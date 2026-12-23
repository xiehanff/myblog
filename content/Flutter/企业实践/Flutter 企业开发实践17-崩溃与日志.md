---
title: Flutter 企业开发实践17-崩溃与日志
date: 2026-05-18
tags:
  - Flutter
  - 崩溃监控
  - 日志体系
  - Crashlytics
  - Sentry
  - runZonedGuarded
  - 企业级
---

# 崩溃与日志

## 先说清楚要解决什么

线上排查问题离不开崩溃监控和日志体系。崩溃监控能告诉你应用在什么时候挂掉，日志体系能还原出事前做过哪些操作。少了前者只能等用户反馈，少了后者即使拿到崩溃堆栈，也往往看不清上下文。

搭建这套架构时主要面临三个问题，一是怎么尽量捕获到所有异常，二是怎么区分 Dart 异常和原生崩溃，三是如何在不拖慢主线程的前提下记录和上报日志。

## Flutter 异常捕获

### Flutter 异常的三层结构

```
┌──────────────────────────────────────────┐
│  Framework 异常（布局溢出、类型错误等）     │  ← FlutterError.onError
├──────────────────────────────────────────┤
│  未处理 Dart 异常（含未 await 的 Future、  │  ← PlatformDispatcher.onError
│  平台回调里抛出的异常）                    │     （Flutter 3.3+）
├──────────────────────────────────────────┤
│  Platform 崩溃（原生层崩溃）               │  ← Crashlytics / Sentry Native
└──────────────────────────────────────────┘
```

这三层的捕获机制各不相同，漏掉任何一层都会出现用户已经闪退、后台却查不到记录的情况。中间这一层在版本演进后也有变化，从 Flutter 3.3 开始，根 Zone 里未处理的异步错误（包括未 await 的 Future 异常）会自动路由到 `PlatformDispatcher.instance.onError`，不需要像 3.3 之前那样再靠 `runZonedGuarded` 兜着。

### FlutterError.onError：接住 Framework 异常

Flutter Framework 内部的错误，像布局溢出、Widget 树异常这些，都会走 `FlutterError.onError` 回调报出来。

```dart
void main() {
  // 捕获 Framework 异常
  FlutterError.onError = (FlutterErrorDetails details) {
    // 开发阶段：继续打印到控制台
    FlutterError.presentError(details);

    // 生产环境：上报到崩溃监控
    CrashReportService.report(
      type: 'framework_error',
      message: details.exceptionAsString(),
      stackTrace: details.stack?.toString(),
      context: details.context?.toString(),
    );
  };

  runApp(const MyApp());
}
```

常见错误包括 RenderBox 溢出、类型转换错误和 Widget 树里的空指针。它们在 Debug 模式下会显示红屏提示，到了 Release 模式则会被静默吞掉，如果不主动接管，线上完全看不到这些报错。

### PlatformDispatcher：接住没处理的 Dart 异常（含异步错误）

从 Flutter 3.3 起，`PlatformDispatcher.instance.onError` 成为官方推荐的全局错误处理入口，替代了过去用 `runZonedGuarded` 包裹 `runApp` 的做法。它会接管平台回调里抛出的异常（如触摸、定时器和微任务），以及根 Zone 里未处理的异步错误（如未 await 的 Future 异常）。

```dart
void main() {
  // 捕获所有未被 try-catch 处理的 Dart 异常（含异步）
  PlatformDispatcher.instance.onError = (error, stack) {
    CrashReportService.report(
      type: 'unhandled_dart_error',
      message: error.toString(),
      stackTrace: stack.toString(),
    );
    return true; // true = 已处理，不再传播
  };

  runApp(const MyApp());
}
```

### runZonedGuarded：现在还有什么场景用得着

