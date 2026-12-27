---
title: Flutter 企业开发实践01-项目架构设计
date: 2026-05-04
tags:
  - Flutter
  - 架构设计
  - Clean Architecture
  - 企业级
  - 模块化
---

# 项目架构设计

## 概述

Flutter 项目刚起步时往往就一个人写 Demo。等人数多起来、模块变多、还要长期维护的时候，代码很容易腐化。业务逻辑散在 Widget 里，数据源换个实现要改几十个文件，模块之间直接 import，动一处牵一片。

做架构设计主要想控制变更的传播半径。一个需求变了，尽量少动文件。为此需要把分层隔开、把模块解耦、把数据源抽出来，再定一套团队都能照着执行的目录约定。

这篇主要聊每层为什么存在，不这么分会遇到什么问题，以及落地时怎么少踩坑。

---

## 一、分层架构：表现层 / 业务层 / 数据层

### 1.1 三层职责划分

```
┌─────────────────────────────┐
│  Presentation Layer (UI)     │  Widget / Controller / State
├─────────────────────────────┤
│  Domain Layer (Business)     │  UseCase / Entity / Repository Interface
├─────────────────────────────┤
│  Data Layer (Infrastructure) │  Repository Impl / DataSource / API / DB
└─────────────────────────────┘
```

| 层 | 职责 | 依赖方向 | 典型类 |
|---|---|---|---|
| 表现层 | 渲染 UI、响应交互、持有视图状态 | → 业务层 | `GetX Controller`、`Widget`、`State` |
| 业务层 | 封装业务规则，定义领域模型和接口 | 无外部依赖（纯 Dart） | `UseCase`、`Entity`、`Repository`（接口） |
| 数据层 | 实现接口，对接 API/DB/缓存 | → 业务层（实现它的接口） | `RepositoryImpl`、`RemoteDataSource`、`LocalDataSource` |

这里的依赖方向只能从外向内。业务层不依赖任何框架类，算是最稳定的一层，以后就算把 GetX 换成 Bloc，业务层代码也不用动。

### 1.2 不分层会怎样

很常见的一种伪分层，就是在 Controller 里直接调 Dio。

```dart
// 示意伪代码：省略 orders 状态字段与 import
// ❌ Controller 直接依赖网络库
class OrderController extends GetxController {
  final dio = Dio();
  Future<void> loadOrders() async {
    final res = await dio.get('/orders');
    orders.value = res.data;
  }
}
```

这样写很快会碰到三个麻烦。
1. 换网络库（Dio → http），所有 Controller 都得改
2. 单元测试 mock 不了数据层，只能跑集成测试
3. 业务规则（比如订单超 30 分钟自动取消）散在各个 Controller 里，复用不了

比较合理的调用链是 Controller 调 UseCase，UseCase 调 Repository 接口，最后由 RepositoryImpl 去调 Dio。

```dart
// 示意伪代码：省略 orders 状态字段与 import
// ✅ 分层调用
class OrderController extends GetxController {
  final GetOrdersUseCase getOrders;
  OrderController(this.getOrders);

  Future<void> loadOrders() async {
    final result = await getOrders();
    orders.value = result;
  }
}

// 业务层——纯 Dart，可独立测试
class GetOrdersUseCase {
  final OrderRepository repo;
  GetOrdersUseCase(this.repo);

  Future<List<Order>> call() async {
    final orders = await repo.getOrders();
    return orders.where((o) => !o.isExpired).toList(); // 业务规则在这里
  }
}

// 数据层——实现接口
class OrderRepositoryImpl implements OrderRepository {
  final OrderRemoteDataSource remote;
  final OrderLocalDataSource local;

  @override
  Future<List<Order>> getOrders() async {
    try {
      final dtos = await remote.fetchOrders();
      await local.cacheOrders(dtos);
      return dtos.map(Order.fromDto).toList();
    } on DioException {
      // 降级到缓存
      final cached = await local.getCachedOrders();
      return cached.map(Order.fromDto).toList();
    }
  }
}
```

### 1.3 到底要不要四层或五层

有些团队会在业务层和数据层中间多加一层 Domain Service，专门放跨 UseCase 的编排逻辑。要不要加，主要看团队规模。

