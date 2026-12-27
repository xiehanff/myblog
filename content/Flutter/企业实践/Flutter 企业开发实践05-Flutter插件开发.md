---
title: Flutter 企业开发实践05-Flutter插件开发
date: 2026-05-18
tags:
  - Flutter
  - 插件开发
  - Platform Channel
  - Pigeon
  - FFI
  - 面试
---

# Flutter 插件开发

## 概述

Flutter 插件解决的问题其实很直接，Dart 代码没法直接访问平台原生 API。想调用蓝牙、相机、支付 SDK 或者推送这类平台能力，就得靠插件在 Dart 和原生代码之间做桥接。

如果只把插件开发看成怎么写 Channel，格局就小了。实际落地时更关乎几个工程判断，比如什么时候该写插件、什么时候写包，通信方式怎么选，跨版本兼容怎么处理。这些决定直接影响团队的开发效率和应用稳定性。

## 核心内容

### 1. 插件还是包，怎么选

包（Package）只包含纯 Dart 代码，不涉及平台原生实现，常见的有 `provider`、`dio`、`get`。

插件（Plugin）由 Dart API 和平台原生实现（Android Kotlin/Java、iOS Swift/ObjC）组成，中间通过 Platform Channel 通信，比如 `camera`、`shared_preferences`。

可以按下面的决策树来选。

```
需要调用平台原生 API？
├── 是 → 插件（Plugin）
│   ├── 已有成熟插件？→ 直接用，评估维护活跃度
│   └── 无成熟插件？→ 自研插件
└── 否 → 包（Package）
    ├── 纯逻辑/数据层？→ 纯 Dart 包
    └── UI 组件？→ 纯 Dart 包（可能依赖 Flutter SDK）
```

全部写成包是不行的，包绕不开 Dart VM 的沙箱限制。比如读取设备电量，Dart 里根本没有对应 API，必须走原生。硬用包去套，要么实现不了，要么最后还得依赖另一个插件绕一圈，不如直接写插件。

下面这些情况通常更适合写插件，其余纯 Dart 逻辑或常规 UI 组件做成包就行。

- 访问平台硬件能力（传感器、蓝牙、NFC）
- 集成平台 SDK（微信支付、极光推送、地图）
- 使用平台特有的 UI 组件（WebView、视频播放器）
- 性能敏感且需要原生计算（图像处理、加密）

### 2. Platform Channel 三种方式

Platform Channel 是 Dart 和原生之间传递消息的机制，底层走异步消息队列，一共提供三种类型。

#### MethodChannel

用得最多的一种，采用一次请求一次响应的模式，和 RPC 调用很像。

```dart
// Dart 端
class BatteryPlugin {
  static const _channel = MethodChannel('com.example/battery');

  Future<int> getBatteryLevel() async {
    final level = await _channel.invokeMethod<int>('getBatteryLevel');
    return level!;
  }
}
```

```kotlin
// Android 端 [Android]
class BatteryPlugin : FlutterPlugin, MethodCallHandler {
  private lateinit var channel: MethodChannel

  override fun onAttachedToEngine(binding: FlutterPlugin.FlutterPluginBinding) {
    channel = MethodChannel(binding.binaryMessenger, "com.example/battery")
    channel.setMethodCallHandler(this)
  }

  // FlutterPlugin 接口的另一个抽象方法，与 onAttachedToEngine 成对，
  // 引擎销毁时必须清理 handler（缺了它 Kotlin 下无法编译）
  override fun onDetachedFromEngine(binding: FlutterPlugin.FlutterPluginBinding) {
    channel.setMethodCallHandler(null)
  }

  override fun onMethodCall(call: MethodCall, result: Result) {
    when (call.method) {
      "getBatteryLevel" -> {
        val level = getBatteryLevelFromSystem()
        result.success(level)
      }
      else -> result.notImplemented()
    }
  }
}
```

绝大多数插件 API 都适合用 MethodChannel，比如取数据、执行操作并等待结果返回。

#### EventChannel

EventChannel 面向持续的事件流，基于 `Stream`，由原生端不断向 Dart 端推送数据。

```dart
// Dart 端
class AccelerometerPlugin {
  static const _channel = EventChannel('com.example/accelerometer');

  Stream<AccelerometerEvent> get events {
    return _channel.receiveBroadcastStream().map((event) {
      final list = event as List;
      return AccelerometerEvent(list[0], list[1], list[2]);
    });
  }
}
```

