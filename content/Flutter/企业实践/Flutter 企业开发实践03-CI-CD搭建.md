---
title: Flutter 企业开发实践03-CI-CD搭建
date: 2026-06-01
tags:
  - Flutter
  - CI/CD
  - GitHub Actions
  - Fastlane
  - 企业级
  - 自动化
---

# CI/CD 搭建

## 概述

没有 CI/CD 的团队发版往往挺折腾。开发手动跑 `flutter build`，等着编译，手动签名，再手动上传，发现打包配置写错了还得重来一遍。发一次版半天就没了，每次都容易出错。

CI/CD 想做的事很直接，就是把人工操作写成代码。构建步骤落进 YAML，签名证书交给密钥管理，分发让脚本跑，人只要点一下发布按钮，甚至这一步也可以省掉。

这篇文章会讲 CI 流水线设计、多环境管理、签名和证书的安全处理，以及 Flutter 专用 CI 方案的取舍。

---

## 一、GitHub Actions / GitLab CI 配置

### 1.1 Flutter 项目的 CI 流水线设计

一条完整的 CI 流水线通常包含这几个环节。

```
Push/PR → Lint → Test → Build → Archive → Distribute
```

下面是一份 GitHub Actions 配置。

```yaml
name: Flutter CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  lint-and-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: subosito/flutter-action@v2
        with:
          flutter-version: '3.22.0'
          channel: 'stable'
      - run: flutter pub get
      - run: dart analyze --fatal-infos
      - run: dart format --set-exit-if-changed .
      - run: flutter test --coverage
      - uses: codecov/codecov-action@v5
        with:
          files: coverage/lcov.info

  build-android:
    needs: lint-and-test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: subosito/flutter-action@v2
        with:
          flutter-version: '3.22.0'
      # 解码签名文件
      - name: Decode keystore
        run: echo "${{ secrets.KEYSTORE_BASE64 }}" | base64 -d > android/app/keystore.jks
      - name: Create key.properties
        run: |
          echo "storePassword=${{ secrets.KEYSTORE_PASSWORD }}" > android/key.properties
          echo "keyPassword=${{ secrets.KEY_PASSWORD }}" >> android/key.properties
          echo "keyAlias=${{ secrets.KEY_ALIAS }}" >> android/key.properties
          echo "storeFile=keystore.jks" >> android/key.properties
      - run: flutter build apk --release
      - uses: actions/upload-artifact@v4
        with:
          name: release-apk
          path: build/app/outputs/flutter-apk/app-release.apk

  build-ios:
    needs: lint-and-test
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - uses: subosito/flutter-action@v2
        with:
          flutter-version: '3.22.0'
      - name: Install Apple certificates
        uses: apple-actions/import-codesign-certs@v2
        with:
          p12-file-base64: ${{ secrets.IOS_CERTIFICATE_BASE64 }}
          p12-password: ${{ secrets.IOS_CERTIFICATE_PASSWORD }}
      - name: Install provisioning profile
        run: |
          mkdir -p ~/Library/MobileDevice/Provisioning\ Profiles
          echo "${{ secrets.PROVISIONING_PROFILE_BASE64 }}" | base64 -d > ~/Library/MobileDevice/Provisioning\ Profiles/profile.mobileprovision
      - run: flutter build ios --release --no-codesign
      - name: Archive & Export
        run: |
          cd ios
          xcodebuild -workspace Runner.xcworkspace -scheme Runner \
            -archivePath build/Runner.xcarchive archive \
            -destination 'generic/platform=iOS'
          xcodebuild -exportArchive \
            -archivePath build/Runner.xcarchive \
            -exportOptionsPlist ExportOptions.plist \
            -exportPath build/ipa
      - uses: actions/upload-artifact@v4
        with:
          name: release-ipa
          path: ios/build/ipa/*.ipa
```

### 1.2 GitLab CI 不一样在哪

比起 GitHub Actions，GitLab CI 在几个地方有些区别。

1. Runner 可以自建。拿台 Mac mini 当 Runner，就能省下 macOS 机器的分钟费。
2. 环境变量在 `Settings → CI/CD → Variables` 里配置，支持 Protected（仅保护分支可用）和 Masked（日志里自动打码）。
3. 缓存机制更适合自建 Runner，缓存目录直接留在本地。

```yaml
# .gitlab-ci.yml
stages:
  - test
  - build

flutter_test:
  stage: test
  tags:
    - mac-mini  # 自建 Runner 的 tag
  script:
    - flutter pub get
    - flutter test
  cache:
    paths:
      - .dart_tool/
      - build/

build_android:
  stage: build
  tags:
    - mac-mini
  script:
    - flutter build apk --release
  artifacts:
    paths:
      - build/app/outputs/flutter-apk/app-release.apk
  only:
    - main
```

