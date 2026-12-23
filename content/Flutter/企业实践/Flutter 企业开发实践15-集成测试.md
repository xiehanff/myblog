---
title: Flutter 企业开发实践15-集成测试
date: 2026-05-18
tags:
  - Flutter
  - 集成测试
  - integration_test
  - Golden测试
  - 性能测试
  - 企业级
---

# 集成测试

## 概述

单元测试验证单个模块能不能正常工作，集成测试验证这些模块拼到一起之后能不能跑通。在 Flutter 里，集成测试会跨过 Dart 层和 Platform 层，模拟真实用户操作，用来检查端到端流程和运行时性能。

做架构时最需要把边界划清楚。哪些场景非得上集成测试，哪些用单元测试就够了，定下来之后 CI 耗时和测试投入产出比才好控制。

## integration_test 包

### 为什么不用 flutter_driver？

`flutter_driver` 已经被官方弃用了（deprecated），现在统一用 `integration_test` 替代。两者对比如下。

| 维度 | flutter_driver | integration_test |
|------|---------------|-----------------|
| 进程模型 | 独立进程，通过 WebSocket 通信 | 同进程，直接调用 |
| 执行速度 | 慢（跨进程通信开销） | 快（同进程直接调用） |
| 调试体验 | 需要 attach | 可直接断点调试 |
| 维护状态 | 已弃用 | 官方推荐 |
| 截图/Golden | 不支持 | 支持 |

### 基本结构

集成测试目录包含两部分，分别是驱动入口和测试逻辑。

```
test_driver/
  integration_test.dart      ← 驱动入口（适配器）
integration_test/
  app_test.dart              ← 测试逻辑
```

```dart
// integration_test/app_test.dart
import 'package:flutter_test/flutter_test.dart';
import 'package:integration_test/integration_test.dart';
import 'package:my_app/main.dart' as app;

void main() {
  IntegrationTestWidgetsFlutterBinding.ensureInitialized();

  group('登录流程', () {
    testWidgets('完整登录流程', (WidgetTester tester) async {
      // 1. 启动 App
      app.main();
      await tester.pumpAndSettle();

      // 2. 输入凭据
      await tester.enterText(
        find.byKey(const Key('email_field')),
        'test@example.com',
      );
      await tester.enterText(
        find.byKey(const Key('password_field')),
        '123456',
      );

      // 3. 点击登录
      await tester.tap(find.byKey(const Key('login_button')));
      await tester.pumpAndSettle();

      // 4. 验证跳转到首页
      expect(find.byKey(const Key('home_page')), findsOneWidget);
    });
  });
}
```

```dart
// test_driver/integration_test.dart
import 'package:integration_test/integration_test_driver.dart';

Future<void> main() => integrationDriver();
```

### 运行方式

```bash
# [双端] 在连接的设备上运行
flutter test integration_test/app_test.dart

# [Android] 指定设备
flutter test integration_test/app_test.dart -d <device_id>

# [iOS] 在模拟器上运行
flutter test integration_test/app_test.dart -d "iPhone 15"
```

### 架构决策：集成测试测哪些

选型时只覆盖用户的关键路径，也就是 Happy Path 加上核心异常路径，没必要把所有分支都搬上来。

必须用集成测试覆盖的通常是这几类。
- 登录/注册主流程
- 支付核心链路
- 关键数据提交（订单、表单）
- 跨页面状态传递

下面这些场景用不着集成测试，交给更轻的测试层级就行。
- 单个组件的渲染细节 → Widget 测试
- 单个函数的边界条件 → 单元测试
- 所有错误分支 → 大部分可用单元测试覆盖

## Golden 测试（快照测试）

### Golden 测试是什么？

Golden 测试的做法很直接，就是把当前渲染结果和预先存好的基准截图（也叫黄金文件）逐像素比对。只要像素对不上，测试就会失败。

```
第一次运行 → 生成 Golden 文件（基准截图）
后续运行   → 渲染结果与 Golden 比对，不一致则失败
```

### 为什么需要 Golden 测试？

