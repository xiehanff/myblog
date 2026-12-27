---
title: Flutter 企业开发实践22-热更新与发版
date: 2026-08-24
tags:
  - Flutter
  - 热更新
  - Shorebird
  - flutter_patcher
  - 自托管
  - 发版策略
  - 灰度发布
---

# 热更新与发版——从"能不能"到"自托管怎么落地"

> 热更新是 Flutter 工程化里被问得最多、也最容易答错的题目。
> 这篇聊清楚三件事。Flutter 为什么做不了 RN 那种热更新，2026 年真实的方案格局什么样，以及自托管方案从打补丁、服务端灰度到崩溃回滚怎么落地。
> 自托管部分以开源库 flutter_patcher（0.1.4，MIT 协议）的源码为例拆解。加载注入、原子安装、签名校验和熔断回滚这些层的设计，基本就是企业级热更新的通用考题。

版本说明，flutter_patcher 部分基于 0.1.4 源码（2026-08，GitHub `xuelinger2333/flutter_patcher`）。Shorebird 现状截至 2026-08，商业条款以官网为准。文里的代码都照着真实 API 写，没在真机跑通的流程会明确标出来。

---

## 概述

结论放前面，细节后面逐节展开。

1. iOS 上不存在合规的热更新。App Store 审核条款 2.5.2 禁止下载并执行可动态改变行为的代码，政策层面就把这条路堵死了。
2. Android 上技术可行，但主路径只有一条。Release 模式下 Dart 代码 AOT 编译成 `libapp.so`，所谓热更新就是在下次冷启动时让引擎加载一份新的 `libapp.so`。Shorebird（云端托管，引擎级差量）和 flutter_patcher（自托管，整包替换）只是同一条路上的两种工程实现。
3. 热更新只能用来应急，替代不了完整的发版策略。灰度发布控制影响范围，功能开关负责远程止血，强制更新处理严重漏洞和接口不兼容，加急审核用来救火。这几样加在一起，比热更新本身更常在面试里考到。

---

## 核心内容

### 1. Flutter 为什么做不了 RN 式热更新

#### 1.1 编译模式对比

| 维度 | React Native | Flutter（Release） |
|------|-------------|---------|
| 运行方式 | JavaScript 引擎执行 JS Bundle（0.76+ 默认新架构，JSI 直连） | Dart AOT 编译为原生机器码 |
| 更新单元 | 替换 JS Bundle 文件 | 替换整个 AOT 产物（`libapp.so`） |
| 典型补丁体积 | Bundle 差量（业务复杂度决定） | Shorebird 差量通常 KB 级；自托管为整包替换，MB 级 |
| 安全性 | Bundle 可被反编译阅读 | AOT 机器码难以逆向 |

核心原因在编译模式。Flutter 的 Release 模式走 AOT（Ahead-of-Time）编译，Dart 代码连同依赖的 Dart 运行时快照一起编进了 `libapp.so`。它没法像脚本那样动态解释执行，想改内容无非两条路，要么把整个产物重新编一遍，要么在引擎加载之前把文件换掉。

#### 1.2 理论上的绕过方案与缺陷

| 方案 | 原理 | 致命缺陷 |
|------|------|---------|
| JIT 模式 | Release 也用 JIT 执行 | iOS 系统层面禁止自修改可执行内存；Android 上失去 AOT 的启动与峰值性能优势 |
| 下发 Dart Kernel | 编译为 Kernel Snapshot 动态加载 | iOS 违反 2.5.2；Android 上引擎不支持运行时切换入口 |
| WebView 壳 | 业务逻辑放 H5 | 不是 Flutter，体验退化 |
| 动态布局引擎 | JSON/DSL 驱动 UI | 只能改外观不能改逻辑，双端一致性维护成本高 |
| **替换 libapp.so** | 冷启动前换掉 AOT 产物 | **Android 上可行，这就是下文全部内容的起点** |

#### 1.3 Flutter 官方的立场

Flutter 团队明确表过态不支持 AOT 热更新，主要出于三点考虑。

1. 安全模型。动态加载代码会绕过操作系统的代码签名体系。
2. 测试成本。线上版本本来就碎，基线和补丁的组合数会随着发布次数一路涨上去，质量保障难度是指数级上升的。
3. 责任边界。官方如果真提供了这个能力，就得给各个渠道的合规后果背书。

所以现实里的选择很清楚，iOS 按正常发版节奏走，Android 只在合规允许的渠道里接第三方方案。

---

### 2. 2026 年的方案格局

#### 2.1 Shorebird：云端托管的代码推送

Shorebird 是目前最成熟的 Flutter 代码推送商业方案，支持 Android、iOS、Mac、Windows、Linux 五端的 Dart 代码补丁（`shorebird release ios` / `shorebird patch ios`，注意 iOS 补丁只支持真机，不支持模拟器）。它在自己的构建工具链里改了 Dart 编译器，构建基线版本时会记下元数据，改完代码后能直接生成引擎级差量补丁，等客户端下次重启生效。

基本工作流如下。

```bash
dart pub global activate shorebird_cli
shorebird login
shorebird init          # 在项目里生成 shorebird.yaml

shorebird release android --artifact apk   # 发布基线版本
# ……修 bug 后……
shorebird patch android                    # 产出差量补丁
shorebird patches list --release-version 1.0.0+1   # 查看某基线下的补丁
```

使用时有几个容易答错的地方。

