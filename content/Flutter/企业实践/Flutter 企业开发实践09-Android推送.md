---
title: Flutter 企业开发实践09-Android推送
date: 2026-05-18
tags: [Flutter, 面试, 架构, 推送, 厂商通道, 透传消息, 离线推送, JPush, 极光]
---

# Android 推送

> 在国内 Android 环境里，做推送远不只是加个 SDK。厂商通道常被当成必选项，但实际项目里未必家家都得接。文章会谈到推送选型、厂商通道接入、消息类型设计、通知点击路由，以及 Flutter 侧封装。中间还会拿一个上线半年的 Flutter 混合开发项目做例子（下文简称该项目），它的 Android 端只走极光长连接，没有接任何厂商通道，刚好用来看看这个取舍怎么权衡。

---

## 概述：Android 推送解决什么问题？

推送是 App 主动触达用户的主要渠道，但国内 Android 环境用不了 Google Play Services，FCM（Firebase Cloud Messaging）基本派不上用场。App 进程被系统杀掉后，自建长连接跟着断开，背后要是没有厂商通道支撑，离线到达率可能连 30% 都不到。

实际做下来，通常会遇到这几层限制。

1. 国内 Android 没有 FCM，指望不上统一推送
2. 国产 ROM 清后台很激进，自建长连接说断就断
3. 各厂商自己维护推送通道，离线到达率最高，但接入和维护成本也高
4. 各家 API 互不兼容，往往需要一层聚合统一管理
5. 工信部和应用商店有合规要求，推送 SDK 得等用户同意隐私政策后才能初始化

---

## 核心内容

### 1. 推送架构：厂商通道 vs 第三方聚合

#### 厂商通道到底解决了什么？

[Android] 国产 ROM（华为 EMUI/HarmonyOS、小米 MIUI、OPPO ColorOS、vivo OriginOS、魅族 Flyme）都有自己的系统级推送服务，跑在系统进程里，不受 App 进程保活的影响。

- 进程被杀照样能送到，消息由系统服务收下，再唤起 App 或者直接弹出通知
- App 不用自己挂长连接，连接统一交给厂商服务维护，更省电省内存
- 不同方案的离线到达率差距很大

| 方案 | 在线到达率 | 离线到达率 | 说明 |
|------|-----------|-----------|------|
| 自建长连接（WebSocket/MQTT） | 90%+ | <30% | 进程被杀即失效 |
| 第三方聚合（极光/个推） | 90%+ | 50-70% | 依赖自建通道+厂商通道混合 |
| 厂商通道直连 | 95%+ | 90%+ | 系统级保障 |

不接厂商通道的代价也很直接。用户锁屏后 App 进程被系统杀掉，自建长连接断开，消息只能靠聚合服务商自己的通道和系统勉强送达，离线到达率会掉得很明显。社交、IM、交易类 App 承受不了这个损失，运营促活类 App 则未必需要为此投入太多成本。

#### 真实案例：一个上线半年的项目为什么"敢"不接厂商通道

该项目的 Android 端只集成了极光 JPush（jpush_flutter 3.3.9，iOS 侧 Pods 为 JPush 5.9.0 + JCore 5.4.0），没有接任何厂商通道，全量消息走极光自有长连接。这是团队权衡成本后做的取舍。

| 权衡维度 | 分析 |
|---------|------|
| 集成成本 | 华为、小米、OPPO、vivo 每家都得注册开发者账号、建应用、配签名指纹；OPPO 和 vivo 还要软著审核；聚合 SDK 里得一家家打开开关、一家家回归，第一次接至少花 1-2 周 |
| 维护成本 | 厂商 SDK 版本发得勤，插件要跟着升，后台配置（像华为的 agconnect-services.json）每年还得更新，审核流程也要重走，这些都算长期"税" |
| 到达率收益 | 厂商通道主要提的是**离线到达率**。该项目是内容运营型 App，不是 IM，推送以每天低频促活为主，没有一条"必须秒到"的消息；从在线时长和推送频率看，长连接在线的那段时间已经覆盖了大部分推送窗口 |
| 双端一致性 | iOS 本来就只能走 APNs，压根没有"厂商通道"可接；双端统一用极光，后台一套、报表一份、服务端 API 一套 |

最终团队选的是拿部分离线到达率换零厂商维护成本。上线半年下来表现比较稳定。以后如果推送变成 IM、交易这类关键链路，厂商通道依然可以在聚合 SDK 里逐个打开，这是选用聚合层带来的余地。

#### 决策框架：要不要接厂商通道？

评估要不要接厂商通道时，可以按下面五个维度过一遍。