- 用来防 UI 回归，像布局偏移、字体截断、间距变化都能及时发现
- 适合组件库和设计系统，方便核对组件渲染有没有偏离设计规范
- 能替代一部分重复的视觉走查，减少人工比对成本

### 实现方式

```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:my_app/widgets/price_tag.dart';

void main() {
  testWidgets('PriceTag Golden 测试', (WidgetTester tester) async {
    await tester.pumpWidget(
      const MaterialApp(
        home: Scaffold(
          body: PriceTag(price: 99.9, discount: 0.8),
        ),
      ),
    );

    await expectLater(
      find.byType(PriceTag),
      matchesGoldenFile('goldens/price_tag.png'),
    );
  });
}
```

```bash
# 第一次运行，生成 Golden 文件
flutter test --update-goldens

# 后续运行，自动比对
flutter test
```

### Golden 测试的维护成本

维护成本是 Golden 测试最麻烦的地方，哪些改动该重生成截图得提前定好规则。

| 变化类型 | 是否应更新 Golden | 处理方式 |
|---------|------------------|---------|
| 有意的设计调整 | 是 | `--update-goldens` 重新生成 |
| 字体/平台差异导致的像素偏移 | 视情况 | 设置 tolerance 或隔离平台 |
| 组件逻辑 bug 导致渲染错误 | 否 | 修复代码而非更新 Golden |

如果不管三七二十一直接跑 `--update-goldens`，Golden 测试就会变成每次都能过的假测试，失去了拦截 UI 回归的作用。

### 怎么降低维护成本

```dart
// 1. 自定义比对容忍度（允许微小像素差异）
await expectLater(
  find.byType(PriceTag),
  matchesGoldenFile('goldens/price_tag.png').withTolerance(0.001),
);

// 2. 锁定字体，避免平台字体差异
// test/fonts/ 目录放置测试用字体
app.main();
await tester.pumpAndSettle();

// 3. 小粒度组件做 Golden，大页面不做
// ✅ 单个按钮、标签、卡片 → Golden 测试
// ❌ 整个页面 → 不适合，变化太频繁
```

## 性能测试

### 帧率监测

`integration_test` 自带了性能追踪，用 `tracingCallback` 就能拿到帧率数据。

```dart
testWidgets('列表滚动性能', (WidgetTester tester) async {
  final binding = IntegrationTestWidgetsFlutterBinding.ensureInitialized();

  await binding.traceAction(
    () async {
      app.main();
      await tester.pumpAndSettle();

      // 模拟滚动操作
      await tester.fling(
        find.byType(ListView),
        const Offset(0, -500),
        3000,
      );
      await tester.pumpAndSettle();
    },
    reportKey: 'scroll_performance',
  );
});
```

### 滚动流畅度指标

| 指标 | 阈值 | 说明 |
|------|------|------|
| 平均帧率 | ≥ 55 fps [Android] / ≥ 58 fps [iOS] | 目标 60fps |
| P95 帧耗时 | < 18ms | 95% 的帧在 16.67ms 内完成 |
| Jank 次数 | 0 | 单帧耗时 > 16.67ms 即为 jank |
| 大 Jank 次数 | 0 | 单帧耗时 > 32ms |

```dart
// 自定义性能断言
testWidgets('首屏渲染性能', (WidgetTester tester) async {
  final binding = IntegrationTestWidgetsFlutterBinding.ensureInitialized();
  final timeline = await binding.traceAction(
    () async {
      app.main();
      await tester.pumpAndSettle();
    },
  );

  // 解析帧率数据
  final frames = timeline.events
      .where((e) => e.name == 'Frame')
      .map((e) => e.duration);

  final avgFrameTime = frames.reduce((a, b) => a + b) / frames.length;
  final jankCount = frames.where((d) => d.inMilliseconds > 16).length;

  expect(avgFrameTime.inMilliseconds, lessThan(16));
  expect(jankCount, equals(0));
});
```

## CI 中运行集成测试

### GitHub Actions 配置

