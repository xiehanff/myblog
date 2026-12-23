---
title: Flutter 企业开发实践14-单元测试
date: 2026-05-18
tags:
  - Flutter
  - 单元测试
  - 测试金字塔
  - mockito
  - BDD
  - 企业级
---

# 单元测试

## 概述

单元测试不是写完业务代码后用来凑数的装饰。在需要持续迭代的项目里，它能保住重构时的安全底线，也能压低回归成本。缺少测试覆盖的仓库，每次发版基本都在碰运气，很难确认改动有没有误伤旧功能。

按投入产出算，刚补单元测试时几乎看不到回报，通常要熬过第 3 次回归验证才开始回本。项目维护周期越长，后面省下的排查时间就越多。

落到团队日常里，得把测试范围划清楚，哪些代码必须测，哪些没必要花时间。这个判断直接关系到团队的测试效率和工程成熟度。

## 测试金字塔

### 为什么是金字塔而不是倒三角？

```
        /  E2E  \          ← 少量，慢，贵
       / Widget  \         ← 适量，中速，中成本
      /   Unit    \        ← 大量，快，便宜
     /_____________\
```

- 单元测试（70%），只验证纯逻辑，不依赖 UI，毫秒级就能跑完
- Widget 测试（20%），验证组件渲染和交互，秒级跑完
- 集成测试（10%），走完整个用户流程，耗时在分钟级

如果反过来做成倒三角，塞进大量 E2E 却没多少单元测试，问题很快就会暴露出来。
- CI 跑一次要 40 分钟以上，开发者不愿意等，测试就形同虚设
- 底层模型改一下，20 个 E2E 用例跟着挂，排查成本很高
- 定位精度差，失败时只知道某个流程坏了，很难判断具体坏在哪个环节

### 金字塔比例的调优

实际项目里各层比例会浮动，大方向依然是底层测试要写得更多。不同业务形态下常见的调整如下表所示。

| 项目特征 | 调整方向 |
|---------|---------|
| 纯 UI 展示类 App | Widget 测试占比提到 30% |
| 业务逻辑复杂的金融 App | 单元测试占比提到 80% |
| 快速迭代的 MVP 阶段 | 单元测试保底 50%，剩下的可以后补 |

## Flutter 单元测试框架：test 包

### 基本结构

`test` 包是 Dart 官方的测试框架，Flutter 单元测试就跑在它上面。

```dart
// counter.dart
class Counter {
  int _value = 0;

  int get value => _value;

  void increment() => _value++;

  void decrement() => _value--;
}
```

```dart
// counter_test.dart
import 'package:test/test.dart';
import 'counter.dart';

void main() {
  late Counter counter;

  setUp(() {
    counter = Counter();
  });

  test('初始值应为 0', () {
    expect(counter.value, equals(0));
  });

  test('increment 后值应加 1', () {
    counter.increment();
    expect(counter.value, equals(1));
  });

  test('decrement 后值应减 1', () {
    counter.decrement();
    expect(counter.value, equals(-1));
  });
}
```

### 分组与标签

```dart
group('Counter', () {
  late Counter counter;

  setUp(() {
    counter = Counter();
  });

  test('初始值', () {
    expect(counter.value, 0);
  });

  group('increment', () {
    test('从 0 增加', () {
      counter.increment();
      expect(counter.value, 1);
    });

    test('连续增加', () {
      counter.increment();
      counter.increment();
      expect(counter.value, 2);
    });
  });
});
```

### 哪些代码必须测？

高 ROI 且必须测的部分主要有四类。
- 状态管理逻辑（Controller / Bloc / Riverpod Notifier）
- 数据转换与校验（Model 的 fromJson / toJson / validate）
- 业务规则（价格计算、权限判断、流程状态机）
- Repository 层（Mock 数据源，验证调用链路）

下面这些 ROI 太低，通常没必要在单元测试里覆盖。
- 纯 UI 渲染（这块交给 Widget 测试）
- 框架自己提供的 API（`setState` 会触发 rebuild，不用测）
- 简单的数据类（只有 getter/setter 的 POJO）
- 第三方库的内部逻辑

## Widget 测试

### 本质：对 Widget 树的断言

Widget 测试针对 Widget 树做结构断言，检查某个 Widget 在不在、属性对不对、点击后的响应符不符合预期，并不涉及像素级的截图比对。

```dart
import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';
import 'counter_page.dart';

void main() {
  testWidgets('点击按钮后计数器增加', (WidgetTester tester) async {
    await tester.pumpWidget(const MaterialApp(home: CounterPage()));

    // 验证初始状态
    expect(find.text('0'), findsOneWidget);
    expect(find.text('1'), findsNothing);

    // 模拟点击
    await tester.tap(find.byIcon(Icons.add));
    await tester.pump(); // 触发帧重建

    // 验证更新后的状态
    expect(find.text('1'), findsOneWidget);
  });
}
```

