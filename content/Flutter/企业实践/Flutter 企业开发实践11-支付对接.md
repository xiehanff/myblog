---
title: Flutter 企业开发实践11-支付对接
date: 2026-05-18
tags: [Flutter, 面试, 架构, 支付, 微信支付, 支付宝, IAP, 幂等性, 对账, fluwx, tobias]
---

# 支付对接

> 支付是 App 里直接碰钱的链路，出了问题没有小 bug。这篇文章聊聊微信支付、支付宝和 iOS 内购在接入上的区别，以及回调幂等、掉单处理和对账在工程上怎么落地。

---

## 概述：支付对接解决什么问题？

支付对接真正折腾人的，是得把钱和账对上。把支付页拉起来其实不算完，怕就怕用户那边已经扣了款、我们这边没发货，或者客户端提示成功了、服务端根本没入账，哪一种都算事故。

三个支付渠道的技术差异大致如下。

| 维度 | 微信支付 | 支付宝 | iOS 内购 (IAP) |
|------|---------|--------|---------------|
| 支付端 | App → 微信 App → 回调 | App 内 SDK → 回调 | App → App Store → 回调 |
| 回调机制 | 服务端异步通知 + App 端回调 | 服务端异步通知 + App 端回调 | 客户端送验 + Notifications V2 + Server API 对账 |
| 订单归属 | 服务端创建 | 服务端创建 | App Store 创建 |
| 审核约束 | 无 | 无 | 必须走 IAP，不允许第三方支付 |
| 退款 | 服务端处理 | 服务端处理 | Apple 管理，App 不能主动退款 |
| 抽成 | 无 | 无 | 30%（小企业 15%） |

下面的示例大多取自一个已经上线半年的 Flutter 混合开发项目（下文简称该项目），采用 iOS 原生宿主加 Flutter module 的结构。微信用 fluwx 5.7.2（本地 fork，仅 Android 启用支付，iOS 编译期裁剪），支付宝用 tobias 5.2.0，IAP 用 in_app_purchase ^3.1.13 + in_app_purchase_storekit ^0.3.8。iOS 线上保留了支付宝、IAP 以及余额/组合支付（微信因虚拟商品合规下线），三个渠道都收在单例 PaymentManager 里。后面就按这套工程来讲，碰到 IAP 验单、发货、完成交易这些资金安全边界的地方，也按当前方案补上了修正。

---

## 核心内容

### 1. 微信支付接入流程与坑

#### 选型：用 fluwx，别手写 MethodChannel

