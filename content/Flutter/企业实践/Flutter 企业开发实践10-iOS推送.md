---
title: Flutter 企业开发实践10-iOS推送
date: 2026-05-18
tags: [Flutter, 面试, 架构, iOS推送, APNs, 静默推送, 推送扩展, JPush, 极光]
---

# iOS 推送

> iOS 和 Android 的推送底层完全是两套机制。iOS 只有 APNs 一条通道，不用折腾各家厂商通道，但限制也不少，证书体系偏复杂，推送扩展能力受限，用户拒收之后也没有别的系统弹窗机会。这篇把 iOS 推送从接入到冷启动的整条链路梳理一遍。

---

## 概述：iOS 推送解决什么问题？

iOS 推送最核心的约束就是 Apple 不允许 App 在后台保持长连接，消息只能经过 APNs（Apple Push Notification service）中转。这样限制的同时，整套推送生态也高度统一，通道、规则和证书体系都由 Apple 管。

下面这张表对比了 iOS 和国内 Android 的主要差异。

| 维度 | iOS | Android (国内) |
|------|-----|---------------|
| 推送通道 | APNs 统一 | 厂商通道碎片化 |
| 后台保活 | 不允许 | 可做但不可靠 |
| 证书管理 | 复杂（p12/p8/pem） | 无证书概念 |
| 离线推送 | APNs 系统级保障 | 依赖厂商通道 |
| 透传/静默 | 有限制（payload 大小、频率） | 相对自由 |
| 富媒体 | 要 Notification Extension | 相对自由 |

除了通用机制，文中还会结合一个已上线半年的 Flutter 混合开发项目（后文简称该项目）的实际做法，聊一聊 jpush_flutter 托管 APNs 注册（宿主 AppDelegate 里没有手写推送代码）、点击通知冷启动时基于 launchOptions 的补偿链路，以及上线前的 entitlements 检查清单。

---

## 核心内容

### 1. APNs 接入全流程：证书配置、设备 Token 获取

#### 证书体系：最让人头疼的入门门槛

[iOS] APNs 证书分成三种格式，分别对应不同的接入方式。

| 类型 | 格式 | 有效期 | 适用场景 |
|------|------|--------|---------|
| 开发证书 (.p12) | PKCS12 | 1 年 | 开发调试 |
| 生产证书 (.p12) | PKCS12 | 1 年 | App Store 发布 |
| Token (.p8) | PKCS8 (API Key) | 永不过期 | 推荐，服务端不用管证书 |

实际项目里一般更推荐 .p8 Token。.p12 证书每年都会过期，到期后必须重新生成并替换服务端配置，一旦漏掉，推送就会全部失效。.p8 Token 永不过期，走 JWT 认证，服务端只要维护 Key ID、Team ID 和 Key 文件。它唯一的麻烦是需要每小时重新签发一次 JWT Token，好在服务端定时处理就行。

#### 证书配置步骤

1. 登录 Apple Developer Console，进入 Keys 页面创建 APNs Key (.p8)。
2. 记录 Key ID 和 Team ID。
3. 下载 .p8 文件。它只能下载一次，弄丢了就得重新生成。
4. 服务端读取 .p8 文件生成 JWT。

```python
# Python 示例：生成 APNs JWT Token
import jwt, time

def generate_apns_token(key_path, key_id, team_id):
    with open(key_path, 'r') as f:
        key = f.read()
    token = jwt.encode(
        {'iss': team_id, 'iat': int(time.time())},
        key,
        algorithm='ES256',
        headers={'alg': 'ES256', 'kid': key_id}
    )
    return token
```

#### 设备 Token 获取：自建插件 vs 插件托管

[iOS] 获取 Token 的标准链路是申请权限，调用 `registerForRemoteNotifications`，等待 APNs 下发 deviceToken，再上报给服务端。落到 Flutter 工程里通常有两条路线。