### Finder 策略选择

| Finder | 适用场景 | 优先级 |
|--------|---------|--------|
| `find.text('...')` | 验证文本内容 | 高（用户视角） |
| `find.byKey(const Key('xxx'))` | 精确定位组件 | 中（需加 key） |
| `find.byType(XXX)` | 验证组件类型存在 | 低（过于宽泛） |
| `find.byWidgetPredicate(...)` | 复杂条件匹配 | 最后手段 |

工程上建议给需要测试的 Widget 统一加上 `Key` 来定位。文案会随国际化变化，靠文本找元素太脆。

```dart
// 生产代码
ElevatedButton(
  key: const Key('login_button'),
  onPressed: _onLogin,
  child: Text(AppLocalizations.of(context)!.login),
)

// 测试代码
await tester.tap(find.byKey(const Key('login_button')));
```

### pump vs pumpAndSettle

- `pump()` 只推进一帧，适合同步更新或立即响应的场景
- `pumpAndSettle()` 会持续推进到所有动画结束，适合带过渡动画的交互
- `pump(Duration)` 按指定时长推进时钟，用来验证定时器或延时逻辑

```dart
// 有动画的场景
await tester.tap(find.byKey(const Key('expand_button')));
await tester.pumpAndSettle(); // 等待展开动画完成
expect(find.byType(DetailPanel), findsOneWidget);

// 有定时器的场景
await tester.pump(const Duration(seconds: 3)); // 快进 3 秒
expect(find.text('已超时'), findsOneWidget);
```

## Mock 策略

### 为什么需要 Mock？

单元测试有一个基本约束，每个测试只验证单个单元的行为。一旦被测对象依赖了真实网络、数据库或文件系统，测试就会退化成集成测试，不仅变慢、结果不稳定，也难以稳定复现。

### mockito vs mocktail

| 维度 | mockito | mocktail |
|------|---------|----------|
| 代码生成 | 需要 `build_runner` | 不需要 |
| API 风格 | `when(mock.method()).thenAnswer(...)` | 同左 |
| 泛型支持 | 需要指定 `@GenerateNiceMocks` | 原生支持 |
| 维护状态 | 官方维护 | 社区维护，API 更简洁 |
| 推荐度 | 大型项目、已有基建 | 新项目、快速启动 |

选型上，新项目可以直接上 mocktail，省去代码生成步骤，编译速度也更快。已经有 mockito 体系的老项目继续沿用就好，没必要专门迁。

### mocktail 使用示例

```dart
// 定义抽象接口（依赖倒置）
abstract class AuthRepository {
  Future<User> login(String email, String password);
  Future<void> logout();
}

// Mock 类
class MockAuthRepository extends Mock implements AuthRepository {}

// 测试
void main() {
  late AuthController controller;
  late MockAuthRepository mockRepo;

  setUp(() {
    mockRepo = MockAuthRepository();
    controller = AuthController(repository: mockRepo);
  });

  test('登录成功时更新用户状态', () async {
    // Arrange
    const user = User(id: '1', name: 'Test');
    when(() => mockRepo.login('test@example.com', '123456'))
        .thenAnswer((_) async => user);

    // Act
    await controller.login('test@example.com', '123456');

    // Assert
    expect(controller.state.user, user);
    verify(() => mockRepo.login('test@example.com', '123456')).called(1);
  });

  test('登录失败时抛出异常', () async {
    when(() => mockRepo.login(any(), any()))
        .thenThrow(AuthException('Invalid credentials'));

    expect(
      () => controller.login('wrong@email.com', 'wrong'),
      throwsA(isA<AuthException>()),
    );
  });
}
```

### Mock 的边界：不要 Mock 你不拥有的类型

```dart
// ❌ 错误：Mock 了第三方库的类型
class MockDio extends Mock implements Dio {}

// ✅ 正确：封装后 Mock 自己的接口
abstract class HttpClient {
  Future<Response> get(String path, {Map<String, String>? headers});
}

class MockHttpClient extends Mock implements HttpClient {}
```

第三方库的内部实现可能随版本调整。直接 Mock 它相当于把外部细节当成稳定契约，升级依赖时容易翻车。更可靠的做法是自己在业务侧包一层抽象接口，测试时只 Mock 自己定义的这层。

### 状态管理层的测试：bloc_test 与 Riverpod overrides

状态层通常排在必测清单前列，但不少团队最后只测了 Repository，卡在不知道怎么 Mock 状态管理框架。主流的两种框架其实都有官方配套写法。

