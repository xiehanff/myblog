---
title: Flutter 企业开发实践29-双Token无感刷新
date: 2026-08-24
tags:
  - Flutter
  - Dio
  - 双Token
  - 无感刷新
  - 并发竞态
  - 单元测试
---

# 双 Token 无感刷新——并发竞态、重放与防递归

> 登录态过期处理是 App 里最常见、也最容易写出 bug 的基础能力。用户用着用着突然被踢回登录页，很多时候都是 token 刷新逻辑出了问题。
> 这篇文章拆解某个线上项目（下文简称该项目）网络层的双 Token 无感刷新实现，涉及双 Dio 隔离、并发锁与二次校验、401/402 状态机、请求重放和防死循环。文中核心逻辑都跑过单元测试，6 个场景全部通过，测试代码也附在后面，方便直接搬进自己的工程。

本文基于 Dio 5.x 和 synchronized 3.x，接口路径均为示意占位。代码是从生产实现里提炼出的可测试版本，与生产版的差异放在第 5 节说明。

---

## 概述

下面把核心要点过一遍。

1. 双 Token 由短期 access 和长期 refresh 组成，用来平衡安全与体验。access 有效期短，泄露后影响可控。refresh 有效期长，用户不用频繁重新登录。过期后用 refresh 换取新 access，用户全程感知不到。
2. 并发处理是整套逻辑里最容易出问题的地方。token 过期时往往同时有多个请求在飞，如果每个 401 都直接发起刷新，轻则浪费请求，重则在服务端启用 refresh token 单次有效语义时，直接把 refresh token 刷失效，导致用户被踢下线。
3. 国内不少后端会把过期信号放进 HTTP 200 响应体的业务码里，例如返回 `code: 401`，HTTP 状态码本身仍是 200。这种情况下拦截器要挂在 `onResponse` 里，拦 `onError` 不会生效。
4. 并发击穿、重放旧 token、402 登出和死循环这类问题单靠人工 review 很难排查干净，文末用 6 个单元测试覆盖了这些场景，改动后可以直接跑测试验证。

---

## 核心内容

### 1. 为什么非得双 Token

单 token 很难两全，有效期设长了，泄露后的攻击窗口就大，设短了用户又得反复登录。双 Token 的做法是把这两种职责分开处理。

| Token | 寿命典型值 | 用途 | 存储 |
|-------|-----------|------|------|
| access_token | 2 小时 | 每个 API 请求的 `Authorization` 头 | 内存（泄露损失可控） |
| refresh_token | 30 天 | 仅用于换新 access | 安全存储 |

完整流程很直接。access 过期后服务端返回过期信号，客户端用 refresh 换取新的 access，再把原请求重放一次，调用方照常拿到结果。业务代码和用户都察觉不到中间的刷新过程，一般叫它无感刷新。

### 2. 核心机制：四个环环相扣的设计

该项目的实现由一个 Dio 网络客户端和拦截器组成，主要靠下面四个设计配合，少了其中哪一项都会在特定场景下出错。

#### 2.1 业务码过期：拦 onResponse，别拦 onError

国内服务端通常把 token 过期的信号放在 HTTP 200 响应体的业务码里。该项目约定 `code: 401` 表示 access 过期，`code: 402` 表示 refresh 也已失效，所以过期处理需要挂在 `onResponse` 回调里。

```dart
onResponse: (response, handler) async {
  if (isTokenExpiredBody(response.data)) {  // code == 401
    // 刷新 + 重放
  }
  handler.next(response);
}
```

如果把逻辑写在 `onError` 里等 HTTP 401，面对这类后端接口就不会被触发。对接国内后端时，第一版写错这里的情况非常多。

#### 2.2 独立刷新 Dio：无递归的根源

刷新请求本身不能再经过业务拦截器链，否则刷新请求自己收到过期响应时会再次触发刷新，造成无限递归。比较稳妥的办法是直接拆分两个 Dio 实例做物理隔离，业务 Dio 挂载 Token 头拦截器和刷新拦截器，刷新 Dio 保持空白实例。

```dart
final businessDio = Dio(); // 挂 TokenHeaderInterceptor + TokenRefreshInterceptor
final refreshDio = Dio();  // 裸实例：不带旧 token，也不会触发刷新
```