| 路线 | 做法 | 适用 |
|------|------|------|
| 自建插件 | 自己写 FlutterPlugin，实现 UNUserNotificationCenterDelegate 和 didRegisterForRemoteNotificationsWithDeviceToken | 深度定制、多服务商 |
| 插件托管（真实项目采用） | 直接用 jpush_flutter 等成熟插件，由插件 hook AppDelegate 完成注册 | 单一服务商、快速上线 |

下面这段是自建路线的核心实现。即使采用托管模式，底层走的也是这套逻辑，排查收不到 Token 的问题时依然要看得懂。

```swift
// iOS 原生端（自建插件核心逻辑）
class PushPlugin: NSObject, FlutterPlugin, UNUserNotificationCenterDelegate {
    func register(with registrar: FlutterPluginRegistrar) {
        UNUserNotificationCenter.current().delegate = self
        UNUserNotificationCenter.current().requestAuthorization(options: [.alert, .badge, .sound]) { granted, error in
            if granted {
                DispatchQueue.main.async {
                    UIApplication.shared.registerForRemoteNotifications()
                }
            }
        }
    }

    // Token 回调
    func application(_ application: UIApplication, didRegisterForRemoteNotificationsWithDeviceToken deviceToken: Data) {
        let token = deviceToken.map { String(format: "%02x", $0) }.joined()
        channel?.invokeMethod("onTokenReceived", arguments: token)
    }

    // 获取 Token 失败
    func application(_ application: UIApplication, didFailToRegisterForRemoteNotificationsWithError error: Error) {
        channel?.invokeMethod("onTokenError", arguments: error.localizedDescription)
    }
}
```

##### 插件托管注册：宿主 AppDelegate 零手写代码

该项目接的是 jpush_flutter 3.3.9（iOS Pods 为 JPush 5.9.0 + JCore 5.4.0），宿主 AppDelegate.m 里没有手写推送注册代码。插件在注册阶段会 hook AppDelegate 生命周期，自己完成 APNs 注册和 JPush SDK 初始化，宿主只负责 window 和混合栈初始化。

Dart 侧只需要管三件事。触发权限申请可以直接调 `jPush.applyPushAuthority(const NotificationSettingsIOS(sound: true, alert: true, badge: true))`。拿到 deviceToken 的时机在 `onReceiveDeviceToken` 回调里，存到本地后和 registrationId 一起上报服务端。另外 `jPush.setup(production: true)` 用来指定 JPush 走 APNs 生产通道，这个值必须和打包环境一致。

托管模式省掉了原生侧的维护成本，不过注册时机和通知代理的回调顺序也被包进插件里了。真遇到收不到推送的情况，通常得按插件版本、上面这几个参数、系统层的顺序往下查。

#### 上线前检查清单（真实项目踩坑版）

| 检查项 | 要求 | 不满足的后果 |
|--------|------|-------------|
| Entitlements 的 aps-environment | App Store/TestFlight 包必须为 `production` | development 环境注册的 token 在生产通道收不到推送，而且没有任何编译期报错，某个项目上线前自查发现这项还留着 development，惊出一身冷汗 |
| setup 的 production 参数 | Dart 侧 `jPush.setup(production: true)` | 传 false 调试行为和线上不一致，问题会拖到线上才暴露 |
| 推送证书与打包环境 | .p8/.p12、provisioning 与打包方式（Debug/Ad hoc/App Store）匹配 | 推送会悄悄失败，注册成功、发送成功，就是收不到 |
| badge 清零时机 | 初始化时 `setBadge(0)` + 点击通知时 `setBadge(0)` | 角标残留，用户反感 |

#### Token 变化场景

[iOS] 下面几种情况会导致 Token 发生变化，必须重新上报。

- 用户卸载重装 App
- 用户恢复设备
- 用户升级 iOS

比较稳妥的做法是每次启动 App 都重新获取并上报一次。

---

### 2. 静默推送（Silent Push）与应用场景

#### 什么是静默推送？

