---
title: Flutter 企业开发实践13-登录与分享
date: 2026-05-18
tags: [Flutter, 面试, 架构, 登录, 分享, Apple Sign In, Token, 微信, 第三方登录, fluwx, ShareSDK]
---

# 登录与分享

> 登录负责确认用户身份，分享负责把内容和增长链路带起来。第三方登录远不止调一下 SDK 拿个 token，iOS 强制要求 Apple Sign In，Token 刷新存在并发竞态，分享回调也容易配错。这篇结合实际项目，拆解登录与分享里的工程决策。

---

## 先说清楚登录和分享要解决什么

登录解决的是身份识别问题，让服务端知道当前请求来自哪个用户。分享面向的是拉新传播，让用户把内容发出去。落到工程实现上，麻烦主要集中在五个方面。

1. 第三方登录碎片化，微信、QQ、微博、Apple 各有各的 SDK，OAuth 流程也不完全一致。
2. iOS 强制要求，只要接入了第三方登录，就必须支持 Apple Sign In，否则会被拒审。
3. Token 生命周期管理，access_token 过期时如果多个请求并发撞上来，会产生刷新竞态。
4. 分享回调可靠性，微信分享回调依赖特定的 Activity 和 URL Scheme，配置出错就收不到结果。
5. 账号合并，同一个人分别用微信和手机号登录后，需要把两个入口识别为同一账号。

下面会讲通用方案，落地代码取自某已上线半年的 Flutter 混合开发项目（下文简称该项目，技术栈为 GetX + Dio + fluwx + Mob ShareSDK），都是实际跑在线上的实现。

---

## 核心内容

### 1. 微信、QQ、微博登录怎么接

#### OAuth 2.0 的标准流程

第三方登录通常走 OAuth 2.0 授权码流程。

```
1. App 调起第三方 App（微信/QQ/微博）
2. 用户在第三方 App 中授权
3. 第三方 App 回调你的 App，携带 authorization code
4. App 将 code 发送给你的服务端
5. 服务端用 code 换取 access_token
6. 服务端用 access_token 获取用户信息（openid、昵称、头像）
7. 服务端查找/创建本地用户，返回 JWT
```

step 4-6 必须在服务端完成，客户端不能参与。换取 token 需要用到 client_secret，这个值一旦放进 App 安装包里，就相当于直接公开了。

#### 微信登录：fluwx 拿授权，服务端换 token

fluwx 5.x 的授权入口是 `authBy(NormalAuth(...))`，需要昵称和头像时 scope 传 `snsapi_userinfo`。客户端只负责拿到 code，后续换取 token 全部交给服务端。

```dart
import 'dart:async';
import 'dart:convert';
import 'dart:math';

/// 微信授权：一次请求对应一个不可预测的 state 和一个 Completer
class WeChatAuthManager {
  WeChatAuthManager(this._wx) {
    // 登录/分享/支付共用响应流，在各自 Manager 内按类型分发
    _wx.addSubscriber(_handleResponse);
  }

  final Fluwx _wx;
  final Random _secureRandom = Random.secure();
  Completer<String?>? _pendingAuth;
  String? _pendingState;

  Future<String?> auth() async {
    if (!await _wx.isWeChatInstalled) return null;
    if (_pendingAuth?.isCompleted == false) {
      throw StateError('微信授权正在进行中'); // 不允许后一次请求覆盖前一次回调
    }

    _pendingState = base64UrlEncode(
      List<int>.generate(32, (_) => _secureRandom.nextInt(256)),
    );
    final completer = Completer<String?>();
    _pendingAuth = completer;

    final launched = await _wx.authBy(
      which: NormalAuth(
        scope: 'snsapi_userinfo',
        state: _pendingState!,
      ),
    );
    if (!launched) completer.complete(null);

    try {
      return await completer.future.timeout(const Duration(minutes: 2));
    } on TimeoutException {
      return null;
    } finally {
      _pendingAuth = null;
      _pendingState = null;
    }
  }

  void _handleResponse(WeChatResponse resp) {
    if (resp is! WeChatAuthResponse || _pendingAuth == null) return;
    // state 必须与本次请求绑定；不匹配的回调直接拒绝并记录安全日志
    if (resp.state != _pendingState) return;
    _pendingAuth!.complete(
      resp.errCode == 0 && (resp.code?.isNotEmpty ?? false) ? resp.code : null,
    );
  }
}
```

实际项目里的登录结果并不只有成功和失败两种，服务端返回码把它拆成了一套状态分支。

```dart
/// 登录控制器：微信登录的真实分支处理
Future<void> onTapWechatLogin() async {
  // 1. fluwx 拿微信 code
  final wxCode = await weChatAuthManager.auth();
  if (wxCode == null) return showToast('授权失败');

  // 2. code + 设备指纹交给服务端换取业务 token
  final resModel = await apiClient.request('/auth/wx-login', data: {
    'code': wxCode,
    'mac': deviceId,        // 设备指纹：服务端用于"一号多机"风控
    'iEmulator': isEmulator, // 模拟器标识，风控拦截用
    'loginType': 1,
  });

  // 3. 登录接口的返回不止成功/失败，还有业务分支
  if (resModel.code == ApiCode.wxNeedBindPhone) {
    // 微信首次登录需绑定手机：携带 wxAuthCode 进注册页（见下文两步流程）
    push(RegistrationPage(wxAuthCode: wxCode, isRegistration: 3));
  } else if (resModel.code == ApiCode.bindOtherDevice) {
    // 一号多机被风控拦截：弹窗引导用户联系微信客服人工解绑
    final contactService = await showActionDialog(
        content: '该手机号已绑定其他设备', sureStr: '联系客服');
    if (contactService) weChatAuthManager.openCustomerService();
  } else if (resModel.isFailed) {
    showToast(resModel.msg ?? '微信登录失败');
  } else {
    loginSuccess(resModel.data); // 拿到 UserTokenModel，进主页
  }
}
```

#### 微信首次登录的两步流程：拿 wxAuthCode 去绑手机

微信授权 code 是一次性的，绑定流程里不能在第一步就消费掉。实际项目的做法是把 wxAuthCode 带着穿过两个页面。

```
1. `/auth/wx-login` 返回"微信需绑手机"(wxNeedBindPhone)
   → 携带 wxAuthCode 进入注册页（isRegistration = 3 绑定手机模式）
2. 用户输入手机号 → sendSmsCode(scene = bindWechat) → 进验证码页
3. 验证码页提交：mobile + code + weChatCode(=wxAuthCode)
   → 服务端校验短信、用 wxAuthCode 换 openid、建立绑定关系、下发业务 token
```

这条流程里有三个细节需要留意。

- wxAuthCode 通过路由参数一路往下传，直到提交绑定请求时作为 `weChatCode` 字段上送，服务端在这一步才真正消费它。
- 注册页和验证码页通过 `isRegistration` 这一个参数区分四种模式（0 登录 / 1 注册 / 2 忘记密码 / 3 微信绑定手机），UI 和验证码逻辑复用同一套代码。
- 绑定接口的返回码同样要处理 `bindOtherDevice`，如果该手机号已经在其他设备登录过，绑定时也会被风控拦下。

接微信登录时有几个地方容易出问题。