这样也顺带保证刷新请求不会携带旧的 access_token，它只在 `queryParameters` 里传 refresh_token，文末第 6 个测试验证的就是这一点。

#### 2.3 并发锁 + 锁内二次校验：N 个 401 只刷一次

token 过期时经常出现这样的情况，页面同时发出 5 个请求，都带着旧 token，随后也都返回 401。如果每个 401 都各自发起刷新，不仅会多发 5 次重复请求，而且在服务端采用 refresh_token 单次有效轮换机制时，第 2 次刷新携带的已经是失效的旧 refresh，接口直接返回 402，用户就会被误踢下线。

这里用锁加二次校验来挡住并发刷新。

```dart
final refreshed = await _refreshLock.synchronized(() async {
  // 第二层：排队这段时间里，可能已经被前面那个请求刷过了
  final current = store.accessToken;
  if (oldToken != null && current != null && current.isNotEmpty
      && oldToken != current) {
    return true;   // 别人已经刷好了，直接去重放
  }
  // 第一层防线（Lock）：同一时刻只有一个请求能走到这儿
  final res = await refreshDio.post(refreshPath, ...);
  // ... 保存新 token
});
```

- 锁外记录触发 401 时对应的 `oldToken`。
- 进入锁后比对当前值，如果 `accessToken` 已经不同于 `oldToken`，说明排队期间前面有请求完成了刷新，跳过刷新直接进入重放流程。

#### 2.4 重放与防死循环

刷新成功后调用 `businessDio.fetch(requestOptions)` 重放原请求。这里走业务 Dio 全链路，会重新经过 Token 头拦截器并自动带上刚换回的新 token，无需拿旧 response 自己拼接结果。重放拿到的响应通过 `handler.resolve()` 直接交回原调用方，业务层不需要做额外处理。

重放同时会引入另一个风险。如果服务端对新 token 依然返回 401（例如服务端异常或多端互踢竞态），请求就会不断重放、收到 401、再次刷新，最终陷入死循环。因此在 `requestOptions.extra` 上加了一个一次性标记。

```dart
if (options.extra['auth_retried'] == true) {
  return handler.next(response); // 已重放过一次：透传，不再刷新
}
// ... 刷新成功后
options.extra['auth_retried'] = true;
final retryResponse = await businessDio.fetch<dynamic>(options);
```

这样每个请求最多重放一次。原生产代码没有这处逻辑，是写测试时补上的加固点，具体差异见第 5 节。

### 3. 完整实现（测试跑过的版本）

```dart
import 'package:dio/dio.dart';
import 'package:synchronized/synchronized.dart';

/// Token 存取与副作用出口（存储和登出交给宿主实现，核心逻辑只依赖这个抽象）
abstract class TokenStore {
  String? get accessToken;
  String? get refreshToken;
  Future<void> save({
    required String accessToken,
    required String refreshToken,
  });
  void onSessionExpired(); // refresh 也失效（402）时的全局登出钩子
}

class TokenRefreshInterceptor extends Interceptor {
  TokenRefreshInterceptor({
    required this.businessDio,
    required this.refreshDio,
    required this.store,
    required this.refreshPath,
    required this.isTokenExpiredBody,
    this.successCode = 0,
    this.sessionExpiredCode = 402,
  });

  final Dio businessDio;
  final Dio refreshDio;      // 独立实例：不挂任何业务拦截器（防递归的根源）
  final TokenStore store;
  final String refreshPath;  // 示意：/api/auth/refresh-token
  final bool Function(Object? body) isTokenExpiredBody;
  final int successCode;
  final int sessionExpiredCode;

  final Lock _refreshLock = Lock();

  @override
  void onResponse(Response response, ResponseInterceptorHandler handler) async {
    final options = response.requestOptions;
    // 防死循环：这个请求已经重放过一次，不管结果如何都透传
    if (options.extra['auth_retried'] == true) {
      return handler.next(response);
    }
    if (!isTokenExpiredBody(response.data)) {
      return handler.next(response);
    }

    final oldToken = store.accessToken;
    final refreshed = await _refreshLock.synchronized(() async {
      // 锁内二次校验：排队期间可能已经被别的请求刷过了
      final current = store.accessToken;
      if (oldToken != null && current != null && current.isNotEmpty
          && oldToken != current) {
        return true;
      }
      try {
        final res = await refreshDio.post(
          refreshPath,
          queryParameters: {'refreshToken': store.refreshToken},
        );
        final body = res.data;
        if (body is! Map) return false;
        final code = body['code'];
        if (code == successCode && body['data'] is Map) {
          final data = Map<String, dynamic>.from(body['data'] as Map);
          await store.save(
            accessToken: data['accessToken'] as String,
            refreshToken: data['refreshToken'] as String,
          );
          return true;
        }
        if (code == sessionExpiredCode) {
          store.onSessionExpired(); // 402：refresh 也失效 → 全局登出
        }
        return false;
      } catch (_) {
        return false; // 刷新接口网络异常：吞掉，透传原响应
      }
    });

    if (!refreshed) {
      return handler.next(response);
    }

    try {
      options.extra['auth_retried'] = true;
      final retryResponse = await businessDio.fetch<dynamic>(options);
      return handler.resolve(retryResponse);
    } catch (_) {
      return handler.next(response);
    }
  }
}

/// 业务 Dio 的 Token 头拦截器（刷新 Dio 不挂它）
class TokenHeaderInterceptor extends Interceptor {
  TokenHeaderInterceptor(this.store);
  final TokenStore store;

  @override
  void onRequest(RequestOptions options, RequestInterceptorHandler handler) {
    final token = store.accessToken;
    if (token != null && token.isNotEmpty) {
      options.headers['Authorization'] = token;
    }
    handler.next(options);
  }
}
```