使用 Bloc 时可以引入 `bloc_test` 包来测状态机，给定初始状态和事件序列后，直接断言产出的状态流。

```dart
// 基于 bloc_test ^9.x / bloc ^8.x
void main() {
  blocTest<LoginBloc, LoginState>(
    '正确凭据登录 → 状态经 loading 到 success',
    build: () {
      final repo = MockAuthRepository();
      when(() => repo.login('user', 'pass'))
          .thenAnswer((_) async => const User(id: '1'));
      return LoginBloc(repo);
    },
    act: (bloc) => bloc.add(const LoginSubmitted('user', 'pass')),
    expect: () => [
      LoginState(status: LoginStatus.loading),
      LoginState(status: LoginStatus.success, user: const User(id: '1')),
    ],
  );
}
```

使用 Riverpod 时则通过 `ProviderScope(overrides: [...])` 覆盖依赖，不直接 Mock Provider 本身，改用测试实现替换进去。

```dart
// 基于 flutter_riverpod / riverpod 3.x
testWidgets('未登录时展示登录按钮', (tester) async {
  await tester.pumpWidget(
    ProviderScope(
      overrides: [
        // 真实 authRepositoryProvider 被测试实现覆盖
        authRepositoryProvider.overrideWithValue(FakeAuthRepo(loggedIn: false)),
      ],
      child: const MaterialApp(home: HomePage()),
    ),
  );
  expect(find.byKey(const Key('login_button')), findsOneWidget);
});
```

两种写法都要把断言落在状态和输出上，不要盯着实现细节。验证 `state.status == success` 会比断言内部调用了几次 repository 靠谱得多，否则代码稍微重构一下，测试就得跟着重写。

## BDD 测试

### 为什么考虑 BDD？

传统单元测试多半按技术实现命名，比如 `test('login with valid credentials updates state')`。BDD 换了个角度，用业务行为描述用例，写成 `test('用户使用正确凭据登录后应看到首页')`。

这样 PM 和 QA 等非技术角色也能读懂并参与评审测试用例。

### bdd_framework 使用

```dart
import 'package:bdd_framework/bdd_framework.dart';

void main() {
  final feature = Feature('用户登录');

  feature.scenario('使用正确凭据登录')
    ..given('用户在登录页面')
    ..when('输入正确的邮箱和密码并点击登录')
    ..then('应跳转到首页')
    ..run((context) async {
      // 实际测试逻辑
      final controller = AuthController(repository: mockRepo);
      when(() => mockRepo.login(any(), any()))
          .thenAnswer((_) async => testUser);

      await controller.login('test@example.com', '123456');

      expect(controller.state.isAuthenticated, isTrue);
    });
}
```

实际落地时，BDD 适合覆盖登录、支付、订单流转等核心业务流程，工具类和数据转换这类基础设施代码用普通单元测试更合适。如果到处都套 BDD 模板，测试代码会比生产代码还难维护。

## 测试覆盖率与持续集成

### 覆盖率目标

| 层级 | 目标覆盖率 | 理由 |
|------|-----------|------|
| Model / Entity | ≥ 90% | 数据转换错了，业务就错了 |
| Controller / Bloc | ≥ 80% | 业务逻辑的核心，回归风险最高 |
| Repository | ≥ 70% | 主要验证调用链路和错误处理 |
| UI Widget | ≥ 50% | 关键交互路径覆盖到就行 |
| 整体 | ≥ 70% | 业界普遍接受的最低线 |

覆盖率跑到 100% 也不代表代码一定正确。这个指标只能说明某行代码执行过，没法证明边界条件都得到了验证。

### 生成覆盖率报告

```bash
# 运行测试并生成覆盖率
flutter test --coverage

# 使用 lcov 格式化（需安装 lcov）
# [Linux/macOS]
genhtml coverage/lcov.info -o coverage/html
open coverage/html/index.html

# [Windows] 使用 coverage 包
dart pub global activate coverage
dart pub global run coverage:format_coverage \
  --lcov --in=coverage --out=coverage/lcov.info \
  --report-on=lib
```

### CI 集成

```yaml
# .github/workflows/test.yml
name: Test
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: subosito/flutter-action@v2
        with:
          flutter-version: '3.x'
      - run: flutter pub get
      - run: flutter test --coverage
      - name: Check coverage threshold
        run: |
          # flutter test --coverage 已直接产出 lcov 格式的 coverage/lcov.info，
          # 从中汇总行覆盖率：LH = 命中行数，LF = 可执行总行数
          PERCENT=$(awk -F: '
            /^LF:/ { lf += $2 }
            /^LH:/ { lh += $2 }
            END { if (lf == 0) print 0; else printf "%.1f", 100 * lh / lf }
          ' coverage/lcov.info)
          echo "line coverage = ${PERCENT}%"
          # 低于 70% 直接让 CI 失败——没有判断的"覆盖率检查"永远通过，等于没有
          awk -v p="$PERCENT" 'BEGIN { if (p < 70) { print "coverage 0.7 required, got " p; exit 1 } }'
      - name: Upload coverage
        uses: codecov/codecov-action@v4
        with:
          files: coverage/lcov.info
```