```yaml
# .github/workflows/integration_test.yml
name: Integration Tests

on:
  push:
    branches: [main, develop]

jobs:
  android:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: 'zulu'
          java-version: '17'
      - uses: subosito/flutter-action@v2
      - run: flutter pub get

      # 启动 Android 模拟器
      - name: AVD Cache
        uses: actions/cache@v4
        id: avd-cache
        with:
          path: |
            ~/.android/avd/*
            ~/.android/adb*
          key: avd-34
      - name: Create AVD and generate snapshot
        if: steps.avd-cache.outputs.cache-hit != 'true'
        uses: reactivecircus/android-emulator-runner@v2
        with:
          api-level: 34
          arch: x86_64
          force-avd-creation: false
          emulator-options: -no-window -gpu swiftshader_indirect -noaudio -no-boot-anim
          disable-animations: true
          script: echo "AVD snapshot generated"

      - name: Run integration tests
        uses: reactivecircus/android-emulator-runner@v2
        with:
          api-level: 34
          arch: x86_64
          disable-animations: true
          script: flutter test integration_test/app_test.dart

  ios:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - uses: subosito/flutter-action@v2
      - run: flutter pub get
      - name: Run integration tests
        run: |
          flutter test integration_test/app_test.dart -d "iPhone 15"
```

### 架构建议：集成测试的 CI 策略

1. PR 阶段只跑 3-5 个核心路径用例，耗时控制在 5 分钟内
2. 代码合并后跑全量集成测试，耗时大约 15-30 分钟
3. 每天夜里用定时任务跑一次全量和性能测试，顺便生成趋势报告

要是每次提交都跑全量集成测试，CI 会慢到拖累研发节奏，久而久之大家就会想办法跳过它，测试也就失去了意义。

## 测试环境隔离与数据准备

### 为什么环境隔离这么重要？

集成测试操作的是真实 UI。要是跟生产环境共用数据库或 API，会很快带来几个问题。
- 测试产生的脏数据会污染生产环境
- 测试结果受外部服务状态影响，很难稳定复现
- 并行执行时，不同用例之间会互相干扰

### 环境隔离怎么做

```dart
// 1. 测试专用 Flavor
void main() {
  IntegrationTestWidgetsFlutterBinding.ensureInitialized();

  testWidgets('登录流程', (tester) async {
    // 使用测试环境配置
    app.main(flavor: AppFlavor.integrationTest);
    await tester.pumpAndSettle();
    // ...
  });
}

// 2. main.dart 中的 Flavor 配置
enum AppFlavor { production, staging, integrationTest }

class AppConfig {
  final String apiBaseUrl;
  final bool useMockData;

  const AppConfig({
    required this.apiBaseUrl,
    this.useMockData = false,
  });

  static AppConfig forFlavor(AppFlavor flavor) => switch (flavor) {
        AppFlavor.production => const AppConfig(
            apiBaseUrl: 'https://api.example.com',
          ),
        AppFlavor.staging => const AppConfig(
            apiBaseUrl: 'https://staging.api.example.com',
          ),
        AppFlavor.integrationTest => const AppConfig(
            apiBaseUrl: 'http://localhost:8080', // 测试专用 mock server
            useMockData: true,
          ),
      };
}
```

### 数据怎么准备

| 方案 | 适用场景 | 优缺点 |
|------|---------|--------|
| Mock Server | 不依赖真实后端 | 可控但需维护 mock 数据 |
| 测试专用 API | 需要验证真实后端 | 可靠但依赖后端配合 |
| 数据库 Seeder | 本地存储测试 | 快速但需清理 |
| Hermetic Test | 完全隔离 | 最可靠但成本高 |

```dart
// 使用 mock server 示例
import 'package:shelf/shelf.dart' as shelf;
import 'package:shelf/shelf_io.dart' as io;

Future<io.HttpServer> startMockServer() async {
  final handler = const shelf.Pipeline()
      .addMiddleware(shelf.logRequests())
      .addHandler((request) {
        if (request.url.path == 'api/login') {
          return shelf.Response.ok(
            '{"token": "test_token", "user": {"id": "1"}}',
            headers: {'Content-Type': 'application/json'},
          );
        }
        return shelf.Response.notFound('Not found');
      });

  return io.serve(handler, 'localhost', 8080);
}
```

## 常见坑

### 1. 集成测试中的时序问题