- 3 人以下的话，三层就够用了，UseCase 装得下业务逻辑。
- 10 人以上，遇到下单 → 扣库存 → 发通知这类跨 UseCase 的事务协调，再放到 Domain Service 里，免得 UseCase 之间互相调用缠成一张网。

没必要为了显得正规硬加层。每多一层，就多出一套接口和实现要维护，新人接手也更难理清入口。

---

## 二、模块化与组件化策略

### 2.1 模块化的动机

单体应用把所有代码都堆在一个 `lib/` 下面，业务大起来以后，改个图标颜色都要重编整个工程，几个人同时改一个文件还老出 Git 冲突，购物车代码里甚至会直接引用用户模块的私有类。

模块化的思路是按业务域把代码拆成独立的 package，每个 package 都有自己的 `pubspec.yaml`，能单独编译和测试。

### 2.2 模块划分粒度

```
app/
├── packages/
│   ├── module_user/        # 用户域：登录、注册、个人信息
│   ├── module_order/       # 订单域：下单、支付、退款
│   ├── module_product/     # 商品域：列表、详情、搜索
│   ├── component_ui/       # UI 组件库：按钮、卡片、主题
│   ├── component_network/  # 网络基础设施
│   └── component_storage/  # 存储基础设施
├── lib/
│   └── main.dart           # 壳工程：组装模块、配置路由
```

切分模块看业务域的边界，别按技术层去拆。`module_order` 里面自己带着 UI、Controller 和 Repository，但它不去 import `module_user` 的实现类。

### 2.3 模块间依赖规则

```
module_order ──→ component_ui        ✅ 依赖基础组件
module_order ──→ component_network   ✅ 依赖基础设施
module_order ──→ module_user         ❌ 不允许直接依赖另一个业务模块
```

业务模块之间不许直接 import。要通信就用下一节讲的那几个机制来解耦。

### 2.4 Flutter Package vs Plugin

| 类型 | 适用场景 | 特点 |
|---|---|---|
| Dart Package | 纯 Dart/Flutter UI 逻辑 | 无平台通道，编译快 |
| Plugin Package | 要调原生能力 | 含平台通道 `[Android]`/`[iOS]`，编译慢 |

业务模块一律用 Dart Package。只有要碰原生交互（推送、支付 SDK）才用 Plugin，而且得单独封成一个 package，别让原生代码渗进业务模块。

---

## 三、模块间通信：EventBus vs Router vs 依赖注入

这三种机制分别用来处理不同粒度的通信。

### 3.1 EventBus：事件广播

它适合一对多、松耦合的事件通知，比如用户登出之后，通知所有模块清理缓存。

```dart
// 示意伪代码：EventBus.instance 为示意 API（常用事件库无此单例，按实际所用包的 API 调整）
// 定义事件
class UserLogoutEvent {}

// 发送
EventBus.instance.fire(UserLogoutEvent());

// 订阅
EventBus.instance.on<UserLogoutEvent>().listen((_) {
  cartController.clearCart();
});
```

需要拿返回值的调用就不适合用它，比如查用户积分。EventBus 把事件发出去就不管了，同步拿不到结果。

另外，EventBus 的订阅忘了取消会内存泄漏，记得在 Controller 的 `onClose()` 里取消掉。

### 3.2 Router：页面跳转即通信

模块 A 想打开模块 B 的页面，顺带传参数、接返回值，走路由最合适。

```dart
// 注册路由（壳工程负责）
GoRouter(routes: [
  GoRoute(path: '/order/detail', builder: (_, state) {
    final orderId = state.extra as String;
    return OrderDetailPage(orderId: orderId);
  }),
]);

// 调用方——无需 import OrderDetailPage
final result = await context.push('/order/detail', extra: 'order_123');
```

这样模块 A 完全不用知道模块 B 的存在，只认一个路由 path，模块间的解耦也最干净。

### 3.3 依赖注入：接口调用

模块 A 要直接调用模块 B 的业务方法并拿返回值时，可以用依赖注入配接口。