自己用 MethodChannel 对接微信支付的话，双端初始化、签名透传、Android 回调 Activity、iOS Universal Link 校验这一套样板代码全得自己维护。省事的做法是直接用 [fluwx](https://pub.dev/packages/fluwx)，外面再包一层支付管理类。该项目用的就是 fluwx 5.7.2 的本地 fork（原因后面在 fork 插件那一节展开），appId 和 Universal Link 都写在 pubspec 的 fluwx 配置块里。插件自带的 ruby 脚本原本能自动改原生工程，不过自动脚本依赖的 ruby 库版本会逼着团队每个人都升级本地环境，不太划算，所以 fork 里把 iOS 自动脚本禁掉了，改成手动配置，fork 注释里也记了这个原因。

```yaml
dependencies:
  fluwx:
    path: packages/fluwx   # 本地 fork
# app_id 与 ios.universal_link 仍写在 pubspec；本项目禁用了自动脚本，
# iOS Associated Domains、URL Scheme 等配置由宿主工程手动维护
```

整条流程走下来，是 App 请求服务端创建订单，服务端统一下单加签并返回七个支付参数，App 拿 fluwx 调起微信，用户在微信付完款后微信异步通知业务服务端（这是最终事实），用户切回 App 时客户端再去轮询服务端并更新 UI。下面按初始化、调起、回调入口这几块分开看。

#### 初始化：registerApi + 统一回调分发

fluwx 的回调走订阅模式，通过 `addSubscriber` 注册一个分发函数，支付、登录、分享的结果都从这个出口进来。初始化放在单例的懒加载里，整个 App 生命周期只跑一次。

```dart
class PaymentManager {
  static final PaymentManager _instance = PaymentManager._();
  factory PaymentManager() => _instance;
  PaymentManager._(); // 单例：全 App 一份 SDK 状态
  final _wx = Fluwx();
  final _tobias = Tobias();
  final _iap = InAppPurchase.instance;
  bool _wxSdkIsInit = false;
  bool _iapInitialized = false;
  Completer<PayResult>? _wxPayResult;
  Completer<PayResult<AppStorePurchaseDetails>>? _applePayResult;
  StreamSubscription<List<PurchaseDetails>>? _purchaseSubscription;

  Future<void> _initWxSdk() async {
    if (_wxSdkIsInit) return; // 幂等
    await _wx.registerApi(appId: wxAppId, // 形如 wx1234567890abcdef
        universalLink: 'https://www.example.com/ul/'); // [iOS] 必配
    // 一个订阅统一分发支付/登录/分享三类回调，避免多处注册互相覆盖
    _wx.addSubscriber((res) {
      if (res is WeChatPaymentResponse) _handleWxPay(res);
      // WeChatAuthResponse / WeChatShareResponse → 登录/分享，同样在此分发
    });
    // 冷启动补偿：被微信回跳拉起时，回调可能早于订阅注册到达
    await _wx.attemptToResumeMsgFromWx();
    _wxSdkIsInit = true;
  }
}
```

`attemptToResumeMsgFromWx` 很容易漏掉。用户付完款跳回来的时候，如果 App 进程已经被系统回收，这次回跳就是冷启动，原生层会比 Dart 更早拿到回调。fluwx 会把消息暂存下来，等订阅注册好再补投一次。漏调这一句，那笔支付的 Future 就会一直挂着。

#### 调起支付：Completer 挂起等原生回调

微信支付是两段式异步。`_wx.pay()` 返回的结果只能说明微信有没有拉起来，付款成没成还得等 `WeChatPaymentResponse` 回调回来。常见的封装方式是用 Completer 挂起。调用时建一个 Completer 并返回它的 future，等回调到达再 complete，这样业务侧只需要一个 `await` 就能拿到最终结果。

```dart
extension WeChatPayExt on PaymentManager {
  /// 七个参数全部由服务端统一下单返回，客户端不参与签名
  Future<PayResult> wechatPay({
    required String appId, required String partnerId,
    required String prepayId, required String packageValue, // "Sign=WXPay"
    required String nonceStr, required int timestamp, required String sign,
  }) async {
    await _initWxSdk();
    _wxPayResult = Completer<PayResult>(); // 1. 挂起一个"等回调"的 Completer
    await _wx.pay(which: Payment(
        appId: appId, partnerId: partnerId, prepayId: prepayId,
        packageValue: packageValue, nonceStr: nonceStr,
        timestamp: timestamp, sign: sign)); // 2. 返回值只代表"拉起成功"
    return _wxPayResult!.future; // 3. 回调到达时才 complete
  }

  void _handleWxPay(WeChatPaymentResponse resp) {
    if (_wxPayResult == null) return; // 非支付触发的回调，忽略
    _wxPayResult!.complete(resp.errCode == 0
        ? PayResult.ok('微信支付成功')
        : resp.errCode == -2
            ? PayResult.fail('微信取消支付')
            : PayResult.fail(resp.errStr ?? '微信支付失败'));
    _wxPayResult = null;
  }
}
```

`errCode` 显式区分 `0`（成功）和 `-2`（用户取消）就够了，其余情况统一按失败处理，顺手把原始 `errStr` 透出去方便排查。另外就算 `errCode == 0` 也不能直接发货，客户端回调只用来更新 UI，真正发货得看服务端支付通知（见第 4、5 节）。

#### [Android] 回调入口：插件已自动生成 wxapi，别再手写

老教程大多会让你在 `包名.wxapi` 下手写 `WXEntryActivity` 和 `WXPayEntryActivity`，用 fluwx 的话其实不用自己写了。插件已经在自己的 AndroidManifest.xml 里通过 `activity-alias` 自动生成了回调入口，WXEntryActivity 也是同样的方式。

```xml
<!-- fluwx 插件自带（宿主不用做任何事） -->
<activity-alias
    android:name="${applicationId}.wxapi.WXPayEntryActivity"
    android:exported="true"
    android:targetActivity="com.jarvan.fluwx.wxapi.FluwxWXEntryActivity" />
```

alias 的 name 用了 `${applicationId}` 占位符，编译后会落在宿主包名下面，正好满足微信要求入口放在包名.wxapi 下的规定。完整的回跳路径是微信跳到 alias，再到插件内部 Activity，转发给宿主的 Flutter 容器 Activity，经 MethodChannel 送到 Dart 订阅者。要是照着老教程又手写了一份 wxapi，微信会跳到你写的那份，插件反倒收不到回调（详见常见坑里的坑7）。

#### [iOS] 虚拟商品合规：从编译期裁剪微信支付

Apple 审核指南 3.1.1 规定虚拟商品必须走 IAP。只要 iOS 安装包里还带着完整的微信支付 SDK，哪怕 UI 入口藏起来了，二进制里的支付符号照样可能被审核扫到，风险不太可控。该项目选择了 fork fluwx，把 podspec 的子模块强制切到 `no_pay`，让 iOS 改用微信官方裁剪版 SDK。

```ruby
# fluwx.podspec（本地 fork 的关键改动）
# 官方默认应该是 'pay'；这里无条件强制 no_pay，宿主漏配也不会带入完整支付 SDK
fluwx_subspec = 'no_pay'

s.subspec 'pay' do |sp|
    sp.dependency 'WechatOpenSDK-XCFramework', '~> 2.0.5'  # 完整 SDK
end

s.subspec 'no_pay' do |sp|
    sp.dependency 'OpenWeChatSDKNoPay', '~> 2.0.5'         # 官方去支付版 SDK
    # NO_PAY=1 让 fluwx 原生代码在预处理阶段剔除支付分支
    pod_target_xcconfig["GCC_PREPROCESSOR_DEFINITIONS"] = "$(inherited) NO_PAY=1"
end
```

切到 no_pay 之后，iOS 包里直接没有微信支付符号，审核上安心很多，比单纯隐藏 UI 入口稳妥，微信登录和分享也不受影响。副作用是调用 `pay()` 会静默失败（见常见坑里的坑6），所以业务层必须同步裁剪。该项目线上 iOS 只留 IAP 和余额/组合支付，支付方式枚举（balance / alipay / apple / combined）里的 `wechat` 一项在 iOS 分支整段注释下线，只有 Android 会显示微信支付入口。

#### fork 插件的工程实践

no_pay 裁剪顺带带出一个更通用的问题，什么时候才值得 fork 三方插件。通常也就两类情况，一种是合规裁剪，官方插件没有提供开关，只能靠 fork 改 podspec。另一种是定制回跳，比如 fluwx 的 Kotlin 扩展把回跳目标硬编码成宿主里某个具体的 Activity 类名，工程结构一动就失效，得 fork 出来改成可配置。

不过 fork 的代价也很明显。以后很难直接跟着社区升级，每次升版本都要手工合并改动。所有魔改点都得用醒目注释标出来，再配一份 fork 说明文档，记清楚改了什么、为什么改以及基于哪个版本。该项目就踩过这个坑，半年后排查一次回跳失效，查了很久才发现是 fork 里的硬编码类名在捣鬼，在上游 issue 里根本搜不到。能向上游提 PR 的话还是提 PR，真到没退路再 fork。动手前最好想清楚这个插件后续要不要跟社区同步升级，锁死旧版本的维护成本团队扛不扛得住。

#### 常见坑

坑1 签名参数大小写 [Android]
微信支付对参数命名很敏感，`partnerId` 不能写成 `partnerid`，`prepayId` 不能写成 `prepayid`，`packageValue` 固定是 `Sign=WXPay` 且区分大小写。这类拼写问题会直接导致调起失败，微信端基本不给有用报错，排查时只能把服务端参数逐个字段核对。

坑2 Universal Link 三处一致 [iOS]
从微信跳回 App 靠的是 Universal Link，fluwx 配置里的 `universal_link`、entitlements 的 Associated Domains（`applinks:www.example.com`），以及该域名路径下可公网访问的 `apple-app-site-association` 文件，这三处必须完全一致。只要有一处对不上，付完款就跳不回 App，用户只能手动切回来，Completer 也会一直挂到超时。

坑3 未安装微信检测 [双端]
调起支付前记得用 `_wx.isWeChatInstalled` 检查一遍。[Android] fluwx 的 manifest 已经声明了对 `com.tencent.mm` 的 `<queries>`。[iOS] 需要在宿主 Info.plist 的 `LSApplicationQueriesSchemes` 白名单里补上 `weixin` 和 `weixinULAPI`，不然检测结果会一直是 false。

---

### 2. 支付宝支付接入流程与坑

#### 标准流程与关键代码

支付宝的接入模式跟微信不同。服务端创建订单并加签，把包含订单信息和签名的完整 orderString 返回给 App，客户端原样传给 `tobias.pay()`。装了支付宝就跳 App 付款，没装则由 SDK 拉起内置 H5 收银台。付完款通过 URL Scheme [iOS] 或 Activity [Android] 回到 App，最终结果同样以支付宝服务端的异步通知为准。[tobias](https://pub.dev/packages/tobias) 封装了支付宝官方 SDK，一个 `pay(orderInfo)` 就能跑完整个流程，下面是该项目（tobias 5.2.0）里的封装。

```dart
extension AliPayExt on PaymentManager {
  // payOrder：服务端加签后的完整订单串，客户端不做任何加工
  Future<PayResult> aliPay({required String payOrder}) async {
    try {
      if (!await _tobias.isAliPayInstalled) {
        return PayResult.fail('请先安装支付宝');
      }
      final res = await _tobias.pay(payOrder);
      switch (res['resultStatus'] as String?) {
        case '9000': // 支付成功
          return PayResult.ok('成功');
        case '8000': // 正在处理中，既不是成功也不是失败
          return PayResult(code: 8000, msg: '正在处理中');
        case '6001': // 用户中途取消
          return PayResult(code: 6001, msg: '支付宝取消支付');
        case '6002': // 网络异常
          return PayResult(code: 6002, msg: '网络错误');
        case '4000': // 系统异常/参数错误（订单无效、签名错误等）
          return PayResult(code: 4000, msg: '系统异常/参数错误');
        default:
          return PayResult.fail('支付失败');
      }
    } catch (e) {
      // 抛 PlatformException 多半是 orderString 非法，换成业务语义返回
      return PayResult.fail('调起支付宝失败');
    }
  }
}
```

resultStatus 的含义和处理方式见下表。

| resultStatus | 含义 | 客户端处理 |
|------|------|------|
| 9000 | 支付成功 | 轮询服务端确认后更新 UI |
| 8000 | 正在处理中 | 继续轮询服务端，禁止按成功/失败二选一 |
| 6001 | 用户取消 | 主动关单（orderClose，见第 4 节），免得留下僵尸订单 |
| 6002 | 网络异常 | 引导重试或查看订单列表 |
| 4000 | 系统异常/参数错误 | 多为 orderString 问题，上报日志排查 |
| 其他 | 未知失败 | 兜底失败，轮询服务端确认真实状态 |

#### 常见坑

坑1 orderString 签名必须在服务端完成
把签名放在客户端，等于把商户私钥打进了安装包，别人反编译就能伪造订单。正常分工是由服务端创建订单、加签并返回订单串，App 只管原样透传给 `pay()`。订单金额和商品内容都攥在服务端手里，客户端没有动手脚的空间。

坑2 8000 是最容易漏掉的状态
如果把 `8000` 丢进 default 当成失败，用户明明已经扣了款，App 却弹出失败提示。要是失败分支还顺手触发关单，付款完成的订单就被直接关掉了，这就成了资损事故。遇到 `8000` 只有一个稳妥的做法，就是继续轮询服务端。

坑3 回调 scheme 撞车 [iOS]
支付宝回跳走的是 URL Scheme，需要在宿主 Info.plist 里注册，并且和开放平台后台的配置保持一致。

```xml
<key>CFBundleURLTypes</key>
<array><dict><key>CFBundleURLSchemes</key>
    <array><string>alipayExampleApp</string></array>
</dict></array>
```

多个 App 注册了同一个 scheme 时，系统会随机分派，回调很容易丢掉，所以 scheme 必须全局唯一，通常可以用 appId 或包名派生。另外别忘了在 `LSApplicationQueriesSchemes` 里加上 `alipay` 和 `alipays`，方便检测本机有没有装支付宝。

---

### 3. iOS 内购（IAP）全流程

#### 为什么 iOS 必须走 IAP？

[iOS] Apple 审核指南 3.1.1 规定虚拟商品和服务必须走 IAP，不准用第三方支付。外卖、电商这类实体商品可以用支付宝或微信，但虚拟货币、会员、订阅和数字内容不行。

踩了这条红线会直接拒审，所以在架构设计阶段就要定好方案。

#### IAP 全流程

```
1. App Store Connect 配置商品（Product ID、价格、类型）
2. App 进入收银台：监听 purchaseStream + 注册 PaymentQueueDelegate
3. queryProductDetails 拉取商品 → 展示价格（必须用 Apple 返回的价格）
4. 用户点击购买 → buyConsumable / buyNonConsumable → App Store 系统面板扣款
5. purchaseStream 收到 purchased → 取得 serverVerificationData（新链路优先签名交易数据，旧客户端可能仍是 receipt）
6. App 把验证数据连同订单号交业务服务端 → 服务端按数据类型验签或走兼容验证
7. 验证通过 → 服务端发货 → App completePurchase 完成交易
```

和微信、支付宝相比，IAP 这边客户端也要尽快把交易凭证送到业务服务端，但服务端不能只指望这一次上送。线上还得接好 App Store Server Notifications V2，再配合 App Store Server API 主动查交易历史，让客户端送验、服务端通知和主动对账三条链路互相补位。该项目原来的实现只做了客户端送验，下面的代码（in_app_purchase ^3.1.13 + in_app_purchase_storekit ^0.3.8）补齐了整套安全边界。

```dart
extension ApplePayExt on PaymentManager {
  /// App 启动后尽早调用；整个进程只注册一次交易监听
  Future<void> initInAppPurchase() async {
    if (_iapInitialized) return;
    if (!await _iap.isAvailable()) throw StateError('当前账号不允许购买');

    _purchaseSubscription = _iap.purchaseStream.listen(
      _listenToPurchaseUpdated,
      onError: (e, s) => reportError('purchaseStream', e, s),
    );
    final addition = _iap.getPlatformAddition<InAppPurchaseStoreKitPlatformAddition>();
    await addition.setDelegate(_PaymentQueueDelegate());
    _iapInitialized = true;
  }

  /// 发起购买前先持久化业务订单与 Product ID 的映射，供崩溃恢复后送验
  Future<PayResult<AppStorePurchaseDetails>> applePay({
    required String productId, required String orderId,
  }) async {
    await initInAppPurchase();
    if (_applePayResult?.isCompleted == false) {
      throw StateError('已有 IAP 交易等待确认'); // 防止后一次购买覆盖前一次回调
    }
    final response = await _iap.queryProductDetails({productId});
    if (response.error != null || response.productDetails.isEmpty) {
      return PayResult.fail('商品数据获取失败'); // notFoundIDs 会给出线索
    }
    await pendingIapOrderStore.save(productId: productId, orderId: orderId);
    final completer = Completer<PayResult<AppStorePurchaseDetails>>();
    _applePayResult = completer;
    final launched = await _iap.buyConsumable(
      purchaseParam: PurchaseParam(
          productDetails: response.productDetails.first),
    );
    if (!launched) {
      await pendingIapOrderStore.remove(productId);
      _applePayResult = null;
      return PayResult.fail('未能调起 App Store');
    }
    try {
      return await completer.future.timeout(const Duration(minutes: 5));
    } on TimeoutException {
      return PayResult.fail('支付结果确认中，请稍后查询订单');
    } finally {
      // 超时后交易仍由常驻监听和服务端补偿处理，但不能让旧 Completer 污染下一笔购买
      if (identical(_applePayResult, completer)) _applePayResult = null;
    }
  }

  Future<void> _listenToPurchaseUpdated(
      List<PurchaseDetails> purchaseDetailsList) async {
    for (final details in purchaseDetailsList) {
      final purchase = details as AppStorePurchaseDetails;
      switch (purchase.status) {
        case PurchaseStatus.pending:
          continue; // 家长批准、扣款确认中：保留未完成交易
        case PurchaseStatus.canceled:
        case PurchaseStatus.error:
          if (purchase.pendingCompletePurchase) {
            await _iap.completePurchase(purchase);
          }
          await pendingIapOrderStore.remove(purchase.productID);
          _completeApplePay(PayResult.fail('取消/购买失败'));
          continue;
        case PurchaseStatus.purchased:
        case PurchaseStatus.restored:
          final orderId = await pendingIapOrderStore.read(purchase.productID);
          if (orderId == null) {
            reportError('iap_order_missing', purchase.productID, null);
            continue; // 不 finish，保留交易等待人工/下次启动补偿
          }
          // 服务端验签 + 幂等发货必须在 completePurchase 之前成功
          final delivered = await paymentApi.verifyAndDeliver(
            orderId: orderId,
            verificationData: purchase.verificationData.serverVerificationData,
          );
          if (!delivered) {
            _completeApplePay(PayResult.fail('验单未完成，请稍后查询订单'));
            continue; // 不 finish，purchaseStream 下次可重新投递
          }
          if (purchase.pendingCompletePurchase) {
            await _iap.completePurchase(purchase);
          }
          await pendingIapOrderStore.remove(purchase.productID);
          _completeApplePay(PayResult.ok(purchase));
      }
    }
  }

  void _completeApplePay(PayResult<AppStorePurchaseDetails> result) {
    if (_applePayResult?.isCompleted == false) _applePayResult!.complete(result);
    _applePayResult = null;
  }

  Future<void> disposeInAppPurchase() async {
    await _purchaseSubscription?.cancel();
    _purchaseSubscription = null;
    _iapInitialized = false;
  }
}

/// 自定义 SKPaymentQueueDelegateWrapper：
/// shouldContinueTransaction → true；shouldShowPriceConsent → false（此处略）
```

这里还是用 Completer 挂起。微信是订阅推送，支付宝是 pay 返回 Map，IAP 是交易流推送，三个渠道的异步形态差得挺远，封装完业务侧统一 `await manager.xxxPay(...)` 就行。不同之处在于 IAP 的交易监听要跟着支付管理器常驻，而且每次事件里的更新都要遍历处理完，别在发起购买前把旧监听取消再重建，否则容易漏掉上个会话留下的未完成交易。

调用 `completePurchase` 代表业务侧已经验证并处理完这次购买，并不是简单的释放队列。一定要等服务端验签并完成幂等发货之后，再去对 `pendingCompletePurchase` 执行完成。如果验单超时或者发货失败，就留着这笔未完成交易，等 App 下次启动继续接收。要是客户端一直没回来，服务端还能靠 Notifications V2 和主动查询补上（见第 6 节）。

#### 商品 ID 与包名绑定

IAP 的 Product ID 只在单个 App 内唯一，并不是全局唯一，两个不同的 App 都能叫 `coin_6`。多个 App 或多 flavor 共用同一套服务端时，光靠商品 ID 服务端分辨不出归属。该项目是在查询和购买前，把包名拼在业务商品 ID 前面。

```dart
// 商品 ID 规则：包名.业务商品ID，形如 com.example.app.goods_1001
final appleProductId = '${packageName}.${product.id}';
final res = await PaymentManager().applePay(
    productId: appleProductId, orderId: orderId);
// PaymentManager 已在 completePurchase 前完成服务端验签与幂等发货；
// 这里只按 res 更新 UI，超时则查询业务订单状态，不能重复发货。
```

拼上包名后，业务商品和 IAP 商品就能一一对应上。服务端拿到验证结果里的 productID 也能直接反查归属，看 App Store Connect 后台的商品列表也更直观。

#### 商品类型

| 类型 | 说明 | 示例 | finishTransaction |
|------|------|------|-------------------|
| Consumable（消耗型） | 一次性消耗 | 金币、钻石 | 必须调用 |
| Non-Consumable（非消耗型） | 永久拥有 | 去广告、高级功能 | 必须调用 |
| Auto-Renewable Subscription（自动续期订阅） | 定期扣款 | 会员月卡 | 必须调用 |
| Non-Renewing Subscription（非续期订阅） | 固定期限 | 季度会员 | 必须调用 |

#### 恢复购买

[iOS] 非消耗型商品和订阅必须提供恢复购买入口，方便用户换设备或重装 App 后找回已购内容。

```dart
Future<void> restorePurchases() async {
  await _iap.restorePurchases();
  // purchaseStream 会收到 status = PurchaseStatus.restored 的交易
}
```

不提供恢复购买会被拒审。

#### 出海 Android：Google Play Billing（与 IAP 成对的存在）

[iOS] 走 IAP，出海 Android 对应的是 Google Play Billing，底层逻辑同样是平台抽成、服务端验证和幂等发货。Flutter 这边直接用 `in_app_purchase` 同一个包就行，它已经把双端抽象好了，Play Billing 只是它在 Android 上的实现，客户端代码大多能复用，差别主要落在服务端。

| 维度 | App Store（IAP） | Google Play Billing |
|------|-----------------|---------------------|
| 验证凭据 | 签名交易（JWS）/ Server API | `purchaseToken` + Google Play Developer API |
| 异步通知 | App Store Server Notifications V2 | Real-Time Developer Notifications（RTDN，Pub/Sub） |
| 服务端官方库 | App Store Server Library | Google Play Developer API 客户端 |

IAP 那套约束在这里照样适用，比如给 `purchaseToken` 建唯一索引做幂等，让 RTDN 和主动查询互相补偿，以及把客户端确认（`completePurchase`）放到服务端发货成功之后。Play Billing 的 SKU 和订阅配置要在 Play Console 里维护，测试得用 License Tester 账号，沙盒跟生产之间的行为差异在出海项目里挺容易踩坑。没有 Google 服务的国内分发渠道还是走前面的微信和支付宝，两套方案并存时用 flavor 隔离。

---

### 4. 支付回调的幂等性与客户端订单状态机

#### 为什么幂等性是支付的生命线？

所有支付平台都会重复推送回调，这本来就是正常机制，常见原因有三个。

1. 网络超时，支付平台不知道你收没收到回调，就重试
2. 服务端响应慢，支付平台超时重试
3. 分布式系统里消息重复本来就是常态

回调处理如果没做幂等，同一笔付款就可能被执行多次，出现付一次钱到两次账的事故。

#### 幂等性实现方案

```dart
// 服务端幂等处理伪代码
class PaymentCallbackHandler {
  Future<CallbackResult> handleWeChatCallback(Map<String, dynamic> data) async {
    // 1. 验签（防止伪造回调）
    if (!_verifySign(data)) {
      return CallbackResult.fail('Invalid sign');
    }

    // 2. 幂等检查：用 out_trade_no 作为幂等键
    final orderId = data['out_trade_no'] as String;
    final existingOrder = await _orderRepository.findById(orderId);

    if (existingOrder?.status == OrderStatus.paid) {
      // 已处理过，直接返回成功（让支付平台停止重试）
      return CallbackResult.success('Already processed');
    }

    // 3. 事务内更新状态（防止并发重复处理）
    await _db.transaction(() async {
      // 乐观锁或唯一索引保证并发安全
      final updated = await _orderRepository.tryUpdateStatus(
        orderId: orderId,
        fromStatus: OrderStatus.pending,
        toStatus: OrderStatus.paid,
        transactionId: data['transaction_id'],
      );
      if (updated) {
        await _deliveryService.deliver(orderId); // 发货
      }
    });

    return CallbackResult.success('OK');
  }
}
```

这里有几个设计取舍值得留意。
- 幂等键用订单号，不用支付平台的 transaction_id（同一订单可能产生多笔交易，比如支付失败后重新支付）
- 并发安全靠乐观锁（CAS）或者数据库唯一索引
- 已经处理过的也照样返回成功，让支付平台别再重试

#### 客户端订单状态机：创建 → 支付 → 轮询 → 取消关单

幂等主要靠服务端保证，但防掉单有一半得靠客户端的订单状态机。拿该项目里“余额 + 支付宝”的组合支付链路来举例。

```
用户点击购买 → PayPasswordDialog 输入支付密码（校验余额部分）
  → orderCreate 创建订单（balancePayAmount + thirdPartyPayAmount 拆分）
  → pay 换取支付凭证（支付宝返回 paymentData 加签订单串）
  → 调起支付宝 SDK，按 resultStatus 分流：
       ├─ 9000 成功 → payStatus 轮询服务端状态
       │               ├─ paid → 成功收尾；paying/pending → 继续轮询/引导去订单列表
       └─ 6001 取消 → orderClose 关单（防僵尸订单）
```

客户端的界面展示全以服务端订单状态机为准。

| 状态 | 含义 | 客户端动作 |
|------|------|------|
| pending | 待支付 | 可继续支付、可取消 |
| paying | 支付中（已调起三方） | 只能轮询等待，禁止再次调起 |
| paid | 已支付 | 成功页、发货 |
| cancelled | 用户已取消 | 回商品页 |
| closed | 已关闭（超时/系统关单） | 提示重新下单 |

下面这段是组合支付场景的真实流程代码（已脱敏）。

```dart
Future<void> onTapBuy() async {
  // 1. 余额部分先验支付密码
  final password = await PayPasswordDialog.show();
  if (password == null || password.trim().isEmpty) return;
  payData['payPassword'] = password.trim();

  // 2. 创建订单：金额拆分由服务端复核，客户端只上报选择
  final createRes = await api.orderCreate(data: {
    'productId': product.id, 'paymentMethod': 'combined',
    'balancePayAmount': balance, // 余额抵扣部分
    'thirdPartyPayAmount': price - balance, // 三方支付部分
    'thirdPartyType': 'alipay', // 三方通道
  });
  if (createRes.isFailed) return;
  payData['orderId'] = createRes.data.orderId;

  // 3. 换取支付凭证：服务端返回加签订单串 paymentData
  final payRes = await api.pay(data: payData);
  if (payRes.isFailed) return;

  // 4. 调起三方支付；失败时如果是用户主动取消就关单，防僵尸订单
  final res =
      await PaymentManager().aliPay(payOrder: payRes.data.paymentData);
  if (res.isFailed) {
    if (res.code == 6001) orderClose(createRes.data.orderId); // 取消→关单
    return;
  }

  // 5. SDK 说成功 → 仍以服务端订单状态为准
  queryPayStatus(payData);
}

void queryPayStatus(Map<String, dynamic> payData) async {
  // 真正的轮询：秒级间隔、10 次封顶。SDK 回调延迟（微信 1-5s）、
  // 支付宝 8000 处理中，都要靠多轮查询等到 paid；一次网络抖动
  // 就把用户踢去"非成功"弹窗是掉单补偿第一层的常见实现 bug
  for (var attempt = 0; attempt < 10; attempt++) {
    if (attempt > 0) {
      await Future<void>.delayed(const Duration(seconds: 1));
    }
    final res = await api.payStatus(
        queryParameters: {'orderId': payData['orderId']});
    if (res.isSuccess && res.data?.orderStatus == 'paid') {
      nav.pop(true); // 支付成功
      return;
    }
    // paying / pending 都继续等；明确失败态（closed）提前退出
    if (res.isSuccess && res.data?.orderStatus == 'closed') break;
  }
  await OrderResultDialog.show(payData: payData); // 超时仍未成功：引导查订单列表
  nav.pop(true);
}
```

这段代码里藏着三个关键约束。一是用户取消后必须关单，因为同一商品同一用户只能有一笔待支付订单，不关掉的话僵尸单会把后续下单卡死，而且关单接口本身也要做成幂等。二是金额拆分由服务端拍板，客户端上报的 `balancePayAmount` 只算意向，服务端得按真实的余额记录重算，防止参数被篡改。三是 SDK 返回成功后照样要轮询服务端，支付宝的 `8000` 和微信回调延迟都会导致客户端以为付完了、服务端却还没收到通知，这也是第 6 节掉单补偿的第一层。

---

### 5. 服务端验证 vs 客户端验证

| 维度 | 服务端验证 | 客户端验证 |
|------|-----------|-----------|
| 安全性 | 高（私钥不暴露） | 低（可被篡改） |
| 可靠性 | 高（回调可重试） | 低（用户可能关闭 App） |
| 速度 | 要走网络请求 | 本地就能判断 |
| 适用场景 | 所有正式环境 | 只用来提前更新 UI 状态 |

服务端验证才是唯一可信来源，客户端验证拿来提前更新下体验就行，别拿它当发货依据。

#### IAP 服务端验证：优先使用签名交易与 Server API

[iOS] `verifyReceipt` 已经废弃，新系统应该围绕 Apple 签名交易数据、App Store Server API 和 App Store Server Notifications V2 来做校验和对账。

| 数据来源 | 作用 | 服务端关键校验 |
|---------|------|---------------|
| 客户端送验的签名交易/JWS | 用户支付后的低延迟确认 | 签名链、bundleId、productId、environment、transactionId、appAccountToken |
| Notifications V2 | 续期、退款、撤销等异步状态变化 | 验证 signedPayload，按 notificationUUID/transactionId 幂等 |
| App Store Server API | 主动查询交易历史与订阅状态 | 使用服务端 JWT 鉴权，按 transactionId 对账 |

服务端处理大致如下面的伪代码所示，具体类型以 Apple 官方 Server Library 为准。

```python
def verify_and_deliver(signed_transaction, expected_order):
    tx = apple_signed_data_verifier.verify(signed_transaction)
    assert tx.bundle_id == expected_order.bundle_id
    assert tx.product_id == expected_order.product_id
    assert tx.app_account_token == expected_order.user_token

    # transaction_id 建唯一索引；重复送验只返回已有发货结果
    with db.transaction():
        payment = db.get_or_create_by_transaction_id(tx.transaction_id)
        if not payment.delivered:
            deliver_entitlement(expected_order)
            payment.mark_delivered()
    return payment
```

旧版 `in_app_purchase` 的 `serverVerificationData` 拿到的可能还是 Base64 receipt。迁移期兼容老客户端没问题，但新系统别再新增 `verifyReceipt` 调用了。服务端这边把 transactionId 持久化下来，逐步迁到 App Store Server API，等客户端升级后改传 StoreKit 2 的签名交易数据。Sandbox 和 Production 的交易数据、设备 token 以及服务端环境也要明确隔开，靠报错之后再去猜环境终归不是长久之计。

---

### 6. 对账与异常处理

#### 掉单：支付最痛的问题

掉单就是用户钱已经扣了，服务端却没收到回调或者没处理对，导致东西没到账。

常见原因大致有这几种。

| 原因 | 发生场景 | 概率 |
|------|---------|------|
| 回调网络超时 | 服务端响应慢、网络抖动 | 中 |
| App 崩溃 | 支付过程中 App 被 kill | 低 |
| 服务端重启 | 回调到达时服务正在部署 | 低 |
| 数据库死锁 | 高并发时事务冲突 | 低 |

#### 掉单处理方案

方案1 主动查询补偿

App 端在收到 SDK 回调后继续轮询服务端订单状态，按秒级间隔跑 10 次左右，拿到 `paid` 才展示成功。第 4 节的 `queryPayStatus` 就是该项目里的做法，不直接采信客户端回调，把轮询服务端状态机当成更新 UI 的唯一依据。

方案2 服务端定时对账

```
服务端定时任务 → 查询"支付中"状态超过 N 分钟的订单
→ 主动调用支付平台查询 API → 补偿状态
```

```python
# 服务端对账定时任务
def reconcile_unconfirmed_orders():
    # 掉单发生在"已调起三方"之后，按第 4 节状态机就是 paying 态：
    # 用户付了钱、三方已成功，但回调没到，订单卡在 paying。
    # 只扫 pending 会漏掉绝大多数掉单（pending 是还没调起，本就不会付钱）。
    # pending 顺带扫是为了关掉超时未付的僵尸单。
    orders = db.query(
        "SELECT * FROM orders "
        "WHERE status IN ('pending', 'paying') "
        "AND updated_at < NOW() - INTERVAL 5 MINUTE"
    )
    for order in orders:
        # 主动查询微信/支付宝
        result = wechat_client.query_order(order.id)
        if result.trade_state == 'SUCCESS':
            # 补偿发货
            deliver_order(order.id)
        elif result.trade_state in ['CLOSED', 'NOTPAY']:
            # 关闭订单
            close_order(order.id)
```

方案3 处理 IAP 的 finishTransaction 遗留交易

[iOS] 如果 App 在调用 `finishTransaction` 之前崩了，这笔交易会留在未完成队列里，下次启动时 `purchaseStream` 还会再次推出来。不处理的话用户就没法继续买东西了。第 3 节把监听放进支付管理类的初始化阶段，没有跟着单次购买动作去创建，就是为了在启动时接住这些遗留交易。只要服务端按 transactionId 做好幂等，客户端重复送验也只会发一次货。

#### 重复支付

重复支付通常发生在两种情况下，要么是用户付完款但 App 没收到回调又点了一次，要么是网络延迟导致重复提交。

防重复支付一般从三处入手。
- 创建订单时加唯一约束，同一商品同一用户只能有一笔待支付订单
- App 端的支付按钮加防重复点击（debounce）
- 服务端创建订单前查一下有没有同商品的待支付订单

---

## 常见坑

### 坑1：微信支付回调不是实时的

微信支付回调可能延迟 1-5 秒。App 端收到支付结果回调之后，不能直接信客户端的结果，得服务端回调说了算。客户端回调只用来更新 UI。

### 坑2：支付宝沙盒环境

支付宝沙盒环境和生产环境的 API 域名不一样，SDK 初始化参数也不一样。上线前一定要确认切到了生产环境，不然生产用户付不了款。

### 坑3：IAP 沙盒测试账号

[iOS] IAP 沙盒测试必须用 App Store Connect 里创建的沙盒测试账号，不能拿真实 Apple ID 测。沙盒账号支付不会真扣款，但交易流程跟生产环境是一样的。注意沙盒账号创建完得等一段时间才能用。

### 坑4：IAP 订阅续期验证

[iOS] 自动续期订阅的验证比一次性购买复杂得多。每次续期都会产生一个新的 transaction，服务端得通过 Apple Server-to-Server Notification V2 接收续期、取消、退款这些事件，不能只靠客户端验证。

### 坑5：Android 回调 Activity 被回收

[Android] 跳去微信 App 之后，如果用户在微信里停留太久，原 App 进程可能会被系统回收，回调链路看起来就断了。fluwx 提供了两层补偿，冷启动回跳时由插件 manifest 里的 `activity-alias` 重新接住回调，等 Dart 侧订阅注册好再调 `attemptToResumeMsgFromWx()` 把暂存消息补投一次。但补偿也不能保证百分之百成功，最终还是得靠轮询服务端订单状态来确认。

### 坑6：iOS 裁剪 no_pay 后调微信支付会静默失败 [iOS]

fork fluwx 切到 `no_pay` 子模块后，`pay()` 不会抛异常，也不会回调错误，因为原生支付代码在预处理阶段就已经被 `NO_PAY=1` 剔除了。这本来就是编译期裁剪要达到的效果，但也要求业务层必须同步下线微信入口，否则线上用户点支付按钮毫无反应，直接就变成客诉了。渠道开关最好由服务端下发，或者做成按平台编译的配置，别全靠客户端硬编码，一旦漏删就会出问题。

### 坑7：插件自动生成的 wxapi 与手写 wxapi 冲突 [Android]

fluwx 通过 `activity-alias` 在宿主包名下自动生成了 `wxapi.WXEntryActivity` 和 `wxapi.WXPayEntryActivity`。从手写方案迁过来时如果忘删旧的 Activity，就会出现两个同名入口，编译时可能直接报 duplicate class，就算勉强编过，微信跳回哪一份也没法确定，插件大概率收不到回调。迁到 fluwx 之后记得把之前手写的 wxapi 代码全删干净。

### 坑8：支付回调依赖 App 存活，必须靠服务端对账兜底 [双端]

微信 WeChatPaymentResponse、支付宝 resultStatus 和 IAP purchaseStream 都依赖 App 进程还活着、回跳和监听链路没断。用户付完款直接杀掉 App、手机关机或者回跳失败，客户端可能再也收不到结果。所以客户端回调只管低延迟刷新 UI，资金准确性必须靠支付平台异步通知、App Store Server Notifications V2 和服务端主动对账（见第 6 节）。客户端轮询只用来优化体验，不能当成 correctness 的依据。

---

## 面试追问

### 支付掉单怎么处理？

掉单就是用户付了钱，服务端没收到回调。工程上通常靠三层叠加处理。第一层是 App 端轮询补偿，支付完成后主动查服务端订单状态。第二层是服务端定时对账，定期扫“支付中”且超时的订单，主动调支付平台查询 API。第三层是支付平台自身的回调重试，前提是回调接口必须幂等，重复推送不会重复发货。重点在于多条路径互相补位，不能只押注一条通道。

### IAP 审核要注意什么？

[iOS] 审核主要卡五件事。虚拟商品必须走 IAP，不能接第三方支付。非消耗型商品和订阅必须提供恢复购买。价格展示得跟 App Store 一致，不能露出其他支付方式的价格。也不能引导用户去网页付钱绕过 IAP。另外 IAP 商品价格只能选 Apple 给出的档位，开发者没法自定义精确价格。

### 微信支付和支付宝支付的技术差异是什么？

微信支付必须跳到微信 App。[iOS] 依赖 Universal Link 回跳，[Android] 回跳入口必须是 `包名.wxapi.WXPayEntryActivity`，用 fluwx 这类插件时这个入口会通过 `activity-alias` + `${applicationId}` 占位符自动生成，宿主别手写免得冲突。支付宝这边由 SDK 自己判断有没有装客户端，没装就走内置 H5 收银台，[iOS] 回调靠的是 URL Scheme。两者的客户端结果都只用来更新 UI，发货一律看服务端异步通知。封装上都可以套一层 Completer 挂起，调起时返回挂起的 Future，回调到达再 complete，对外暴露统一的 `await` 接口。

### iOS 上为什么你们的 App 没有微信支付？怎么做到的？

[iOS] Apple 审核指南 3.1.1 规定虚拟商品必须走 IAP，包里只要带着第三方支付能力就有拒审风险，所以我们在 iOS 下线了微信支付。光隐藏入口还不够，需要 fork fluwx，把 podspec 子模块强制切到 `no_pay`，换成微信官方裁剪版 SDK `OpenWeChatSDKNoPay`，再靠 `NO_PAY=1` 预处理宏在编译期剔除插件原生支付代码，这样比运行时隐藏稳妥得多，登录和分享也不受影响。配套要把业务层支付方式枚举里的 wechat 项下线，iOS 渠道只保留 IAP 和余额/组合支付，同时记住 no_pay 下调 `pay()` 会静默失败，渠道开关得跟着服务端配置联动。代价是以后不好直接跟着社区升级，改动点要用注释和 fork 文档记下来，能提 PR 还是优先提 PR。

### 如何保证支付回调的幂等性？

幂等键选订单号，回调进来查一遍订单状态，已经付过了就直接返回成功。并发安全靠数据库事务配合乐观锁（CAS）或者唯一索引。处理过的订单照样返回成功，避免支付平台一直重试。回调里别做非幂等操作（比如直接加余额），统一走状态机流转。

### 设计一个支持多支付渠道的支付架构，如何处理掉单、对账、幂等？

1. 统一抽象层。定一个 `PaymentService` 接口，每个渠道一个实现（WeChatPayService、AlipayService、IAPService），统一返回 `PaymentResult`。
2. 状态机。订单状态只允许单向流转 `pending → paying → paid → delivered`，每次变更都写事件日志。
3. 幂等键。拿订单号作幂等键，配合数据库唯一索引和 CAS 保证并发安全。
4. 掉单补偿。客户端轮询（秒级）、服务端定时对账（分钟级）和支付平台回调重试（平台级）三层配合。
5. 对账系统。每天做 T+1 对账，拉取支付平台结算文件跟服务端订单逐笔核对，差异单标成异常等人工处理。
6. IAP 特殊处理。finishTransaction 必须放在服务端验证之后再调，没 finish 的交易会在 App 重启后再次推送，监听逻辑要能接住。

---

## 参考资源

- [微信支付开发文档](https://pay.weixin.qq.com/wiki/doc/apiv3/wxpay/pages/index.shtml)
- [支付宝开放平台](https://opendocs.alipay.com/open/204)
- [Apple In-App Purchase 官方文档](https://developer.apple.com/documentation/storekit/in-app_purchase)
- [in_app_purchase Flutter 插件](https://pub.dev/packages/in_app_purchase)
- [fluwx（微信 SDK Flutter 封装）](https://pub.dev/packages/fluwx)
- [tobias（支付宝 SDK Flutter 封装）](https://pub.dev/packages/tobias)
- [OpenWeChatSDKNoPay 微信官方裁剪版 SDK（CocoaPods）](https://cocoapods.org/pods/OpenWeChatSDKNoPay)
- [Apple Server-to-Server Notifications V2](https://developer.apple.com/documentation/appstoreservernotifications)
- [App Store Server API](https://developer.apple.com/documentation/appstoreserverapi)
- [Apple verifyReceipt 迁移说明](https://developer.apple.com/documentation/appstorereceipts)