### 1.3 CI 里怎么管 Flutter 版本

```yaml
# 方式1：固定版本（推荐生产环境）
- uses: subosito/flutter-action@v2
  with:
    flutter-version: '3.22.0'

# 方式2：从 pubspec.yaml 读版本（版本只维护这一处）
# 注意：flutter-version-file 读的是 pubspec 里的 environment.flutter 字段
# （不是 environment.sdk，那是 Dart SDK 约束如 ^3.4.0，当版本号用会直接失效）
- uses: subosito/flutter-action@v2
  with:
    flutter-version-file: pubspec.yaml

# pubspec.yaml 里要这样写：
# environment:
#   sdk: ^3.4.0
#   flutter: 3.22.0   ← flutter-version-file 读的是这一行

# 方式3：用 FVM（Flutter Version Management）
# 注意 GitHub 托管的 runner 没预装 fvm，得先装：
# - run: dart pub global activate fvm && echo $HOME/.pub-cache/bin >> $GITHUB_PATH
- run: fvm flutter build apk --release
```

我个人更推荐方式 2。版本号只在 `pubspec.yaml` 里维护一处，YAML 和 pubspec 不会对不上。不过得注意，它读取的是 `environment.flutter` 那一行，如果写进了 `sdk` 约束里，CI 会悄悄用错版本。

---

## 二、Fastlane 自动化打包

### 2.1 为什么还要上 Fastlane

CI 平台跑 `flutter build` 很轻松，但后面的签名和上架比较琐碎。`[Android]` 这边要生成签名 APK、上传 Google Play、填写发版说明。`[iOS]` 则要匹配证书、Archive、导出 IPA，再上传 App Store Connect 并提交审核。

Fastlane 把这些琐碎步骤收成了一条命令，而且不绑定特定平台，GitHub Actions 和 GitLab CI 都能共用同一套配置。

### 2.2 Fastlane 配置

```
项目根目录/
├── android/
│   └── fastlane/
│       ├── Appfile        # 包名、JSON 密钥路径
│       └── Fastfile       # 打包逻辑
├── ios/
│   └── fastlane/
│       ├── Appfile        # Bundle ID、Apple ID
│       ├── Fastfile
│       └── Matchfile      # 证书管理配置
└── Gemfile                # Ruby 依赖锁定
```

Android 对应的 Fastfile 如下。

```ruby
default_platform(:android)

platform :android do
  desc "Build and upload to Google Play"
  lane :release do
    sh("flutter build appbundle --release")
    upload_to_play_store(
      track: 'internal',
      aab: '../build/app/outputs/bundle/release/app-release.aab',
      json_key: 'path/to/service-account.json'
    )
  end
end
```

iOS 对应的 Fastfile 如下。

```ruby
default_platform(:ios)

platform :ios do
  desc "Build and upload to App Store Connect"
  lane :release do
    match(type: "appstore", readonly: true)  # 从 Git 仓库拉取证书
    sh("flutter build ios --release --no-codesign")
    build_ios_app(
      workspace: "Runner.xcworkspace",
      scheme: "Runner",
      export_method: "app-store",
      output_directory: "./build"
    )
    upload_to_app_store(
      skip_screenshots: true,
      skip_metadata: true
    )
  end
end
```

### 2.3 match：证书管理

iOS 证书管理向来最容易翻车。`match` 的办法是把证书和 Provisioning Profile 存进一个私有 Git 仓库，团队成员和 CI 都从仓库里拉取。

```ruby
# Matchfile
git_url("https://github.com/your-org/certificates")
storage_mode("git")
type("appstore")
app_identifier("com.your.app")
username("your@apple-id.com")
```

安全上需要留意三件事。
1. 证书仓库用 `match_password` 加密。
2. CI 里密码通过环境变量注入，别写死在配置文件中。
3. 证书仓库收紧读取权限，只开放给 CI 和指定的开发者。

---

## 三、多环境管理（dev/staging/prod）

### 3.1 为什么一个 App 要分三个环境

| 环境 | 用途 | 后端 | 安装方式 |
|---|---|---|---|
| dev | 开发自测 | 本地/开发服务器 | 直接运行 |
| staging | 测试团队验证 | 预发布服务器 | 内测分发 |
| prod | 线上用户 | 生产服务器 | 应用商店 |

三个环境可能会同时装在一台测试机上，所以每个环境都得有不同的包名或 Bundle ID。