- 微信开放平台需要单独注册 App，审核通常要 1-3 个工作日。
- 应用签名必须和开放平台登记的一致，Debug 签名和 Release 签名要分别配置。
- [Android] 回调依赖 `wxapi/WXEntryActivity`，类名和包名不能有任何拼写差异。
- [iOS] Universal Link 配错的话，微信授权结束后无法跳回 App。
- 客户端每次发起授权都要生成不可预测的 state，回调回来后逐值校验。code 有效期短，加上绑定流程跨好几个页面，需要做好超时后重新授权的处理。

#### 审核模式大开关：服务端下发一套"过审形态"

生产 App 提审 iOS 时，经常需要临时隐藏部分登录方式和功能入口。实际项目里是由服务端下发一个审核状态开关来统一控制。

```dart
/// 审核模式开关（真实项目实现精简版）
Future<void> fetchAuditMode() async {
  try {
    // 冷启动请求：渠道 + 版本号，服务端据此判断当前是否处于审核期
    final res = await apiClient.get('/config/audit-status',
        queryParameters: {'channelId': channelId, 'version': appVersion},
        options: Options(receiveTimeout: const Duration(milliseconds: 3000)));
    if (res.isSuccess) {
      // 拿不到状态默认按审核期处理（fail-safe：宁可多隐藏，不可漏隐藏）
      auditMode = res.data ?? true;
      GetStorage().write('app.auditMode', auditMode);
    }
  } finally {
    // 无论成败都要把状态同步给原生容器，保证双端行为一致
    nativeChannel.invokeMethod(
        'syncAuditStatus', jsonEncode({'auditStatus': auditMode}));
  }
}

// 登录页消费开关：审核期 iOS 只留手机号 + 游客登录，隐藏微信规避 4.8 约束
if (auditMode && Platform.isIOS) {
  canGuestLogin.value = true;
  canWechatLogin.value = false;
}
```

这套开关落地时有四个工程细节要顾到。

1. fail-safe 默认值。开关请求失败时默认按审核模式处理，避免审核期间接口正好异常，把不该出现的入口漏出来。
2. 持久化与网络恢复重试。结果写入本地存储，下次冷启动就算离线也能读取上一次的状态。首次请求如果失败，就监听网络恢复事件再补发一次。
3. 双端同步。混合开发里的原生容器（tabbar、原生页面、广告 SDK）也依赖审核状态，Flutter 拿到状态后必须通过 MethodChannel 同步给原生，免得 Flutter 侧藏住了而原生侧还在展示。
4. 游客登录专供审核使用。服务端维护游客账号池接口，客户端随机取一组账号密码走普通密码登录，本地再打上 `isGuestLogin` 标记，业务层据此隐藏充值、发帖等入口。过审后关闭开关，游客入口就会随之隐藏。

#### QQ 登录

QQ 登录的流程和微信接近，主要差异整理在下表。

| 维度 | 微信 | QQ |
|------|------|-----|
| SDK | fluwx | tencent_kit（QQ 互联 Flutter 插件） |
| 授权方式 | OpenSDK | QQ 互联 SDK |
| 回调 | WXEntryActivity / Universal Link | onActivityResult / URL Scheme |
| openid 格式 | 28 位字符串 | 32 位字符串（不是纯数字） |
| unionid | 支持（同一开放平台账号下的 App 互通） | 支持（QQ 互联提供 unionid，同一开发者主体下经 `/oauth2.0/me?unionid=1` 获取） |

> 微信和 QQ 都要求同一开发者主体或开放平台账号，unionid 才能互通。接入之前要确认各平台主体归属一致，不然多个 App 之间拿到的 unionid 对不上，账号体系也就串不起来。

#### 微博登录

微博登录在现在的新项目里已经很少见了，一般不会接入。如果业务确实需要，要留意微博 SDK 年久失修、Flutter 插件质量参差不齐，第三方应用审核比较严格，而且开放平台 API 文档更新不太及时。

#### 运营商三网一键登录（国内做产品选型绕不开）

国内项目常把它和短信验证码并列提供，底层靠运营商网关取号。SIM 卡在网时，SDK 通过移动、联通或电信（通常经闪验、极光这类聚合方）换取本机号码授权 token，用户点一下本机号码一键登录就能完成，不用输手机号也不用等短信。少一步等待和输入，登录转化率通常会比短信码高出一截。

真要接入时有三个问题需要处理好。

1. 前置条件比较严格。必须有蜂窝网络在网（双卡取当前数据卡），而且运营商 SDK 预取号存在超时。Wi-Fi-only 设备或取号失败时，要平滑回落到短信验证码，一键登录算快路径，短信登录负责保底。
2. 隐私合规要求很高。取号本身就是收集手机号，隐私政策、SDK 列表声明和首次弹窗授权都少不了，预取号也必须等用户同意隐私政策后再触发。
3. iOS 同样受 4.8 条款约束。一键登录页上如果同时放了运营商之外的第三方登录方式，别忘了核对 Apple Sign In 的要求（见下节）。

该项目目标用户以微信登录为主，没有接入一键登录，但在技术选型评审时，它和短信码的转化率对比以及回落链路设计通常都会被问到。

---

### 2. Apple Sign In（iOS 必须）

#### 为什么 iOS 必须支持 Apple Sign In？

[iOS] Apple 审核指南 4.8 规定，只要 App 支持微信、QQ、微博等任何第三方社交登录，就必须同时提供 Apple Sign In，否则会被拒审。Apple 认为第三方登录服务可能追踪用户，而 Sign in with Apple 支持隐藏邮箱，能给用户多一层隐私保护。

不过也有几种例外情况不需要接入。

- 只支持纯手机号或邮箱登录、没接第三方登录的 App
- 不上架 App Store 的企业内部 App
- 仅使用学校 SSO 登录的教育类 App

#### Apple Sign In 流程

```
1. App 调起 Apple Sign In 授权弹窗
2. 用户选择"使用 Apple 登录"（可选择隐藏邮箱）
3. Apple 返回 authorization code + identity token + user info
4. App 将 authorization code + identity token 发送给服务端
5. 服务端验证 identity token（JWT 签名验证）
6. 解析 token 获取用户标识（sub 字段）
7. 查找/创建本地用户，返回业务 JWT
```

```dart
// Apple Sign In：使用维护活跃的 sign_in_with_apple 社区插件
// 注意：早期的 apple_sign_in 插件（AppleSignIn.performRequests 那套 API）已废弃，
// 新项目优先使用 sign_in_with_apple，并在升级时核对 Apple 原生 API 变化
import 'package:sign_in_with_apple/sign_in_with_apple.dart';

class AppleSignInService {
  Future<AppleSignInResult?> signIn() async {
    // iOS 13+ 才支持；Android/Web 端需要自己的后端做中继
    if (!await SignInWithApple.isAvailable()) {
      return null;
    }

    final credential = await SignInWithApple.getAppleIDCredential(
      scopes: [
        AppleIDAuthorizationScopes.email,
        AppleIDAuthorizationScopes.fullName,
      ],
      // 仅 Android/Web 端需要；iOS 原生流程可省略
      webAuthenticationOptions: WebAuthenticationOptions(
        clientId: 'com.example.app.service', // Services ID
        redirectUri: Uri.parse('https://www.example.com/auth/callback'),
      ),
    );

    // 首次授权才有 email / familyName / givenName，之后只返回 userIdentifier
    return AppleSignInResult(
      authorizationCode: credential.authorizationCode,
      identityToken: credential.identityToken,
      userIdentifier: credential.userIdentifier,
      email: credential.email, // 后续授权为 null，首次必须上报服务端保存
      fullName: '${credential.familyName ?? ''}${credential.givenName ?? ''}',
    );
  }
}
```