```swift
// iOS 端 [iOS]
class AccelerometerStreamHandler: NSObject, FlutterStreamHandler {
  private var motionManager: CMMotionManager?

  func onListen(withArguments arguments: Any?, eventSink events: @escaping FlutterEventSink) -> FlutterError? {
    motionManager = CMMotionManager()
    motionManager?.accelerometerUpdateInterval = 1.0 / 60.0
    motionManager?.startAccelerometerUpdates(to: .main) { data, _ in
      guard let data = data else { return }
      events([data.acceleration.x, data.acceleration.y, data.acceleration.z])
    }
    return nil
  }

  func onCancel(withArguments arguments: Any?) -> FlutterError? {
    motionManager?.stopAccelerometerUpdates()
    motionManager = nil
    return nil
  }
}
```

传感器数据、GPS 位置更新、WebSocket 消息推送、进度回调这类场景一般都用 EventChannel。

理论上也可以反复调 MethodChannel 来模拟事件流，但那样就成了 Dart 端轮询，延迟偏高还费 CPU。EventChannel 由原生端主动推送，实时性更好，资源开销也低。

#### BasicMessageChannel

用于双向消息传递，编解码器可以自定义，不局限于请求-响应或者单向流。

```dart
// Dart 端 - 自定义消息协议
class MessagePlugin {
  static const _channel = BasicMessageChannel<String>(
    'com.example/message',
    StringCodec(),
  );

  Future<String> sendMessage(String message) async {
    final reply = await _channel.send(message);
    return reply ?? '';
  }
}
```

通常在需要双向通信、自定义二进制协议，或者协议本身不属于简单请求-响应模式时才会用到它，具体场景包括下面这些。

- 双向通信（如 IM SDK 的消息收发）
- 自定义二进制协议（使用 `BinaryCodec` 或 `StandardMessageCodec`）
- 非标准请求-响应格式的通信协议

#### 三种 Channel 对比

| 维度 | MethodChannel | EventChannel | BasicMessageChannel |
|------|---------------|--------------|---------------------|
| 通信模式 | 请求-响应 | 单向流 | 双向消息 |
| 返回类型 | `Future<T>` | `Stream<T>` | `Future<T>`（单次） |
| 编解码 | StandardMethodCodec | StandardMethodCodec | 可自定义 |
| 典型场景 | 调用方法 | 事件监听 | 双向通信 |
| 内部实现 | 基于 BasicMessageChannel | 基于 MethodChannel | 底层实现 |

### 3. Pigeon：用代码生成代替手写

手写 Platform Channel 很容易踩到类型不安全的坑。方法名靠字符串约定，参数类型得手动对齐，返回值还要强转。原生端改了签名，Dart 端编译照样通过，真正跑起来才会崩。

Pigeon 通过接口定义生成两端代码，从根上避开了这个问题。

```dart
// pigeon/input_api.dart
import 'package:pigeon/pigeon.dart';

@HostApi()
abstract class InputApi {
  @async
  InputResult processInput(InputRequest request);

  @async
  List<String> getSupportedTypes();
}

class InputRequest {
  InputRequest({required this.type, required this.data, this.options});
  String type;
  String data;
  Map<String?, String?>? options;
}

class InputResult {
  InputResult({required this.success, this.result, this.errorCode});
  bool success;
  String? result;
  int? errorCode;
}
```

运行下面的命令生成代码。

```bash
# 生成 Dart 端
dart run pigeon --input pigeon/input_api.dart \
  --dart_out lib/src/input_api.g.dart

# 生成 Android 端 [Android]
dart run pigeon --input pigeon/input_api.dart \
  --kotlin_out android/app/src/main/kotlin/InputApi.g.kt

# 生成 iOS 端 [iOS]
dart run pigeon --input pigeon/input_api.dart \
  --swift_out ios/Runner/InputApi.g.swift
```

生成后，Dart 端就可以这样调用。

```dart
// 自动生成的代码，类型安全
class InputPlugin {
  final InputApi _api = InputApi();

  Future<InputResult> process(String type, String data) async {
    final request = InputRequest(type: type, data: data);
    return await _api.processInput(request);
  }
}
```

下面对比一下 Pigeon 和手写 Channel。

| 维度 | 手写 Channel | Pigeon |
|------|-------------|--------|
| 类型安全 | 否，运行时崩溃 | 是，编译期检查 |
| 方法签名一致性 | 靠人工保证 | 自动生成，强一致 |
| 重构友好 | 改一处忘改另一处 | 改接口定义，重新生成 |
| 代码量 | 多，样板代码重复 | 少，只写接口定义 |
| 学习成本 | 低 | 需要理解 Pigeon 语法 |
| 灵活性 | 高，可随意定制 | 受限于支持的特性 |

