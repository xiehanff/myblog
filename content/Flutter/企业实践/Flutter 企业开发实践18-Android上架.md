---
title: Flutter 企业开发实践18-Android上架
date: 2026-05-18
tags:
  - Flutter
  - Android
  - 上架
  - 签名
  - 多渠道打包
  - 应用市场
---

# Android 上架：签名、打包与多渠道分发

## 概述

Android 上架远不是打个 APK 传到商店就结束了。企业应用在发布前得把三件事落实到位，包括 keystore 签名管理、多渠道归因打包以及各个应用市场的合规审核。哪一环出纰漏，轻则渠道数据混成一团没法归因，重则直接被拒审或者上架后遭下架。

这篇文章会从架构取舍的角度，讲清楚每一步背后的原因，以及跳过这些步骤可能带来的后果。

---

## 核心内容

### 1. 应用签名与密钥管理

#### 1.1 为什么 Android 必须签名

Android 系统靠签名做身份验证和完整性校验。覆盖安装时，系统会比对新 APK 和已安装版本的签名，只要不一致就直接拒绝。所以签名密钥一旦丢失，原包名的应用就再也发不了更新了。

密钥管理失控通常会导致三种后果。
- keystore 丢失后无法继续发版，想接着更新就得换包名重新上架，老用户也没法平滑升级
- 密钥泄露，其他人也能冒充应用发版并注入恶意代码
- 多人共用同一个密钥文件，出问题后追查不到版本是由谁签出来的

#### 1.2 签名配置实践 [Android]

Flutter 项目的 Android 签名配置位于 `android/app/build.gradle` 文件中。

```groovy
android {
    // ...

    signingConfigs {
        release {
            // ❌ 硬编码密钥路径，不要这么做
            // storeFile file("my-release-key.jks")

            // ✅ 从环境变量或 local.properties 读取
            def keystoreProperties = new Properties()
            def keystorePropertiesFile = rootProject.file('keystore.properties')
            if (keystorePropertiesFile.exists()) {
                keystoreProperties.load(new FileInputStream(keystorePropertiesFile))
            }

            storeFile file(keystoreProperties['storeFile'])
            storePassword keystoreProperties['storePassword']
            keyAlias keystoreProperties['keyAlias']
            keyPassword keystoreProperties['keyPassword']
        }
    }

    buildTypes {
        release {
            signingConfig signingConfigs.release
            minifyEnabled true
            shrinkResources true
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
        }
    }
}
```

下面这份 `keystore.properties` 配置文件千万不要提交到 Git 仓库。

```properties
storeFile=/path/to/release-key.jks
storePassword=your_store_password
keyAlias=your_key_alias
keyPassword=your_key_password
```

记得在 `.gitignore` 里把这些密钥相关文件排掉。

```
keystore.properties
*.jks
*.keystore
```

#### 1.3 Google Play App Signing（2026年现状）

从 2021 年开始，Google Play 强制启用 Play App Signing。开发者用上传密钥（upload key）签名后上传，Google 会再用托管的签名密钥（app signing key）重新签名并分发。

这套机制带来的差异体现在密钥托管边界上。
- upload key 只在传包环节使用，丢失后可以申请轮换
- app signing key 由 Google 托管且无法导出，不用担心在本地弄丢
- 国内应用市场没有类似机制，签名密钥必须由团队自己保管

平时管密钥可以参照下面几条做法。

| 措施 | 说明 |
|------|------|
| 离线存储 keystore | U 盘/保险柜，至少两份异地备份 |
| 密码与文件分离 | keystore 文件和密码不要存在同一地方 |
| 交接文档 | 记录密钥用途、创建时间、负责人 |
| CI/CD 环境变量 | 密码以加密 secret 形式注入，不落盘 |

#### 1.4 Flutter 构建签名命令

```bash
# 构建 APK（使用 build.gradle 中的签名配置）
flutter build apk --release

# 构建 App Bundle（Google Play 推荐）
flutter build appbundle --release

# 带 Dart 混淆构建
flutter build apk --release --obfuscate --split-debug-info=/<project-name>/symbols
```

---

### 2. 多渠道打包方案

#### 2.1 为什么需要多渠道

国内 Android 分发市场比较分散，华为、小米、OPPO、vivo 和应用宝各自独立。只有区分出用户是从哪个市场安装的应用，后续才能把几件事情跑通。
- 做渠道归因，统计各市场带来的新增用户
- 按渠道维度监控崩溃率和留存率
- 针对特定市场做差异化配置，比如避开某个市场不允许集成的 SDK

如果不做多渠道打包，所有来源的数据都会混在一起，没法核对推广 ROI。

#### 2.2 传统方案：Android Manifest placeholder