#### 隐藏邮箱怎么处理

Apple Sign In 允许用户选择隐藏我的电子邮件，此时 Apple 会生成一个中转邮箱（`xxxxx@privaterelay.appleid.com`），再把邮件转发到用户的真实邮箱。这对客户端和服务端设计都有直接影响。

- 拿到的 email 可能是中转地址，不一定是真实邮箱。
- 首次授权之后 Apple 不再返回 email 和 fullName，后续只会返回 userIdentifier。
- 第一次授权拿到 email 和 fullName 时就要立刻上报保存，漏掉了后面拿不回来。
- 业务如果确实需要真实邮箱（例如发营销邮件），不能依赖 Apple Sign In 返回的地址。

#### 服务端验证 identity_token

```python
# Python 示例：验证 Apple identity_token（服务端）
import jwt

def verify_apple_identity_token(identity_token):
    # 1. 解码 JWT header 拿 kid，从 Apple 公钥端点取公钥
    kid = jwt.get_unverified_header(identity_token)['kid']
    public_key = get_apple_public_key(kid)

    # 2. 验签 + 校验 aud（你的 Bundle ID）/ iss
    payload = jwt.decode(
        identity_token, public_key, algorithms=['RS256'],
        audience='com.example.app', issuer='https://appleid.apple.com')

    # 3. sub 是唯一用户标识；email 可能是中转邮箱
    return {
        'user_id': payload['sub'],
        'email': payload.get('email'),
        'email_verified': payload.get('email_verified', False),
    }
```

#### 不接 Apple Sign In 的替代过审路线（真实项目方案）

接 Apple Sign In 并不是唯一办法。该项目当时没有接 Apple Sign In，而是用前面提到的审核模式开关，在审核期把微信登录入口隐藏掉，只保留手机号验证码登录和游客登录。审核期间 App 不暴露任何第三方社交登录，就不会触发 4.8，过审后再切换开关恢复微信登录。

两条路线的取舍如下。

| 维度 | 接入 Apple Sign In | 审核模式隐藏第三方登录 |
|------|------|------|
| 开发成本 | 插件接入 + Capability 配置 + 服务端验签 | 一个服务端开关 + 登录入口显隐逻辑 |
| 合规风险 | 低，官方推荐路径 | 属于"灰色"操作，存在被审核团队识破后按 2.3.1（隐藏功能）拒审的风险 |
| 用户体验 | 正式用户多一种登录方式 | 审核期与过审后登录方式不一致，且 Apple 账号体系用户无对应登录手段 |
| 维护成本 | 一次接入长期稳定 | 每次提审/过审都得人工切服务端状态，还要保证双端同步 |

从长期维护看，正规路线还是应该直接接入 sign_in_with_apple，成本是一次性的，也不用承担合规风险。审核模式开关更适合作为备选手段，实际项目里它本来就同时控制运营位、分享入口等功能的显隐，规避 Apple Sign In 只是顺带的作用。如果确实决定走审核模式这条路，fail-safe 默认审核态和双端同步一定要守住，漏掉一次就可能被拒审耽误一周以上。

---

### 3. Flutter 侧怎么把登录统一抽象

#### 设计目标

统一登录抽象层的目标很直接，业务层只需要关心登录成功后拿到 JWT，底层走微信、QQ 还是 Apple 不用它操心。

```dart
/// 登录服务抽象
abstract class AuthService {
  /// 获取支持的登录方式
  List<LoginMethod> get supportedMethods;

  /// 执行登录
  Future<AuthResult> login(LoginMethod method);

  /// 退出登录
  Future<void> logout();
}

/// 登录方式
enum LoginMethod { wechat, qq, apple, phone, email }

/// 登录结果
class AuthResult {
  final bool success;
  final String? accessToken;
  final String? refreshToken;
  final String? error;
  final UserInfo? userInfo;
  AuthResult(
      {required this.success, this.accessToken, this.refreshToken, this.error, this.userInfo});
}

/// 用户信息（统一模型，昵称/头像/邮箱/手机号等字段按业务增减，此处略）
class UserInfo {
  final String userId;
  final String? nickname;
  UserInfo({required this.userId, this.nickname});
}
```

#### 工厂 + 策略模式

```dart
/// 登录策略工厂
class LoginStrategyFactory {
  static final _strategies = <LoginMethod, LoginStrategy>{
    LoginMethod.wechat: WeChatLoginStrategy(),
    LoginMethod.qq: QQLoginStrategy(),
    LoginMethod.apple: AppleLoginStrategy(),
    LoginMethod.phone: PhoneLoginStrategy(),
  };

  static LoginStrategy? getStrategy(LoginMethod method) {
    return _strategies[method];
  }
}

/// 登录策略接口
abstract class LoginStrategy {
  Future<AuthResult> login();
}

/// 微信登录策略
class WeChatLoginStrategy implements LoginStrategy {
  @override
  Future<AuthResult> login() async {
    final wechatResult = await WeChatLoginService().login();
    if (wechatResult == null) {
      return AuthResult(success: false, error: 'WeChat login failed');
    }
    // 将微信 code 发送给服务端，换取业务 JWT
    return _serverAuth(wechatResult.code, LoginMethod.wechat);
  }
}

/// Apple 登录策略
class AppleLoginStrategy implements LoginStrategy {
  @override
  Future<AuthResult> login() async {
    final appleResult = await AppleSignInService().signIn();
    if (appleResult == null) {
      return AuthResult(success: false, error: 'Apple Sign In failed');
    }
    // 将 authorizationCode 发送给服务端验证
    return _serverAuth(appleResult.authorizationCode!, LoginMethod.apple);
  }
}
```

#### 真实项目的中间形态：靠返回码驱动的登录状态机

上面这套属于标准的 Strategy 抽象。该项目实际采用的是更轻的中间形态，用一个 LoginController 直接把按钮连到各登录方法，按服务端返回码走分支，最后统一由 `_getUserInfo` 收口。游客登录和微信绑定手机是其中比较有代表性的两个实现。

```dart
/// 游客登录（真实项目实现精简版）：账号池 + 本地标记
Future<void> onTapGuestLogin() async {
  // 1. 服务端提供一批游客账号（仅审核模式返回）
  final pool = await apiClient.requestList('/guest/accounts');
  if (pool.isEmpty) return showToast('游客登录不可用');

  // 2. 随机取一组账号密码，复用普通密码登录通道
  final account = pool[Random().nextInt(pool.length)];
  final resModel = await apiClient.request('/auth/password-login', data: {
    'mobile': account.mobile,
    'password': account.password,
    ...deviceMap, // 设备指纹
  });
  if (resModel.isFailed) return showToast(resModel.msg ?? '游客登录失败');

  // 3. 打上游客标记并持久化，业务层据此隐藏充值/发帖等入口
  User.instance().isGuestLogin = true;
  GetStorage().write('app.isGuest', true);
  _getUserInfo(resModel.data);
}
```