[iOS] 静默推送是 APNs 里的一种消息类型，不弹通知，只把 App 唤醒到后台跑一段代码（最长 30 秒）。

```json
// 静默推送 payload
{
  "aps": {
    "content-available": 1
  },
  "data": {
    "action": "sync_messages",
    "conversationId": "abc123"
  }
}
```

这里的标志字段是 `content-available: 1`。静默推送不会弹出通知栏，用户感知不到，系统会在后台唤醒 App 并回调 `application(_:didReceiveRemoteNotification:fetchCompletionHandler:)`。不过系统不保证唤醒时机，延迟几分钟到几小时都有可能，而且单次后台执行时间最多 30 秒。

#### 哪些场景会用它

| 场景 | 说明 |
|------|------|
| IM 消息同步 | 收到静默推送就去拉最新消息，等用户打开 App，数据已经准备好了 |
| 内容预加载 | 新闻类 App 收到静默推送，提前把文章内容下下来 |
| 数据同步 | 配置变了、账户状态变了，通知一下 |
| Badge 更新 | 服务端让 App 把角标数字更新一下 |

#### 静默推送的限制

静默推送的限制比较多，用之前得把预期降下来。

1. iOS 会结合电量、网络和使用频率自己决定什么时候唤醒 App，不保证即时送达。发得太频繁，还会被系统限流。
2. 走 APNs 的常规远程通知 payload 上限是 4KB，超过会被直接拒绝。
3. 授权和投递要分开看。即便关掉了 alert、sound 和 badge 授权，也不代表后台通知就一定能送到。后台通知本身属于低优先级、不保证投递，而且用户一旦强杀 App，系统就不会再唤醒它。
4. 开启低电量模式后，后台通知可能会被延迟，甚至直接丢弃。

如果拿静默推送去扛即时通讯的核心消息链路，用户很容易频繁遇到消息延迟，实际体验反而不如直接发通知栏消息。它更适合作为预拉取和同步的优化手段，不适合当主力通道。

---

### 3. 推送扩展：Notification Service Extension（富媒体推送）

#### 为什么需要推送扩展？

[iOS] 标准 APNs 通知只能展示文字，带不了图片、视频或音频。想要展示富媒体内容，需要通过 Notification Service Extension 在展示前做一次加工。

```
APNs 推送到达 → 系统启动 NotificationServiceExtension
             → Extension 下载富媒体资源
             → 修改通知内容，附加附件
             → 系统展示带图片/视频的通知
```

#### Extension 接入

1. 在 Xcode 中添加 Notification Service Extension Target。
2. 实现 `UNNotificationServiceExtension`。

```swift
class NotificationService: UNNotificationServiceExtension {
    var contentHandler: ((UNNotificationContent) -> Void)?
    var bestAttemptContent: UNMutableNotificationContent?

    override func didReceive(_ request: UNNotificationRequest,
                             withContentHandler contentHandler: @escaping (UNNotificationContent) -> Void) {
        self.contentHandler = contentHandler
        bestAttemptContent = (request.content.mutableCopy() as? UNMutableNotificationContent)

        guard let content = bestAttemptContent,
              let imageUrlString = content.userInfo["image_url"] as? String,
              let imageUrl = URL(string: imageUrlString) else {
            // 没有富媒体，直接展示
            contentHandler(request.content)
            return
        }

        // 下载图片
        let task = URLSession.shared.downloadTask(with: imageUrl) { [weak self] url, _, error in
            guard let self, let url, let content = self.bestAttemptContent else { return }
            // 把下载的文件挪到临时目录
            let tempDir = NSTemporaryDirectory()
            let tempPath = tempDir + "push_image.jpg"
            try? FileManager.default.moveItem(atPath: url.path, toPath: tempPath)
            // 创建附件
            if let attachment = try? UNNotificationAttachment(identifier: "image",
                                                               url: URL(fileURLWithPath: tempPath)) {
                content.attachments = [attachment]
            }
            contentHandler(content)
        }
        task.resume()
    }

    override func serviceExtensionTimeWillExpire() {
        // 30 秒内没弄完，系统会调这个方法，得赶紧返回
        if let contentHandler = contentHandler, let bestAttemptContent = bestAttemptContent {
            contentHandler(bestAttemptContent)
        }
    }
}
```