1. 看推送在业务里的分量，IM、交易、告警这类消息本身就是业务的场景必须接，运营促活类消息晚到也影响不大，可以缓一缓甚至不接
2. 看对离线到达率的容忍度，50-70% 能接受的话聚合通道就够用，要求 90%+ 就得上厂商通道
3. 看团队人力和工期，人手少且首版赶进度时，通常用聚合通道上线，厂商通道放到二期
4. 看资质是否齐全，软著或企业开发者账号还没办下来时，OPPO 和 vivo 会卡在审核环节，暂时只能走聚合通道
5. 看后续扩展空间，选极光、个推这类聚合 SDK 时确认它支持之后按需增量开启厂商通道

> 厂商通道解决的只是进程被杀后还能把消息送到，推送内容差或者发得太频繁，通道再强也无济于事。想清楚推什么、推给谁，比选通道更重要。

#### 第三方聚合的价值

极光（JPush）、个推、信鸽这类第三方推送服务，作用是把各家厂商接口收成一层统一接入层。

```
┌──────────┐
│  你的服务端  │
└─────┬─────┘
      │ 统一 API
┌─────▼─────┐
│  聚合 SDK  │  ← 极光/个推
├─────┬─────┤
│ 华为 │ 小米 │ OPPO │ vivo │ 自建通道 │
└─────┴─────┘
```

集成一次就能自动路由到对应的厂商通道，省掉了分别对接的麻烦。代价是多了一层 SDK 依赖，厂商通道版本跟进可能滞后一些，另外还要接受聚合服务商本身的商业限制。

#### 选型决策

| 场景 | 推荐方案 | 原因 |
|------|---------|------|
| 社交、IM、交易类，推送是核心功能 | 厂商通道直连（或聚合 + 全量厂商通道） | 到达率和时效性要求高 |
| 运营促活类 App，团队小、工期紧 | 聚合通道先行，不接厂商通道 | 离线到达率的损失可以接受，厂商维护成本为零（真实项目采用） |
| 团队不到 5 人，要快速上线 | 第三方聚合 | 接入成本最低 |
| 大型 App，多条业务线 | 自建聚合服务端 + 厂商通道 | 完全可控，服务端统一路由 |

---

### 2. 华为/小米/OPPO/vivo 厂商通道接入要点

#### 共同流程

几家厂商的接入步骤大同小异。

1. 注册开发者账号并创建应用，拿到 AppID/AppKey/ClientSecret
2. 集成客户端 SDK，获取 PushToken 并上报服务端
3. 服务端对接推送 API，按 Token 或主题下发消息
4. 处理推送回调，完成通知展示和点击跳转

#### 各厂商差异对比

| 维度 | 华为 Push | 小米 Push | OPPO Push | vivo Push |
|------|----------|----------|----------|----------|
| 接入门槛 | 得做华为开发者认证 | 个人就能开 | 要软著审核 | 要软著审核 |
| SDK 体积 | ~1.5MB | ~800KB | ~600KB | ~700KB |
| 通知 vs 透传 | 都支持 | 都支持 | 仅通知栏消息 | 都支持 |
| 主题推送 | 支持 | 支持 | 不支持 | 支持 |
| 内测/审核 | 要申请审核 | 不用 | 要申请 | 要申请 |
| HarmonyOS 适配 | HMS Core Push | - | - | - |

#### 关键接入坑

华为 HMS [Android]
- 必须放置 `agconnect-services.json` 配置文件，放错位置会编译报错，而且报错信息并不直观
- 设备需要安装 HMS Core（apk），部分老机型没有预装，得引导用户补装
- Debug 签名和 Release 签名对应的 ClientSecret 不同，切换构建环境时容易遗漏
- 审核周期大概 1-3 个工作日

小米 Push [Android]
- 支持透传消息，但 MIUI 12+ 限制后台启动 Activity
- 卸载重装后 `regId` 会变化，服务端需要同步更新
- 国际版小米手机无法使用小米推送

OPPO Push [Android]
- 不支持透传消息，仅能发送通知栏消息，这是接入时最需要注意的限制
- 平台审核要求提交软著
- 通知渠道得提前建好，否则低重要性级别的通知可能直接不显示

vivo Push [Android]
- 同样需要软著审核
- `regId` 长度不固定，建表设计字段时别把长度卡死
- 落地页类名需要在 vivo 平台注册，否则点击通知无法跳转

---

### 3. 透传消息 vs 通知栏消息

这两种消息类型决定了客户端能控制到什么程度，也是推送方案里最常见的分叉。

#### 通知栏消息（Notification Message）

```
服务端 → 厂商推送服务 → 系统直接展示通知 → 用户点击 → 唤起 App
```