### 3.2 Flutter 多环境配置方案

如果希望同时装多个环境，推荐使用 Flavor。Android 这边用 `productFlavors`，iOS 这边配 Xcode Scheme。

```groovy
// android/app/build.gradle
android {
  flavorDimensions = ["environment"]
  productFlavors {
    dev {
      dimension = "environment"
      applicationIdSuffix = ".dev"
      resValue "string", "app_name", "MyApp-Dev"
    }
    staging {
      dimension = "environment"
      applicationIdSuffix = ".staging"
      resValue "string", "app_name", "MyApp-Staging"
    }
    prod {
      dimension = "environment"
      resValue "string", "app_name", "MyApp"
    }
  }
}
```

```bash
# 构建 dev 环境
flutter build apk --flavor dev
flutter build ios --flavor dev
```

iOS 这边得建对应的 Scheme，例如 `Runner-dev`、`Runner-staging`（prod 可以直接用默认 Scheme，也可以建 `Runner-prod`）。

还有一种轻量方案是 dart-define，不用动原生配置，靠编译时常量就能切环境。

```bash
flutter build apk \
  --dart-define=ENV=staging \
  --dart-define=API_URL=https://staging.api.com
```

```dart
// 读取配置
class EnvConfig {
  static const env = String.fromEnvironment('ENV', defaultValue: 'dev');
  static const apiUrl = String.fromEnvironment('API_URL', defaultValue: 'http://localhost:8080');
}
```

两者最大的差别在于能不能改包名。Flavor 可以让多个环境在同一台设备上共存，dart-define 做不到这一点，测试机要同时装好几个环境的包时，还是得用 Flavor。

### 3.3 环境配置文件管理

```
lib/
├── config/
│   ├── app_config.dart       # 抽象类
│   ├── dev_config.dart       # dev 实现
│   ├── staging_config.dart   # staging 实现
│   └── prod_config.dart      # prod 实现
```

```dart
abstract class AppConfig {
  String get apiBaseUrl;
  String get appName;
  bool get enableLogging;
  Duration get apiTimeout;
}

class DevConfig implements AppConfig {
  @override
  String get apiBaseUrl => 'http://10.0.2.2:8080'; // Android 模拟器访问宿主机
  @override
  String get appName => 'MyApp-Dev';
  @override
  bool get enableLogging => true;
  @override
  Duration get apiTimeout => const Duration(seconds: 30);
}

class ProdConfig implements AppConfig {
  @override
  String get apiBaseUrl => 'https://api.myapp.com';
  @override
  String get appName => 'MyApp';
  @override
  bool get enableLogging => false;
  @override
  Duration get apiTimeout => const Duration(seconds: 10);
}
```

接着在 DI 层按环境变量注册对应配置。

```dart
void setupDependencies() {
  final config = switch (EnvConfig.env) {
    'prod' => ProdConfig(),
    'staging' => StagingConfig(),
    _ => DevConfig(),
  };
  Get.put<AppConfig>(config);
}
```

---

## 四、自动化测试在 CI 中的集成

### 4.1 测试金字塔

```
        ┌──────────┐
        │  E2E 测试  │  ← 少量，慢，验证核心流程
       ┌┴──────────┴┐
       │  Widget 测试  │  ← 中量，验证 UI 交互
      ┌┴────────────┴┐
      │   单元测试     │  ← 大量，快，验证业务逻辑
     └──────────────┘
```

### 4.2 CI 里跑哪些测试

```yaml
# 单元测试：每次 PR 都跑
- run: flutter test --coverage

# Widget 测试：合并到 main 时跑
- run: flutter test test/widgets/

# 集成测试：发版前跑（要真机）
- run: flutter test integration_test/
  # GitHub Actions 里用 reactivecircus/android-emulator-runner
```

### 4.3 集成测试在 CI 里的麻烦

集成测试依赖真机或模拟器，在 CI 里配置起来相对繁琐。Android 可以直接用模拟器 action。

```yaml
- uses: reactivecircus/android-emulator-runner@v2
  with:
    api-level: 33
    script: flutter test integration_test/
```

iOS 侧需要在 macOS Runner 上拉起模拟器。

```yaml
- name: Run integration tests
  run: |
    xcrun simctl create "iPhone 15" "iPhone 15" iOS17.0
    flutter test integration_test/ -d "iPhone 15"
```

集成测试本身容易抖动，模拟器启动慢，UI 渲染时序也拿不准。实践里一般只给购买、注册这类核心流程写集成测试，把失败重试次数设为 1 次，而且不卡 PR 合并，只在发版前做拦截。

### 4.4 测试覆盖率门禁