- 补丁在下次冷启动才生效，不会在当前进程里直接热替换。
- 免费档限制的是每月补丁安装量，跟补丁条数无关，具体额度以官网定价页为准。
- iOS 合规性仍有解释空间。Shorebird 官方声称自己的补丁机制符合 App Store 条款，但要不要上还得各团队自行评估，部分国内渠道明确禁止。
- Native 代码和 `pubspec.yaml` 里的依赖都改不了。

#### 2.2 自托管：flutter_patcher

因为企业内网分发、私有渠道或数据合规要求，代码不能交给第三方云的时候，就只能走自托管。开源库 [flutter_patcher](https://pub.dev/packages/flutter_patcher)（MIT）把替换 libapp.so 这条路完整做成了工程方案，能力概况如下。

| 能力 | 说明 |
|------|------|
| 更新范围 | Dart 代码 + 在 `pubspec.yaml` 注册的 Flutter 资产 |
| 生效时机 | 下次冷启动 |
| 完整性 | MD5 + 可选 Ed25519 签名（Android 13+ 原生验签） |
| 崩溃保护 | 启动失败自动回滚 + 坏补丁黑名单 |
| 托管 | 任意 HTTP 服务：自己的 CDN / 对象存储 / nginx 静态目录 |
| 平台 | 仅 Android；iOS/macOS/桌面/Web 上所有 API 为安全空操作 |
| 版本约束 | Flutter ≥3.3（loader 注入在 3.19~3.44 验证过）、minSdk 24、AGP 8.11+、Kotlin 2.2.20+、JDK 17 |

#### 2.3 对比与选型

|                | Shorebird                | flutter_patcher（自托管）     | 纯发版            |
|----------------|--------------------------|------------------------------|-------------------|
| 平台           | Android/iOS/Mac/Win/Linux | 仅 Android                   | 双端              |
| 补丁形态       | 引擎级差量（KB 级）      | 整包 libapp.so（MB 级）+ 资产 | —                 |
| 依赖的云       | Shorebird 云（必须）      | 自己的服务器（必须自建）      | 无                |
| 回滚/熔断      | 云端控制                 | 端侧自动 + 服务端停发         | 渠道灰度          |
| 适用           | 快速迭代产品、双端诉求    | 企业内部分发、私有渠道、强合规 | 渠道政策严格的产品 |

选型上直接看需求。需要支持 iOS 或者不想自己搭基础设施，就用 Shorebird。只在 Android 私有渠道发、要求代码不出自家服务器的，选自托管。上架 Google Play 的应用则不要碰任何运行时下发可执行代码的方案，具体边界看下面。

#### 2.4 合规边界

- Google Play 政策禁止应用在运行时下载可执行代码。自托管热更新只适用于自控分发渠道，比如企业内部分发、官网直发，以及国内不限制这一点的应用商店（以各渠道当前政策为准）。
- 华为等部分国内市场对热更新有明确限制，接入前要逐个渠道核对。
- iOS 受 2.5.2 条款约束，不要碰。

---

### 3. 自托管原理：冷启动替换 libapp.so（源码剖析）

下面拿 flutter_patcher 0.1.4 的源码拆开看整条链路，顺便把自研热更新方案设计里常考的点串起来。

#### 3.1 三种角色

```text
开发机                     服务端                      用户设备
────────                 ──────────                 ──────────
改 Dart 代码               存储与分发                  检查更新
  │                          │                          │
flutter build apk          上传 patch.zip              applyPatch() 下载+校验+落盘
  │                          │                          │
pack CLI 抽取产物   ───→   CDN / 对象存储   ─────────→  下次冷启动加载
                                                        │
                                                 启动成功 → 继续用
                                                 启动失败 → 自动回滚
```

#### 3.2 注入时机：为什么是 ContentProvider

想替换 `libapp.so`，必须抢在 Flutter 引擎初始化之前把磁盘补丁校验和加载路径替换做完。Android 进程启动顺序是固定的，大概像下面这样。

```text
Application.attachBaseContext()
  ↓
installContentProviders()   ← flutter_patcher 的 AutoInitProvider 在这里执行
  ↓
Application.onCreate()
  ↓
Activity 创建 → 首次初始化 FlutterEngine → FlutterInjector 开始被使用
```

插件挂了一个不暴露任何数据的 `ContentProvider`（`FlutterPatcherAutoInitProvider`），借 `installContentProviders()` 的时机做补丁加载。这个节点比 `Application.onCreate` 早，也必然早于 Activity。Firebase 和 WorkManager 的自动初始化用的是同一个办法，好处是宿主不用改自己的 Application 类。

唯一的例外是宿主在 `attachBaseContext` 里就预热了 FlutterEngine 的大型混合工程。这时引擎创建早于 provider，自动注入来不及。这类项目得在 Manifest 里把自动初始化摘掉，改成手动调用。

```xml
<provider
    android:name="com.flutter_patcher.flutter_patcher.FlutterPatcherAutoInitProvider"
    android:authorities="${applicationId}.flutter_patcher.autoinit"
    tools:node="remove" />
```

```kotlin
class MyApp : FlutterApplication() {
    override fun attachBaseContext(base: Context) {
        super.attachBaseContext(base)
        FlutterPatcherApplication.attachPatcher(base) // 手动挂载
    }
}
```

#### 3.3 LoaderHook：反射替换 FlutterLoader

这是整套方案里最偏底层的一步。Flutter 的 Android embedding 有个单例 `FlutterInjector`，内部持有 `FlutterLoader`，引擎初始化时靠它定位 AOT 产物。flutter_patcher 在 `LoaderHook.kt` 里做了两件事。

1. 通过反射拿到 `FlutterInjector` 实例上的 `flutterLoader` 字段。
2. 用自定义的 `PatchedFlutterLoader` 把它换掉，子类只重写下面这一个方法。

```kotlin
// PatchedFlutterLoader（节选，源码 android/.../LoaderHook.kt）
override fun ensureInitializationComplete(context: Context, args: Array<String>?) {
    val patched = (args ?: emptyArray()).toMutableList()
    patched.add("--aot-shared-library-name=$patchSoPath")   // 指向补丁 so 的绝对路径
    if (!patchAssetsPath.isNullOrEmpty()) {
        patched.add("--flutter-assets-dir=$patchAssetsPath")
    }
    super.ensureInitializationComplete(context, patched.toTypedArray())
}
```

引擎参数 `--aot-shared-library-name` 从 Flutter 1.x 起就一直存在，可以接受任意文件路径。引擎本身就支持从指定路径加载 AOT 产物，只是默认情况下没人传这个参数。

反射依赖 Flutter 内部字段名，插件为此加了三层防御。

| 层级 | 策略 | 风险 |
|------|------|------|
| 1 | 候选字段名精确匹配（默认 `flutterLoader`，可通过 `init(loaderFieldCandidates: [...])` 下发新名字） | 无 |
| 2 | 按字段类型匹配（`FlutterLoader` 或其子类） | 无 |
| 3 | 启发式（首个非 static 非 ExecutorService 字段） | 可能命错字段，**默认关闭** |

第 3 层默认关着。宁可退回内置 so，也别注到错误字段上引发无法预测的崩溃。做热更新，fail-safe 应该排在成功率前面。

#### 3.4 资产热更新：AssetManifest 合并与私有资产包

替换 `libapp.so` 只管 Dart 代码，图片、JSON 这类资产走的是另一条链路（0.1.3+ 支持）。装补丁的时候，插件会在本地合成一份完整的资产包。

1. 把基线 APK 里 `assets/flutter_assets/*` 全量拷到 staging 目录。
2. 用补丁带的新资产覆盖对应路径。
3. 合并资产索引。`AssetManifest.bin` 是 Flutter 用 `StandardMessageCodec` 编出来的资产键到变体列表的映射表，插件解码后对每个被打补丁的资产执行 `upsert`（替换或插入变体列表），再重新编码写回。
4. 逐个校验每个资产文件的 MD5。
5. 把整棵树重新打成一个私有的 `flutter_assets.apk`。

冷启动加载时，`LoaderHook` 除了换掉 loader，还会反射替换 `FlutterInjector.flutterJniFactory`，让自定义的 `FlutterJNI` 在执行 `runBundleAndSnapshotFromLibrary` 之前调用 `AssetManager.addAssetPath`，把这份私有资产包挂进系统的 AssetManager。业务里的 `Image.asset()` 和 `rootBundle.load()` 一行不用改就能读到新资产，没被打补丁的路径仍然回落到 APK 内置资产。

补资产比补代码麻烦就在这里。代码只有一个 `libapp.so`，资产还得管索引表合并和双来源回落。

#### 3.5 安装事务：原子提交与断电恢复

补丁安装（`applyPatch`）最怕写到一半断电或者进程被杀，导致下次启动加载半个补丁。flutter_patcher 用 staging、pending、current 三级目录配合安装标记，把安装做成了事务。

```text
staging/   ← 下载校验后在这里解包 so、合成资产包（随便中断，无害）
   ↓ 逐个 rename
pending/   ← finalizePatch 内部的短暂中间态；先写 install marker
   ↓ rename（真正的事务提交点）
current/   ← 下次冷启动实际加载的内容；旧版本挪到 previous/ 后删除
```

所有写文件操作都会调用 `fd.sync()` 落盘。冷启动时如果发现 `installing` 标记还在，说明上次没提交完，`recoverInterruptedInstall` 会按有 previous 就回滚到 previous、没有就丢掉半成品的规则清理现场。

这个磁盘事务保的是装完或者没装，至于装好的补丁能不能启动，那是崩溃保护的事，两套机制相互独立。

#### 3.6 校验链：四道关卡

安装和冷启动两个阶段都会按固定顺序跑一遍校验。

```text
payload MD5（外层 zip 或裸 so）
  → Ed25519 签名（对 md5 hex 字符串签名）
  → versionCode 匹配（补丁绑定宿主 APK 的 versionCode）
  → patch.zip 内部逐文件 MD5（libapp.so + 每个资产）
```

这里有两个很容易忽略的安全语义。

1. `md5` 缺省会导致签名一起失效。因为签名的消息体就是 md5 hex 字符串，没有 md5 就没有可签名的内容。如果只靠 HTTPS 保传输完整性，这两项校验会同时跳过。原生侧下载完仍会算一遍实际 md5 写进元数据，供启动期校验和黑名单使用。
2. strictSignature 用来防降级攻击。Android 13（API 33）以下没有 JDK 原生 Ed25519，默认策略（`strictSignature: true`）会让低版本设备遇到带签名的补丁时直接拒载，不会跳过验签放行，否则攻击者专门挑低版本设备就能绕过校验。想关掉就得显式接受降级。

另外 ZIP 里的文件路径都会过一遍 `isSafeZipPath`（拒绝绝对路径、`\` 开头、`..` 穿越与空字节），防范经典的 Zip Slip 攻击。

#### 3.7 崩溃保护：熔断、黑名单、观察窗口

热更新最怕的事故就是坏补丁把启动搞崩，崩完下次启动又加载同一份补丁，陷进死循环。flutter_patcher 做了四层防护。

第一层负责判断上次到底是不是崩了。Android 11+ 会调用 `ActivityManager.getHistoricalProcessExitReasons`（按上次记录的 pid 查）获取进程退出的官方原因，只有 `CRASH / CRASH_NATIVE / ANR / INITIALIZATION_FAILURE` 这四类计入熔断计数，用户划掉、系统 OOM 和强停都不算。Android 10 及以下退回到 `patch_loading` 标志位，首帧前退出算崩溃，首帧后不算。

第二层在首帧渲染后立刻清零。Dart 侧调过 `init()` 后，首个渲染帧回调会触发 `reportBootSuccess`，把熔断计数清掉，正常启动的用户不会一直卡在启动中的状态里。

第三层是 verifyAfter 观察窗口。首帧渲染后默认继续盯 5 秒，只算前台时间。窗口里如果 `init()` 安装的 `PlatformDispatcher.onError` 或 `FlutterError.onError` 钩子抓到未处理异常，会上报给原生侧按一次真崩溃计数，把进程没死但首屏白屏或不可用的情况也覆盖进去。窗口关闭后，钩子会透明转发给原来的处理器，普通业务异常不再触发熔断。

第四层是黑名单。触发熔断后，坏补丁会以 `(version, md5)` 复合键记进本地黑名单。服务端如果再下发同一份坏补丁，下载前就直接拒掉。开发者用同一个 version 修复重发时 md5 会变，仍然可以重新下载验证。黑名单跨 APK 升级保留（防服务端忘了下架），FIFO 上限 50 条。手动调 `rollback()` 不会进黑名单。

默认 `maxCrashCount = 1`，即 fail-fast，失败一次直接熔断。生产环境不建议调高，确认有问题的补丁重试只会把事故放大。

---

### 4. 客户端接入实战

下面的代码都用 flutter_patcher 0.1.4 的公开 API（`lib/flutter_patcher.dart`）。

#### 4.1 依赖与初始化

```yaml
# pubspec.yaml
dependencies:
  flutter_patcher: ^0.1.4
```

```dart
import 'package:flutter/material.dart';
import 'package:flutter_patcher/flutter_patcher.dart';

Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await FlutterPatcher.init(
    // Ed25519 公钥（X.509 SubjectPublicKeyInfo 的 Base64），空串关闭签名校验
    publicKeyBase64: const String.fromEnvironment('PATCH_PUBLIC_KEY'),
    maxCrashCount: 1,                        // fail-fast
    verifyAfter: const Duration(seconds: 5), // 首帧后的观察窗口
  );
  runApp(const MyApp());
}
```

`init()` 主要做三件事，把配置持久化到原生侧供下次冷启动的自动加载流程读取，装好 Dart 错误钩子，再注册首帧成功回调。这个方法幂等，重复调用也没问题。

#### 4.2 生成签名密钥（服务端保管私钥）

```bash
# 私钥：只放服务端/构建机
openssl genpkey -algorithm ed25519 -out patch_sk.pem