- 通知由系统直接展示，App 不需要处于运行状态
- 消息体格式固定，包含 `title` + `content` + `clickAction`
- App 进程可能并未启动，用户点击通知后才会被唤起
- 适合运营推送、公告和活动通知

#### 透传消息（Data Message / Silent Message）

```
服务端 → 厂商推送服务 → App 接收数据 → App 自己决定要不要展示通知
```

- App 需要有活跃进程，或者依靠厂商 SDK 的 Receiver 接收
- 消息体格式自定义，展示逻辑由 App 自己决定
- 可以用于前端数据处理、静默同步、自定义通知样式和 IM 消息聚合
- OPPO 不支持透传，做多厂商方案时得单独处理

#### 架构决策：怎么选？

| 需求 | 选择 | 原因 |
|------|------|------|
| 纯运营推送，到达率优先 | 通知栏消息 | 离线也能送达 |
| IM 消息，需要前端处理后再展示 | 透传消息 | 需要前端聚合、去重、自己画 UI |
| 两者都有 | 混合方案 | 透传优先，离线 fallback 到通知栏 |

混合方案通常按在线状态切换。

```
App 在线 → 透传消息 → 前端处理 → 自定义通知
App 离线 → 通知栏消息 → 用户点击 → 进入对应页面
```

前提是服务端能感知 App 的在线状态，在线走透传，离线走通知栏。IM 类 App 基本都采用这种组合。

---

### 4. 离线推送与点击跳转

#### 离线推送的流程

[Android] 离线推送的完整链路如下。

```
1. App 运行时获取 PushToken，上报服务端
2. App 进程被杀
3. 服务端检测到 App 离线（WebSocket 断开 / 心跳超时）
4. 服务端改走厂商通道发送通知栏消息
5. 厂商系统服务接收消息，展示通知
6. 用户点击通知 → 系统拉起 App（通过 Intent）
7. App 在启动路径中解析 Intent，跳转到目标页面
```

#### 点击跳转的实现：extras 协议解析 + type 分发 + 混合栈范式

下面是该项目的实现（极光 jpush_flutter + flutter_boost 混合栈）。通知里的业务参数由服务端写进 extras，客户端在点击回调里解析成 `PushModel`。

```dart
/// 通知 extras 中的业务协议模型（服务端与客户端共同维护的跳转协议）
class PushModel {
  String? type;      // 跳转类型编号：1/3/8 切 tab、2 直播 H5、4~14 各业务页、99 任意 H5
  String? momentId;  // type=11 时：内容详情 id
  String? orderType; // type=12 时：订单频道
  String? jumpUrl;   // type=99 时：任意 H5 落地页地址

  factory PushModel.fromJson(Map<dynamic, dynamic> json) => PushModel(
      type: json["type"], jumpUrl: json["jumpUrl"],
      momentId: json['momentId'], orderType: json['orderType']);
  PushModel({this.type, this.momentId, this.orderType, this.jumpUrl});
}
```

第一步是解析 extras，Android 和 iOS 的结构不同。

[Android] 极光把通知的附加字段放在 `extras['cn.jpush.android.EXTRA']` 里，取决于下发方式，它可能是 JSON 字符串，也可能是 Map。[iOS] 点击回调直接带出 userInfo，根节点就是业务字段。

```dart
static void _handlerPushMsg(Map<String, dynamic> message) async {
  // 守卫 1：未登录不跳，避免把用户"闪送"到登录页背后的业务页
  if (User.isLogin == false) return;

  // 守卫 2：登录/引导流程中不跳（登录页/验证码/注册/忘记密码/引导容器）
  final topName = BoostNavigator.instance.getTopPageInfo()?.pageName ?? '';
  const loginFlow = [RouteConfigKey.baseMain, RouteConfigKey.loginPage,
    RouteConfigKey.loginCode, RouteConfigKey.forterPassword, RouteConfigKey.registration];
  if (loginFlow.contains(topName)) return;

  // extras 解析：双端结构差异在这里消化
  try {
    dynamic extra;
    if (Platform.isAndroid) {
      final extras = message['extras'];
      if (extras is! Map) return;
      extra = extras['cn.jpush.android.EXTRA'];
      if (extra is String) extra = jsonDecode(extra);
    } else {
      extra = message; // iOS：根节点即业务字段
    }
    if (extra is! Map) return;
    pushModel = PushModel.fromJson(extra);
  } on FormatException {
    PushMonitor.reportInvalidPayload(message); // 非法 JSON 拒绝执行并上报
    return;
  }

  // 混合栈跳转范式：先回到主页容器，再 push 目标页
  if (topName != RouteConfigKey.baseTabBar) {
    BoostNavigator.instance.popUntil(route: RouteConfigKey.baseTabBar);
    await Future.delayed(const Duration(milliseconds: 200)); // 等 pop 动画收尾
  }
  jumpTo();
}
```