Flutter 3.3 之前，未 await 的 Future 异常只有 `runZonedGuarded` 能接住，所以不少老代码都会用它包裹 `runApp`。从 3.3 起，根 Zone 的这类错误会统一路由到 `PlatformDispatcher.onError`，新项目不需要再包 `runApp` 了。如今仍需要用到 `runZonedGuarded` 的场景，基本只剩自建 Zone 并希望为它单独划定错误处理边界的情况。自建 Zone 默认继承父 Zone 的错误处理器，显式包一层才能拥有独立的捕获逻辑。

### 完整的异常捕获方案

```dart
void main() {
  // 1. 确保 WidgetsBinding 初始化
  WidgetsFlutterBinding.ensureInitialized();

  // 2. 捕获 Framework 异常（布局溢出、Widget 树错误等）
  FlutterError.onError = (details) {
    if (kReleaseMode) {
      CrashReportService.report(
        type: 'framework',
        message: details.exceptionAsString(),
        stackTrace: details.stack?.toString() ?? '',
      );
    } else {
      FlutterError.presentError(details);
    }
  };

  // 3. 接住剩下所有没处理的 Dart 异常，含没 await 的 Future 异常
  //    （Flutter 3.3+ 会路由到这里，不用再包 runZonedGuarded）
  PlatformDispatcher.instance.onError = (error, stack) {
    CrashReportService.report(
      type: 'unhandled',
      message: error.toString(),
      stackTrace: stack.toString(),
    );
    return true;
  };

  runApp(const MyApp());
}
```

如果漏掉 `FlutterError.onError`，Release 模式下的布局异常就查不到了。如果漏掉 `PlatformDispatcher.onError`，未处理的同步和异步 Dart 错误会被静默丢弃。主 Isolate 里的异常基本都靠这两个入口接管，另外还有一个常被忽略的盲区在子 Isolate。`Isolate.spawn` 和 `compute` 内部抛出的异常不会经过上述两个入口，需要配合 `Isolate.current.addErrorListener` 或在子 Isolate 里单独捕获处理，具体见常见坑 1。

## 原生崩溃捕获

### Dart 异常 vs 原生崩溃

| 维度 | Dart 异常 | 原生崩溃 |
|------|----------|---------|
| 发生层 | Dart VM | Android (ART) / iOS (Mach) |
| 捕获方式 | try-catch / Zone | 信号处理器 / 异常处理器 |
| 堆栈语言 | Dart | C++ / Java / Objective-C / Swift |
| 典型原因 | 空指针、类型错误、未处理的 Future | 内存越界、空引用、Native 插件 bug |
| App 会不会退出 | 一般不会退 | 一般马上退 |

两者的主要区别在于进程是否存活。Dart 异常捕获后还能继续运行，原生崩溃往往会直接结束进程，程序能做的只是尽量保存崩溃现场。

### 崩溃监控选型：先想清楚用户在哪

选型时得看用户分布（截至 2026-08 的情况）。大陆设备访问 Firebase 的上报域名不够稳定，Crashlytics 更适合出海项目。面向国内用户的项目一般有两个选择，要么自建 Sentry，把崩溃监控和 APM 放在一起且数据留在内网，要么用轻量的腾讯 Bugly，国内节点直连且免费。下面分别介绍出海常用的 Crashlytics 和国内常见的 Sentry 接入方式。

#### 出海项目：Firebase Crashlytics

```yaml
# pubspec.yaml
dependencies:
  firebase_crashlytics: ^3.5.0
```

```dart
void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await Firebase.initializeApp(
    options: DefaultFirebaseOptions.currentPlatform, // flutterfire configure 生成
  );

  // 两大入口。注意别再用 runZonedGuarded 包 runApp，那会和
  // PlatformDispatcher.onError 重复上报同一条异常
  FlutterError.onError = FirebaseCrashlytics.instance.recordFlutterFatalError;

  PlatformDispatcher.instance.onError = (error, stack) {
    FirebaseCrashlytics.instance.recordError(error, stack, fatal: true);
    return true;
  };

  // 开关要在 runApp 之前设置，否则初始化期的崩溃不受控
  await FirebaseCrashlytics.instance.setCrashlyticsCollectionEnabled(
    !kDebugMode,
  );

  runApp(const MyApp());
}
```