# 公钥：Base64 后嵌入客户端（建议经 --dart-define 注入而非硬编码）
openssl pkey -in patch_sk.pem -pubout -outform DER | base64 -w0

# 对补丁 md5 签名（发布流水线里执行）
printf "%s" "<补丁md5小写hex>" | openssl pkeyutl -sign -inkey patch_sk.pem -rawin | base64 -w0
```

#### 4.3 生产一个补丁

```bash
# 1. 修复 bug 后重新构建 release
flutter build apk --release

# 2. 从新 APK 抽取产物，打包为 patch.zip
#    --target-version-code 是"用户设备上已安装基线 APK"的 versionCode
dart run flutter_patcher:pack \
  --apk build/app/outputs/flutter-apk/app-release.apk \
  --version 2.5.4-h1 \
  --target-version-code 47

# 3. 需要同时热更资产时（资产必须在 pubspec.yaml 里注册过）
dart run flutter_patcher:pack \
  --apk build/app/outputs/flutter-apk/app-release.apk \
  --version 2.5.4-h2 \
  --target-version-code 47 \
  --assets assets/hero.png,assets/strings/zh.json
```

产物是 `dist/patch.zip` 和 `dist/manifest.json`（含 md5/abi/targetVersionCode）。这套方案不做差量，每个补丁都是完整的 `libapp.so`（通常几 MB）。这也是自托管相对 Shorebird 的主要代价，但在内部分发场景里一般能接受。

#### 4.4 检查、下载、应用与进度

```dart
class PatchUpdateController extends ChangeNotifier {
  String _log = '';
  String get log => _log;