第二步是根据 type 分发到对应页面。

`jumpTo` 用一个 switch 集中管理跳转目标，运营在后台配置 type 编号就能生效。

```dart
static void jumpTo() async {
  if (pushModel == null) return;
  if (User.isLogin == false) return;

  final pushType = pushModel?.type ?? '';
  switch (pushType) {
    case "1":
    case "3":
    case "8":
      // 运营位类：只切 tab，不新开页面
      BaseTabBarController.to?.goToByTitle("探索");
      break;
    case "2":
      // 直播开播提醒：跳 H5 直播页
      BoostNavigator.instance.push(RouteConfigKey.uniWebView, arguments: {"url": "${HttpDefine.h5BaseUrl}/open-live"});
      break;
    case "4":
    case "5":
    case "6":
    case "7":
    case "9":
    case "10":
    case "14":
      // 各类业务详情页（粉丝中心/收益明细/提现明细/会员中心/消息中心/虚拟物品记录…）
      BoostNavigator.instance.push(_routeForType(pushType));
      break;
    case "11":
      // 内容被评论：先按 momentId 拉详情（目标可能已删除），成功后再跳
      final res = await ApiClientExt.requestAction(/* getMomentDetail */);
      if (res.isFailed || res.data == null) { pushModel = null; return; }
      BoostNavigator.instance.push(RouteConfigKey.momentsDetail, arguments: {"data": res.data});
      break;
    case "12":
      // 订单同步：按 orderType 跳对应频道的订单页
      if (pushModel?.orderType == "1") {
        BoostNavigator.instance.push(RouteConfigKey.orderPageA);
      } else if (pushModel?.orderType == "2") {
        BoostNavigator.instance.push(RouteConfigKey.orderPageB);
      }
      break;
    case "99":
      // H5 落地页也是外部输入：仅允许 HTTPS + 可信域名
      final uri = _trustedCampaignUri(pushModel?.jumpUrl);
      if (uri == null) {
        PushMonitor.reportRejectedUrl(pushModel?.jumpUrl);
        pushModel = null;
        return;
      }
      BoostNavigator.instance.push(
          RouteConfigKey.uniWebView, arguments: {"url": uri.toString()});
      break;
  }
  pushModel = null; // 一次性消费，防止重复触发
}

Uri? _trustedCampaignUri(String? raw) {
  final uri = Uri.tryParse(raw ?? '');
  const allowedHosts = {'www.example.com', 'campaign.example.com'};
  if (uri == null || uri.scheme != 'https' || !allowedHosts.contains(uri.host)) {
    return null;
  }
  return uri;
}
```

这套分发设计考虑了下面几点。

| 设计点 | 动机 |
|--------|------|
| 用 type 编号，不用 URI Scheme | 运营后台配置简单，客户端一个 switch 就能管住；H5 只收 HTTPS + 域名白名单；消费完置空，防重复触发 |
| 守卫条件（未登录、登录流程里不跳） | 推送可能落在任何栈状态上，不加守卫就会出现"登录页上叠着业务页"这种怪栈 |
| 先 popUntil 回主页再 push | flutter_boost 混合栈下这样返回键语义才对，从目标页返回一定回主页，不会随机落到别的页面 |

#### 关键坑：冷启动 vs 热启动

- 冷启动（App 未运行）时，点击数据挂在启动参数里（[iOS] launchOptions、[Android] 启动 Intent），此时 Flutter 的 `addEventHandler` 还没注册，收不到回调
- 热启动（App 在后台）时，点击通知走 `onOpenNotification` 回调正常消费。两条链路都得接住，不然冷启动点通知会没反应，而测试阶段又很容易只测热启动
- 该项目的做法是在推送初始化末尾主动调一次 `_getLaunchData()`，通过自建 MethodChannel 从原生侧拉取启动参数（[Android] 解析 `JMessageExtra → n_extras`，[iOS] 解析 `UIApplicationLaunchOptionsRemoteNotificationKey`），再把得到的 PushModel 送进同一个 jumpTo 分发，让冷热启动行为保持一致（双端实现见 10-iOS推送篇第 6 节）

---

### 5. 推送到达率统计与优化

#### 到达率统计为什么这么难？

推送链路环节多，中间每一层都可能丢消息。

```
服务端发送 → 聚合平台 → 厂商推送服务 → 系统通知展示 → 用户看到
     ↓            ↓             ↓              ↓
   超时/限流    路由失败     Token失效/限频   通知折叠/静默
```