组装方式如下。

```dart
final store = MyTokenStore();          // 宿主实现：安全存储 + 登出导航
final businessDio = Dio();
final refreshDio = Dio();              // 裸实例，什么都不挂
businessDio.interceptors.add(TokenHeaderInterceptor(store));
businessDio.interceptors.add(TokenRefreshInterceptor(
  businessDio: businessDio,
  refreshDio: refreshDio,
  store: store,
  refreshPath: '/api/auth/refresh-token',
  isTokenExpiredBody: (body) => body is Map && body['code'] == 401,
));
```

### 4. 六个单元测试：每个场景对应一类线上事故

逻辑对不对不能只靠猜，得靠能跑起来的测试验证。测试时不访问真实网络，通过 Dio 的自定义 `HttpClientAdapter` 搭一个假服务端，记录每次请求的路径和 `Authorization` 头，这样哪个请求在什么时候带了什么 token 都能直接断言。

```dart
class FakeAdapter implements HttpClientAdapter {
  FakeAdapter(this._handler);
  final Future<Response<String>> Function(RequestOptions) _handler;
  final requests = <RecordedRequest>[];  // 记录 path + Authorization

  @override
  Future<ResponseBody> fetch(options, requestStream, cancelFuture) async {
    requests.add(RecordedRequest(options.uri.path,
        options.headers['Authorization'] as String?));
    final response = await _handler(options);
    return ResponseBody.fromBytes(
      response.data?.codeUnits ?? const <int>[],
      response.statusCode ?? 200,
    );
  }

  @override
  void close({bool force = false}) {}
}
```

假服务端默认在收到旧 token 时返回 HTTP 200 加 `code:401`，收到新 token 时返回成功，按业务码过期的后端形态来模拟。

#### 测试 1：并发 5 个 401，只刷一次（最重要）

```dart
final futures = [for (var i = 0; i < 5; i++) dio.get('/api/business/list')];
final responses = await Future.wait(futures);

expect(biz.countOf('/api/business/list'), 10);  // 5 原始 + 5 重放
expect(refresh.countOf(refreshPath), 1);        // 只发 1 次刷新
// 5 个调用方全部拿到成功响应；重放请求全部带新 token
```

这一条用来验证并发锁 + 二次校验的正确性。缺少锁会发起 5 次刷新。锁内缺少二次校验，排队的后 4 个请求仍会拿着旧 refresh_token 再刷 4 次，单次有效语义下就会导致误登出。断言同时检查重放请求携带的是新 token（新旧 token 各出现 5 次），因为重放时忘了更换请求头是仅次于并发刷新的常见 bug。

#### 测试 2：刷新后新请求直接成功