  Future<void> checkAndApply() async {
    // checkUpdate 是可选的便捷方法：请求内置的最小 JSON 协议
    // 服务端协议不一样的话，自己解析响应后直接构造 PatchInfo 就行
    final check = await FlutterPatcher.checkUpdate(
      'https://cdn.example.com/api/patch/check',
    );
    if (!check.hasUpdate || check.patch == null) {
      _log = '已是最新';
      notifyListeners();
      return;
    }

    final result = await FlutterPatcher.applyPatch(
      check.patch!,
      onProgress: (p) {
        // p.phase: downloading / verifying / finalizing
        // p.fraction: 下载进度 0.0~1.0（无 Content-Length 时为 null）
        _log = '${p.phase.name}  ${p.fraction != null
            ? '${(p.fraction! * 100).toStringAsFixed(0)}%'
            : ''}';
        notifyListeners();
      },
    );

    if (result.ok) {
      _log = '补丁已安装，下次冷启动生效';
    } else {
      // error 分类：invalidArgs / blacklisted / network / md5Mismatch /
      //            signatureInvalid / unsupportedAbi / assetPackageInvalid /
      //            ioError / unknown
      _log = '失败：${result.error?.name} ${result.message ?? ''}';
    }
    notifyListeners();
  }

  /// 已经自己下载好补丁字节时的入口（内置预置补丁、自定义下载器）
  Future<void> applyBytes(Uint8List bytes) async {
    final result = await FlutterPatcher.applyPatchBytes(
      bytes,
      version: '2.5.4-h1',
      targetVersionCode: 47,
    );
    _log = result.ok ? '已安装' : '失败：${result.error?.name}';
    notifyListeners();
  }
}
```

`applyPatch` 返回成功只表示文件已经落盘，补丁要等下次冷启动才会加载。常见的引导方式是弹个提示条加一个立即重启按钮，点击后用 `exit` 还是引导用户划掉，按产品策略定。

#### 4.5 启动诊断上报（监控闭环的关键）

`applyPatch` 只能反映安装期的结果，想确认上次冷启动到底有没有加载补丁，得读诊断信息。

```dart
final diag = await FlutterPatcher.lastBootDiagnostic;
if (diag != null && !diag.isHealthy) {
  // 上报到 APM。重点盯这几个状态：
  // droppedCircuitBreaker  熔断触发，强告警，服务端立即停发
  // droppedMd5Mismatch / droppedSignatureInvalid  完整性失败，排查分发链路
  // droppedVersionCodeMismatch  多为正常 APK 升级，统计一下就行
  // hookInstallFailed      注入失败，检查 Flutter 版本兼容
  await myApm.report('patch_boot', {
    'status': diag.status.name,
    'patchVersion': diag.patchVersion,
    'appVersionCode': diag.appVersionCode,
    'crashCount': diag.crashCount,
    'message': diag.message,
  });
}
```

#### 4.6 回滚

```dart
await FlutterPatcher.rollback(); // 删除补丁，下次冷启动回到 APK 内置版本
```

手动回滚不进黑名单，因为这代表运营决策，不一定意味着补丁本身有缺陷。

---

### 5. 服务端如何配合

自托管的核心工作都在服务端。下面这套参考设计可以直接落地。

#### 5.1 检查更新协议

客户端定时轮询，建议启动时请求一次，之后每隔几小时查一次。

```http
GET /api/patch/check?app_version_code=47&abi=arm64-v8a&current_patch=2.5.4-h1
```

无更新时返回下面这样。

```json
{ "has_update": false }
```

有更新时返回以下字段，snake_case 和 camelCase 客户端都能识别。

```json
{
  "has_update": true,
  "version": "2.5.4-h2",
  "patch_url": "https://cdn.example.com/patches/v47/arm64-v8a/2.5.4-h2.zip",
  "md5": "0123456789abcdef0123456789abcdef",
  "target_version_code": 47,
  "signature": "BASE64_ED25519_SIGNATURE"
}
```

#### 5.2 ABI 路由与补丁托管

`libapp.so` 不同 ABI 之间不通用，每个 patch.zip 里只装一个 ABI 的产物，多 ABI 得分开打包分发。客户端可以通过下面两个接口查当前 ABI 和版本号拿去路由。

```dart
final abi = await FlutterPatcher.deviceAbi; // 如 arm64-v8a
final vc = await FlutterPatcher.appVersionCode;
```

服务端目录可以按下面这样组织，对象存储、CDN 或 nginx 都行。

```text
patches/
└── v47/                          # 基线 APK versionCode
    ├── arm64-v8a/
    │   └── 2.5.4-h2.zip
    ├── armeabi-v7a/
    │   └── 2.5.4-h2.zip
    └── x86_64/
        └── 2.5.4-h2.zip