```groovy
android {
    productFlavors {
        huawei { manifestPlaceholders = [CHANNEL_VALUE: "huawei"] }
        xiaomi { manifestPlaceholders = [CHANNEL_VALUE: "xiaomi"] }
        oppo { manifestPlaceholders = [CHANNEL_VALUE: "oppo"] }
        vivo { manifestPlaceholders = [CHANNEL_VALUE: "vivo"] }
        tencent { manifestPlaceholders = [CHANNEL_VALUE: "tencent"] }
    }
}
```

对应的 `AndroidManifest.xml` 配置如下。

```xml
<meta-data
    android:name="CHANNEL"
    android:value="${CHANNEL_VALUE}" />
```

这种做法最大的问题在于每个渠道都要重新编译和重新签名，10 个渠道就得完整构建 10 遍。Flutter 项目执行一次 `flutter build` 大概需要 3-5 分钟，10 个渠道加起来至少要耗掉半小时。

#### 2.3 美团 Walle 方案（推荐）

Walle（瓦力）利用了 APK 本身就是 ZIP 归档这一特性，直接把渠道信息写入 ZIP 的 Signing Block，省掉了重新编译和重新签名的步骤。

```
+----------------+
|   APK 内容     |  ← 不动
+----------------+
| Signing Block  |  ← 在这里写入渠道 ID
+----------------+
| Central Dir    |  ← 不动
+----------------+
| End of Central |  ← 不动
+----------------+
```

具体接入流程按顺序操作即可。

1. 在项目级 `build.gradle` 里添加插件依赖。

```groovy
buildscript {
    dependencies {
        classpath 'com.meituan.android.walle:plugin:1.1.7'
    }
}
```

2. 在 App 级 `build.gradle` 里启用插件并配置输出规则。

```groovy
apply plugin: 'walle'

walle {
    // 指定渠道配置文件
    channelFile = file("${project.rootDir}/channel.txt")
    // 自定义 APK 输出路径
    apkOutputDirectory = file("${project.buildDir}/outputs/channels")
    apkFileNameFormat = '${appName}-${packageName}-${channel}-${versionName}-${versionCode}-${buildTime}.apk'
}
```

3. 新建 `channel.txt`，每行写一个渠道名。

```
huawei
xiaomi
oppo
vivo
tencent
qihoo
baidu
```

4. 在 Dart 侧通过 MethodChannel 读取渠道信息。

```dart
import 'package:walle/walle.dart';

// 通过 MethodChannel 调用原生获取
class ChannelUtil {
  static Future<String> getChannel() async {
    // Android 原生侧通过 WalleChannel.getChannel(context) 获取
    const channel = MethodChannel('app_channel');
    return await channel.invokeMethod('getChannel') ?? 'unknown';
  }
}
```

5. 执行下面两条命令生成多渠道包。

```bash
# 先构建一个基线 APK
flutter build apk --release

# 用 Walle 生成多渠道包
./gradlew assembleReleaseChannels
```

两种方案在 10 个渠道下的耗时对比如下。

| 方案 | 10 个渠道耗时 | 原理 |
|------|-------------|------|
| productFlavors | 30-50 分钟 | 每个渠道重新编译 |
| Walle | 10-30 秒 | 只写入渠道信息 |

#### 2.4 自建方案思路

如果不想引入 Walle 依赖，也可以自己实现类似的机制。

- 在 APK 的 `META-INF/` 目录塞个空文件（比如 `META-INF/channel_xiaomi`），利用 ZIP 这块不影响签名的特性
- 这种方式的局限在于 Google Play 不允许 `META-INF` 里多出文件，有些市场也会把这些文件清掉

---

### 3. 主流应用市场上架

#### 3.1 国内六大市场对比 [Android]

| 市场 | 开发者注册 | 审核周期 | 首次审核 | 特殊要求 |
|------|-----------|---------|---------|---------|
| 华为应用市场 | 企业认证 1-3 天 | 1-3 天 | 3-5 天 | 鸿蒙适配说明（2026年建议提供） |
| 小米应用商店 | 企业认证 1 天 | 1-2 天 | 2-3 天 | 隐私政策审核严格 |
| OPPO 软件商店 | 企业认证 1-2 天 | 1-2 天 | 3-5 天 | SDK 列表声明 |
| vivo 应用商店 | 企业认证 1-2 天 | 1-3 天 | 3-5 天 | 实名认证+人脸 |
| 腾讯应用宝 | 企业认证 1-3 天 | 1-3 天 | 3-7 天 | 软著必须提供 |
| 360 手机助手 | 企业认证 1-2 天 | 1-3 天 | 2-5 天 | 安全检测报告 |

#### 3.2 上架通用流程

```
企业资质认证 → 创建应用 → 上传 APK/AAB → 填写商店信息 → 提交审核 → 审核通过 → 上架
```

上架前有几类材料需要提前排进项目计划。