这套薄抽象在实践里的取舍主要体现在三点。

- 登录结果需要早点对象化。游客登录能复用密码登录通道，前提是返回结果保留了业务返回码（`wxNeedBindPhone`/`bindOtherDevice`），只返回一个简单的 bool 处理不了这些分支。
- 收口逻辑保持唯一。密码、验证码、微信和游客几种方式最终都汇聚到同一个 `_getUserInfo(tokenModel)`，完成保存 token、拉取用户信息和触发全局 `loginSuccess()`，这样第 5 节的 Token 管理逻辑只需要写一遍。
- 抽象力度看规模决定。登录方式不超过四种且共用同一套服务端返回码协议时，“控制器 + 返回码分支”比 Strategy 模式更直接。等登录方式继续增加或者出现多套异构协议，再往 Strategy 演进也不晚。

#### 不这么做会怎样？

如果完全不做抽象，每个页面的登录代码都直接调用第三方 SDK，新增一种登录方式时得把所有页面改一遍，登录异常、Token 存储和事件上报也收不起来，以后要替换登录 SDK 影响面会很大。

---

### 4. 第三方分享 SDK 怎么接

#### 分享架构：双 SDK 方案（真实项目选型）

该项目的分享架构采用混合方案，微信直连 fluwx，QQ 和微博走 Mob ShareSDK。

```
┌────────────────────────────────────────────────┐
│                 Flutter 业务层                   │
│        ShareManager（统一入口，三方法）            │
│   shareByImage / shareByWebpage / shareText     │
├──────────────────────────┬─────────────────────┤
│    微信：fluwx 直连        │  QQ/微博：Mob ShareSDK │
│  WeChatShare*Model       │  SSDKMap 构参          │
│  addSubscriber 回调分发    │  SSDKResponseState    │
├──────────────────────────┴─────────────────────┤
│        微信 OpenSDK / QQ 互联 SDK / 微博 SDK       │
└────────────────────────────────────────────────┘
```

项目代码注释里写得很直接，ShareSDK 集成微信不友好，得自己单独集成。微信是分享量最大的平台，fluwx 对微信登录、分享、支付、客服的回调链路、Universal Link 适配和参数模型维护得更及时，所以微信选择了直连。QQ 和微博分享频次低，单独维护原生插件不划算，用 ShareSDK 一起接进来最省事。代价是 ShareManager 里要多写一个分支，微信类型走 fluwx，其余走 ShareSDK，好在两套 SDK 的差异都留在 ShareManager 内部，业务层不用感知。

#### ShareType 枚举与统一入口

```dart
/// 分享平台枚举（真实项目实现精简版）
enum ShareType {
  wechat,         // 微信好友
  wechatTimeline, // 朋友圈
  qq,
  qqZone,
  sina;           // 微博

  /// 映射到 ShareSDK 平台常量
  ShareSDKPlatform toPlatform() => switch (this) {
        ShareType.wechat => ShareSDKPlatforms.wechatSession,
        ShareType.wechatTimeline => ShareSDKPlatforms.wechatTimeline,
        ShareType.qq => ShareSDKPlatforms.qq,
        ShareType.qqZone => ShareSDKPlatforms.qZone,
        ShareType.sina => ShareSDKPlatforms.sina,
      };

  /// 安装检测用主平台：朋友圈复用微信、QQ空间复用QQ
  ShareSDKPlatform get checkInstallPlatform => switch (this) {
        ShareType.wechatTimeline => ShareSDKPlatforms.wechatSession,
        ShareType.qqZone => ShareSDKPlatforms.qq,
        _ => toPlatform(),
      };

  String get platformName => const {
        ShareType.wechat: '微信',
        ShareType.wechatTimeline: '朋友圈',
        ShareType.qq: 'QQ',
        ShareType.qqZone: 'QQ空间',
        ShareType.sina: '微博',
      }[this]!;
}

/// 统一入口：三个方法按内容类型划分，只负责构参；
/// 初始化/安装检测/回调转 Future 收敛在 _shareBySdk 一处
class ShareManager {
  static final ShareManager _instance = ShareManager._();
  factory ShareManager() => _instance;
  ShareManager._();

  bool _shareSdkIsInit = false; // ShareSDK 惰性初始化标记

  /// 图片分享（海报、截图）
  Future<ShareResult> shareByImage(
      {required ShareType type, required Uint8List imageData}) async {
    if (type == ShareType.wechat || type == ShareType.wechatTimeline) {
      return WeChatShareManager().shareImage(type, imageData);
    }
    // QQ 只认本地文件路径：先落盘再分享
    final imagePath = await saveImageToLocal(imageData);
    final sdkMap = SSDKMap();
    if (type == ShareType.sina && Platform.isAndroid) {
      // [Android] 微博必须用 setSina，参数顺序与 setGeneral 完全不同
      sdkMap.setSina(
          '', '', [imagePath], '', '', 0, 0, '', true, '', '', SSDKContentTypes.image);
    } else {
      // QQ 与 [iOS] 微博一致，走 setGeneral
      sdkMap.setGeneral('', '', [imagePath], '', imagePath, '', '', '', '', '',
          SSDKContentTypes.image);
    }
    return _shareBySdk(type, sdkMap);
  }

  /// 网页分享
  Future<ShareResult> shareByWebpage(
      {required ShareType type, required WebpageShareModel model}) async {
    if (type == ShareType.wechat || type == ShareType.wechatTimeline) {
      return WeChatShareManager().shareWebpage(type, model);
    }
    final sdkMap = SSDKMap();
    switch (type) {
      case ShareType.qq:
      case ShareType.qqZone:
        // QQ 网页分享：标题 + 副标题 + 图URL + 网页URL（[iOS] 微博构参相同）
        sdkMap.setGeneral(model.title ?? '', model.subTitle ?? '',
            [model.imageUrl ?? ''], '', '', model.webUrl ?? '', '', '', '', '',
            SSDKContentTypes.webpage);
      case ShareType.sina:
        if (Platform.isIOS) {
          sdkMap.setGeneral(model.title ?? '', model.subTitle ?? '',
              [model.imageUrl ?? ''], '', '', model.webUrl ?? '', '', '', '', '',
              SSDKContentTypes.webpage);
        } else {
          // [Android] setSina 的文本字段在第一位，imageUrl 在倒数第三个
          sdkMap.setSina(model.subTitle ?? '', model.title ?? '', null, '',
              model.webUrl ?? '', 0, 0, '', true, model.imageUrl ?? '', '',
              SSDKContentTypes.webpage);
        }
      default:
        break;
    }
    return _shareBySdk(type, sdkMap);
  }

  /// 文本分享（构参同 shareByImage，contentType 换成 text）
  Future<ShareResult> shareText(
      {required ShareType type, required String content}) async {
    if (type == ShareType.wechat || type == ShareType.wechatTimeline) {
      return WeChatShareManager().shareText(type, content);
    }
    // [Android] QQ 纯文本分享经常调不起/无回调：直接降级为复制内容+提示
    if (type == ShareType.qq && Platform.isAndroid) {
      await Clipboard.setData(ClipboardData(text: content));
      showToast('已复制，可打开QQ粘贴分享');
      return ShareResult(success: true);
    }
    // 构参同 shareByImage：sina 走 setSina(content, ...)、其余 setGeneral('', content, ...)，
    // contentType 换成 SSDKContentTypes.text
    final sdkMap = SSDKMap();
    if (type == ShareType.sina) {
      sdkMap.setSina(
          content, '', null, '', '', 0, 0, '', true, '', '', SSDKContentTypes.text);
    } else {
      sdkMap.setGeneral(
          '', content, null, '', '', '', '', '', '', '', SSDKContentTypes.text);
    }
    return _shareBySdk(type, sdkMap);
  }

  /// ShareSDK 侧公共链路：惰性初始化 → 安装检测 → 分享 → 回调转 Future
  Future<ShareResult> _shareBySdk(ShareType type, SSDKMap sdkMap) async {
    if (!_shareSdkIsInit) {
      // 顺序不能反：先提交 Mob 隐私合规，再注册 QQ/微博平台
      await SharesdkPlugin.uploadPrivacyPermissionStatus(1, (_) {});
      final register = ShareSDKRegister()
        ..setupQQ('qqAppId', 'qqAppSecret')
        ..setupSinaWeibo('sinaAppId', 'sinaAppSecret', '', 'sinaRedirectUri');
      SharesdkPlugin.regist(register);
      _shareSdkIsInit = true;
    }
    // isClientInstalled 返回值双端类型不一致，必须双兼容：
    // [Android] 返回 Map（values 含 "installed"），[iOS] 返回 bool
    final res =
        await SharesdkPlugin.isClientInstalled(type.checkInstallPlatform);
    final installed = (res is Map && res.values.contains('installed')) ||
        (res is bool && res);
    if (!installed) {
      return ShareResult(success: false, error: '请先安装${type.platformName}');
    }
    final completer = Completer<ShareResult>();
    SharesdkPlugin.share(type.toPlatform(), sdkMap,
        (state, userData, shareEntity, error) {
      // SSDKResponseState 回调 → Completer → 统一 ShareResult
      completer.complete(switch (state) {
        SSDKResponseState.Success => ShareResult(success: true, error: '分享成功'),
        SSDKResponseState.Cancel => ShareResult(success: false, error: '取消分享'),
        _ => ShareResult(success: false, error: '分享失败'),
      });
    });
    return completer.future;
  }
}
```