#### 自定义键值对和用户信息

```dart
// 设置用户标识（崩溃报告中关联用户）
await FirebaseCrashlytics.instance.setUserIdentifier('user_12345');

// 自定义键值对（崩溃时的上下文信息）
await FirebaseCrashlytics.instance.setCustomKey('plan', 'premium');
await FirebaseCrashlytics.instance.setCustomKey('login_count', 42);

// 记录非致命异常
try {
  riskyOperation();
} catch (e, stack) {
  FirebaseCrashlytics.instance.recordError(e, stack, fatal: false);
}

// 记录面包屑（breadcrumbs）
FirebaseCrashlytics.instance.log('User opened product page: P-10086');
FirebaseCrashlytics.instance.log('Added to cart');
```

### 国内首选：Sentry（自建）

```yaml
# pubspec.yaml
dependencies:
  sentry_flutter: ^8.0.0
```

```dart
void main() async {
  await SentryFlutter.init(
    (options) {
      options.dsn = 'https://xxx@sentry.io/xxx';
      options.tracesSampleRate = 1.0; // 性能追踪采样率
      options.attachStacktrace = true;
      options.environment = kReleaseMode ? 'production' : 'development';
    },
    appRunner: () => runApp(const MyApp()),
  );
}

// 手动上报
try {
  await performPayment();
} catch (e, stack) {
  await Sentry.captureException(e, stackTrace: stack);
}

// 添加面包屑
Sentry.addBreadcrumb(Breadcrumb(
  message: 'User tapped checkout',
  category: 'ui',
  level: SentryLevel.info,
));

// 设置用户上下文
Sentry.configureScope((scope) {
  scope.setUser(User(id: '12345', email: 'user@example.com'));
  scope.setTag('subscription', 'premium');
});
```

### Crashlytics vs Sentry vs Bugly

| 维度 | Crashlytics | Sentry（自建） | Bugly |
|------|-------------|--------|------|
| 大陆可用性 | ❌ 上报域名不可达 | ✅ 自托管 | ✅ 国内节点 |
| 部署 | Firebase 生态，Google 托管 | 自建或云托管 | 腾讯云托管 |
| 合规 | 数据在 Google 服务器 | 可选自建，合规灵活 | 国内节点 |
| 性能监控 | 需搭配 Firebase Performance | 内置 APM | 卡顿/ANR 为主，能力有限 |
| 崩溃分组 | 自动 | 自动 + 可自定义 | 自动 |
| 原生崩溃 | 支持 | 支持 | 支持 |
| 价格 | 免费额度大 | 自建机器成本 / 云版额度有限 | 免费 |
| 推荐场景 | 出海且已用 Firebase | 企业首选、有合规要求 | 国内轻量快速接入 |

## 日志体系设计

### 为什么不用 `print()`？

- `print()` 在 Release 模式下可能被优化掉
- 无法分级（无法区分 debug/info/warning/error）
- 无法持久化（App 重启后日志丢失）
- 无法上报（线上问题无法回溯）
- 无法结构化查询

### 分级设计

```dart
enum LogLevel {
  debug,   // 开发调试信息，Release 模式不输出
  info,    // 关键业务节点（用户登录、页面切换）
  warning, // 可恢复的异常（网络超时重试）
  error,   // 不可恢复的异常（支付失败、数据损坏）
  fatal;   // 导致功能完全不可用的严重错误

  bool get shouldPersist => index >= LogLevel.info.index;
  bool get shouldReport => index >= LogLevel.warning.index;
}
```

各级别的处理方式有所区分。`debug` 仅面向开发调试，Release 模式下不输出、不持久化也不上报。`info` 记录关键业务节点，写入本地文件但不上报。`warning` 对应可恢复异常，本地持久化并走批量上报。`error` 和 `fatal` 代表不可恢复异常，除本地持久化外需要立即上报。

### 格式化