刷新成功后重新发起一个新请求，业务端只收到 1 次请求，刷新次数不再增加。这一条验证 token 更新后的正常路径不会触发多余刷新。

#### 测试 3：402 → 登出回调 + 原 401 透传

让刷新接口返回 `code:402`，断言 `store.sessionExpiredCount == 1`，全局登出钩子恰好触发一次。同时验证调用方收到的是原始 401 响应，不被吞掉也不伪装成成功，本地 token 保持未改。402 场景常见的问题是触发登出之后仍把 401 当正常响应继续跑业务，透传语义就靠这条测试保护。

#### 测试 4：刷新接口网络异常 → 不崩溃、不误登出

模拟弱网下刷新请求直接抛出异常，断言原 401 响应正常透传且 `sessionExpiredCount == 0`。网络抖动不代表会话失效，把弱网误判成登出会直接影响用户体验。

#### 测试 5：重放仍 401 → 不死循环

让服务端对任何 token 都返回 401，用来模拟服务端异常或多端互踢竞态。断言刷新恰好发生 1 次，业务请求恰好 2 次（原始和重放各一次），最终透传 401。如果没有 `auth_retried` 标记，这个场景会一直循环下去。

#### 测试 6：刷新请求自身不带 Authorization

断言刷新请求的 `Authorization` 头为 `null`，直接验证独立 Dio 的隔离效果。这条看起来很简单，但防的是递归风险。以后如果有人图省事把业务拦截器挂到刷新 Dio 上，这条测试会立刻报错。

### 5. 与生产实现的差异（如实记录）

文中的代码是从该项目提炼出来的版本，和线上代码相比有一处加固，也有几处简化。

1. 增加了 `auth_retried` 一次性标记。原生产代码的重放逻辑没有打这个标记，如果服务端对新 token 依然返回 401（测试 5 的场景），就会陷入刷新循环。虽然在线上触发概率很低，需要服务端配合出错，但一旦发生就是请求风暴，补上测试后就顺手把这处隐患堵上了。
2. 并发等待机制做了简化。目前通过锁内二次校验让并发 401 快速通过，第一个请求负责刷新，后面的请求直接复用结果。如果面对极端并发，更精细的做法是维护一个真正的等待队列，刷新完成后统一唤醒重放，避免每个请求分别持锁等待，吞吐会更好。`synchronized` 胜在实现简单且不容易出错，按团队习惯选择即可。
3. 原生产代码还包含刷新失败冷却期（失败后 5 秒内不再尝试刷新，防止请求风暴打爆刷新接口），以及 401 风暴下的全量登出保护。这些属于运维层加固，思路与常见坑第 3 条对应，本文省略了具体实现。

### 6. 工程化细节清单

如果要放到线上运行，除了主流程之外还需要处理下面几个细节。

1. `CancelToken` 与重放。原请求已被取消时不要再重放。`cancelFuture` 已触发的情况下 `fetch` 会抛出 `DioException.cancel`，在 catch 分支透传也可以，不过重放前主动检查 `cancelToken.isCancelled` 会更稳妥。
2. 上传和流式请求的重放。如果请求体 `data` 是 `Stream`，重放时流可能已经被消费。上传接口建议改用支持重复读取的 `FormData`（Dio 内部针对文件路径会重新开流），或者干脆对这类路径跳过重放。
3. 多 isolate 与多引擎。`Lock` 只在单个 isolate 内生效，混合栈里如果原生侧和 Flutter 侧各自维护一份 token，保存前要比对时间戳或版本号，避免旧值覆盖服务端返回的最新值。
4. 时钟偏移。不要依赖客户端本地时间去预判过期并提前刷新，用户一旦调整系统时间就会失效。以服务端返回的 401 信号为准做被动刷新更可靠。
5. 重放与幂等性。只要收到 401 就会重放对应请求，读写接口都会重放。写接口本身需要具备幂等性，这属于服务端契约，刷新拦截器本身解决不了。
6. 登出竞态。402 触发全局登出时，可能仍有请求正在重放途中。登出清空 token 后，重放请求会不带 token 发出去并再次拿到 401，此时会被 `auth_retried` 标记拦下直接透传，不会继续循环。另外需要用类似 `sessionExpiredCount` 的守卫控制，避免重复触发登出跳转。