```yaml
- name: Check coverage
  run: |
    flutter test --coverage
    # 移除 generated 文件
    lcov --remove coverage/lcov.info 'lib/**/*.g.dart' 'lib/**/*.freezed.dart' -o coverage/lcov.info
    # 生成报告
    genhtml coverage/lcov.info -o coverage/html
    # 检查阈值（示例：核心模块覆盖率 > 80%）
    COVERAGE=$(lcov --summary coverage/lcov.info 2>&1 | grep lines | awk '{print $2}' | sed 's/%//')
    if (( $(echo "$COVERAGE < 80" | bc -l) )); then
      echo "Coverage $COVERAGE% is below 80%"
      exit 1
    fi
```

---

## 五、Codemagic / Bitrise 等 Flutter 专用 CI 方案

> 补一条历史说明，Visual Studio App Center 已于 2025 年 3 月 31 日正式退役（微软官方公告，账号和 API 均已停用）。网上还能搜到不少 App Center 的分发教程，现在都用不了了，选型时直接避开。

### 5.1 专用 CI vs 通用 CI

| 维度 | GitHub Actions / GitLab CI | Codemagic | Bitrise |
|---|---|---|---|
| 配置自由度 | 极高 | 中 | 中高 |
| macOS 机器 | 按分钟计费（2026-01 起降价：标准 macOS 约 $0.062/min、M1 larger runner 约 $0.102/min；macOS 任务按约 10 倍分钟数消耗配额） | 包含在套餐内 | 包含在套餐内 |
| Flutter 预装 | ❌ 需手动安装 | ✅ 开箱即用 | ✅ 开箱即用 |
| iOS 签名管理 | 需自己处理 | ✅ 自动化签名 | ✅ 自动化签名 |
| 免费额度 | 2000 min/月（Linux 计） | 500 min/月 | 有免费档（以官网为准） |
| 适合场景 | 需要定制流水线 | 快速上手、小团队 | 移动专项、需要托管 Mac 集群 |

### 5.2 Codemagic 配置示例

```yaml
# codemagic.yaml
workflows:
  ios-workflow:
    name: iOS Release
    environment:
      ios_signing:
        distribution_type: app_store
        bundle_identifier: com.your.app
      flutter: stable
    scripts:
      - name: Get Flutter packages
        script: flutter pub get
      - name: Run unit tests
        script: flutter test
      - name: Build IPA
        script: |
          flutter build ipa --release \
            --export-options-plist=/Users/builder/export_options.plist
    artifacts:
      - build/ios/ipa/*.ipa
    publishing:
      app_store_connect:
        apple_id: your@apple-id.com
        password: $APP_STORE_CONNECT_PASSWORD
```

### 5.3 怎么选

团队不到 5 人且预算充足的话，选 Codemagic 能省掉搭建 CI 和管签名的不少麻烦。中大型团队通常更适合 GitHub Actions 或 GitLab CI 配合 Fastlane，方便按需定制。如果手里已经有 macOS 机器，自建 GitLab Runner 长期下来最省钱。

---

## 六、构建产物分发与内测分发

### 6.1 分发渠道

| 平台 | 内测分发 | 生产分发 |
|---|---|---|
| Android | Firebase App Distribution / 蒲公英 | Google Play / 国内各应用市场 |
| iOS | TestFlight | App Store |

### 6.2 Firebase App Distribution 集成

```yaml
# GitHub Actions 中的分发步骤
- name: Distribute to testers
  uses: wzieba/Firebase-Distribution-Github-Action@v1
  with:
    appId: ${{ secrets.FIREBASE_APP_ID }}
    serviceCredentialsFileContent: ${{ secrets.FIREBASE_CREDENTIALS }}
    groups: internal-testers
    file: build/app/outputs/flutter-apk/app-release.apk
```

### 6.3 TestFlight 自动分发

```ruby
# Fastfile 中
lane :beta do
  build_ios_app(...)
  upload_to_testflight(
    # 二选一，两个参数互相矛盾：
    # - skip_waiting: 上传完就返回，但此时构建还没处理完，
    #   不能 distribute_external（会静默失败）
    # - 等待处理完成后再分发到外部测试组
    skip_waiting_for_build_processing: false,
    distribute_external: true,
    groups: ["Internal Testers"]
  )
end
```

### 6.4 完整的发版自动化流程

```
开发者打 tag (v1.2.0)
  → CI 触发构建
    → 运行全量测试
    → 构建 Android AAB + iOS IPA
    → 上传到 Firebase / TestFlight
    → 创建 GitHub Release
    → 通知团队（Slack / 飞书 Webhook）
```