#### 微信直连 fluwx：缩略图得先下载塞进 thumbData

微信的分享回调走一条全局流（`addSubscriber`），登录、分享和支付按响应类型各自处理。网页分享有个容易踩的细节，缩略图必须提前下载成二进制放进 `thumbData`，如果只传图片 URL，微信会静默失败。

```dart
class WeChatShareManager {
  final _wx = Fluwx();
  Completer<ShareResult>? _shareResult;

  Future<void> init() async {
    await _wx.registerApi(
        appId: 'wxAppId', universalLink: 'https://www.example.com/ul/');
    _wx.addSubscriber((resp) {
      // 登录/分享/支付按响应类型分发，此处只处理分享
      if (resp is WeChatShareResponse) {
        final msg = switch (resp.errCode) {
          0 => '微信分享成功',
          -2 => '取消分享',
          _ => resp.errStr ?? '分享失败',
        };
        _shareResult
            ?.complete(ShareResult(success: resp.errCode == 0, error: msg));
      }
    });
  }

  /// 网页分享：缩略图先经缓存管理器下载，读 bytes 塞 thumbData（<=32KB）
  Future<ShareResult> shareWebpage(
      ShareType type, WebpageShareModel model) async {
    if (!await _wx.isWeChatInstalled) {
      return ShareResult(success: false, error: '请先安装微信');
    }
    final file = await cacheManager.cacheImage(model.imageUrl);
    if (file == null) {
      return ShareResult(success: false, error: '缩略图下载失败');
    }
    _shareResult = Completer<ShareResult>();
    final shareModel = WeChatShareWebPageModel(
      model.webUrl ?? '',
      title: model.title,
      description: model.subTitle,
      thumbData: file.readAsBytesSync(), // 不塞 thumbData 微信会静默失败
      scene: _scene(type),
    );
    return _dispatch(shareModel);
  }

  /// 图片分享：海报/截图 bytes 直接进 WeChatImageToShare（无缩略图问题）
  Future<ShareResult> shareImage(ShareType type, Uint8List imageData) async {
    if (!await _wx.isWeChatInstalled) {
      return ShareResult(success: false, error: '请先安装微信');
    }
    _shareResult = Completer<ShareResult>();
    return _dispatch(WeChatShareImageModel(
        WeChatImageToShare(uint8List: imageData),
        scene: _scene(type)));
  }

  /// 文本分享：WeChatShareTextModel(content, scene: _scene(type))，结构同上

  WeChatScene _scene(ShareType type) =>
      type == ShareType.wechat ? WeChatScene.session : WeChatScene.timeline;

  Future<ShareResult> _dispatch(dynamic shareModel) async {
    if (await _wx.share(shareModel) == false) {
      return ShareResult(success: false, error: '调起微信失败');
    }
    return _shareResult!.future; // 等待 addSubscriber 回调 resolve
  }
}
```

#### 海报分享：截图长图 + 二维码

邀请分享、成就分享这类运营场景，直接发网页卡片转化比较有限。项目里的做法是用 RepaintBoundary 离屏渲染一张带二维码的超屏长图，拿到 bytes 后继续走统一的 `shareByImage` 链路。

```dart
/// 海报分享（真实项目实现精简版）
Future<void> sharePoster(BuildContext context) async {
  // captureFromLongWidget：离屏渲染一张超屏长图（背景图 + 内容卡片 +
  // 用户信息 + PrettyQrCode 二维码），无需真实挂载到页面
  final bytes = await ScreenshotController().captureFromLongWidget(
    Material(color: Colors.transparent, child: posterWidget(context)),
    context: context,
    pixelRatio: 3, // 保证长图清晰度
  );
  // 长图复用图片分享链路：微信/朋友圈/QQ/保存相册全部统一
  await ShareManager().shareByImage(type: ShareType.wechat, imageData: bytes);
}
```

实现上有三个细节。长图放在页面不可见区域，通过 `captureFromLongWidget` 离屏渲染。二维码内容是 H5 落地页拼上邀请码参数，让扫码和分享卡片共用一套归因逻辑。截图失败时还要准备降级方案，例如改为分享网页卡片。

#### 分享的坑

坑1，微信分享缩略图有大小限制。

[双端] 微信分享网页类型的缩略图不能超过 32KB，超过之后会静默失败，不报错，只是不显示缩略图。分享之前需要像下面这样压缩一遍。

```dart
Future<Uint8List> compressThumbnail(Uint8List bytes) async {
  // 循环降质直到 <32KB：微信超限会静默失败（不报错，只是不显示缩略图）
  var quality = 85;
  var compressed = bytes;
  while (compressed.lengthInBytes > 32 * 1024 && quality > 10) {
    compressed = await FlutterImageCompress.compressWithList(bytes,
        minHeight: 150, minWidth: 150, quality: quality);
    quality -= 10;
  }
  return compressed;
}
```