1. 商店素材包括 512x512 图标、至少 4 张不同尺寸的截图、应用简介和更新说明，最好建立统一的管理流程，别等发版时临时凑。
2. 隐私政策 URL 是所有商店的必选项，文案内容必须和实际的数据采集行为保持一致。
3. 软著是应用宝等市场的硬性材料，申请周期通常在 30-60 天，需要提前启动。
4. 按工信部要求，第三方 SDK 清单以及各自的用途都要逐项声明清楚。
5. 自 2024 年 4 月起，App 备案号成了国内所有应用商店上架的必填项，没有备案号连提审入口都进不去。常规办理周期在 20 个工作日上下，建议和软著一起前置到项目排期里。

#### 3.3 Google Play 上架 [Android]

```bash
# 构建 AAB
flutter build appbundle --release

# 上传到 Google Play Console
# 通过浏览器或 fastlane supply 命令行工具
```

上架 Google Play 还要满足下面几项要求。
- Google Play 从 2021-08 起，新应用强制用 AAB（老应用更新还是可以提 APK）
- targetSdkVersion 最低要求（见下节）
- 数据安全声明（Data safety section）
- 内容分级问卷

---

### 4. 各市场审核要点与差异

#### 4.1 通用审核红线

存在下面这些问题的应用，基本会被所有市场直接拒审。
- 没有隐私政策或隐私政策不完整
- 超范围采集个人信息
- 强制索权（不给权限不让用）
- 包含其他市场的下载链接
- 存在 WebView 劫持或诱导下载

#### 4.2 各市场差异化审核

华为对鸿蒙兼容性有要求，Flutter 应用需要声明是否支持鸿蒙。后台服务管得也比较严，不允许常驻通知栏，热更新更是零容忍，一旦检测到动态加载代码就会直接拒审。

小米的隐私政策审核尤为严格，会逐条核对隐私声明和实际采集行为。开屏广告有时长限制，不能超过 5 秒并且必须提供跳过入口，应用内自更新弹窗也要符合平台规范。

OPPO 对 SDK 列表的声明格式有专门要求，并且会严格检查权限申请时机，不能在应用启动时把权限一次性全申请了。应用内的 H5 页面同样需要满足备案要求。

vivo 审核时会实际运行应用进行测试，对耗电和性能有明确要求，启动超过 5 秒就有可能被拒。推送通道也有限制，建议接入厂商推送。

应用宝把软著当作硬性材料，对 QQ 和微信登录分享的 SDK 版本设有最低要求，应用内支付通道也卡得比较严，必须走官方通道。

#### 4.3 Flutter 特有的审核注意事项

| 问题 | 原因 | 解决方案 |
|------|------|---------|
| 首次启动白屏 | Flutter Engine 初始化慢 | 加个启动页（splash screen），非关键模块延迟加载 |
| 体积过大 | Flutter Engine 约 5-8MB | 用 App Bundle + 按需加载（deferred components） |
| WebView 白屏 | 审核人员网络问题 | 加超时提示和重试机制 |
| 推送不生效 | 未集成厂商推送通道 | 必须把各厂商推送 SDK 集成上 |

---

### 5. SDK 版本适配与 targetSdkVersion 要求

#### 5.1 为什么 targetSdkVersion 很重要

`targetSdkVersion` 声明的是你的应用适配到哪个 Android 版本。系统看这个值来决定要不要给你上新版的安全限制。

如果 targetSdkVersion 设得太低，会直接带来下面这些影响。
- Google Play 直接不给上架，而且这个门槛逐年往上调，2025-08-31 起要求 target API 35/Android 15，2026-08-31 起要求 target API 36/Android 16，具体以 Play 官方公告为准
- 国内主流市场也在慢慢跟上
- 用户手机上会弹安全警告

#### 5.2 各市场要求（截至 2026-08）

| 市场 | 最低 targetSdkVersion |
|------|---------------------|
| Google Play | 35（2025-08 起）→ 36（2026-08 起） |
| 华为/小米/OPPO/vivo | 以各商店开发者后台当前公告为准，通常比 Play 晚一到两个版本 |
| 应用宝 | 相对宽松，同样逐年跟进 |

> targetSdk 的门槛不是固定的，Android 每年发新版后商店要求都会往上调。上架前还是以各市场开发者后台当前的公告为准。

在 Flutter 项目里，SDK 版本可以在 Gradle 配置中指定。

```groovy
android {
    defaultConfig {
        minSdkVersion 24    // Flutter 3.35+ 默认值（3.22~3.34 默认 21）
        targetSdkVersion 36 // 满足 2026 年 Google Play 要求
    }
}
```

#### 5.3 版本适配关键变更

升到 targetSdkVersion 33（Android 13）后，有几项变化需要重点关注。
- 通知权限 `POST_NOTIFICATIONS` 必须运行时申请
- 新增 `NEARBY_WIFI_DEVICES` 权限替代部分 `ACCESS_FINE_LOCATION`
- 剪贴板读取有 toast 提示