---

## 常见坑

### 1. 并发刷新击穿

token 过期时如果 5 个请求同时在飞，可能会触发 5 次刷新，用户突然被踢下线。原因通常是服务端开启了 refresh_token 单次有效轮换，第二次刷新带着的已经是失效的旧值。解决方法是在锁内做 `oldToken` 二次校验（见 2.3，对应测试 1）。

### 2. 重放请求还带着旧 token

刷新接口已经成功返回，但重放的请求依然报 401，多数是因为重放时从原 `requestOptions.headers` 复制了旧的 Authorization 头。重放需要走业务 Dio 全链路，让 Token 头拦截器重新读取最新值，测试 1 里的双 token 计数断言专门防这类问题。

### 3. 刷新失败风暴

弱网环境下刷新连续失败，每个新的 401 都会再次发起刷新，很容易形成请求风暴压垮刷新接口。通常需要加上失败冷却期，例如失败后 5 秒内不再发起刷新，期间的 401 直接透传。

### 4. 拦错回调：onError vs onResponse

照搬通用教程在 `onError` 里拦截 HTTP 401，在国内后端上通常不会触发，因为服务端返回的是 HTTP 200 加业务码 401。过期判定需要放在 `onResponse` 里，以 `response.data` 中的业务码为准（见 2.1）。

### 5. 刷新接口自身触发刷新

如果刷新接口的响应也经过业务拦截器，就会陷入无限递归。解决办法是拆出独立的刷新 Dio，不挂 Token 头拦截器和刷新拦截器，测试 6 会从请求头上直接校验这一点。

### 6. 402 与网络异常混为一谈

如果弱网导致刷新失败就被当成会话失效，用户会被误登出。应该把明确的业务语义 402 和网络异常分开处理，只有 402 才触发登出，网络异常透传原响应且不登出，测试 3 和测试 4 分别验证了这两种情况。

---

## 面试追问

### 1. 双 Token 的机制与必要性？

短期 access 把泄露后的影响控制在较小范围内，长期 refresh 降低用户的重新登录频率。过期时客户端用 refresh 换取新 access 并重放原请求，用户无感。展开回答时可以补充两者的存储位置差异（内存对比安全存储），以及 refresh 单次有效轮换语义对并发设计的影响。

### 2. token 过期瞬间多个并发请求怎么处理？

大致分三层处理。独立锁保证同时只有一个刷新请求在飞。锁外记下 `oldToken`，进入锁后比对当前 token，已经被前面的请求刷新过就直接复用。其余请求等刷新完成后统一携带新 token 重放。可以重点说明 refresh 单次有效时重复刷新会导致误登出，以及重放时必须重新经过 Token 头拦截器读取最新值。

### 3. 为什么你的刷新逻辑要拦 onResponse？

国内不少后端把过期状态放进 HTTP 200 响应体的业务码里，用 `onError` 拦 HTTP 401 不会触发，所以判据要看 `response.data` 中的业务码。这也是动手写拦截器之前得对照后端接口契约的一个典型例子。

### 4. 刷新链路怎么防死循环？

死循环有两个常见来源。一个是刷新请求自身再次触发刷新，靠独立 Dio 做物理隔离来根治。另一个是重放后依然返回 401，靠在 `requestOptions.extra` 上打一次性标记限制每个请求最多重放一次。回答时补充如何用单元测试覆盖这两种场景会更完整。

### 5. 怎么保证这套并发逻辑是对的？

写单元测试并用自定义的 `HttpClientAdapter` 模拟假服务端，记录每次请求的 Authorization 头。这样就能把并发 N 个 401 只刷一次、重放全带新 token、402 恰好登出一次这些预期变成可执行断言。并发逻辑光靠代码 review 很难看准，自动化测试更可靠。

---

## 参考资源

- [Dio（pub.dev）](https://pub.dev/packages/dio) - 拦截器与自定义 HttpClientAdapter 文档
- [synchronized（pub.dev）](https://pub.dev/packages/synchronized) - Lock 串行化
- [RFC 6749: OAuth 2.0 Authorization Framework](https://datatracker.ietf.org/doc/html/rfc6749) - refresh_token 语义（第 6 节）
