---
title: Flutter 企业开发实践02-技术选型决策
date: 2026-05-18
tags:
  - Flutter
  - 技术选型
  - 状态管理
  - 企业级
  - 架构决策
---

# 技术选型决策

## 先说清楚要解决什么

做技术选型绕不开团队规模、项目排期、人员流动和现有技术债这些现实条件，它是在这些约束下找一个合适的折中。比如状态管理要是选错了，代价远不止换一个依赖库，所有页面的状态代码都得跟着改一遍，一个迭代延期一个月很常见。

这里不给库排先后，因为离开项目上下文很难说哪一个更好。下文会给出几组选型对比矩阵，以及一套评估框架，以后碰到新方案可以直接套用。

---

## 一、状态管理选型

### 1.1 四大方案对比矩阵

| 维度 | GetX | Bloc | Riverpod | Provider |
|---|---|---|---|---|
| **学习成本** | 极低（5 分钟上手） | 中（需理解 Stream/Cubit） | 中高（编译时安全带来复杂度） | 低（入门级方案） |
| **样板代码量** | 最少 | 较多（Event/State/Bloc 三件套） | 中（注解+代码生成） | 少 |
| **可测试性** | 中（依赖 Get.find） | 好（纯 Stream，易 mock） | 好（Provider 覆盖机制） | 好 |
| **编译时安全** | ❌ 运行时才报错 | ✅ Event/State 类型安全 | ✅ 编译时检查最强 | ❌ 运行时 |
| **生态完整度** | 极高（路由/依赖注入/国际化） | 高（Bloc 库全家桶） | 中（核心库 + 插件） | 低（只管状态） |
| **适合团队** | 小团队/快速迭代 | 中大团队/金融类严谨场景 | 中大团队/追求类型安全 | 新手学习/极简项目 |
| **主要风险** | 全家桶耦合、隐式依赖 | 样板代码多影响效率 | 语法糖多、新人上手慢 | 功能弱、大型项目力不从心 |

### 1.2 选型决策树

```
团队 < 5 人 且 追求速度？
  ├─ 是 → GetX（但隔离业务层，保留未来迁移可能）
  └─ 否 → 需要强类型保障？
       ├─ 是 → Riverpod（编译时安全）
       └─ 否 → 团队熟悉 Stream？
            ├─ 是 → Bloc（Stream 生态天然契合）
            └─ 否 → GetX（门槛最低）
```

### 1.3 各方案的核心代码模式

GetX 的写法是 Controller 配合响应式变量。

```dart
// 示意伪代码：省略 _repo 字段声明与 import
class UserController extends GetxController {
  final user = Rxn<User>();
  final isLoading = false.obs;

  Future<void> loadUser() async {
    isLoading.value = true;
    user.value = await _repo.getUser();
    isLoading.value = false;
  }
}

// UI 侧
Obx(() => Text(controller.user.value?.name ?? ''))
```

Bloc 通过 Event 驱动状态机运转。

```dart
// 示意伪代码：省略 _repo 字段声明与 import
sealed class UserEvent {}
class LoadUser extends UserEvent {}

sealed class UserState {}
class UserInitial extends UserState {}
class UserLoading extends UserState {}
class UserLoaded extends UserState {
  final User user;
  UserLoaded(this.user);
}

class UserBloc extends Bloc<UserEvent, UserState> {
  UserBloc(this._repo) : super(UserInitial()) {
    on<LoadUser>((event, emit) async {
      emit(UserLoading());
      final user = await _repo.getUser();
      emit(UserLoaded(user));
    });
  }
}
```

Riverpod 采用声明式 Provider。

```dart
// 示意伪代码：riverpod 代码生成需 part 'xxx.g.dart' 声明与 userRepositoryProvider 定义，此处省略
@riverpod
Future<User> user(Ref ref) async {
  final repo = ref.watch(userRepositoryProvider);
  return repo.getUser();
}

// UI 侧
class UserPage extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final userAsync = ref.watch(userProvider);
    return userAsync.when(
      data: (user) => Text(user.name),
      loading: () => CircularProgressIndicator(),
      error: (e, _) => Text('Error: $e'),
    );
  }
}
```