坑2，微信小程序分享。

[双端] 微信小程序分享需要额外传入 `userName`、`path` 和 `hdImageData`，并且要提前在微信开放平台完成小程序关联，没关联的 App 发不出小程序卡片。

坑3，QQ 分享回调。

[Android] QQ 分享回调依赖 `QQShareCallbackActivity`，同时要在 `AndroidManifest.xml` 里配好 scheme 和 host。配错之后就算分享成功也收不到回调，页面上不会给用户任何结果反馈。

坑4，iOS Universal Link。

[iOS] 微信和 QQ 分享的回调在 iOS 上都依赖 Universal Link，配错会导致分享完跳不回 App，所有分享场景的回调链路都需要实际测一遍。

---

### 5. Token 怎么管、怎么刷

#### Token 生命周期

```
登录成功 → 获得 access_token (短期, 通常 2h) + refresh_token (长期, 通常 30d)
     ↓
请求 API → 携带 access_token
     ↓
access_token 过期 → 用 refresh_token 换取新的 access_token
     ↓
refresh_token 过期 → 用户需要重新登录
```

#### Token 存哪儿才安全

通常做法是使用 flutter_secure_storage，[iOS] 写入 Keychain，[Android] 写入 EncryptedSharedPreferences。

```dart
/// Token 安全存储
class TokenStorage {
  static const _accessTokenKey = 'access_token';
  static const _refreshTokenKey = 'refresh_token';

  final storage = const FlutterSecureStorage();

  Future<void> saveTokens(
      {required String accessToken, required String refreshToken}) async {
    await storage.write(key: _accessTokenKey, value: accessToken);
    await storage.write(key: _refreshTokenKey, value: refreshToken);
  }

  Future<String?> getAccessToken() => storage.read(key: _accessTokenKey);
}
```

不要用 `SharedPreferences` 存 Token。Android 上 SharedPreferences 就是明文 XML 文件，在 root 过的设备上可以直接读出来。

该项目当时为了赶迭代进度，用 get_storage 以 JSON 明文保存了 token（把 `UserTokenModel` 整体序列化写进 `app.token_info`）。回头看这确实留下了安全债，get_storage 同样是明文文件，只比裸 SharedPreferences 多了一层结构化序列化。线上靠 access_token 短期有效加上服务端可吊销勉强控制风险，但新建的企业项目还是应该直接上 flutter_secure_storage。明文 token 上面挂的字段（IM token、openid 等）越来越多以后，再迁移成本就会滚大。

#### Token 刷新的并发竞态

这是 Token 管理里比较容易遗漏的一类问题。设想几个并发请求同时发现 access_token 过期，于是各自去调用 refresh 接口。

```
请求A: access_token 过期 → refresh → 拿到新 token1 → 用 token1 发请求
请求B: access_token 过期 → refresh → 拿到新 token2 → 用 token2 发请求
请求C: access_token 过期 → refresh → 拿到新 token3 → 用 token3 发请求
```

多次 refresh 之后，第一次拿到的 token1 很可能马上被 token2 作废，还在用 token1 重发的请求就会全部失败。

解决方式由四部分组成，分别是独立 Dio 刷新、Lock 防并发、请求队列挂起重放以及失败冷却。下面这段是该项目的生产实现精简版，四个关键点如下。

1. 401 是业务码，不是 HTTP 状态码。国内不少服务端会把 token 过期放在 HTTP 200 响应体的 `code` 里返回（该项目约定 401 代表 access_token 过期需要刷新，402 代表 refreshToken 失效），因此要拦截 `onResponse`，拦 `onError` 不会生效。
2. 刷新走独立的 `_tokenDio`。刷新请求不经过业务 dio，也就绕开了 Token 拦截器，避免刷新请求自己返回 401 后递归触发刷新。
3. 使用 `Lock`（synchronized 包）、`_isRefreshing` 标记和 `Queue<Completer>`。同一时刻只允许一个刷新请求在执行，后续遇到 401 的请求挂进队列，等刷新完成后统一唤醒重放。
4. 失败冷却加上 402 强制登出。刷新失败后 5 秒内不再重试，防止大量请求连环压垮刷新接口。如果 refreshToken 也失效（402），就直接全局 logout 清理状态并返回登录页。

```dart
/// Token 自动刷新（真实项目实现精简版，核心约 100 行）
class ApiClient {
  static final ApiClient _instance = ApiClient._internal();
  factory ApiClient.instance() => _instance;

  final _dio = Dio(BaseOptions(connectTimeout: Duration(seconds: 8)));
  // 刷新专用 dio：不带 Token 拦截器，避免递归触发刷新
  final _tokenDio = Dio(BaseOptions(connectTimeout: Duration(seconds: 8)));

  final _lock = Lock(reentrant: false);        // synchronized 包
  bool _isRefreshing = false;                  // 是否正在刷新
  bool _isRefreshFailed = false;               // 刷新失败标记
  int? _refreshFailedTime;                     // 失败时间戳：5 秒冷却防雪崩
  final Queue<Completer> _requestQueue = Queue(); // 挂起等待刷新的并发请求

  ApiClient._internal() {
    _dio.interceptors.add(TokenHeaderInterceptor());
    _dio.interceptors.add(InterceptorsWrapper(onResponse: _onResponse));
  }

  /// 拦"业务码 401"：HTTP 200 但 code == 401 表示 token 过期
  Future<void> _onResponse(
      Response response, ResponseInterceptorHandler handler) async {
    if (HttpDefine.isTokenNeedsRefresh(response.data) == false) {
      handler.next(response);
      return;
    }
    // 已有刷新在飞：当前请求挂进队列等结果
    if (_isRefreshing) {
      final completer = Completer();
      _requestQueue.add(completer);
      final ok = await completer.future;
      if (ok) {
        handler.resolve(await _retryRequest(response.requestOptions));
      } else {
        handler.next(response); // 刷新失败：原样放行，由上层统一提示
      }
      return;
    }
    await _lock.synchronized(() async {
      // 冷却期内直接放行，避免请求风暴反复打刷新接口
      if (_isRefreshFailed && _isInCoolDown()) {
        handler.next(response);
        return;
      }
      _isRefreshing = true;
      try {
        final (ok, code) = await _requestToken();
        if (ok) {
          _isRefreshFailed = false;
          _refreshFailedTime = null;
          _processQueue(true); // 唤醒所有等待请求重放
          handler.resolve(await _retryRequest(response.requestOptions));
        } else {
          _isRefreshFailed = true;
          _refreshFailedTime = DateTime.now().millisecondsSinceEpoch;
          _processQueue(false);
          if (code == 402) {
            // refreshToken 也失效：强制登出，清态回登录页
            AppGlobal.logout();
          }
          handler.next(response);
        }
      } catch (e) {
        _isRefreshFailed = true;
        _refreshFailedTime = DateTime.now().millisecondsSinceEpoch;
        _processQueue(false);
        handler.next(response);
      } finally {
        _isRefreshing = false;
      }
    });
  }

  /// 用独立 dio 请求刷新接口
  Future<(bool, int)> _requestToken() async {
    final refreshToken = User.refreshToken ?? '';
    if (refreshToken.isEmpty) return (false, 402); // 未登录态直接判失效
    try {
      final res = await _tokenDio.post('/auth/refresh-token',
          queryParameters: {'refreshToken': refreshToken});
      final model = BaseResModel.fromJson(res.data,
          fromJsonT: (json) => UserTokenModel.fromJson(json));
      if (model.isSuccess && model.data != null) {
        // 内存与持久化同步更新（见下方 User 单例）
        User.instance().saveTokenInfo(model.data!);
        return (true, 0);
      }
      return (false, res.data['code'] == 402 ? 402 : -1);
    } catch (_) {
      return (false, -1); // 网络异常等：进入冷却
    }
  }

  /// 重放：必须用最新 token 重塞 header，不能复用旧 RequestOptions 里的值
  Future<Response> _retryRequest(RequestOptions requestOptions) async {
    final options = Options(
        method: requestOptions.method, headers: requestOptions.headers);
    options.headers?['Authorization'] = User.accessToken ?? '';
    return _dio.request(requestOptions.path,
        data: requestOptions.data,
        queryParameters: requestOptions.queryParameters,
        options: options);
  }

  void _processQueue(bool success) {
    while (_requestQueue.isNotEmpty) {
      _requestQueue.removeFirst().complete(success);
    }
  }

  bool _isInCoolDown() =>
      _refreshFailedTime != null &&
      DateTime.now().millisecondsSinceEpoch - _refreshFailedTime! < 5000;
}
```