```

全链路走 HTTPS。`patch_url` 也支持 `file://` 用于本地测试或内置预置补丁，校验逻辑完全一致。

#### 5.3 发布流水线中的签名

签名动作放在发布补丁这一步做，不用每次请求现签。对 `dist/patch.zip` 的 md5 签一次，结果连同元数据一起入库。私钥只留在发布流水线的密钥管理系统里（CI 的 secret store / KMS），Web 服务和客户端只接触公钥和签名结果。

#### 5.4 灰度放量：按设备分桶

补丁比常规发版更需要灰度，它绕过了渠道审核，出了问题没有外部闸门拦着。通常按稳定的设备 ID 做哈希分桶，保证同一台设备每次命中的结果一致。

```sql
-- 发布记录表（参考实现）
CREATE TABLE patch_release (
  id            BIGINT PRIMARY KEY AUTO_INCREMENT,
  version       VARCHAR(64)  NOT NULL,          -- 2.5.4-h2
  target_vc     INT          NOT NULL,          -- 基线 versionCode，如 47
  abi           VARCHAR(16)  NOT NULL,          -- arm64-v8a / ...
  md5           CHAR(32)     NOT NULL,
  signature     TEXT         NOT NULL,
  patch_url     VARCHAR(512) NOT NULL,
  rollout_permille INT       NOT NULL DEFAULT 0, -- 0~1000 千分比
  status        VARCHAR(16)  NOT NULL,          -- ramping/full/paused/rolled_back
  released_at   DATETIME     NOT NULL,
  notes         VARCHAR(512)                    -- 变更说明/回滚原因
);
```