### 1.4 不选某个方案的真实理由

Provider 功能太单薄，没有依赖自动销毁，没有代码生成，也缺少编译时安全。写 5 个页面的 Demo 没问题，放到企业级项目里就显得吃力了。

如果团队有一半人不熟悉 Stream，硬上 Bloc 往往会写出空有壳子的假 Bloc。Event 和 State 形式上都建好了，里头照样写着命令式代码。

要是指望在编译期就把状态管理的 bug 拦截下来，GetX 就不太合适。它容易把问题留到运行时，等线上用户触发 crash 才发现 `Get.find<XxxController>()` 根本找不到实例。

### 1.5 迁移成本评估

| 从 → 到 | 代码改动量 | 风险 |
|---|---|---|
| Provider → Riverpod | 中（API 相似） | 低 |
| GetX → Bloc | 大（全部重写 Controller → Bloc） | 高 |
| Bloc → Riverpod | 中（概念可映射） | 中 |
| 任意 → GetX | 小（GetX 吞一切） | 低（但全家桶锁定） |

如果希望日后迁移轻松一点，业务逻辑最好别留在 Controller/Bloc/Provider 里，统一放进 UseCase。真到换库的时候，只需替换表现层这层壳，业务代码可以原样保留。

---

## 二、网络库选型

### 2.1 Dio vs http

| 维度 | Dio | http (package:http) |
|---|---|---|
| 拦截器 | ✅ 内置，支持请求/响应/错误拦截 | ❌ 无，需自己封装 |
| 超时控制 | ✅ 细粒度（连接/接收/发送） | ✅ 全局超时 |
| 请求取消 | ✅ CancelToken（逐请求） | ❌ 无逐请求取消（只能 `client.close()` 整体中断，注意 `AbortController` 是浏览器 JS 的 API，http 包没有） |
| 文件上传/下载 | ✅ 流式+进度回调 |  需自行封装 |
| 代理/证书 | ✅ 支持自定义 HttpClient | ✅ 但 API 更底层 |
| 体积 | 较大 | 极轻量 |
| 维护方 | 中文社区活跃 | Dart 官方团队 |

### 2.2 企业级项目为什么选 Dio

企业级项目挑 Dio，看重的其实是拦截器机制，功能多寡反而在其次。下面这段鉴权拦截器就是一个典型的统一处理入口。

```dart
class AuthInterceptor extends Interceptor {
  @override
  void onRequest(RequestOptions options, RequestInterceptorHandler handler) {
    final token = TokenManager.instance.accessToken;
    if (token != null) {
      options.headers['Authorization'] = 'Bearer $token';
    }
    handler.next(options);
  }

  @override
  void onError(DioException err, ErrorInterceptorHandler handler) {
    if (err.response?.statusCode == 401) {
      // Token 过期 → 刷新 → 重试
      _refreshAndRetry(err, handler);
    } else {
      handler.next(err);
    }
  }
}
```

鉴权、日志和错误映射各自独立成一个拦截器，职责划分清晰。要是换成 `http`，这些逻辑就得手动塞进每个请求里，也能实现，但维护成本高，而且很容易漏。

### 2.3 拦截器链设计

```
Request → [日志] → [鉴权] → [加密] → [超时] → Network → Response
Response ← [日志] ← [错误映射] ← [解密] ← ← ← ← ← ← ← Network
```

挂载顺序需要留意。日志拦截器放在最外层，请求第一个经过它，响应最后一个离开它，这样才能记下完整的出入数据。鉴权拦截器排在日志后面，日志里记录的就是鉴权前的原始请求。

### 2.4 错误处理的分层

```dart
// 数据层：将 DioException 转为领域异常
try {
  final response = await dio.get('/user/profile');
  return UserDto.fromJson(response.data);
} on DioException catch (e) {
  throw _mapDioException(e); // 转为 NetworkException / AuthException / ...
}

// 业务层：只处理领域异常
try {
  final user = await userRepo.getUser();
  return user;
} on AuthException {
  // Token 无效，触发登出
} on NetworkException {
  // 网络异常，返回缓存
}

// 表现层：只处理展示逻辑
onError: (error) => showErrorSnackBar(error.message)
```