#### 推送 Payload 格式

```json
{
  "aps": {
    "alert": {
      "title": "新消息",
      "body": "你收到了一条图片消息"
    },
    "mutable-content": 1,
    "category": "MESSAGE_CATEGORY"
  },
  "image_url": "https://example.com/image.jpg"
}
```

payload 里的 `mutable-content: 1` 是触发 Notification Service Extension 的开关。

#### Extension 的坑

1. Extension 是独立 Target 和单独的可执行文件，Bundle ID 和 Entitlements 都跟主 App 分开，直接拿不到主 App 的权限。
2. 系统给的下载窗口只有 30 秒，超时就得把未修改的通知内容原样交回去。
3. Extension 的可用内存大约在 24-30MB，下载大图容易触发 OOM。
4. Notification Service Extension 只负责改通知内容，做不了自定义 UI，有界面定制需求还得另加 Notification Content Extension。
5. Extension Target 里不能引入 Flutter 框架，只能用纯原生代码实现。

---

### 4. 推送权限申请与用户拒收后的处理

#### 什么时候弹权限弹窗

[iOS] 申请推送权限不要在 App 刚启动时就直接弹系统框，常见且效果更好的时机有两种。

1. 等用户进入聊天页或者下完单这类明确需要通知的场景再申请，用户更容易理解原因。
2. 在调系统弹窗之前，用自己的弹窗说明推送用途，用户点同意之后再拉起系统授权框。

```dart
// Flutter 侧预授权流程
class PushPermissionManager {
  /// 检查当前权限状态
  Future<PushPermissionStatus> checkStatus() async {
    final status = await _channel.invokeMethod<int>('checkPermissionStatus');
    return PushPermissionStatus.fromValue(status);
  }

  /// 请求推送权限（带预授权）
  Future<bool> requestWithPrePermission() async {
    // 1. 先看有没有授权
    final status = await checkStatus();
    if (status == PushPermissionStatus.authorized) return true;
    if (status == PushPermissionStatus.denied) return false; // 已经拒收过了，弹不出来

    // 2. 弹预授权弹窗
    final preGranted = await _showPrePermissionDialog();
    if (!preGranted) return false;

    // 3. 调系统权限弹窗
    return await _requestSystemPermission();
  }
}
```

#### 用户拒收之后怎么办

[iOS] 用户一旦拒绝推送权限，系统授权弹窗就不会再出现了，App 里只能提供入口，引导用户去系统设置页手动打开。

```dart
// 引导用户去设置
Future<void> openAppSettings() async {
  // iOS: 打开 App 设置页
  await _channel.invokeMethod('openNotificationSettings');
}
```

```swift
// iOS 原生
if let url = URL(string: UIApplication.openSettingsURLString) {
    UIApplication.shared.open(url)
}
```

#### 替代方案

用户拒收推送之后，还可以靠下面几种替代方案维持触达。

| 方案 | 说明 | 限制 |
|------|------|------|
| App 内消息中心 | 在 App 里展示未读消息 | 用户不打开 App 就看不到 |
| 短信验证码/通知 | 服务端通过短信通知 | 成本高，骚扰感强 |
| 邮件通知 | 低优先级场景 | 打开率极低 |
| 静默推送 | 想借它在后台同步数据 | 用户关推送后同样不生效 |

如果跳过预授权、启动就弹系统授权框，授权率通常只有 20-30%。加上预授权说明之后，一般能提到 50-60%。

---

### 5. Flutter 侧的统一推送抽象层设计

#### 设计目标

跨平台推送最棘手的地方在于两端能力并不对等，iOS 走 APNs，Android 走厂商通道或聚合通道。抽象层主要负责把三件事收拢起来。