```python
# 检查接口核心逻辑（参考实现，Python/任意后端同理）
def check_patch(app_version_code, abi, current_patch, device_id):
    rel = query_latest_patch(
        target_vc=app_version_code, abi=abi, status__in=("ramping", "full"))
    if rel is None:
        return {"has_update": False}

    bucket = int(hashlib.md5(f"{device_id}:{rel.id}".encode()).hexdigest(), 16) % 1000
    if bucket >= rel.rollout_permille:        # 未命中灰度
        return {"has_update": False}
    if current_patch == rel.version:           # 已安装
        return {"has_update": False}
    return {
        "has_update": True,
        "version": rel.version,
        "patch_url": rel.patch_url,
        "md5": rel.md5,
        "target_version_code": rel.target_vc,
        "signature": rel.signature,
    }
```

放量节奏可以走 1% → 5% → 20% → 50% → 100%，每档至少观察一个完整的日活周期，指标异常立刻置成 `paused`。

#### 5.5 紧急止血

发现坏补丁后按下面三步处理。

1. 检查接口停止返回这个补丁（`status` 置 `rolled_back`），拦截新用户继续下载。
2. 针对已经装上的用户分情况处理。触发过熔断的端侧已经本地回滚并拉黑，不会再加载。还没触发熔断的用户（比如还没重启，或者问题没暴露）则需要发一个新 version + 新 md5 的修复补丁去覆盖。
3. 复盘完把事故补丁的 `(version, md5)` 记进发布台账。

服务端没有远程删除已落盘补丁的通道，覆盖式发新补丁是唯一的远程修复手段，所以平时必须保证补丁发布流水线随时可用。

#### 5.6 本地联调

仓库自带一个最小的 mock 服务，拿来验证完整的 HTTP 流程足够了，但别用在生产环境。

```bash
dart run flutter_patcher:mock_server --dist dist --port 8080
# 模拟器配合：adb reverse tcp:8080 tcp:8080，客户端请求 http://127.0.0.1:8080/check
```

---

### 6. 版本与补丁管理

#### 6.1 versionCode 绑定：补丁的"兼容域"

每个补丁都要声明它适配哪个基线 APK 的 `versionCode`，会在两个时机做强制校验。

- 安装时，服务端下发的 `targetVersionCode` 如果和本机对不上，直接报 `invalidArgs` 拒装。
- 每次冷启动时，本机 versionCode 变了（用户升级了 APK），旧补丁会被静默丢弃，退回内置版本。

用户升级 APK 后旧补丁自然就失效了，不用额外写清理逻辑。相应的代价是灰度发版期间如果有多个 versionCode 并存，每个基线都得单出一份补丁（`--target-version-code` 各不相同），发布系统要按基线维度管理补丁矩阵。

#### 6.2 什么会作废一个补丁

| 变更 | 补丁是否作废 | 说明 |
|------|-------------|------|
| 基线 APK 升级（versionCode 变化） | ✅ 端侧自动丢弃 | 按 `targetVersionCode` 分发新补丁 |
| Flutter SDK / 引擎升级 | ✅ 必须重新产出 | `libapp.so` 与引擎 ABI 级耦合，旧补丁不可复用 |
| 构建配置变化（混淆规则、flavor、签名） | ✅ 建议重新产出 | 产物有差异，可能出现行为不一致 |
| 只改 Dart 代码 / 资产内容 | ❌ 正常出补丁 | 热更新的目标场景 |
| 改 Native 代码 / AndroidManifest / 依赖插件 | ❌ 无法热更 | 只能发版 |

#### 6.3 什么能补、什么不能补

| 能热更 | 不能热更 |
|-------|---------|
| `lib/` 下的一切：Widget、逻辑、路由、常量 | Native 代码（Kotlin/Java/C++） |
| 纯 Dart 包的升级（不牵动原生侧） | `AndroidManifest.xml`、APK `res/` |
| 已注册资产的内容替换（`Image.asset` / `rootBundle.load` 自动读到新字节） | 新增/删除原生插件、字体注册变更 |

#### 6.4 补丁版本号与发布台账

- 补丁版本建议写成 `基线版本-h序号`（如 `2.5.4-h1`、`2.5.4-h2`），跟基线 APK 的对应关系一眼就能看出来。
- 修复重发必然带来内容变化，必须换 md5。同 version 但不同 md5 的包不会被本地黑名单误拦。
- 每个补丁的发布记录（version / target_vc / abi / md5 / 签名 / 放量比例 / 状态 / 时间）都要落库，第 5.4 节的 `patch_release` 表就是台账本身，事后复盘全靠它。
- 监控大盘重点盯补丁生效率（`patched` 占比）、熔断率（`droppedCircuitBreaker`）、按 error 分类的安装失败分布，以及各基线的补丁覆盖进度。

---

### 7. 发版策略：灰度与回滚

热更新解决的是"快"，发版策略解决的是"稳"，两者的监控和止血思路是一脉相承的。

#### 7.1 为什么灰度

全量发布一旦撞上严重 Bug，100% 的用户会同时中招。灰度发布（Staged Rollout）把影响范围拉成一个可控的递增序列，方便在扩散前及时止损。常见节奏是 `1% → 5% → 20% → 50% → 100%`，每档观察 24-48 小时。

#### 7.2 各端灰度能力（注意语义差异）

Google Play [Android] 在 Console 里内置了分阶段发布，随时能暂停（halt rollout）。但要注意 Play 没有真正的回滚机制，`versionCode` 只能单调递增，已经更新的用户降不回去，止血只能靠暂停放量再用更高的 `versionCode` 发修复版。

App Store [iOS] 的 Phased Release 只对自动更新的用户生效（7 天线性放量），也可以随时暂停，手动点更新的用户不受它控制，同样不支持回滚。