配套的请求头拦截器除了带 token，还要注入设备头，服务端的一号多机风控（也就是登录时的 `bindOtherDevice` 分支）依赖同一套设备指纹。

```dart
/// 除 token 外还注入设备头：服务端"一号多机"风控（登录时的
/// bindOtherDevice 分支）依赖同一套指纹
class TokenHeaderInterceptor extends Interceptor {
  @override
  void onRequest(RequestOptions options, RequestInterceptorHandler handler) {
    final token = User.accessToken ?? '';
    if (token.isNotEmpty) options.headers['Authorization'] = token;
    options.headers['platform'] = Platform.isAndroid ? 'Android' : 'iOS';
    options.headers.addAll(
        {'appVersion': appVersion, 'platformVersion': osVersion, 'channel': channelId});
    handler.next(options);
  }
}
```

#### 用户态单例：内存和存储同步

刷新和登录操作的是同一个 `User` 单例，冷启动时从本地存储恢复状态，避免出现刷新成功但重放请求还带着旧 token 的情况。

```dart
class User {
  static final User _instance = User._internal();
  factory User.instance() => _instance;
  User._internal() { _loadFromStorage(); } // 冷启动恢复登录态

  UserTokenModel? _tokenInfo;

  static String? get accessToken => instance()._tokenInfo?.accessToken;
  static String? get refreshToken => instance()._tokenInfo?.refreshToken;
  // isLogin 必须双 token 同时有效，半态视为未登录
  static bool get isLogin =>
      (accessToken ?? '').isNotEmpty && (refreshToken ?? '').isNotEmpty;

  void saveTokenInfo(UserTokenModel model) {
    _tokenInfo = model; // 内存 + get_storage 同步更新
    GetStorage().write('app.token_info', jsonEncode(model));
  }

  void _loadFromStorage() {
    final json = GetStorage().read<String>('app.token_info');
    if (json != null) _tokenInfo = UserTokenModel.fromJson(jsonDecode(json));
  }

  void clearData() {
    _tokenInfo = null;
    GetStorage().remove('app.token_info');
  }
}

/// token 模型：除双 token 外还挂 imToken（IM SDK 连接凭证，与业务 token
/// 生命周期解耦，刷新时服务端一并下发）、openid（微信绑定关系判定用）
class UserTokenModel {
  int? userId;
  String? accessToken;
  String? refreshToken;
  String? imToken;
  String? openid;
  DateTime? expiresTime;
}
```

登录成功和强制登出都在这里统一收口，前面 402 分支最终调用的就是这个方法。

```dart
class AppGlobal {
  /// 登录成功：上报设备信息与推送 ID 后清栈进主页
  static void loginSuccess() {
    reportDeviceInfo();     // 设备指纹：机型/系统/渠道/是否模拟器
    reportPushRegisterId(); // 推送 registrationId 与账号绑定
    navigator.offAll(MainPage());
  }

  /// 全局登出：IM 退出 → 清用户态 → 清路由栈回登录页
  static void logout() {
    imManager.logout();
    User.instance().clearData();
    navigator.offAll(LoginPage());
  }
}
```

#### refresh_token 轮换策略

| 策略 | 说明 | 安全性 |
|------|------|--------|
| 不轮换 | refresh_token 永不过期 | 低（泄露后永久有效） |
| 单次轮换 | 每次 refresh 后返回新的 refresh_token，旧的作废 | 中高（泄露后最多用一次） |
| 滑动过期 | 每次使用 refresh_token 后延长过期时间 | 中 |

实践中建议采用单次轮换，每次 refresh 都返回新的 refresh_token 并立即作废旧的。如果已经作废的 refresh_token 又被拿来请求，大概率已经泄露，服务端应直接撤销该用户的所有 Token。

---

## 常见坑

### 坑1：微信登录/分享回调 Activity

[Android] 微信的回调必须在 `包名.wxapi.WXEntryActivity`（登录）和 `包名.wxapi.WXPayEntryActivity`（支付）里接收。类名、包名错一个字符，回调就静默丢了，一点报错都没有。

### 坑2：Apple Sign In 首次授权后的信息丢失

[iOS] Apple Sign In 只在首次授权时返回 email 和 fullName，后面再授权就只有 userIdentifier 了。首次没存下来，这些信息就永久丢了。所以第一次授权的时候，就得马上把 email 和 fullName 上报给服务端。

### 坑3：Token 刷新并发重入

多个并发请求同时撞上 Token 过期时，如果不加锁各自发起 refresh，较早拿到的 Token 可能很快就被后面的 refresh 作废。该项目加了三层防护。`Lock` 限制同一时刻只有一个刷新请求在执行，后续 401 请求进入 `Queue<Completer>` 等待唤醒重放，并且重放时必须重新写入最新 token 到 header，不能复用旧 RequestOptions 里的值。刷新失败后还要设置 5 秒冷却，防止瞬时故障引起所有请求连环重试打爆接口。如果服务端把 401 放在业务码里（HTTP 200），拦截逻辑必须写在 `onResponse` 中，写到 `onError` 不会触发。

### 坑4：iOS 强制 Apple Sign In

[iOS] App 支持微信/QQ 登录、却没提供 Apple Sign In，Apple 审核会直接拒。要么把 Apple Sign In 加上，要么只保留手机号/邮箱登录。只留第三方社交登录是不行的。

### 坑5：Universal Link 配置

[iOS] 微信登录和分享在 iOS 上都依赖 Universal Link 回调。apple-app-site-association 文件配错、域名未验证或 HTTPS 证书有问题，都会导致授权后跳不回 App。相比分享收不到回调只是没有提示，登录一旦收不到 code 整个流程就会卡住。fluwx 初始化时记得调用 `attemptToResumeMsgFromWx()`，用来兼容微信回调到达时 App 刚好冷启动的情况。配置完成后用 Apple 的验证工具检查一遍。