```dart
// ❌ 网络请求未完成就断言
await tester.tap(find.byKey('login_button'));
await tester.pump(); // 只推进一帧，网络请求可能还没回来
expect(find.byKey('home_page'), findsOneWidget); // 不稳定

// ✅ 等待异步操作完成
await tester.tap(find.byKey('login_button'));
await tester.pumpAndSettle(const Duration(seconds: 5)); // 给足时间
expect(find.byKey('home_page'), findsOneWidget);
```

### 2. Golden 测试的平台差异

同一个 Widget 在不同平台（macOS CI 和 Windows 开发机）上，字体渲染会有细微差别，Golden 截图就可能对不上。通常会让 CI 和本地统一使用同一套测试字体，同时给比对设一个合理的 tolerance，或者干脆按平台分开存 Golden 文件。

### 3. 集成测试的 flaky 问题

集成测试跑起来不稳定（flaky）很常见，问题一般出在网络延迟导致超时、动画还没播完就去点元素，或者不同设备的性能差异拉开了时序。

排查和处理时，可以从这几处下手。
- 用 `pumpAndSettle` 替代固定时长的 `pump(Duration)`
- 设置合理的超时时间
- 对关键断言加 retry 机制
- 在 CI 里把 flaky 用例标成 `@Tags(['flaky'])`，单独调度执行

### 4. 测试数据的清理

```dart
// ❌ 测试间数据不清理
testWidgets('创建订单', (tester) async {
  // 第一次运行通过
  // 第二次运行失败：订单已存在
});

// ✅ setUp 中清理数据
setUp(() async {
  await testDatabase.clearAll();
  await mockServer.reset();
});
```

## 面试追问

**集成测试和单元测试的区别？**

单元测试验证单个函数或类，不碰 UI 和 I/O，毫秒级就能跑完。集成测试跑的是端到端流程，涉及 UI 渲染、平台交互以及真实或模拟的 I/O，耗时通常在秒级到分钟级。按照测试金字塔来分配，单元测试放在最底层，数量多、跑得快；集成测试放在顶层，数量少、耗时高，专门覆盖关键业务路径。

**Golden 测试怎么维护？什么时候该更新 Golden？**

维护 Golden 测试时要分清有意变更和无意回归。只有设计确实调整了才去更新 Golden 文件，代码 bug 引起的渲染差异得修代码。平时把 Golden 限制在小粒度组件上，锁定测试字体，再配一个合适的 tolerance 容忍微小像素差异，维护成本就能控下来。

**你怎么处理集成测试中的 flaky 问题？**

可以从三个层面处理。技术上用 `pumpAndSettle` 替代硬编码等待，把超时设合理，给关键断言加上 retry。架构上尽量减少对外部服务的依赖，改用 mock server 或测试专用 API。到了 CI 这一层，把 flaky 用例单独标记出来避免阻塞主流程，同时持续跟踪它们的修复率。

**你在 CI 中怎么安排集成测试的策略？**

PR 阶段只跑 3-5 个核心路径用例，争取 5 分钟内出结果，不打断开发节奏。代码合并后再跑全量集成测试，覆盖所有端到端场景。另外配一个每日定时任务，跑全量和性能回归，输出帧率和耗时趋势报告。说到底就是让快的测试在合并前拦截明显问题，让慢的测试在后台排查深层隐患。

**你怎么设计测试环境隔离方案？**

用 Flavor 给集成测试单独配一套环境。API 层走 mock server（可以用 shelf 自己起）或测试专用后端，本地存储改用内存数据库或测试专用数据库，并在 setUp 里及时清理。对隔离度要求更高的项目可以上 Hermetic Test，让每个测试都在独立沙箱里运行，不与外部服务交互。

## 参考资源

- [Flutter 官方集成测试文档](https://docs.flutter.dev/testing/integration-tests)
- [integration_test 包](https://pub.dev/packages/integration_test)
- [Golden 测试指南](https://api.flutter.dev/flutter/flutter_test/matchesGoldenFile.html)
- [Android Emulator Runner Action](https://github.com/ReactiveCircus/android-emulator-runner)
- Google - Hermetic Testing: https://testing.googleblog.com/2013/04/hermetic-servers.html