如果通信场景特别复杂，比如自定义二进制协议，或者必须依赖 BasicMessageChannel 做双向通信，就不太适合用 Pigeon。Pigeon 目前主要支持 `@HostApi`（Dart 调原生）和 `@FlutterApi`（原生调 Dart）两种模式。

### 4. FFI（dart:ffi）适用场景

FFI（Foreign Function Interface）让 Dart 可以直接调用 C/C++ 动态库，绕过 Platform Channel 和消息队列，直接在内存层面完成调用。

```dart
import 'dart:ffi';
import 'package:ffi/ffi.dart';

// 加密库示例
typedef NativeEncrypt = Pointer<Utf8> Function(Pointer<Utf8> data, Pointer<Utf8> key);
typedef DartEncrypt = Pointer<Utf8> Function(Pointer<Utf8> data, Pointer<Utf8> key);

class CryptoFFI {
  late final DynamicLibrary _lib;
  late final DartEncrypt _encrypt;

  CryptoFFI() {
    _lib = Platform.isAndroid
        ? DynamicLibrary.open('libcrypto.so')
        : DynamicLibrary.process(); // iOS: 静态链接 [双端]
    _encrypt = _lib.lookupFunction<NativeEncrypt, DartEncrypt>('encrypt');
  }

  String encrypt(String data, String key) {
    final dataPtr = data.toNativeUtf8();
    final keyPtr = key.toNativeUtf8();
    try {
      final resultPtr = _encrypt(dataPtr, keyPtr);
      return resultPtr.toDartString();
    } finally {
      calloc.free(dataPtr);
      calloc.free(keyPtr);
    }
  }
}
```

对比一下 FFI 和 Platform Channel 的差异。

| 维度 | Platform Channel | FFI |
|------|-----------------|-----|
| 通信方式 | 异步消息队列 | 同步内存调用 |
| 性能 | 有序列化/反序列化开销 | 接近原生调用 |
| 平台 API 访问 | 通过平台 SDK 间接访问 | 不支持，只能调 C/C++ |
| 适用语言 | Kotlin/Swift/ObjC | C/C++ |
| 调试 | 有日志栈 | 较难调试，需 GDB/LLDB |
| 内存安全 | 由平台 GC 管理 | 手动管理，易内存泄漏 |

遇到下面几类需求时可以考虑 FFI。
- 需要在多平台复用现成的 C/C++ 库（加密算法、图像处理、音视频编解码）
- 计算性能要求很高，想省掉 Channel 的序列化开销
- 确实需要同步调用，而 Channel 只支持异步

反过来，如果调用对象是 Java/Kotlin/Swift API，FFI 根本够不着。团队里没人熟悉 C/C++ 时维护成本也会很高，只是获取一个简单的平台能力也没必要上 FFI。

### 5. 插件发布流程

#### 发布到 pub.dev

```bash
# 1. 检查包规范
dart pub publish --dry-run

# 2. 发布（需要 Google 账号授权）
dart pub publish
```

发布前逐项确认以下内容。
- `pubspec.yaml` 填好 description、homepage/repository、platforms
- `README.md` 包含使用说明和示例
- `CHANGELOG.md` 记录版本变更
- `example/` 目录提供完整示例
- 通过 `dart format` 和 `dart analyze` 检查
- 许可证文件（`LICENSE`）

#### 私有仓库发布

企业内部代码通常不对外公开，需要走私有仓库，常见方案有两种。

方案一是直接用 Git 仓库引用。

```yaml
# pubspec.yaml
dependencies:
  my_plugin:
    git:
      url: https://git.company.com/flutter/my_plugin.git
      ref: v1.2.0  # 或 main / commit hash
```

方案二是自建 pub server。

```bash
# 使用 unpub 搭建私有 pub 仓库
dart pub global activate unpub
unpub --database=mongodb://localhost:27017/dart_pub --port=4000

# 发布到私有仓库
dart pub publish --server=http://pub.company.com
```

```yaml
# pubspec.yaml 引用
dependencies:
  my_plugin:
    hosted:
      name: my_plugin
      url: https://pub.company.com
    version: ^1.2.0
```

团队规模不大、内部包少于 10 个时，直接用 Git 仓库引用就够了。中大团队包数量多，更适合自建 pub server，不过要多承担一套 CI/CD 集成和版本管理的维护成本。

### 6. 插件开发最佳实践

#### 线程安全