UI 层不要直接判断 `DioException.type`，那样表现层就耦合了数据层的实现细节。

---

## 三、路由选型

### 3.1 三大方案对比

| 维度 | GoRouter | auto_route | GetX Router |
|---|---|---|---|
| 声明式路由 | ✅ 路径字符串 | ✅ 代码生成 | ✅ 路径字符串 |
| 深度链接 | ✅ 原生支持 | ✅ 原生支持 |  需额外配置 |
| 嵌套导航 | ✅ ShellRoute | ✅ NestedRouter |  有限支持 |
| 导航守卫 | ✅ Redirect | ✅ Guards | ✅ Middleware |
| 代码生成 | ❌ 手写路由表 | ✅ 自动生成 | ❌ 手写 |
| Web 支持 | ✅ 官方推荐 | ✅ 支持 | ❌ 不推荐 |
| 维护方 | Flutter 官方 | 社区（个人维护，Milad Akarie） | GetX 社区 |

### 3.2 决策建议

- 纯移动端且已经上了 GetX 全家桶的项目，直接用 GetX Router 就行，没必要为了看起来更正规额外引入 GoRouter，平白增加学习成本。
- 需要 Web 支持和深度链接时，选 GoRouter，Flutter 官方维护，API 相对稳定。
- 路由数量在 50+ 的大型项目可以考虑 auto_route，靠代码生成减少手写路由表时的遗漏。

### 3.3 GoRouter 的导航守卫实践

```dart
GoRouter(
  redirect: (context, state) {
    final isLoggedIn = AuthService.instance.isLoggedIn;
    final isLoginRoute = state.matchedLocation == '/login';

    if (!isLoggedIn && !isLoginRoute) return '/login';
    if (isLoggedIn && isLoginRoute) return '/home';
    return null; // 不重定向
  },
  routes: [
    GoRoute(path: '/login', builder: (_, __) => LoginPage()),
    GoRoute(path: '/home', builder: (_, __) => HomePage()),
  ],
);
```

这里有个容易踩的地方。GoRouter 的 `redirect` 在每次路由变化时都会执行，要是检查逻辑比较耗时（比如异步验证 Token），最好用 `refreshListenable` 监听状态变化来触发重定向，不要把异步操作直接写进 redirect。

---

## 四、本地存储选型

### 4.1 四大方案对比

| 维度 | SharedPreferences | Hive | Isar | Drift |
|---|---|---|---|---|
| 数据模型 | Key-Value | Key-Value + TypeAdapter | 对象数据库 | 关系型（SQLite） |
| 性能 | 中 | 快 | 极快 | 中 |
| 查询能力 | ❌ 只能按 key 取 |  有限过滤 | ✅ 索引查询 | ✅ 完整 SQL |
| 加密 | ❌ | ✅ AES-256 | ✅ 内置 |  需 SQLCipher |
| 关系支持 | ❌ | ❌ |  Link 对象 | ✅ 外键/JOIN |
| 原生依赖 | ✅ 平台原生 |✅ 纯 Dart |  Rust FFI `[双端]` | ✅ SQLite 内置 |
| **维护状态（2026-08）** | ✅ Flutter 官方 | ⚠️ 原仓库 2023 年起停更，社区分叉 `hive_ce` 延续维护 | ⚠️ v4 长期停滞、作者不活跃 | ✅ 活跃 |
| 适合场景 | 简单配置 | 中等复杂缓存 | 大量结构化数据 | 关系型业务数据 |

> 维护状态一定要纳入选型矩阵。拿文末评估长期依赖的那几条标准来对照，Hive 官方包从 2023 年起就停止更新了（新项目建议用社区分叉 `hive_ce`），Isar v4 也长期没有实质进展。这两个库性能确实好，但企业项目得评估作者停更带来的风险，毕竟数据层的迁移成本比网络层高得多。如果团队不接受社区分叉版，不如直接选 Drift，SQLite 生态成熟，底层也更可控。

### 4.2 选型决策