targetSdkVersion 34（Android 14）带来的主要调整如下。
- 前台服务类型必须声明
- 隐式 Intent 和 Pending Intent 需要指定包名
- `Photo` 和 `Video` 部分权限替代 `READ_MEDIA_*`

targetSdkVersion 35（Android 15）则进一步收紧了界面和后台规则。
- 强制 edge-to-edge 显示（系统栏不再自动留白，需自行处理安全区 insets）
- 前台服务政策进一步收紧

```dart
// Flutter 侧权限适配示例
// 使用 permission_handler 包
Future<void> requestNotificationPermission() async {
  if (Platform.isAndroid) {
    final androidInfo = await DeviceInfoPlugin().androidInfo;
    if (androidInfo.version.sdkInt >= 33) {
      // Android 13+ 必须请求通知权限
      final status = await Permission.notification.request();
      if (!status.isGranted) {
        // 权限被拒绝，降级处理
        log('通知权限被拒绝，部分功能受限');
      }
    }
  }
}
```

#### 5.4 Flutter 版本与 SDK 版本对应关系

| Flutter 版本 | 默认 minSdkVersion | 说明 |
|-------------|-------------------|------|
| 3.10 ~ 3.21 | 19 | |
| 3.22 ~ 3.34 | 21 | |
| 3.35+ | 24 | 当前默认 |

> minSdk 取决于所使用的 Flutter 版本模板，新项目跟着默认值走即可。targetSdk 则由当年的应用商店政策决定，两者是分开维护的。

---

## 常见坑

### 1. Keystore 丢失

开发者离职时没做好 keystore 交接，后续新版本就无法覆盖安装。一旦发生这种情况，只能更换包名重新上架，老用户没法自动更新，所以提前做好备份和交接比事后补救划算得多。

### 2. 多渠道包签名不一致

使用 productFlavors 打包时如果漏配了某个渠道的签名，这个渠道的安装包同样覆盖安装不上。平时应该统一走 `signingConfigs.release`，并在 CI 流水线里加上 `apksigner verify` 校验步骤。

### 3. 渠道信息被覆盖

部分市场会对上传的 APK 重新签名或重新打包，导致 Walle 写入的渠道信息丢失。遇到这类市场可以改用 `productFlavors` 硬编码渠道，或者配合服务端在首次启动时按安装来源记录渠道。

### 4. targetSdkVersion 升级后权限崩了

比如从 31 直接升到 34，原本正常的通知、位置等功能可能会突然失效。每次上调 targetSdkVersion 前，最好对照 Android 版本变更日志逐条检查，再把所有权限相关链路回归测一遍。

### 5. 应用宝软著卡住

应用宝审核必须提供软著，而软著申请通常要等 30-60 天。项目立项初期就应该同步提交申请，别等到快发版了才想起来。

---

## 面试追问

### 多渠道打包你是怎么做的？

回答时可以从选型理由讲起，说明 Walle 免重新编译、出包快，再讲清楚它把渠道信息写进 APK Signing Block 的原理，最后补充端上怎么读取以及归因统计怎么落地。

### 各个应用市场审核有什么坑？

按市场把差异化要求列清楚，比如华为的鸿蒙适配、小米严格的隐私政策核对、应用宝强制要求的软著，以及 OPPO 和 vivo 对权限申请时机的检查，顺便强调这些材料要前置准备。

### targetSdkVersion 升级你遇到过什么问题？

可以拿 33 到 34 的升级作为例子，讲清前台服务类型声明、通知权限运行时申请和分区存储适配这些变化，重点落在回归测试和兼容性验证是怎么做的。

### 密钥管理你们是怎么做的？

从团队和流程层面回答，说明 keystore 离线备份、密码与文件分开存放、CI/CD 中使用加密 secret 注入以及保留交接文档。如果涉及 Google Play，还可以补充 Play App Signing 的双密钥机制。

### 如果让你设计一套自动化上架流水线，你会怎么设计？

沿着代码提交、自动构建、自动签名、Walle 多渠道打包、调用各市场 API 或 fastlane 自动提审、审核状态监控和上架通知这条链路展开，重点讲不同市场 API 能力差异带来的适配成本，以及审核被拒后怎么处理回退。

---

## 参考资源

- [Android 应用签名官方文档](https://developer.android.com/studio/publish/app-signing)
- [美团 Walle 多渠道打包](https://github.com/Meituan-Dianping/walle)
- [Google Play Console 帮助](https://support.google.com/googleplay/android-developer)
- [Android 14 行为变更](https://developer.android.com/about/versions/14/behavior-changes-14)
- [各应用市场开发者平台汇总](https://dev.umiuni.com/appstores)