国内渠道 [Android] 里只有华为等部分市场支持分阶段发布，多数渠道不支持。通用的替代方案是用服务端 Feature Flag 控制新功能可见性，再配合强制更新接口收敛版本分布（见第 8 节）。

#### 7.3 灰度期间盯什么

| 指标 | 参考阈值（经验值，按业务基线调整） | 数据源 |
|------|------|--------|
| 崩溃率 | 显著高于基线即暂停 | Bugly / Crashlytics / 自建 |
| ANR 率 | 显著高于基线即暂停 | 各厂商后台 / Play Console |
| 启动时间 | 劣化超过基线 20% 就查 | 自定义埋点 |
| 核心转化率 | 下降超 5% 则调查 | 业务埋点 |
| 评价/反馈 | 差评率飙升即暂停 | 各渠道评论 |

---

### 8. 升级提醒与强制更新

#### 8.1 何时强制

强制更新相当于不更新就不让用，适用场景非常有限。

- 严重安全漏洞修复
- 服务端 API 彻底不兼容旧版
- 本地数据库结构变更，旧版无法工作
- 强制合规要求（如隐私政策重大变更）

一般的 Bug 修复、UI 优化和新功能不要上强制更新，用户当时很可能处在弱网环境里。

#### 8.2 实现

```dart
import 'dart:io';

import 'package:package_info_plus/package_info_plus.dart';
import 'package:url_launcher/url_launcher.dart';
import 'package:flutter/material.dart';

Future<void> maybeShowForceUpdate(
  BuildContext context, {
  required String minSupportedVersion,
}) async {
  final info = await PackageInfo.fromPlatform();
  if (_compareVersions(info.version, minSupportedVersion) >= 0) return;

  await showDialog<void>(
    context: context,
    barrierDismissible: false, // 点遮罩不可关，PopScope 只挡返回键，挡不住遮罩点击
    builder: (context) => PopScope(
      canPop: false,           // 挡系统返回键
      child: AlertDialog(
        title: const Text('需要更新'),
        content: const Text('当前版本过旧，请更新后继续使用。'),
        actions: [
          FilledButton(
            onPressed: () => _openStore(),
            child: const Text('立即更新'),
          ),
        ],
      ),
    ),
  );
}

Future<void> _openStore() async {
  if (Platform.isAndroid) {
    await launchUrl(Uri.parse('market://details?id=com.example.app'));
  } else {
    await launchUrl(Uri.parse('https://apps.apple.com/app/idXXXXXXXXX'));
  }
}

int _compareVersions(String a, String b) {
  final ap = a.split('.').map(int.parse).toList();
  final bp = b.split('.').map(int.parse).toList();
  for (var i = 0; i < 3; i++) {
    if (ap[i] != bp[i]) return ap[i].compareTo(bp[i]);
  }
  return 0;
}
```

实现上有两个细节要注意。强制弹窗要在前台时展示，部分国产 ROM 会把后台弹窗当广告拦掉。入口建议挂在首页 `onResume` 这类时机，别一启动就弹。

#### 8.3 可选更新的频率控制

可选更新弹窗如果每次启动都弹很容易惹烦用户。一般会限制跳过本版本不再提醒、最多提醒 3 次、两次间隔至少 3 天，用 `SharedPreferences` 记一下状态就行，这里不展开。

---

### 9. 紧急回滚

#### 9.1 先纠正一个常见误区

不少文章写 Google Play 支持回滚到任意历史版本，这是错的。

- Google Play 不支持版本回滚，能做的只有暂停分阶段发布，防止问题继续扩散。
- 已经更新到坏版本的用户，唯一的恢复路径是以更高的 `versionCode` 发布修复版。
- iOS 道理一样，而且更严格，App Store 不允许降级，修复版还得重新过审。

移动端的回滚实际上指的是停扩散（暂停灰度或停发补丁）、远程止血（功能开关或服务端兼容）和覆盖修复（发新版本或新补丁）这一整套动作。

#### 9.2 iOS 加急审核

App Store 有加急审核通道（Expedited Review），申请入口在开发者网站的 Contact 页，一般针对严重 Bug 或时效性事件。苹果没公开说过配额，滥用会导致后续申请被拒。把它当稀缺资源管。

#### 9.3 回滚决策流程

```text
发现严重问题
  ↓
评估影响（崩溃率 / 资损 / 舆情）
  ↓
├─ 影响可控 → 功能开关关闭问题功能 → 常规节奏修复
├─ 影响较大 → 暂停灰度/停发补丁 + 功能开关 + 修复版提审
└─ 影响严重（资损级）→ 全渠道暂停 + 全平台加急 + 必要时服务端降级旧接口
```

---

## 常见坑

### 1. Flutter SDK 升级后复用旧补丁

团队升级完 Flutter 后还沿用升级前打的补丁，部分设备加载后会出现异常行为。这是因为 `libapp.so` 和 Flutter 引擎的快照格式耦合很深，跨引擎版本的产物没有兼容性保证。一旦 SDK 或引擎版本有变动，所有在放量的补丁都要重新产出，并以新 md5 发布。

### 2. 混合栈预热引擎导致补丁失效

宿主 App 为了做首屏加速，在 `Application.attachBaseContext` 里预热 FlutterEngine，结果补丁一直不生效。问题出在自动初始化的 ContentProvider 执行晚于引擎创建，反射注入赶不上。解决方法是把 Manifest 里的自动初始化 provider 移除，在 `attachBaseContext` 里手动调 `FlutterPatcherApplication.attachPatcher(base)`（见 3.2 节）。