不同环节所说的到达，口径并不一样。
- 服务端到达率指聚合平台或厂商 API 返回成功，通常在 99%+
- 设备到达率指设备 SDK 收到回调，视厂商通道情况在 70-90%
- 展示到达率指通知真正出现在通知栏里，受折叠规则和静默时段影响
- 用户感知到达率指用户确实看到通知，这个指标没法精确统计

#### 统计方案设计

```dart
/// 推送事件上报模型
class PushEvent {
  final String messageId;
  final PushEventStage stage;
  final DateTime timestamp;
  final String? channel; // huawei, xiaomi, oppo, vivo, custom
  final String? error;

  PushEvent({
    required this.messageId,
    required this.stage,
    required this.timestamp,
    this.channel,
    this.error,
  });
}

/// 事件阶段
enum PushEventStage {
  serverSent,      // 服务端已发送
  deviceReceived,  // 设备收到
  notificationShown, // 通知已展示
  userClicked,     // 用户点击
}
```

统计时可以盯住下面四个指标。

| 指标 | 计算方式 | 目标值 |
|------|---------|--------|
| 到达率 | deviceReceived / serverSent | >85% |
| 展示率 | notificationShown / deviceReceived | >90% |
| 点击率 | userClicked / notificationShown | 业务相关 |
| 端到端到达率 | notificationShown / serverSent | >75% |

#### 优化手段

1. 每次启动刷新并上报 PushToken，过期 Token 是拉低到达率的主要原因
2. [Android] 建高重要级别的通知渠道，减少被系统折叠的概率
3. App 在线时，如果厂商通道发送失败就 fallback 到自建通道
4. 控制推送频率，避免触发厂商限流导致批量丢弃
5. 把短时间内的多条推送合并成一条，免得在通知栏里折叠

---

### 6. Flutter 侧插件封装：以 JPushManager 为例

封装的目的是屏蔽底层差异，让业务层不用关心当前走的是哪个通道。实际项目里也未必非得上来就写一套 PushService 接口和多个实现。该项目直接在极光官方插件 jpush_flutter（3.3.9）外面包了一个两百多行的 JPushManager 单例，把初始化、权限、回调流、registrationId 上报和点击路由分发都收在同一个文件里。业务层只和 JPushManager 打交道，真要替换推送服务商时，改动基本局限在这一处（跨平台抽象接口见 10-iOS推送篇第 5 节）。

#### setup：appKey 由 Dart 传入，原生零配置

jpush_flutter 支持在 Dart 侧调用 `setup` 时直接传入 appKey，原生工程不用改动 manifest 或 plist，第三方参数也能集中放到一个配置类里维护，避免双端各写一份。

```dart
/// 第三方参数集中配置（真实值在工程中维护，此处为占位）
class ThirdPartyConfig {
  static const jPushAppKey = "jpushAppKey";
}

class JPushManager {
  static late JPushFlutterInterface jPush;

  static Future<bool> setupJPush() async {
    try {
      jPush = JPush.newJPush();
      jPush.setup(
        appKey: ThirdPartyConfig.jPushAppKey,
        channel: "developer-default",
        production: true, // iOS：走生产环境，必须与打包环境一致
        debug: false,
      );
      // 权限申请、回调注册、registrationId 获取见下文
      return true;
    } catch (e) {
      return false; // 初始化失败吞异常打日志，不能带崩主流程
    }
  }
}
```

appKey 常见有两种配法。一种是 Dart 动态传入，该项目用的就是这种方式，配置集中在 ThirdPartyConfig，切换多环境和多渠道包更方便，原生工程里不需要留推送配置。另一种是在 AndroidManifest meta-data 或 Info.plist 里硬编码，不依赖 Flutter 初始化时序，但双端两份配置容易不一致。项目里选定一种就行，混用的问题见坑8。

#### 权限申请：iOS applyPushAuthority / Android 13+ 动态权限

[双端] setup 完成后会接着处理通知权限，两端做法不同。

```dart
if (Platform.isIOS) {
  // iOS：由插件代理申请通知权限（alert/sound/badge）
  jPush.applyPushAuthority(
      const NotificationSettingsIOS(sound: true, alert: true, badge: true));
} else {
  // Android 13+：POST_NOTIFICATIONS 变为运行时权限，用 permission_handler 申请
  final status = await Permission.notification.status; // 先查再弹
  Permission.notification.request().then((s) {/* 记录状态，用于引导与归因 */});
}
```

#### addEventHandler：一条回调流覆盖五类事件