```yaml
# 自动创建 Release
- name: Create GitHub Release
  uses: softprops/action-gh-release@v1
  with:
    tag_name: ${{ github.ref_name }}
    name: Release ${{ github.ref_name }}
    files: |
      build/app/outputs/flutter-apk/app-release.apk
      ios/build/ipa/*.ipa
```

---

## 常见坑

### 1. CI 里 Flutter 版本和本地对不上

本地用 Flutter 3.22 开发，CI 却拿 3.19 去构建，编译往往直接报错。比较稳的做法是在 `pubspec.yaml` 的 `environment.flutter` 字段写死版本号，CI 里用 `flutter-version-file: pubspec.yaml` 来读取。留意别写错位置，`environment.sdk` 是 Dart SDK 约束，两者不是同一个字段。

### 2. iOS 签名在 CI 里反复失败

证书过期、Profile 对不上、Keychain 访问权限，iOS 签名问题经常占去 CI 调试时间的一半（50%）。用 `match` 统一托管证书会省心很多，CI 里一律用 `match` 的 `readonly` 模式拉取，别让 CI 创建新证书。

### 3. 构建缓存没用上

每次 CI 都从零跑 `flutter pub get` 再重新编译，动辄耗掉 10 多分钟。把 `.dart_tool/` 和 `build/` 目录缓存下来，就能复用 Flutter 的增量编译。

```yaml
- uses: actions/cache@v3
  with:
    path: |
      ~/.pub-cache
      .dart_tool
    key: ${{ runner.os }}-pub-${{ hashFiles('**/pubspec.lock') }}
```

### 4. 多环境打包容易搞混配置

有时候 staging 的包打出去了，里面配的却是 prod 的 API 地址。可以在 App 启动页显眼的位置标出当前环境，比如挂一个红色角标 STAGING，同时在打包脚本里加一步校验。

### 5. 集成测试的时序问题

`pumpAndSettle()` 在性能偏弱的 CI 机器上容易超时。可以把 `pumpAndSettle()` 换成 `pump(Duration)`，或者把 `pumpAndSettle` 的超时时间调大一些。

---

## 面试追问

### CI 流水线中 lint 和 test 哪个先跑？

一般让 lint 跑在前面。lint 只需秒级就能给出反馈，格式和明显的代码问题很快就能暴露出来。test 要等几分钟，排在后面，开发者不用苦等测试跑完才发现低级错误。

### Flutter 的 CI 构建时间太长怎么办？

1. 缓存 pub cache 和 build 目录。
2. 拆分 Job 并行，让 Android 和 iOS 的构建同时跑。
3. 按变更范围构建。PR 只改了 Dart 代码就两端都编，只改了 Android 原生代码就只编 Android。
4. 使用 self-hosted Runner，自建 macOS 机器可以省掉冷启动开销。
5. 如果前面步骤已经跑过 pub get，后面可以加上 Flutter 的 `--no-pub` 选项。

### iOS 证书管理的最佳实践是什么？

1. 用 `match` 统一管证书，或者手动存进加密的 Git 仓库。
2. CI 里开启 `readonly: true` 模式，不创建也不修改证书。
3. 证书过期前 30 天自动告警。
4. 做好环境隔离，dev/staging/prod 各用各的 Bundle ID 和证书，互不影响。

### 如何实现"一键发版"？

1. 开发者在 GitHub 上打一个 Release Tag。
2. CI 监听 Tag 创建事件，自动触发发版流水线。
3. 流水线依次执行测试、构建、签名、上传商店和通知。
4. 所有证书、密钥、密码这类敏感信息都放在 CI 的 Secret 里，YAML 中只引用变量名。

### 多个 Flutter App 共享 CI 配置怎么管理？

1. 把通用的 CI 步骤模板化，抽成 GitHub Actions 的 Composite Action 或 GitLab CI 的 include 文件。
2. 每个 App 特有的配置，通过环境变量覆盖。
3. Fastlane 的通用 lane 可以抽成 Ruby Gem 给各 App 引用。
4. Flutter、Ruby、CocoaPods 这些依赖版本统一登记在团队 Wiki 里维护。

---

## 参考资源

- [Flutter 官方 - CI/CD 指南](https://docs.flutter.dev/deployment/cd)
- [Fastlane 官方文档](https://docs.fastlane.tools/)
- [Codemagic 官方文档](https://docs.codemagic.io/)
- [GitHub Actions - Flutter 工作流模板](https://github.com/marketplace/actions/flutter-action)
- [match - 证书管理最佳实践](https://docs.fastlane.tools/actions/match/)