CI 里可以配一个覆盖率门槛，例如低于 70% 就阻断流水线。不过阈值也别卡得太死，定得过高反而会逼着大家写一堆没实际校验价值的测试来凑数字。

## 常见坑

### 1. 测试中的异步泄漏

```dart
// ❌ 忘记 await，测试提前结束
test('异步操作', () {
  controller.fetchData(); // 没有 await
  expect(controller.state.data, isNotNull); // 断言在数据到达前执行
});

// ✅ 正确写法
test('异步操作', () async {
  await controller.fetchData();
  expect(controller.state.data, isNotNull);
});
```

### 2. Widget 测试中的 pump 不足

```dart
// ❌ 动画未完成就断言
await tester.tap(find.byKey(const Key('button')));
// 缺少 pump，Widget 树还没更新
expect(find.text('成功'), findsOneWidget); // 失败

// ✅ 确保帧被处理
await tester.tap(find.byKey(const Key('button')));
await tester.pumpAndSettle();
expect(find.text('成功'), findsOneWidget);
```

### 3. Mock 的过度使用

如果一个测试里 80% 的篇幅都在搭 Mock，真正验证行为的只有几行，往往说明被测单元依赖过重。这时候应该回头拆分重构代码，急着往里堆测试只会越来越难改。

### 4. 测试之间共享状态

```dart
// ❌ 使用全局变量在测试间共享状态
User currentUser = User();

test('test A', () {
  currentUser = User(name: 'A');
});

test('test B', () {
  // B 可能受 A 的影响，执行顺序不同结果不同
  expect(currentUser.name, ???);
});

// ✅ 每个测试在 setUp 中重置状态
setUp(() {
  currentUser = User();
});
```

### 5. 测试代码不做代码评审

测试代码跟生产代码同等重要。乱成一团的测试代码比没有测试更危险，它会给你虚假的安全感。测试代码同样要讲命名规范、避免重复、保持可读。

## 面试追问

**你的测试覆盖率是多少？你怎么决定哪些代码需要测？**

回答时可以把重点放在选型和取舍上。Model 和 Controller 层覆盖率做到 >80%，UI 层把关键路径覆盖住就够了。覆盖率用来防止回归，没必要为了冲高数字去做无意义的覆盖。

**Mock 和 Stub 有什么区别？你什么场景用哪个？**

Mock 用来验证交互行为，确认某个方法有没有被调用、调用了几次。Stub 只负责返回预设数据，让被测流程能顺利跑下去。需要查调用关系时用 Mock，只需构造前置数据时用 Stub。以 mocktail 为例，`when(...).thenAnswer()` 属于 Stub，`verify(...)` 属于 Mock。

**你的 CI 中测试跑多久？怎么优化？**

可以按测试层级拆分耗时目标，单元测试控制在 <2 分钟，Widget 测试 <5 分钟，集成测试 <15 分钟。提速手段主要是并行执行、按受影响模块做增量测试，以及把用例按 Shard 分片。

**你遇到过测试代码维护成本过高的问题吗？怎么解决的？**

这题考察工程判断力。测试维护成本一旦盖过它拦住 bug 的收益，说明测试结构本身需要调整了。常见的做法包括减少对实现细节的耦合，尽量只断言行为。也可以用 Builder 模式简化测试数据构造，并把重复用到的 test helper 抽离成公共方法。

**你怎么测试有副作用的外部依赖（网络、数据库、文件系统）？**

做法是通过依赖倒置隔离外部依赖，测试时只 Mock 抽象接口，不去 Mock 具体实现。至于数据库 migration 这类必须跑真实逻辑的场景，交给集成测试配合内存数据库或临时目录去验证，不要在单元测试里直连真实服务。

## 参考资源

- [Flutter 官方测试文档](https://docs.flutter.dev/testing)
- [mocktail 包](https://pub.dev/packages/mocktail)
- [mockito 包](https://pub.dev/packages/mockito)
- [Effective Dart: Testing](https://docs.flutter.dev/testing/overview)
- Martin Fowler - TestPyramid: https://martinfowler.com/bliki/TestPyramid.html
- Google Testing Blog: https://testing.googleblog.com/