```dart
jPush.addEventHandler(
  // 前台收到通知：一般只做日志/统计，前台展示策略可在此扩展
  onReceiveNotification: (message) async {},
  // 用户点击通知：前台/后台/热启动都走这里（冷启动除外，见第 4 节）
  onOpenNotification: (Map<String, dynamic> message) async {
    jPush.setBadge(0);          // 点击即清角标
    _handlerPushMsg(message);   // 进入统一路由分发
  },
  // 收到自定义透传消息
  onReceiveMessage: (message) async {},
  // 应用内消息（运营 in-app 弹窗）点击
  onInAppMessageClick: (message) async {},
  // iOS deviceToken 回调：持久化，随 registrationId 一起上报服务端
  onReceiveDeviceToken: (Map<dynamic, dynamic> tokenData) async {
    GetStorage().write('deviceToken', tokenData['deviceToken']);
  },
);
jPush.setBadge(0); // 每次初始化兜底清一次角标
```

#### registrationId：获取 → 持久化 → 两次上报的时机设计

registrationId 是极光分配的设备标识，服务端靠它做定向推送。它的获取是异步的，还可能延迟返回，而上报又依赖登录态，两个条件并不同步。该项目的处理方式比较直接，拿到就落盘，已登录就尝试上报，等登录成功后再补报一次。

```dart
jPush.getRegistrationID().then((value) async {
  // 1. 先持久化：与登录态解耦，任何时候拿到都先落盘
  await GetStorage().write('registrationId', value);
  // 2. 尝试上报：已登录才报，未登录静默跳过
  AppGlobal.upRegisterId();
});
```

```dart
extension AppGlobalTool on AppGlobal {
  /// 上报 registrationId（未登录/未拿到都不报）
  static void upRegisterId() async {
    if (User.isLogin == false) return;
    final registerId = GetStorage().read<String?>('registrationId');
    if (registerId == null) return;
    final dataMap = {"registerId": registerId};
    final deviceToken = GetStorage().read<String?>('deviceToken');
    if (deviceToken?.isNotEmpty == true) dataMap[Platform.isIOS ? 'iosToken' : 'androidToken'] = deviceToken;
    await ApiClientExt.requestAction(ApiPaths.registerIdSave, data: dataMap);
  }
}

class AppGlobal {
  /// 登录成功回调：登录态就绪，补报一次
  static void loginSuccess() async {
    AppGlobalTool.upDeviceInfo();
    AppGlobalTool.upRegisterId(); // 关键：登录后再报一次
  }
}
```

三个上报时机各自负责一种情况。

| 时机 | 动作 | 原因 |
|------|------|------|
| setup 完成后 | getRegistrationID → 持久化 + 尝试上报 | registrationId 是异步到的，首次启动还可能是空的，所以必须落盘，不能只搁在内存里 |
| 登录成功回调 | 再上报一次 | 上报接口要登录态；用户可能是"先启动、后登录"，冷启动那一次报不上 |
| 每次冷启动 | 重取 + 再报 | 卸载重装、换设备都会换 id，每次启动刷新一遍比较保险 |

#### 封装的整体结构

业务层只依赖 JPushManager，内部包含 setupJPush（初始化与权限）、addEventHandler（回调流）、registrationId（持久化与补报）、_handlerPushMsg（守卫与解析）、jumpTo（分发表）和 _getLaunchData（冷启动补偿）这几块。再往下是 jpush_flutter 3.3.9 桥接层和原生 SDK（[iOS] JPush 5.9.0 + JCore 5.4.0 底层走 APNs，[Android] 极光长连接，未接厂商通道）。

#### 不这么做会怎样？

如果各业务模块直接调推送 SDK 或厂商通道，通常会碰到这几个问题。
- 后续更换推送方案时，所有调用点都要跟着改
- Android extras 和 iOS userInfo 格式不同，业务层会冒出大量 if-else 和平台判断
- registrationId 上报时机分散在各处，服务端拿不全设备标识
- 点击统计和冷启动补偿没法统一收口

---

### 7. 隐私合规：推送 SDK 必须延迟初始化

#### 为什么不能在 main() 里初始化推送？

工信部《App 违法违规收集使用个人信息行为认定方法》和各应用商店都要求，用户同意隐私政策之后，App 才能初始化会采集设备信息的第三方 SDK。推送 SDK 在初始化时会读取设备标识、注册长连接，属于采集个人信息的操作，直接放到 `main()` 或 Application.onCreate 里初始化很容易在审核阶段被拒或被通报。

#### 真实项目的延迟初始化链路

该项目会等用户明确同意隐私协议，之后再去拉版本配置、初始化推送。判断条件只有 `privacyConsent == true`，首帧渲染完成、审核状态或远程开关都不能用来替代用户同意。