Platform Channel 的回调运行在平台主线程上，遇到耗时操作必须切到后台线程。

```kotlin
// Android: 耗时操作必须切到后台线程 [Android]
override fun onMethodCall(call: MethodCall, result: Result) {
  when (call.method) {
    "heavyProcess" -> {
      thread {
        val output = doHeavyWork(call.arguments as String)
        // 回到主线程返回结果
        handler.post { result.success(output) }
      }
    }
    else -> result.notImplemented()
  }
}
```

```swift
// iOS: 同理 [iOS]
func handle(_ call: FlutterMethodCall, result: @escaping FlutterResult) {
  switch call.method {
  case "heavyProcess":
    DispatchQueue.global(qos: .userInitiated).async {
      let output = self.doHeavyWork(call.arguments as! String)
      DispatchQueue.main.async {
        result(output)
      }
    }
  default:
    result(FlutterMethodNotImplemented)
  }
}
```

如果直接在主线程做耗时任务，UI 会卡住，Android 上容易触发 ANR，iOS 上会明显掉帧。反过来在后台线程直接调用 `result.success()` 同样不行，会直接抛出异常。

#### 生命周期管理

FlutterPlugin 接口提供了生命周期钩子，释放资源的工作要放到 `onDetachedFromEngine` 里做。

```kotlin
class MyPlugin : FlutterPlugin, MethodCallHandler, ActivityAware {
  private var channel: MethodChannel? = null
  private var activity: Activity? = null
  private var sensorManager: SensorManager? = null

  override fun onAttachedToEngine(binding: FlutterPlugin.FlutterPluginBinding) {
    channel = MethodChannel(binding.binaryMessenger, "my_plugin")
    channel?.setMethodCallHandler(this)
  }

  override fun onDetachedFromEngine(binding: FlutterPlugin.FlutterPluginBinding) {
    channel?.setMethodCallHandler(null)
    channel = null
    sensorManager = null
    // 释放所有原生资源
  }

  // ActivityAware 生命周期：接口共 4 个抽象方法，一个都不能少，
  // Kotlin 下缺任何一个都无法编译（Java 下则是必须补 @Override 的抽象方法）
  override fun onAttachedToActivity(binding: ActivityPluginBinding) {
    activity = binding.activity
  }

  // 配置变更（旋转屏幕等）导致 Activity 重建时，先走这里 detach
  override fun onDetachedFromActivityForConfigChanges() {
    activity = null
  }

  // 重建后的新 Activity 走这里重新 attach
  override fun onReattachedToActivityForConfigChanges(binding: ActivityPluginBinding) {
    activity = binding.activity
  }

  // 引擎与 Activity 彻底分离（页面销毁）时走这里
  override fun onDetachedFromActivity() {
    activity = null
  }
}
```

不清理资源很容易导致内存泄漏。常见的例子是 EventChannel 的 StreamHandler 一直持有 Context 引用，引擎销毁后 Context 也没法被回收。

#### 向后兼容

改动插件 API 时要注意向后兼容，避免调用方一升级就编译不过或者运行崩溃。

```dart
// 好的做法：新增参数给默认值，不破坏已有调用
@HostApi()
abstract class PaymentApi {
  // v1.0: processPayment(String orderId)
  // v2.0: 新增 currency 参数，但旧版本不传也能用
  @async
  PaymentResult processPayment(PaymentRequest request);
}

class PaymentRequest {
  PaymentRequest({required this.orderId, this.currency = 'CNY'});
  String orderId;
  String currency; // 新增字段有默认值
}
```

平时可以按下面这套版本策略执行。
- 遵循 SemVer，破坏性变更升大版本号
- 新增方法不影响旧方法
- 新增参数都给默认值
- 废弃方法标记 `@Deprecated`，至少保留一个大版本周期
- 在 CHANGELOG 明确标注 Breaking Changes

#### Federated Plugin 架构

体量较大的插件适合采用联邦架构（Federated Plugin），把接口定义和各平台实现拆开。

```
my_plugin/              ← Dart API（面向用户）
  lib/
    my_plugin.dart
    src/
      method_channel_my_plugin.dart  ← 默认 MethodChannel 实现

my_plugin_platform_interface/  ← 平台接口定义
  lib/
    my_plugin_platform_interface.dart

my_plugin_android/      ← Android 实现（可选）
my_plugin_ios/          ← iOS 实现（可选）
my_plugin_web/          ← Web 实现（可选）
```