1. 统一消息模型，屏蔽两端消息格式的差异。
2. 对 iOS 不支持的能力做好降级方案。
3. 统一管理 Token，处理好两端的格式差异和异步获取时机，再对外做统一上报。

#### 真实项目的落地形态：一个 Manager 收敛五大职责

该项目没有一开始就拆出抽象接口，而是直接用 JPushManager 单例同时服务双端（极光在 iOS 上也包了一层 APNs）。跨端差异全收在它内部，业务层不用感知平台细节，完整实现可以参考 09-Android推送篇第 6 节。

| 职责 | iOS 行为 | Android 行为 | 统一出口 |
|------|---------|-------------|---------|
| 初始化 | setup(production: true)，插件自动注册 APNs | setup 建立极光长连接 | setupJPush() |
| 权限 | applyPushAuthority(alert/sound/badge) | permission_handler 动态申请（13+） | setup 内部按 Platform 分支 |
| 标识上报 | registrationId + deviceToken | registrationId | 持久化 + 登录后补报 |
| 通知点击路由 | userInfo 根节点即业务字段 | extras['cn.jpush.android.EXTRA']（可能是 JSON 字符串） | 统一 PushModel + jumpTo 分发 |
| 冷启动补偿 | 提取远程通知 payload + MethodChannel 拉取 | 原生启动数据拉取 | _getLaunchData()（见下一节） |

```dart
/// 双端共用的推送管理器骨架
class JPushManager {
  static late JPushFlutterInterface jPush;
  static PushModel? pushModel; // 待消费的点击/冷启动数据

  // 职责 1+2：setupJPush 初始化与权限（内部按 Platform 分支）
  // 职责 3：registrationId 持久化 + 登录成功后补报
  // 职责 4：通知点击路由（守卫 → 解析 → popUntil 主页 → type 分发）
  // 职责 5：冷启动补偿（_getLaunchData，见第 6 节）
}
```

这五个职责基本是一个可用推送层的底线，缺一项都会在对应场景出问题。少了冷启动补偿，点击通知拉起 App 就会没反应；少了登录补报，服务端就拿不到最新的 registrationId。将来真遇到多服务商需求，再在这一层下面按 PushService 接口拆成 iOS 和 Android 两套实现，业务层不用跟着改。

#### 平台差异处理策略

| 能力 | iOS | Android | 抽象层策略 |
|------|-----|---------|-----------|
| 透传消息 | 静默推送（受限） | 厂商 SDK 支持 | 统一为 data 消息，iOS 降级为静默推送 |
| 富媒体通知 | Notification Extension | 自定义布局 | 抽象层标记 isRichMedia，iOS 走 Extension |
| 通知点击跳转 | UNUserNotificationCenter | Intent 路由 | 统一为 URI Scheme 跳转 |
| 后台保活 | 不允许 | 可做 | 这块能力不抽象 |
| Token 获取 | 注册后异步回调 | 注册后异步回调 | 统一 onTokenRefresh 回调 |

```dart
/// 工厂方法：真实项目双端共用 JPushManager，暂不需要工厂
/// 多服务商场景下的演进方向
PushService createPushService() {
  if (Platform.isIOS) return IOSPushService();
  if (Platform.isAndroid) return AndroidPushService();
  throw UnsupportedError('Unsupported platform');
}
```

---

### 6. 冷启动推送链路：launchOptions 的补偿方案

#### 问题：点击通知冷启动时，回调还没注册

[iOS] 用户点击通知冷启动 App 时，通知数据放在 `launchOptions[UIApplicationLaunchOptionsRemoteNotificationKey]` 里。但此时 Flutter Engine 刚启动，`addEventHandler` 还没有注册完成，onOpenNotification 自然收不到这条事件。冷启动点通知没反应是 iOS 推送里非常容易漏测的场景，因为平时调试时 App 往往挂在后台，走的是热启动回调，很容易以为已经跑通了。