```
main() → runApp() → 首页容器读取本地 privacyConsent
  → 未同意：展示隐私协议 → 用户拒绝：不初始化任何三方 SDK
                         └→ 用户同意：持久化 consent 版本与时间
  → 获取版本/渠道配置（失败不影响 consent 判断）
  → MethodChannel 同步 consent 给原生宿主
  → consent == true → initAllSDK() → JPushManager.setupJPush()
  → 开屏加载 / 进入主流程
```

这样做同时兼顾了合规和启动体验。同意记录里保存了协议版本、时间和渠道，代码层也有明确的 consent 状态拦截。网络注册和权限弹窗不再卡在首屏之前，冷启动不会因此变慢。Flutter 和原生宿主共用同一份 consent 状态，两端也不会出现一方提前初始化的情况。

相应的代价是初始化越晚，registrationId 返回得越晚，冷启动点击推送的补偿链路也就更不能省（见第 4 节和 10-iOS推送篇第 6 节）。延迟初始化和冷启动补偿需要放到一起设计。

---

## 常见坑

### 坑1：PushToken 时机问题

PushToken 是异步获取的，网络差时还会延迟返回。不要在 `main()` 里同步读取 Token 并上报，改成在回调里处理。

```dart
PushService.instance.init();
PushService.instance.onTokenRefresh((token) {
  // 这里上报，不要在 init() 后同步 getToken
  api.reportPushToken(token);
});
```

### 坑2：华为 HMS Core 未安装

[Android] 部分老款华为手机没预装 HMS Core，直接调 Push API 会静默失败，初始化之前最好判断一下 HMS Core 是否可用。

```kotlin
if (HuaweiApiAvailability.getInstance().isHuaweiMobileServicesAvailable(context) == ConnectionResult.SUCCESS) {
    // 初始化华为推送
} else {
    // fallback 到其他通道
}
```

### 坑3：OPPO 不支持透传

设计推送方案时必须把 OPPO 不支持透传考虑进去。IM 类 App 常见做法是在 OPPO 设备上走“通知栏消息 + 离线消息拉取”，用户点开 App 后再补拉一次历史消息。

### 坑4：通知渠道未创建

[Android] Android 8.0+ 必须有通知渠道才能展示通知。厂商 SDK 一般会建好默认渠道，如果需要静音渠道、高重要级别渠道这类自定义渠道，得在推送到达之前创建好。

```kotlin
val channel = NotificationChannel(
    "high_priority",
    "重要通知",
    NotificationManager.IMPORTANCE_HIGH
)
notificationManager.createNotificationChannel(channel)
```

### 坑5：多进程回调

[Android] 厂商 SDK 的推送回调可能是在独立进程里触发的，可 Flutter Engine 跑在主进程。回调一旦落在非主进程，MethodChannel 通信就会失败。解法是在非主进程里用 `ContentProvider` 或者 `BroadcastReceiver` 把它转发到主进程。

### 坑6：registrationID 获取过早拿到空值

[Android] registrationId 由极光服务端在长连接注册成功后下发，整个过程是异步的，还可能延迟。刚调完 setup 就同步获取，首次启动或弱网下很容易拿到空字符串。

- 在 setup 完成后异步调用 `getRegistrationID()`，把结果持久化存进本地（比如 GetStorage），不要只留在内存里。拿到空值时别做密集重试，等下次启动刷新并在登录成功后补报一次
- registrationId 只用于推送，别拿它当业务侧的设备唯一标识

### 坑7：多进程 App 的 SDK 重复初始化

[Android] 如果 App 配置了多进程（比如 `:push`、`:remote`），`Application.onCreate` 会在每个进程各执行一次。推送 SDK 在非主进程重复初始化会浪费资源，严重的还会导致回调错乱和点击路由失效，所以在 Application 里要判断进程名。

```kotlin
override fun onCreate() {
    super.onCreate()
    // 只有主进程才初始化推送/统计等 SDK
    if (packageName == Application.getProcessName()) initPushSDK()
}
```

用 jpush_flutter + 混合栈时要特别留意，Flutter Engine 只在主进程里，非主进程触发 MethodChannel 必然失败。

### 坑8：appKey 两种配置模式混用

[Android] 极光的 appKey 有两种配置方式，一种是 Dart 侧 setup 动态传入，另一种是 AndroidManifest meta-data 硬编码。两者同时存在时以动态传入为准。如果混用，排查问题时改了 manifest 可能根本不生效，也容易出现 Android manifest 和 iOS plist 不一致的情况。工程里只保留一种方式更稳妥，该项目选的是 Dart 传入，统一放在 ThirdPartyConfig，原生工程里不留推送配置。

```xml
<!-- 模式②：manifest 硬编码（与 Dart 动态传入二选一，不要并存） -->
<meta-data android:name="JPUSH_APPKEY" android:value="jpushAppKey" />
```