```dart
// 模块 B 定义接口（放在 shared 包中）
abstract class UserService {
  Future<User> getCurrentUser();
  Future<int> getUserPoints();
}

// 模块 B 实现接口
class UserServiceImpl implements UserService { ... }

// 壳工程注册
Get.lazyPut<UserService>(() => UserServiceImpl());

// 模块 A 通过接口调用——不知道实现类是谁
final points = await Get.find<UserService>().getUserPoints();
```

### 3.4 选型决策

| 通信需求 | 推荐方式 | 原因 |
|---|---|---|
| 广播通知（登出、全局刷新） | EventBus | 一对多，松耦合 |
| 打开另一个模块的页面 | Router | 解耦最彻底 |
| 调用另一个模块的业务方法 | DI + 接口 | 类型安全，可测试 |
| 共享数据（如当前用户） | DI + 单例 | 全局唯一，状态一致 |

不要直接 import 另一个业务模块的类，架构腐化往往就是从这一步开始的。

---

## 四、Repository 模式隔离数据源

### 4.1 Repository 解决什么问题

没有 Repository 的时候，Controller 会直接调 Dio。

```dart
// ❌ 数据源耦合
final res = await dio.get('/user/profile');
user.value = User.fromJson(res.data);
```

这样写会碰到几个麻烦。
1. 从远程切到本地缓存，所有调用点都得改
2. 几个 Controller 拿同一份数据，缓存逻辑写了好几遍
3. 离线模式没法优雅降级

### 4.2 Repository 的职责边界

Repository 相当于业务层和数据层之间的一份契约。它往上只返回领域对象（`User`、`Order`），不把 DTO 或 Dio Response 漏出去。往下负责编排 Remote 和 Local DataSource，处理缓存策略与降级逻辑。至于 UI 状态和页面跳转，都不归它管。

```dart
abstract class UserRepository {
  Future<User> getUser(String id);
  Future<void> saveUser(User user);
}

class UserRepositoryImpl implements UserRepository {
  final UserRemoteDataSource remote;
  final UserLocalDataSource local;
  final NetworkInfo networkInfo;

  @override
  Future<User> getUser(String id) async {
    if (await networkInfo.isConnected) {
      final dto = await remote.fetchUser(id);
      await local.saveUserDto(dto);
      return User.fromDto(dto);
    }
    // 离线降级
    final cached = await local.getUserDto(id);
    if (cached != null) return User.fromDto(cached);
    throw OfflineException();
  }
}
```

### 4.3 DataSource 的拆分

```
UserRepository
  ├── UserRemoteDataSource   → Dio / GraphQL
  └── UserLocalDataSource    → Hive / Drift / SharedPreferences
```

RemoteDataSource 返回 DTO（Data Transfer Object），LocalDataSource 负责存和读 DTO。DTO 转 Entity 这一步在 Repository 里做，上层永远只碰 Entity。

有人会问为什么不直接在 DataSource 层就转成 Entity。因为同一个 DataSource 可能被好几个 Repository 复用，每个 Repository 对同一个 DTO 的转换规则未必一样，放在 Repository 里转会更灵活。

---

## 五、大型项目的目录结构设计

### 5.1 推荐目录结构（Feature-First）

```
lib/
├── app/                          # 应用壳
│   ├── app.dart                  # MaterialApp 配置
│   ├── routes.dart               # 路由注册
│   └── di/                       # 依赖注入注册
│       └── injection.dart
├── features/                     # 按业务域组织
│   ├── auth/
│   │   ├── presentation/         # UI + Controller
│   │   │   ├── pages/
│   │   │   ├── controllers/
│   │   │   └── widgets/
│   │   ├── domain/               # 业务核心（纯 Dart）
│   │   │   ├── entities/
│   │   │   ├── repositories/     # 接口
│   │   │   └── usecases/
│   │   └── data/                 # 实现
│   │       ├── repositories/     # 实现
│   │       ├── datasources/
│   │       └── models/           # DTO
│   ├── order/
│   └── product/
├── core/                         # 跨 feature 的基础设施
│   ├── network/
│   ├── storage/
│   ├── theme/
│   └── utils/
└── main.dart
```