```
只需要存 Token/主题等简单配置？ → SharedPreferences
需要存复杂对象但量不大（<1000 条）？ → hive_ce（Hive 社区分叉）
需要高性能查询大量数据？ → 评估 Isar 维护风险后决策，或直接 Drift
数据之间有复杂关系？ → Drift
```

### 4.3 存储层的抽象

底层选了哪个存储库都一样，前面最好包一层 Repository 接口。

```dart
abstract class TokenStorage {
  Future<String?> getAccessToken();
  Future<void> saveAccessToken(String token);
  Future<void> clear();
}

// SharedPreferences 实现
class SharedPreferencesTokenStorage implements TokenStorage {
  static const _key = 'access_token';
  final SharedPreferences prefs;

  @override
  Future<String?> getAccessToken() async => prefs.getString(_key);
  @override
  Future<void> saveAccessToken(String token) async =>
      prefs.setString(_key, token);
  @override
  Future<void> clear() async => prefs.remove(_key);
}

// Hive 实现（可以随时切换）
class HiveTokenStorage implements TokenStorage {
  static const _boxName = 'auth';
  static const _key = 'access_token';

  @override
  Future<String?> getAccessToken() async {
    final box = await Hive.openBox(_boxName);
    return box.get(_key);
  }
  // ...
}
```

直接在业务代码里写 `prefs.getString('token')` 有两个隐患。一是以后换存储库得全局搜索替换，二是 key 属于魔法字符串，拼错了只有跑起来才会暴露。抽出接口和常量类之后，这类问题在编译期就能拦住。

---

## 五、选型方法论

### 5.1 评估框架：5 维度打分法

评估候选方案时，可以按下面几个维度打 1-5 分，再做加权求和。

| 维度 | 权重 | 评估标准 |
|---|---|---|
| **团队契合度** | 30% | 团队已有经验、学习曲线陡峭程度 |
| **生态成熟度** | 20% | Star 数、Issue 响应速度、Breaking Change 频率 |
| **可维护性** | 20% | 样板代码量、重构友好度、类型安全 |
| **性能** | 15% | 包体积、运行时开销、编译时间 |
| **可迁移性** | 15% | 替换成本、是否锁定生态 |

这里团队契合度占的权重最高。技术方案再先进，团队用不转也是负担，一套大家熟练掌握的 GetX，在实际产出上往往比勉强上手的 Riverpod 强得多。

### 5.2 避免"选型陷阱"

**陷阱 1 追逐最新**

Riverpod 3.0 刚发布就立刻迁过去，结果撞上生态包适配滞后，部分 API 在 3.0.x 里还在调整，三个月内又改了两轮。新库发布后最好至少观望 6 个月，等 minor 版本的 API 稳定下来再上生产。

**陷阱 2 Demo 驱动选型**

看了一个 TodoMVC Demo 觉得好简单，真上生产才发现全局状态管理、错误恢复和代码拆分这些东西 Demo 里一样都没有。选型之前，最好拿真实业务的复杂度走一遍。

**陷阱 3 全家桶锁定**

GetX 把路由、状态管理、依赖注入和国际化全包圆了，一旦重度依赖，后续想单独换掉某一部分非常麻烦。建议按关注点分开选型，就算最后用的都是 GetX 的子模块，也要保证它们各自能独立替换。

### 5.3 渐进式迁移策略

1. 新页面改用新方案，老代码暂时不动，新需求直接按新选型的库来写。
2. 中间加一层适配器过渡，新旧方案之间需要通信时通过适配器桥接。
3. 按 feature 模块分批迁移，不要指望一次全换完。
4. 留出回滚窗口，每个迁移阶段单独提交，出了问题也能退回上一阶段。

### 5.4 技术雷达：持续评估

可以每季度做一次技术雷达 review，把团队用到的库按下面四档归类。

| 状态 | 含义 | 行动 |
|---|---|---|
| Adopt | 推荐在项目中使用 | 新项目默认选型 |
| Trial | 值得尝试，需验证 | 在非核心模块试水 |
| Assess | 有潜力但不确定 | 持续关注，PoC 验证 |
| Hold | 不推荐使用 | 新项目不用，老项目计划迁移 |

---

## 常见坑

### 1. 状态管理混用