### 坑6：审核模式开关双端不同步

[双端] 混合开发里 Flutter 和原生容器都会读取审核状态。如果只在 Flutter 侧拉取开关而没通过 MethodChannel 同步给原生，可能出现 Flutter 页面藏好了登录入口、原生 tabbar 上却还挂着运营位的情况，审核员看到一个漏网入口就可能拒审。开关应当只拉一次并集中存储，拿到结果后无论成败都要通知原生，默认值按审核态 fail-safe 处理。

### 坑7：Mob 隐私合规提交时机

[双端] Mob ShareSDK 初始化之前必须提交隐私合规授权（`uploadPrivacyPermissionStatus(1)`），再执行 `ShareSDKRegister` 注册平台。顺序颠倒后部分机型会静默初始化失败。这次提交也必须放在用户同意 App 隐私协议之后，否则工信部合规检测会判为未经同意收集信息。项目里的做法是把 ShareSDK 做成惰性初始化，等到第一次触发分享再执行 init，自然落在隐私弹窗之后。

### 坑8：isClientInstalled 返回值双端类型不一致

[双端] `SharesdkPlugin.isClientInstalled` 在 Android 上返回 `Map`（values 里带 `"installed"` 字符串），在 iOS 上返回 `bool`。只按一种类型解析的话，另一端肯定会误判成未安装并拦掉分享入口。代码里要同时兼容两种返回类型，检测到未安装时也要给用户明确提示。

---

## 面试追问

### iOS 为什么必须支持 Apple Sign In？

Apple 审核指南 4.8 规定，只要 App 支持任何第三方社交登录服务，就必须同时提供 Sign in with Apple。第三方登录可能追踪用户行为，而 Apple Sign In 允许用户隐藏真实邮箱，这是 Apple 用来约束隐私保护的要求。例外情况是 App 完全不接第三方社交登录，只保留手机号或邮箱登录。

### Token 过期怎么处理？

常见方案是双 Token 机制，短期 access_token（2h）配合长期 refresh_token（30d）。日常请求带上 access_token，过期后自动用 refresh_token 换新并重试。实际落地有四个细节要注意。

1. 如果服务端把 token 过期放在 HTTP 200 响应体的业务码里，就得拦截 `onResponse`，不要拦 `onError`。
2. 刷新请求使用独立的 Dio 实例，避免自己触发自己造成递归刷新。
3. 并发竞态靠锁和请求队列处理，多个请求同时遇到过期时只放行一个刷新请求，其余挂进 `Queue<Completer>` 等待刷新完成后唤醒重放，并且重放时要重新写入最新 token。
4. 刷新失败后设置冷却期（例如 5 秒），防止大量请求反复冲击刷新接口。如果 refreshToken 也失效，就执行全局登出、清空用户态并返回登录页。

### 第三方登录的账号合并怎么做？

同一个人可能分别用微信和手机号登录，导致产生两个账号。常见的合并思路是由服务端维护 `user_auths` 表，让一个用户关联微信 openid、手机号、Apple userIdentifier 等多个绑定记录。登录时查 `user_auths` 表，匹配到就直接关联已有用户。新用户注册环节也提供绑定已有账号的入口。合并时还要处理数据冲突，比如两个账号下都有订单时，需要把订单迁移归并到同一个账号。

### 微信分享和微信登录共用一个 SDK 吗？

是的，微信开放平台的 OpenSDK 同时支持登录、分享和支付，Flutter 侧通常用 fluwx 统一封装。登录走 `WXEntryActivity` 的 `onResp` 回调（type = `SEND_AUTH`），分享走同一个 `WXEntryActivity` 的 `onResp` 回调（type = `SEND_MESSAGE_TO_WX`），需要按类型分别处理。fluwx 这边则通过 `addSubscriber` 订阅全局响应流，再根据 `WeChatAuthResponse`、`WeChatShareResponse` 和 `WeChatPaymentResponse` 分发给对应的 Completer。

### 第三方分享为什么用"双 SDK"而不是 ShareSDK 一把梭？

微信直连 fluwx、QQ 和微博走 Mob ShareSDK，是一个偏务实的折中方案。微信分享占比最高，fluwx 在回调链路、Universal Link 和参数模型上的跟进比 ShareSDK 更及时，因此单独直连。QQ 和微博频次低，自己维护原生插件投入产出比不高，用 ShareSDK 一起接进来更省事。这样做需要在 ShareManager 里多维护一个分支，同时适配响应流和 SSDKResponseState 两种回调转 Future 的方式，但差异都封装在 manager 内部，业务层不用关心。

### 审核模式开关怎么设计？要注意什么？

审核模式是由服务端下发的开关，客户端冷启动时带着渠道号和版本号去拉取审核状态，据此控制登录方式和运营位等入口的显隐。设计时需要注意四点。

1. fail-safe，接口失败时默认按审核期处理，宁可多隐藏也不要漏隐藏。
2. 持久化加上网络恢复重试，保证离线冷启动时也能读到上次保存的状态。
3. 双端同步，混合开发里 Flutter 拿到状态后必须通过 MethodChannel 通知原生容器，防止两端表现不一致。
4. 控制好开关粒度，它只管入口显隐，不要用来下发具体业务逻辑。

### 设计一个统一登录架构，如何处理多平台差异、Token 管理和账号合并？

1. 统一抽象层，通过 `AuthService` 接口配合 `LoginStrategy` 策略模式，让每种登录方式对应一个策略实现，业务层只调用 `AuthService.login(method)`。
2. Token 管理，配合安全存储（Keychain / EncryptedSharedPreferences）、双 Token 机制、基于 Completer + 锁的并发安全刷新管理器以及拦截器自动 401 重试。
3. 账号合并，服务端用 `user_auths` 表关联多个绑定记录，登录时查询已有绑定，未匹配上则进入注册和绑定流程，并提供绑定已有账号的入口。
4. 平台差异，iOS 端展示 Apple Sign In（Android 不展示），微信和 QQ 登录前检测客户端是否安装，未安装就隐藏对应入口。
5. 降级方案，第三方登录失败时回落到手机号登录，保障用户还能正常登录。
6. 安全策略，refresh_token 采用单次轮换，检测到泄露即撤销该用户所有 Token，所有第三方登录的 code 与 token 交换均在服务端完成。

---

## 参考资源

- [微信开放平台](https://open.weixin.qq.com/)
- [QQ 互联](https://connect.qq.com/)
- [Sign in with Apple 官方文档](https://developer.apple.com/documentation/sign_in_with_apple)
- [fluwx Flutter 插件](https://pub.dev/packages/fluwx)
- [sign_in_with_apple Flutter 插件](https://pub.dev/packages/sign_in_with_apple)
- [Mob ShareSDK（sharesdk_plugin）](https://pub.dev/packages/sharesdk_plugin)
- [flutter_secure_storage](https://pub.dev/packages/flutter_secure_storage)
- [synchronized（Dio 刷新防并发锁）](https://pub.dev/packages/synchronized)
- [screenshot（长图/海报截图）](https://pub.dev/packages/screenshot)
- [OAuth 2.0 RFC 6749](https://datatracker.ietf.org/doc/html/rfc6749)