这么拆分的好处在于平台实现可以独立替换。使用方可以在 `pubspec.yaml` 里覆盖默认实现并换成自己的版本，不用去 fork 整个插件。后续增加 Web、Desktop 这类新平台也互不干扰。

## 常见坑

### 1. Channel 名称冲突

多个插件共用同一个 Channel 名称时，后注册的 handler 会把前面的覆盖掉。命名时记得带上反转域名作为前缀，比如 `com.company.plugin/method`。

### 2. 数据类型限制

Platform Channel 默认只支持自动序列化下面几种类型。

- 基本类型 `bool`、`int`、`double`、`String`
- 集合 `List`、`Map`
- `Uint8List`（二进制数据）

自定义对象、`DateTime` 和枚举都不在支持列表里。要传递自定义对象得自己转成 Map，或者交给 Pigeon 自动生成序列化代码。

### 3. 编解码性能

`StandardMethodCodec` 在序列化大数组、大 Map 时开销不小。遇到数据量大又传输频繁的情况，可以换成下面两种方式。
- 用 `BasicMessageChannel` + `BinaryCodec` 传原始二进制
- 用 FFI 直接共享内存

### 4. 插件注册顺序

Flutter 3.0+ 走 `FlutterPlugin` 自动注册（`GeneratedPluginRegistrant`），不用再手动在 `MainActivity` 里注册。不过你要是用了 `ActivityAware`，得保证 `onAttachedToActivity` 在业务调用之前跑完，不然拿不到 Activity。

### 5. iOS 最低版本

插件在 `podspec` 里声明的最低 iOS 版本必须 ≤ 宿主 App 的最低版本，否则 `pod install` 会直接报错。建议写成 `s.ios.deployment_target = '13.0'`（注意这是 podspec 语法，宿主 Podfile 里才是 `platform :ios, '13.0'`）。之所以按 13 声明，是因为 Flutter 3.22 只把插件模板最低版本提到了 12.0，直到 3.32 宣布弃用 iOS 12、3.35 正式生效才跨到 iOS 13，2026 年的新插件直接按 13 对齐即可。

## 面试追问

### 什么时候该写插件、什么时候写包？

需要访问平台原生能力就写插件，纯 Dart 逻辑就写包。判断起来很简单，就看 Dart SDK 里有没有对应能力。没有而且纯 Dart 也实现不了，那就写插件，典型场景包括硬件访问、平台 SDK 集成和平台特有 UI。

### Pigeon 比手写 Channel 好在哪？

最大的好处是类型安全。手写 Channel 时方法名和参数分别依赖字符串和动态类型，原生端改了签名，Dart 端编译不会报错。Pigeon 根据接口定义生成两端代码，签名天然一致，问题在编译期就能暴露出来。另外样板代码也少了很多，重构起来更放心。

### FFI 什么时候用？和 Platform Channel 怎么选？

FFI 适合调用 C/C++ 库，比如复用现成的加密、图像、音视频库，或者性能要求高到需要同步调用、不想承担 Channel 的序列化开销。Platform Channel 则适合调用 Java/Kotlin/Swift 这类平台 SDK。两者不冲突，同一个插件里完全可以混用。

### Federated Plugin 架构解决了什么问题？

它把 Dart API、平台接口定义和平台实现这三层拆开解耦了。这样平台实现可以独立替换，用户也能覆盖默认实现。新增 Web 或 Desktop 支持时不会改动主包，各平台实现还能各自发版。代价是仓库结构更复杂，维护成本也高一些，简单插件通常用不上。

### 如何设计一个高性能的 Platform Channel 通信方案？

1. 优先上 Pigeon，保证类型安全，手写也少出错
2. 大数据传输用 `BasicMessageChannel` + `BinaryCodec`，避开 StandardMethodCodec 的序列化开销
3. 高频数据流用 EventChannel，别去轮询 MethodChannel
4. 极端性能场景就考虑 FFI 或 Isolate 共享内存
5. 原生端耗时操作一律异步，别堵主线程
6. 批量操作合成一次 Channel 调用，少通信几次

## 参考资源

- [Flutter 官方 - 开发 Packages 和 Plugins](https://docs.flutter.dev/packages-and-plugins/developing-packages)
- [Pigeon 官方文档](https://pub.dev/packages/pigeon)
- [dart:ffi 官方文档](https://dart.dev/guides/libraries/c-interop)
- [Federated Plugins 设计](https://docs.flutter.dev/packages-and-plugins/developing-packages#federated-plugins)
- [Platform Channel 源码解读](https://github.com/flutter/flutter/tree/master/packages/flutter/lib/src/services)