```dart
class LogEntry {
  final LogLevel level;
  final String message;
  final String? tag;
  final String? stackTrace;
  final Map<String, dynamic>? context;
  final DateTime timestamp;
  final String sessionId;
  final String userId;
  final String appVersion;

  LogEntry({
    required this.level,
    required this.message,
    this.tag,
    this.stackTrace,
    this.context,
    DateTime? timestamp,
    required this.sessionId,
    required this.userId,
    required this.appVersion,
  }) : timestamp = timestamp ?? DateTime.now();

  // 结构化输出
  Map<String, dynamic> toJson() => {
        'level': level.name,
        'message': message,
        'tag': tag,
        'stack_trace': stackTrace,
        'context': context,
        'timestamp': timestamp.toIso8601String(),
        'session_id': sessionId,
        'user_id': userId,
        'app_version': appVersion,
      };

  // 控制台可读格式
  @override
  String toString() =>
      '[${timestamp.toIso8601String()}] [${level.name.toUpperCase()}] '
      '${tag != null ? '[$tag] ' : ''}$message'
      '${stackTrace != null ? '\n$stackTrace' : ''}';
}
```

### 持久化

```dart
class LogPersistence {
  final String _logDir;
  final int _maxLogFiles;
  final int _maxFileSizeBytes;

  LogPersistence({
    required String logDir,
    int maxLogFiles = 10,
    int maxFileSizeBytes = 1024 * 1024, // 1MB per file
  })  : _logDir = logDir,
        _maxLogFiles = maxLogFiles,
        _maxFileSizeBytes = maxFileSizeBytes;

  Future<void> write(LogEntry entry) async {
    final file = await _currentLogFile;
    final json = jsonEncode(entry.toJson());

    // 检查文件大小，超限则滚动
    if (await file.length() > _maxFileSizeBytes) {
      await _rotateLogFiles();
    }

    await file.writeAsString('$json\n', mode: FileMode.append);
  }

  Future<File> get _currentLogFile async {
    final dir = Directory(_logDir);
    if (!await dir.exists()) {
      await dir.create(recursive: true);
    }
    return File('$_logDir/app_log_${_dateKey()}.jsonl');
  }

  String _dateKey() {
    final now = DateTime.now();
    return '${now.year}${now.month.toString().padLeft(2, '0')}${now.day.toString().padLeft(2, '0')}';
  }

  Future<void> _rotateLogFiles() async {
    final dir = Directory(_logDir);
    final files = await dir.list()
        .where((f) => f.path.endsWith('.jsonl'))
        .toList();

    if (files.length >= _maxLogFiles) {
      // 删除最旧的文件
      files.sort((a, b) => a.path.compareTo(b.path));
      await files.first.delete();
    }
  }

  // 读取指定日期范围的日志
  Future<List<LogEntry>> readLogs({
    DateTime? since,
    LogLevel? minLevel,
  }) async {
    final dir = Directory(_logDir);
    final entries = <LogEntry>[];

    await for (final file in dir.list()) {
      if (!file.path.endsWith('.jsonl')) continue;
      final lines = await File(file.path).readAsLines();
      for (final line in lines) {
        if (line.isEmpty) continue;
        try {
          final entry = LogEntry.fromJson(jsonDecode(line));
          if (since != null && entry.timestamp.isBefore(since)) continue;
          if (minLevel != null && entry.level.index < minLevel.index) continue;
          entries.add(entry);
        } catch (_) {
          // 跳过格式错误的行
        }
      }
    }

    return entries..sort((a, b) => a.timestamp.compareTo(b.timestamp));
  }
}
```

## 日志上报策略

### 为什么不能每条日志都立即上报？

- 网络请求有开销，上报太勤就是耗电耗流量
- 小请求一多，服务端压力也上来了
- 弱网下上报可能失败，日志就这么丢了
- 用户隐私，不能趁用户没察觉就频繁发网络请求

### 批量上报