```
点击通知 → iOS 冷启动拉起 App（launchOptions 携带通知数据）
        → Flutter Engine 启动 → 此刻才注册 addEventHandler（已错过回调）
        → 通知数据静静躺在 launchOptions 里，无人消费
```

#### 真实方案：原生缓存 + MethodChannel 主动拉取

该项目的做法是让 AppDelegate 从 launchOptions 提取远程通知 payload，再通过自建 MethodChannel 暴露一个读完即清的 getLaunchData 接口，等 Flutter 推送初始化结束时主动拉取一次，走统一的路由分发。

第一步在 iOS 端完成，AppDelegate 只负责把远程通知 payload 缓存下来。

```objective-c
// AppDelegate.h
@interface AppDelegate : FlutterAppDelegate <UIApplicationDelegate>
@property(nonatomic, strong) NSDictionary *pendingRemoteNotification;
@end

// AppDelegate.m 的 didFinishLaunchingWithOptions 中
_pendingRemoteNotification =
    launchOptions[UIApplicationLaunchOptionsRemoteNotificationKey];
// 只缓存远程通知 payload，不把 URL、UIApplication 等其他启动对象送进 Channel
// 其余只做 window / 混合栈初始化：没有任何手写推送代码（注册由插件托管，见第 1 节）
```

第二步同样在 iOS 端，在原生桥接类 NativeFlutterBridge 的 MethodChannel（如 `com.example.app.method.channel`）里增加一个分支，读取后立刻清空缓存。

```objective-c
- (void)handleMethodCall:(FlutterMethodCall *)call result:(FlutterResult)result {
    if ([call.method isEqualToString:@"getLaunchData"]) {
        AppDelegate *app = (AppDelegate *)UIApplication.sharedApplication.delegate;
        NSMutableDictionary *res = [NSMutableDictionary new];
        NSDictionary *payload = app.pendingRemoteNotification;
        app.pendingRemoteNotification = nil; // clear-on-read：原生侧保证只消费一次
        if (payload == nil) {
            res[@"code"] = @1; res[@"msg"] = @"没有推送数据";
        } else {
            res[@"code"] = @0; res[@"msg"] = @"成功";
            res[@"data"] = payload;
        }
        result(res);
    }
}
```

第三步在双端共用的 Flutter 代码里做，等 setupJPush 初始化到末尾时主动拉取并解析。

```dart
static void _getLaunchData() async {
  final res = await NativeInteractiveManager.instance()
      .nativeInvokeMethod(type: NativeMethodType.getLaunchData);
  if (!res.isSuccess) return; // 正常启动：没有推送数据

  if (Platform.isAndroid) {
    // Android 冷启动：启动参数里取极光附加字段，再取业务 extras（可能是 JSON 字符串）
    dynamic jMessageExtra = res.data?['JMessageExtra'];
    if (jMessageExtra is String) jMessageExtra = jsonDecode(jMessageExtra);
    pushModel = PushModel.fromJson(jMessageExtra['n_extras']);
  } else {
    // iOS 原生已提取并 clear-on-read，这里只接收 APNs payload
    final payload = res.data;
    if (payload is! Map) return;
    pushModel = PushModel.fromJson(payload);
  }
  // 之后与热启动共用同一套守卫 + jumpTo 分发（见第 5 节职责 4）
}
```

落地时有四个细节需要留意。

1. 拉取时机要放在 setupJPush 末尾。调用太早时引擎或通道还没就绪，会直接失败；太晚的话，用户已经在首页停了一会儿才被跳走。
2. 两端的数据结构要分开解析。iOS 原生侧只提取 `UIApplicationLaunchOptionsRemoteNotificationKey` 对应的 payload；Android 走 `JMessageExtra → n_extras`，这个字段可能是 JSON 字符串，代码里得同时兼容 String 和 Map。
3. 冷启动解析出的 PushModel 和热启动（onOpenNotification）共用同一个 jumpTo 分发入口，保证两条路径的行为一致。
4. 缓存要做成一次性消费。原生侧在返回前清空 pending payload，Dart 侧跳转完成后把 pushModel 置空，避免 setup 重试或页面重建引起重复跳转。