---

## 面试追问

### 为什么国内 Android 推送绕不开"厂商通道"这个话题？

国内没有 Google Play Services，FCM 用不了。App 进程被系统杀掉后，自建长连接跟着断开，离线推送基本失效。厂商通道跑在系统进程里，不受 App 生命周期影响，能把离线到达率从 <30% 提升到 90%+。不过要不要接还得看业务，IM 和交易类属于必接，运营促活类可以权衡成本后再定。

### 厂商通道是必须接入的吗？什么情况下可以不接？

不是必须接。IM、交易、告警这类消息直接构成业务、且要求离线到达率达到 90%+ 的场景必须接。低频运营促活推送、团队小工期紧，或者软著等厂商审核资质还没办齐时，可以暂缓甚至不接。该项目 Android 端全量走极光自有长连接，没有接厂商通道，以部分离线到达率换取零厂商维护成本（省掉四家的后台配置、软著审核和 SDK 跟进），上线半年下来符合预期。前提是在选聚合 SDK 时确认后续支持增量开启厂商通道，给未来调整留出余地。

### 透传消息和通知栏消息有什么区别？

透传消息由 App 收到后自行处理，可以展示通知也能静默消费，灵活性更高，但前提是 App 有活跃进程。通知栏消息由系统直接展示，不依赖 App 运行，不过展示逻辑没法自定义。另外 OPPO 不支持透传，多厂商接入时要单独考虑。

### 如何设计推送的消息路由？用户点击通知后怎么跳转到对应页面？

以该项目为例，服务端在通知 extras 里下发 type/momentId/jumpUrl 等业务字段，客户端在点击回调里统一解析成 PushModel。Android 要从 extras['cn.jpush.android.EXTRA'] 里取，而且值可能是 JSON 字符串，iOS 直接读 userInfo。跳转前要过守卫条件，未登录或处于登录、引导流程里都不跳。混合栈下通过 popUntil 回到主页容器，再 push 目标页。随后按 type 查分发表，切 tab 类只切换主页 tab，业务页类 push 对应路由，99 号仅放行 HTTPS 域名白名单里的 H5，未知类型和非法 URL 拒绝执行并上报，消费完成后置空。冷启动收不到回调，需要从原生拉取一次启动参数做补偿，再复用同一套分发逻辑。

### 推送到达率怎么统计？各环节的到达率差异是什么？

推送链路每一层都可能丢消息，所以要按服务端发送、设备收到、通知展示、用户点击分阶段上报事件。通知展示这一环最难统计，系统不会告诉 App 通知到底有没有展示出来，通常拿设备收到做近似。导致到达率下降最常见的原因有三个，分别是 Token 过期、厂商限频和通知折叠。

### 推送 SDK 的初始化时机有什么合规要求？怎么落地？

推送 SDK 会采集设备标识，必须等用户看过隐私政策并明确同意后，才能初始化或调用会采集信息的接口。首帧渲染完成、服务端配置返回或审核态，都不能代替用户同意。落地时把同意的协议版本和时间持久化，Flutter 与原生共用同一份状态，用户拒绝就一直不初始化，同意后再加载渠道配置并执行 setup。由于初始化变晚会导致 registrationId 来得更晚，冷启动点击补偿和延迟注册监控需要一并配套。

### 如果让你从零设计一个推送架构，支持多厂商通道且可扩展，你会怎么设计？

1. 服务端拆出统一推送 API 层、路由层（按设备 Token 前缀或厂商标识分发到对应通道）和厂商适配器层（每家一个适配器，实现同一套接口）
2. 客户端在 Flutter 侧定义 PushService 抽象接口，Android 侧按 Build.MANUFACTURER 选择 PushDelegate，每个 PushDelegate 封装一家厂商 SDK
3. 消息模型保持统一，带上 isNotification 字段，服务端根据 App 在线状态决定发透传还是通知栏
4. 后续新增厂商只需补适配器或 Delegate，不用改路由逻辑和业务代码
5. 每个环节都打点上报，拼出一条端到端的到达率漏斗

---

## 参考资源

- [华为推送服务开发指南](https://developer.huawei.com/consumer/cn/hms/huawei-pushkit/)
- [小米推送服务文档](https://dev.mi.com/console/doc/detail?pId=230)
- [OPPO 推送服务](https://push.oppo.com/)
- [vivo 推送服务](https://dev.vivo.com.cn/documentCenter/doc/366)
- [极光推送 Flutter 插件](https://docs.jiguang.cn/jpush/client/Flutter/Flutter_plugin/)
- Android Notification Channels 官方文档