```dart
class LogReporter {
  final LogPersistence _persistence;
  final HttpClient _httpClient;
  final _buffer = <LogEntry>[];
  Timer? _flushTimer;

  static const _batchSize = 50;
  static const _flushInterval = Duration(seconds: 30);

  void start() {
    _flushTimer = Timer.periodic(_flushInterval, (_) => flush());
  }

  void add(LogEntry entry) {
    _buffer.add(entry);

    // fatal 级别立即上报
    if (entry.level == LogLevel.fatal) {
      flush();
      return;
    }

    // 达到批量大小也触发上报
    if (_buffer.length >= _batchSize) {
      flush();
    }
  }

  Future<void> flush() async {
    if (_buffer.isEmpty) return;

    final batch = List<LogEntry>.from(_buffer);
    _buffer.clear();

    try {
      // 压缩后上报
      final json = jsonEncode(batch.map((e) => e.toJson()).toList());
      final compressed = gzip.encode(utf8.encode(json));

      await _httpClient.post(
        '/logs/batch',
        body: compressed,
        headers: {
          'Content-Type': 'application/json',
          'Content-Encoding': 'gzip',
        },
      );
    } catch (e) {
      // 上报失败，回写到 buffer + 持久化
      _buffer.addAll(batch);
      await _persistToOfflineCache(batch);
    }
  }

  Future<void> _persistToOfflineCache(List<LogEntry> entries) async {
    for (final entry in entries) {
      await _persistence.write(entry);
    }
  }

  // App 启动时重试离线缓存
  Future<void> retryOfflineLogs() async {
    final offlineLogs = await _persistence.readLogs(
      since: DateTime.now().subtract(const Duration(days: 7)),
      minLevel: LogLevel.warning,
    );
    if (offlineLogs.isNotEmpty) {
      _buffer.addAll(offlineLogs);
      await flush();
    }
  }

  void stop() {
    _flushTimer?.cancel();
    flush();
  }
}
```

### 压缩策略

| 策略 | 压缩率 | CPU 开销 | 适用场景 |
|------|--------|---------|---------|
| gzip | ~80% | 中 | 通用方案 |
| 不压缩 | 0% | 无 | 日志量极小 |
| 采样 | ~90%+ | 无 | 高频日志（如性能指标） |

### 离线缓存

```dart
class OfflineLogCache {
  final LogPersistence _persistence;
  static const _maxCacheDays = 7;

  // 上报成功后清理已上报的日志
  Future<void> cleanReportedLogs(DateTime before) async {
    final dir = Directory(_persistence.logDir);
    await for (final file in dir.list()) {
      if (!file.path.endsWith('.jsonl')) continue;
      // 只保留最近 7 天的日志
      final stat = await file.stat();
      if (stat.modified.isBefore(
        DateTime.now().subtract(Duration(days: _maxCacheDays)),
      )) {
        await file.delete();
      }
    }
  }
}
```

### 隐私合规

```dart
class PrivacyLogFilter {
  static final _sensitivePatterns = [
    RegExp(r'\b\d{16,19}\b'),           // 银行卡号
    RegExp(r'\b1[3-9]\d{9}\b'),         // 手机号
    RegExp(r'\b[\w.]+@[\w.]+\.\w+\b'),  // 邮箱
    RegExp(r'token["\s:=]+[\w\-\.]+'),   // Token
  ];

  static String sanitize(String message) {
    var result = message;
    for (final pattern in _sensitivePatterns) {
      result = result.replaceAll(pattern, '***REDACTED***');
    }
    return result;
  }
}

// 在 LogReporter 中集成
void add(LogEntry entry) {
  final sanitized = LogEntry(
    level: entry.level,
    message: PrivacyLogFilter.sanitize(entry.message),
    tag: entry.tag,
    stackTrace: entry.stackTrace,
    context: entry.context?.map(
      (k, v) => MapEntry(k, v is String ? PrivacyLogFilter.sanitize(v) : v),
    ),
    timestamp: entry.timestamp,
    sessionId: entry.sessionId,
    userId: entry.userId,
    appVersion: entry.appVersion,
  );
  _buffer.add(sanitized);
}
```