#### 整体时序

```
冷启动点击通知
  │
  ▼
AppDelegate.didFinishLaunching ──提取并缓存──▶ remote notification payload
  │
  ▼
Flutter Engine 启动 → 首帧 → 用户隐私同意已确认、渠道配置就绪（见 09 篇第 7 节）
  │
  ▼
JPushManager.setupJPush() ──getLaunchData──▶ MethodChannel ──▶ NativeFlutterBridge
  │                                              │
  ▼◀──────────── payload 返回并在原生清空 ───────┘
解析 PushModel → 守卫 → jumpTo 统一分发
```

---

## 常见坑

### 坑1：开发环境 vs 生产环境证书

[iOS] 开发证书和生产证书是两套，Token 绑环境。拿开发证书的 Token 往生产 APNs 发推送，发不出去，反过来也一样。调试时最常见的错误就是证书和环境对不上。

### 坑2：以为模拟器完全不能测推送

[iOS] 过去常说模拟器测不了 APNs、必须用真机，这个说法现在已经过时了。Xcode 11.4+ 可以用 `xcrun simctl push <device> <bundle-id> <payload.apns>` 直接往模拟器注入推送，不过 payload 是本地构造的，不走真实 APNs 链路。到了 Xcode 14 / iOS 16+，模拟器登录 Apple ID 后还能注册并接收真实的 APNs 远程推送。日常基础调试用模拟器就够了，静默推送、Notification Extension 和生产环境验证还是要靠真机，这几类行为在模拟器上和真机并不完全等价。

### 坑3：Notification Extension 未签名

[iOS] Extension 是独立 Target，需要单独配置一份 Provisioning Profile。如果 Extension 的签名配错了，富媒体推送会静默退化成普通文字通知，没有任何报错，现象就是图片出不来。

### 坑4：静默推送频率限制

[iOS] Apple 对静默推送有频率限制。短时间内发太多，系统会一点点加大延迟，最后干脆丢掉。具体阈值 Apple 文档里没公开，经验值是每小时不超过 2-3 条/设备。

### 坑5：iOS 15+ 通知摘要

[iOS] iOS 15 引入了通知摘要，用户可以把通知设为稍后汇总展示。哪怕推送成功送达设备，用户也可能几小时后才会看到。这是系统层行为，开发侧控制不了，排查触达时要记住推送到达不等于用户感知。

### 坑6：aps-environment 遗留 development，生产收不到推送

[iOS] Entitlements 里的 `aps-environment` 决定 App 注册到开发通道还是生产 APNs 通道。Xcode 自动签名调试时经常把它写成 `development`，打包 App Store/TestFlight 如果没检查这一项，编译期不会报任何错，但 token 会被注册到开发通道，导致生产环境怎么推都收不到，而且客户端注册和服务端发送都会返回成功。那个上线半年的项目曾在发版前自查时发现这里还留着 development，后来就把这一项固定加进了发版清单。

```xml
<!-- 上线前必查：App Store/TestFlight 包必须为 production -->
<dict>
    <key>aps-environment</key>
    <string>production</string>
</dict>
```

### 坑7：推送证书与打包环境不匹配

[iOS] 推送能不能送达，要看 Entitlements 的 aps-environment、推送凭证、APNs endpoint 和打包方式（Debug/Ad hoc/App Store）是否互相匹配。`.p8` 虽然简化了证书续期和多 App 密钥管理，但 Sandbox 和 Production 的区分依然不能忽略，设备 token 和服务端连的环境必须对得上。排查时建议按顺序核对签名后的 entitlement、token 来源、JPush/APNs 环境参数以及服务端发送 endpoint（具体见坑1 和第 1 节的检查清单）。

---

## 面试追问

### iOS 推送和 Android 推送的核心差异是什么？