### 5.2 Feature-First vs Layer-First

| 维度 | Feature-First | Layer-First |
|---|---|---|
| 目录组织 | 按业务域 `features/auth/` | 按技术层 `presentation/` |
| 改一个功能 | 只动一个 feature 目录 | 要跨多个层目录 |
| 适合团队 | 多团队各负责一个 feature | 小团队、功能少 |
| 迁移到模块化 | 每个 feature 自然升级为 package | 要重构的地方很多 |

企业级项目建议直接用 Feature-First。Layer-First 在代码量小的时候看着挺整齐，可页面超过 50+ 之后，改一个登录流程就得在 5 个目录之间来回跳，效率非常低。

### 5.3 core/ 的膨胀治理

`core/` 最容易沦为垃圾桶，平时得靠几条规矩管住。

1. 至少有 2 个以上 feature 在用的代码才放进来，只有一个 feature 用到的就留在各自目录里。
2. core 下每个子目录只管一件独立的事，比如 network、storage、theme，别建 `common/` 或 `misc/` 这种筐。
3. 定期 review，如果 core 里的某个类只剩一个 feature 在用，就挪回去。

---

## 六、Clean Architecture 在 Flutter 中的实践

### 6.1 Clean Architecture 的核心思想

Uncle Bob 的 Clean Architecture 强调源码依赖只能从外圈指向内圈，内圈放业务规则，外圈放框架和工具。落到 Flutter 里，大概是下面这条链路。

```
Entities (内圈) → Use Cases → Interface Adapters (Controller/Repository) → Frameworks & Drivers (外圈)
```

### 6.2 落地时最常见的过度设计

一种常见的过度设计，是给每个 CRUD 操作都建 4 个文件。

```
CreateOrderUseCase.dart
ReadOrderUseCase.dart
UpdateOrderUseCase.dart
DeleteOrderUseCase.dart
```

如果 CRUD 逻辑简单到只有一行 `repo.getXxx()`，直接在 Controller 里调 Repository 接口就够了。UseCase 是用来封装复杂业务规则的，没必要给每个方法都套一层壳。

另一种过度设计，是把 Entity 和 DTO 硬拆成两套完全不同的字段，逼着到处写转换。其实很多时候 Entity 就是 DTO 多了几个计算属性，分得太死反而徒增维护成本。平时按复杂度区分会更务实。

```dart
// 简单场景：Entity 和 DTO 共用
class User {
  final String id;
  final String name;
  const User({required this.id, required this.name});
}

// 复杂场景：Entity 包含业务逻辑，DTO 只做序列化
class Order {
  final String id;
  final DateTime createdAt;
  final List<OrderItem> items;

  // Entity 特有：业务规则
  bool get isExpired => DateTime.now().difference(createdAt).inMinutes > 30;
  double get totalPrice => items.fold(0, (sum, item) => sum + item.price);
}

class OrderDto {
  final String id;
  final String createdAt;  // JSON 里是字符串
  final List<Map<String, dynamic>> items;
}
```

### 6.3 可测试性验证

判断 Clean Architecture 有没有落地好，看业务层能不能脱离 Flutter 框架单独跑测试就行了。

```dart
// ✅ 不 import 任何 Flutter 包，纯 Dart 单元测试
void main() {
  test('过期订单应被过滤', () async {
    final repo = MockOrderRepository();
    when(() => repo.getOrders()).thenAnswer((_) async => [
      Order(id: '1', createdAt: DateTime.now().subtract(Duration(minutes: 31))),
      Order(id: '2', createdAt: DateTime.now()),
    ]);

    final useCase = GetValidOrdersUseCase(repo);
    final result = await useCase();

    expect(result.length, 1);
    expect(result.first.id, '2');
  });
}
```

如果 `Order` 类里 import 了 `flutter/material.dart`，说明分层已经被打破了，Entity 不该知道 Flutter 的存在。

---

## 常见坑

### 1. Controller 变成"上帝类"

一个 `HomeController` 扛着 20 个变量、10 个方法，首页所有功能都塞在一起。按功能把 Controller 拆开会清爽很多，一个页面本来就可以有多个 `GetBuilder`，各自绑各自的 Controller。