## 完整架构总览

```
App 内部
┌──────────────────────────────────────────────────────┐
│  异常捕获层                                           │
│  ├─ FlutterError.onError    → Framework 异常          │
│  ├─ PlatformDispatcher.onError → 其余未处理 Dart 异常 │
│  └─ Isolate addErrorListener → 子 Isolate 异常        │
├──────────────────────────────────────────────────────┤
│  日志记录层                                           │
│  ├─ Logger.log()           → 业务日志                 │
│  ├─ Logger.error()         → 错误日志                 │
│  └─ Breadcrumb.add()       → 面包屑                   │
├──────────────────────────────────────────────────────┤
│  存储与上报层                                         │
│  ├─ LogPersistence         → 本地 JSONL 文件          │
│  ├─ LogReporter            → 批量压缩上报              │
│  └─ CrashReportService     → Crashlytics / Sentry     │
├──────────────────────────────────────────────────────┤
│  原生崩溃捕获                                         │
│  ├─ [Android] Crashlytics NDK / Sentry Native         │
│  └─ [iOS] KSCrash / PLCrashReporter                  │
└──────────────────────────────────────────────────────┘
```

## 常见坑

### 1. 子 Isolate 的异常两个全局入口都收不到

```dart
// ❌ 以为全局钩子能兜住一切，可 Isolate.spawn 里的异常
//    不经过 FlutterError.onError，也不经过 PlatformDispatcher.onError
Isolate.spawn((_) {
  throw Exception('lost'); // 静默丢失，App 不崩、上报里也没有
}, null);

// ✅ 给子 Isolate 挂错误监听，转投到统一上报
final exit = ReceivePort();
final error = ReceivePort();
error.listen((msg) {
  CrashReportService.report(type: 'isolate', message: msg.toString());
});
await Isolate.spawn(entryPoint, null,
    onError: error.sendPort, onExit: exit.sendPort);
// compute() 同理：包一层 try-catch 把异常带回主 Isolate 再上报
```

`runZonedGuarded` 解决不了这个问题，它只管 Zone，不管 Isolate。

### 2. Crashlytics 初始化前崩溃无法捕获

```dart
// ❌ 初始化顺序错误
void main() {
  // 如果这里崩溃，Crashlytics 还没初始化，无法捕获
  someRiskyOperation();

  WidgetsFlutterBinding.ensureInitialized();
  Firebase.initializeApp();
  FirebaseCrashlytics.instance...;
}

// ✅ 最小化 main 中的代码，先初始化再做事
void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await Firebase.initializeApp();
  // 设置异常处理器
  FlutterError.onError = FirebaseCrashlytics.instance.recordFlutterFatalError;
  // 然后才启动 App
  runApp(const MyApp());
}
```

### 3. 日志文件占满磁盘

持久化日志要是不加清理策略，跑久了可能把用户的磁盘占满。

处理办法也比较常规，可以同时限制日志文件数量（例如最多 10 个）、单文件大小（例如 1MB）和保留天数（例如 7 天），并在 App 启动时顺手清理过期文件。

### 4. 上报网络请求本身导致的崩溃

上报逻辑本身如果抛出异常，就会触发死循环，从异常进入上报，上报失败再抛异常，又会继续触发上报。

```dart
// ✅ 上报逻辑用 try-catch 包裹，静默失败
Future<void> flush() async {
  try {
    await _httpClient.post('/logs/batch', body: compressed);
  } catch (e) {
    // 静默处理，不再上报这个上报失败
    _buffer.addAll(batch);
  }
}
```

### 5. Release 产物的符号化：split-debug-info ≠ 混淆

这两个构建参数的作用不太一样，对线上堆栈的影响也不同。