项目里同时上了 Provider、GetX 和 Bloc，三种状态管理并存。新人进来不知道该跟哪套，甚至同一个页面里混着两种写法。一个项目原则上只保留一种状态管理方案，迁移期允许短期共存，迁完必须把旧的清理掉。

### 2. Dio 实例未单例化

每个 DataSource 都 `new Dio()` 新建一个，拦截器和 BaseOptions 根本对不齐。Dio 应该做成全局单例，统一通过 DI 注入。

### 3. 路由硬编码字符串

`context.push('/order/detail')` 散落在 10 个地方，改路径时很容易漏改。把路由集中写成常量类会稳妥很多。

```dart
class AppRoutes {
  static const orderDetail = '/order/detail';
  static const userProfile = '/user/profile';
}
```

### 4. 本地存储存敏感数据明文

像 `prefs.setString('password', password)` 这种写法在 Android 上会直接以 XML 明文落盘，root 过的设备可以直接读出来。敏感数据必须加密保存，可以用 Hive 加密箱、Isar 加密或 flutter_secure_storage。

### 5. 选型讨论变成宗教战争

技术选型属于工程决策，没必要争成信仰之争。两个方案争执不下时，可以安排一次限时 PoC，双方各花 2 天实现同一个复杂页面，直接对比代码量和可维护性，靠实际结果拍板。

---

## 面试追问

### 为什么不推荐 Provider 做企业级状态管理？

Provider 本身没什么毛病，只是它更像是“依赖注入 + 监听”的一层薄封装。企业级项目经常需要响应式变量、自动销毁、导航集成和代码生成支持，这些它都没有。拿 Provider 硬做这些需求，好比用锤子拧螺丝，勉强能行，但非常费劲。

### GetX 全家桶的风险具体在哪？

1. 隐式依赖比较危险，`Get.find<XController>()` 在编译期做不了校验，只有跑起来才知道有没有提前注册。
2. 全局状态容易互相污染，`Get.put()` 注册的实例默认挂在全局，写完测试得手动清理。
3. 生态锁定较深，如果路由、状态管理和 DI 全绑在 GetX 上，后续想拆掉其中一块往往牵一发动全身。

### Dio 的拦截器中发起网络请求会导致死循环吗？

会。鉴权拦截器里刷新 Token 的请求如果还走同一个 Dio 实例，就会再次触发拦截器，陷入无限递归。解决办法是给 Token 刷新单独建一个不带鉴权拦截器的 Dio 实例，或者用 `handler.resolve()` 把刷新后的 Token 直接写回请求。

### 如何在 Riverpod 和 Bloc 之间做选择？

两者最大的差别在状态变更模型。Bloc 靠 Event 驱动，偏向命令式；Riverpod 则是声明式的依赖图。如果业务更贴近用户做了 X 接着系统做 Y 这种事件流，用 Bloc 会顺手一些；如果只是把几份数据组合起来驱动 UI，Riverpod 写起来更简洁。两边其实都能覆盖对方的工作，挑跟团队习惯更合拍的那个就行。

### 怎么判断一个 Flutter 库值不值得长期依赖？

可以从 5 个方面来判断。

1. 维护活跃度，最近 6 个月有 commit，Issue 平均响应时间低于 7 天。
2. Breaking Change 频率，major 版本之间间隔超过 6 个月。
3. 测试覆盖率，核心逻辑有单元测试，不能光靠几个 Demo 撑场面。
4. 社区采纳度，pub.dev 平台分数超过 120，GitHub Star 超过 1000。
5. 迁移路径，作者是否提供迁移指南，API 废弃时有没有过渡期。

如果这 5 项里有 3 项以上不满足，就得考虑自己包一层，或者换其他替代方案。

---

## 参考资源

- [Flutter 官方 - 状态管理选型指南](https://docs.flutter.dev/data-and-backend/state-mgmt/options)
- [Dio 官方文档](https://pub.dev/packages/dio)
- [GoRouter 官方文档](https://pub.dev/packages/go_router)
- [Very Good Ventures - 技术选型方法论](https://verygood.ventures/blog)
- [Reso Coder - Flutter 状态管理对比](https://resocoder.com/)