### 2. Repository 变成简单的 API 代理

如果 Repository 里只剩一行 `return await remote.getXxx()`，没有缓存、降级，也不做数据编排，那还不如让 Controller 直接调 DataSource。Repository 总得承担点实际工作，比如缓存策略、降级逻辑或者数据转换。

### 3. 忽略循环依赖

模块 A import 模块 B，模块 B 又 import 模块 A，这种直接循环 Dart 编译器会报错。更隐蔽的是 A 的 interface 依赖 B 的 interface，B 的实现反过来又依赖 A 的实现，平时记得定期用 `dart pub deps` 查一下依赖图。

### 4. 过早模块化

3 个人的团队一上来就拆 10 个 package，改个需求都要跨 package 改接口，进度反而被拖慢。起步阶段用 Feature-First 把目录理顺就够了，等团队扩充或者编译速度真成瓶颈，再考虑拆 package。

### 5. 业务层偷偷依赖框架

```dart
// ❌ Entity 里用了 Flutter 的 Color
class Product {
  final Color brandColor;  // 依赖了 dart:ui
}
```

业务层该用纯 Dart 类型（比如用 `int` 表示颜色值），到表现层再转成 `Color`。

---

## 面试追问

### 为什么分层后代码量反而变多了，值得吗？

代码量确实会多一些，但这是为了换变更隔离和可测试性。不分层的时候，改一个 API 字段得把整个项目搜一遍。分层以后，只要动 DTO 和对应的 fromDto 方法。面试聊到这个，重点说明分层是为了改的时候少改，代码行数多少反而是次要的。

### GetX 的 Controller 属于哪一层？

Controller 属于表现层，负责持有视图状态、响应 UI 事件以及调用 UseCase 或 Repository。一旦把业务逻辑塞进 Controller，它就会慢慢变成胖 Controller，分层也就没了意义。平时判断起来挺直观，只要 Controller 里出现 `if (条件) 做业务决策` 这类逻辑，就该抽到 UseCase 里去。

### 如果项目已经是一坨"面条代码"，怎么渐进式重构？

1. 补上核心业务流程的集成测试，保证重构完功能没跑偏。
2. 从数据层下手，把散落各处的 Dio 调用收拢到 Repository，暂时不动调用方。
3. 接着从 Controller 里挑出业务规则，抽到 UseCase。
4. 等 Feature-First 的目录理顺之后，再按需拆 package。

别指望一次性全部推倒重来，用绞杀者模式一点点替换会稳妥很多。

### Repository 的缓存策略怎么设计？

平时用得最多的是这三种。

Cache-First 会优先读缓存，没有命中再去请求网络，适合配置类数据。Network-First 相反，直接请求网络，失败了再退回缓存，适合实时性要求高的数据。Stale-While-Revalidate 会直接把缓存返回给页面，同时在后台发请求更新缓存，列表页优化体验时挺常用。

具体选哪种看业务场景，跟个人偏好没关系。实现时在 Repository 里通过参数控制策略就行，没必要每种策略单独建一个 Repository。

### 多个 Flutter 应用共享业务模块，怎么设计 package 结构？

```
packages/
├── core/                    # 最底层：工具类、基础类型
├── domain_user/             # 用户领域：Entity + Repository 接口 + UseCase
├── domain_order/            # 订单领域
├── infra_network/           # 基础设施实现
├── infra_storage/
├── feature_user_ui/         # UI 层（可能不同 App 的 UI 不同）
└── feature_order_ui/
```

要记住 domain 包得保持纯 Dart，不引入 Flutter 依赖，这样包括后端在内的其他 Dart 项目也能复用。不同 App 的界面通常有差别，UI 层按 App 拆开就行。

---

## 参考资源

- [Clean Architecture - Robert C. Martin](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
- [Reso Coder - Flutter Clean Architecture](https://resocoder.com/flutter-clean-architecture-tdd/)
- [Very Good Ventures - Flutter 项目结构](https://verygood.ventures/blog/very-good-flutter-project-structure)
- [Flutter 官方 - 大型应用架构指南](https://docs.flutter.dev/app-architecture)