- `--split-debug-info=<dir>` 负责剥离调试符号，本身不做混淆。默认 Release 构建不混淆，但剥离符号后线上堆栈里的 Dart 符号会变成 dwarf 偏移，需要配合构建时归档的符号目录才能还原。
- `--obfuscate` 才是真正的混淆，必须配合 `--split-debug-info` 一起使用，开启后堆栈里的标识符都会变成 `aBc123` 这类短名。

```bash
# 构建（保留符号到本地目录，这个目录要归档！）
flutter build apk --release --split-debug-info=build/symbols --obfuscate

# 本地还原一条线上堆栈：flutter symbolize 是官方解码工具
flutter symbolize -d build/symbols/app.android-arm64.symbols -i stack.txt

# Sentry：上传调试信息文件
sentry-cli upload-dif -o org -p project ./build/symbols
```

接入 Crashlytics 时还需要注意，它不会自动上传 Dart 符号目录。`flutter build` 在本地生成了符号文件，并不意味着 Firebase 后台已经拿到。CI 流程里需要按照 Firebase Flutter 官方文档的 flutterfire 上传命令同步产物，漏传的话后台堆栈只会留下地址和短名，无法定位到具体代码行。

## 面试追问

Dart 异常和原生崩溃的区别？

Dart 异常发生在 Dart VM 层，try-catch 或全局错误处理入口都可以接住，App 通常不会退出。原生崩溃发生在 Android ART 或 iOS Mach 层，依赖信号处理器捕获，App 一般会直接退出。Flutter 项目需要同时配置这两层，Dart 层用 `FlutterError.onError` 接管 Framework 异常，用 `PlatformDispatcher.onError` 接管其余未处理的异常（Flutter 3.3+ 包含异步错误），原生层交给 Crashlytics NDK 或 Sentry Native。另外子 Isolate 的异常不会进入上述两个入口，需要单独挂 `addErrorListener`。

你的线上崩溃率是多少？怎么定义的？

业界常用公式是崩溃率等于崩溃用户数除以活跃用户数，常规目标在 0.1%（千分之一）以内，头部 App 一般要求低于 0.01%。回答时注意把崩溃率和 ANR 率分开说，Android 上的 ANR 不算崩溃但同样影响体验，同时也要交代清楚统计口径是按用户维度还是会话维度。

日志上报怎么保证不丢？

主要靠三层机制配合。批量 + 压缩上报可以降低网络请求失败的概率。上报失败后回写到本地持久化文件，等下次启动再重试。fatal 级别日志直接立即上报，不进批量队列。另外上报逻辑内部抛出的异常不能继续触发上报，以免陷入无限循环，必须在内部静默处理。

怎么设计一个合规的日志体系？

对照 GDPR 和个保法要求，主要需要满足四方面。敏感信息如银行卡号、手机号、邮箱和 Token 在落盘与上报前要替换为占位符。支持用户查询和删除自己的日志数据。给日志设置保留期限上限，例如本地 7 天、服务端 90 天。数据收集范围要明确告知用户。落地时在写入环节统一过一遍 `PrivacyLogFilter` 即可。

runZonedGuarded 的原理是什么？为什么它能捕获异步异常？

Zone 是 Dart 提供的执行上下文隔离机制，类似线程局部存储，每个 Zone 都可以注册独立的错误处理函数。`runZonedGuarded` 会创建一个新 Zone 并挂上错误处理函数。当 Future 内部抛出未捕获的异常时，Dart VM 会沿着 Zone 链向上查找，直到找到注册了错误处理的 Zone。它正是靠在 Zone 这一层设置错误传播终点来接住异步异常，跟全局 try-catch 是两种机制。

## 参考资源

- [Flutter 官方错误处理文档](https://docs.flutter.dev/testing/errors)
- [Firebase Crashlytics](https://firebase.google.com/docs/crashlytics)
- [Sentry Flutter SDK](https://pub.dev/packages/sentry_flutter)
- [Dart Zones 深度解析](https://dart.dev/articles/archive/zones)
- [Flutter 异常处理最佳实践](https://docs.flutter.dev/testing/errors)