### 3. 服务端忘下架坏补丁

端侧熔断回滚后，用户还在反复下载同一个坏补丁，白白浪费流量，体验也差。原因在于只靠端侧回滚，服务端没联动停发。端侧黑名单只能保证不再加载，服务端必须配合停发。监控里要把 `droppedCircuitBreaker` 配成强告警，直接对接发布系统。

### 4. `md5` 缺省以为还有签名保护

服务端协议漏了 md5 字段，团队却以为还有 Ed25519 签名撑着。实际上签名消息体就是 md5 hex，没有 md5 的时候两项校验会一起跳过。要么补齐 md5 和签名，要么明确接受仅 HTTPS 的安全模型并写进评审记录。

### 5. 灰度期间版本碎片化

灰度期 1.x 与 2.x 并存，再加上各基线的补丁矩阵，服务端要兼容的组合很快就会爆炸。接口侧按向下兼容三原则处理，新字段设为 optional，旧字段不删，客户端忽略未知字段。大版本切换时设置 `minSupportedVersion` 收敛存量，补丁严格按 `(versionCode, abi)` 分域管理。

### 6. 强制更新弹窗被绕过

弹窗加了 `PopScope(canPop: false)`，用户点一下弹窗外的遮罩还是能关掉。`showDialog` 默认 `barrierDismissible: true`，而 `PopScope` 只拦截系统返回键。`barrierDismissible: false` 和 `PopScope` 得同时设上（见 8.2 节）。

### 7. 版本号字符串比较

直接调 `'2.10.0'.compareTo('2.9.0')` 会返回负数，误判 2.10 低于 2.9。版本号比较必须分段按数值算（见 8.2 节 `_compareVersions`）。

### 8. 构建号不统一导致发布混乱

iOS 和 Android 各维护一套 buildNumber，补丁的 `targetVersionCode` 很容易对不上。最好由 CI 单一数据源统一注入（Git tag 或自增序列），执行 `flutter build --build-number=$CI_BUILD_NUMBER`，补丁发布脚本也从同一个来源读基线 versionCode。

---

## 面试追问

### 1. Flutter 为什么做不了 RN 式热更新？

Release 模式下 Dart 经 AOT 编成机器码进 `libapp.so`，没有能解释执行的中间产物。iOS 受 2.5.2 条款限制，政策层面直接封死。Flutter 官方出于安全模型与版本碎片化成本考虑，也不打算支持。如果想往深处聊，可以补充 AOT 产物和引擎的耦合关系，以及 `--aot-shared-library-name` 这个引擎级参数。

### 2. Android 上热更新的可行路径是什么？

核心是在冷启动之前替换 `libapp.so`。整个过程分三步走。时机上要抢在引擎初始化之前，ContentProvider 是标准载体。注入方式是通过反射替换 `FlutterInjector.flutterLoader`，用引擎参数指向补丁路径。稳定性上则靠校验链、原子安装和熔断回滚一起保证。Shorebird 和自托管在这三步里的差别，主要在于云端托管还是自建、差量更新还是整包替换。

### 3. 自托管热更新怎么防止"补丁把 App 砖了"？

可以从四层来讲。第一层是启动失败判定，API 30+ 用 ApplicationExitInfo 把真崩溃和用户主动退出区分开。第二层是首帧渲染后清零计数。第三层靠 verifyAfter 窗口把首帧后出现的 Dart 异常也计作崩溃，覆盖白屏类故障。第四层用 `(version, md5)` 黑名单防反复下发。再往上一层就是服务端灰度和停发联动。回答时顺带说明 fail-fast（maxCrashCount=1）比盲目重试更稳妥，会更有说服力。

### 4. 补丁和 APK 版本怎么关联？

补丁和基线 `versionCode` 强绑定，安装和冷启动都会做双重校验。APK 升级后旧补丁自动失效。灰度发版期如果有多个基线并存，就按 `(versionCode, abi)` 维护补丁矩阵。SDK 一旦升级，必须重新产出全部补丁。

### 5. 灰度发布你怎么做？

渠道灰度（Play 分阶段或 iOS Phased Release）配合自有渠道的设备哈希分桶。每档放量盯住崩溃率、ANR 和核心转化，出现异常立刻暂停。回答时要强调暂停不等于回滚，移动端没有真正的版本回滚，止血得靠停扩散、功能开关和覆盖发版一起完成。

### 6. 设计一套完整的发版与应急体系？

整体可以搭成四层。L1 做预防（灰度、功能开关和自动化测试），L2 做监控（崩溃、ANR 和业务指标告警，热更新场景再加补丁生效率与熔断率），L3 做止血（暂停放量、停发补丁、远程关功能），L4 做修复（覆盖发版、iOS 加急）。时效上 L3 要做到分钟级，L4 通常在小时到天级。

---

## 参考资源

- [flutter_patcher（GitHub 源码）](https://github.com/xuelinger2333/flutter_patcher)，文里的源码剖析基于 0.1.4
- [flutter_patcher（pub.dev）](https://pub.dev/packages/flutter_patcher)
- [Shorebird 官方文档](https://docs.shorebird.dev/)
- [Google Play 分阶段发布说明](https://support.google.com/googleplay/android-developer/answer/6346149)
- [App Store 加急审核入口](https://developer.apple.com/contact/app-store/?topic=expedite)
- [Flutter Android 发版指南](https://docs.flutter.dev/deployment/android)
- [语义化版本规范](https://semver.org/)