iOS 就 APNs 一个通道，离线推送由系统兜着，App 不用自己建长连接。国内 Android 则要接多家厂商通道，碎片化比较重。另外 iOS 有证书体系，证书过期会导致推送全部失效，Android 没有证书概念；iOS 不允许后台保活，Android 虽然能做但并不稳定，不过 iOS 额外提供了静默推送和 Notification Extension 这类系统级扩展能力。

### 为什么推荐用 .p8 Token 而不是 .p12 证书？

.p12 证书每年都会过期，需要手动更新服务端配置，一旦漏掉，推送就会大面积失败。.p8 Token 永不过期，服务端走 JWT 认证，省掉了证书续期的运维风险。唯一的额外成本是每小时需要重新签发一次 JWT，交给服务端定时处理就行。

### 静默推送有什么限制？能用来做 IM 消息推送吗？

静默推送不会弹通知，也不保证即时送达，后台运行上限只有 30 秒，低电量模式下可能被延迟或丢弃，用户关掉通知权限后同样失效。因此它不适合作为 IM 的核心消息通道，更适合用来做后台预同步，让用户打开 App 时就能看到最新数据。真正需要触达用户的 IM 消息还是得走通知栏。

### 用户拒收推送权限后怎么办？

用户一旦拒绝，系统授权弹窗就不会再出现，App 里只能提供跳转系统设置页的入口，引导用户手动打开。比较稳妥的做法是在拉起系统弹窗前，加一个预授权弹窗把推送用途说明白，用户同意后再调系统授权，通常能拉高不少授权率。对于已经拒收的用户，还可以降级走 App 内消息中心或短信触达。

### 点击推送冷启动 App 时，Flutter 侧怎么拿到通知数据？

冷启动时，通知数据挂在 iOS 的 launchOptions 或 Android 的启动 Intent 里，但 Flutter 侧的推送回调还没完成注册。常见的处理方式是由 iOS 原生在 didFinishLaunching 中只提取远程通知 payload，通过自建 MethodChannel 暴露一个读完即清的 getLaunchData 接口。等 Flutter 推送初始化完成后主动拉取一次，转成统一消息模型，再走跟热启动相同的路由分发。这一步冷启动补偿很容易被忽略，测试时如果 App 一直停在后台，热启动正常就误以为没问题，真到冷启动点击通知就会没有反应。

### 如果让你设计一个跨平台推送架构，如何处理两端能力差异？

思路上主要是抽象共性、降级差异。具体可以把两端消息格式的不同（例如极光 Android 的 extras 嵌套和 iOS 的 userInfo）消化在平台实现层，对外暴露统一的消息模型。同时提供统一的 PushService 接口或单例 Manager，在内部按 iOS 和 Android 分别实现。能力不对等的地方通过标记位（比如 isRichMedia）让不支持的平台降级处理。Token 管理统一走“回调 + 本地持久化 + 登录后补报”的流程，至于后台保活这种两端都不可靠的能力就直接不抽象。如果还处在单服务商阶段，一个 Manager 收拢初始化、权限、标识上报、点击路由和冷启动补偿这五块职责就够用了，等真的要接多家服务商时再往下拆接口。

---

## 参考资源

- [Apple Push Notification Service 官方文档](https://developer.apple.com/documentation/usernotifications)
- [Setting Up a Remote Notification Server](https://developer.apple.com/documentation/usernotifications/setting_up_a_remote_notification_server)
- [Notification Service Extension 指南](https://developer.apple.com/documentation/usernotifications/modifying_content_in_newly_delivered_notifications)
- [APNs API Reference (Provider API)](https://developer.apple.com/documentation/usernotifications/setting_up_a_remote_notification_server/sending-notification-requests-to-apns)
- [极光推送 iOS 集成文档](https://docs.jiguang.cn/jpush/client/iOS/ios_guide_new)
- [flutter_local_notifications 插件](https://pub.dev/packages/flutter_local_notifications)
