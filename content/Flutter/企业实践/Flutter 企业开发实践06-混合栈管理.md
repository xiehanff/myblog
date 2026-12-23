---
title: Flutter 企业开发实践06-混合栈管理
date: 2026-05-18
tags:
  - Flutter
  - 混合栈
  - FlutterBoost
  - Thrio
  - 引擎管理
  - 面试
---

# 混合栈管理

## 概述

App 里同时存在原生页面和 Flutter 页面时，两边的路由和页面生命周期得统一管起来，这就是混合栈要处理的事。

单纯往 App 里嵌一个 Flutter 页面并不复杂，麻烦往往出在工程架构上。原本就已经有一堆原生页面，有的是历史留下的，有的是特定业务离不开原生能力。往这种工程里逐步加 Flutter，就得回答几个实际问题，两边页面怎么自然跳转，页面栈交给谁来管，引擎内存又怎么控制。

如果所有页面都用 Flutter 写，也用不着混合栈。它通常只出现在渐进式接入 Flutter 的项目里。

本文基于一个已经上线半年的 Flutter 混合开发项目整理（下文简称该项目）。其中 Flutter module 承担 100+ 个业务路由，Android（Kotlin）和 iOS（Objective-C）双端宿主通过 flutter_boost 5.0.2（单引擎多容器）渐进接入，原生侧保留了短视频、广告和推送这类强原生能力。后文的关键代码片段大多取自这套真实工程，标识符已经做过匿名化处理，阅读时可以结合自己的项目对照。

## 核心内容

### 1. 为什么需要混合栈？

拿一个常见场景举例。某个电商 App 原生已经写了 50 个页面，后续新页面改用 Flutter 开发，紧接着就会冒出下面这些问题。

- 从原生商品页跳到 Flutter 购物车页，怎么跳？
- Flutter 购物车页跳到原生支付页，怎么跳？
- 连续跳了好几层（原生→Flutter→原生→Flutter），返回键怎么处理？
- 每打开一个 Flutter 页面就创建一个引擎，内存涨起来怎么办？

如果这些问题没理顺，实际跑起来很容易碰到几种状况。

- 跳转体验割裂，比如动画不连续、黑屏闪烁
- 返回栈混乱，按返回键可能跳过页面，甚至直接卡死
- 内存持续上涨，每开一个页面都建独立 Engine，实例、插件和业务缓存会一层层叠上去
- 生命周期错乱，Flutter 页面的 `dispose` 不触发，资源就会泄漏

该项目就是个直接的例子。原生工程早期做好了短视频、广告和推送，后面的新业务基本都在 Flutter 里开发，路由表已经超过 100 条。Flutter 甚至反过来接管了首页框架，tab 结构写在 Flutter 里，视频 tab 对应的却是原生视图层。没有混合栈方案，这种互相嵌套的关系根本撑不起来。

### 2. Flutter 容器方案

#### 单引擎多容器

整个 App 只创建一个 FlutterEngine，多个 Flutter 页面共用它，通过切换路由栈来展示不同页面。

```
┌─────────────────────────────────┐
│         FlutterEngine (1个)      │
│  ┌───────┐ ┌───────┐ ┌───────┐ │
│  │Page A │ │Page B │ │Page C │ │  共享同一个引擎与 Navigator
│  └───────┘ └───────┘ └───────┘ │
└─────────────────────────────────┘
    ↑           ↑          ↑
┌───────┐  ┌───────┐  ┌───────┐
│VC/Act1│  │VC/Act2│  │VC/Act3│  ← 原生容器
└───────┘  └───────┘  └───────┘
```

只维护一个 Engine，固定资源开销会低一些，页面之间共享状态也方便。当然，实际内存基线受 Flutter 版本、插件、图片缓存和业务状态影响，最终还是得在目标设备上实测。

麻烦的地方在于 Flutter 的 Navigator 只有一个栈。多个原生容器都要映射到同一个引擎的同一个 Navigator 上，就必须自己维护栈关系，FlutterBoost 这类方案主要就在处理这件事。

#### 多引擎方案

每个 Flutter 页面或容器都创建独立的 FlutterEngine，彼此互不干扰。这么做实现简单，页面隔离得彻底，不过每个 Engine 都要初始化自己的 isolate，实例、插件和业务缓存的开销也会跟着叠加。

Flutter 提供了引擎组（`FlutterEngineGroup`）来降低多引擎的固定资源开销。

```kotlin
// Android：每个 Engine 仍有独立 isolate，但复用同一组底层资源 [Android]
val engineGroup = FlutterEngineGroup(context)
// 两个 Engine 的导航、UI 与应用状态彼此隔离
val engine1 = engineGroup.createAndRunEngine(context, dartEntrypoint1)
val engine2 = engineGroup.createAndRunEngine(context, dartEntrypoint2)
// iOS 同理：FlutterEngineGroup.makeEngine(withEntrypoint:) [iOS]
```

`FlutterEngineGroup` 可以让多个 Engine 共享 GPU context、字体度量和 isolate group snapshot 等可复用资源，但每个 Engine 仍然运行独立的 Dart isolate。按照 Flutter 当前文档，额外实例的固定增量大约在 180KB 左右。实际总增量还得把插件、图片缓存和业务状态算进去，最好在目标设备上用 release/profile 包实测，不要把旧项目 5-10MB 的经验值当成框架保证。

两种方案的对比大致如下。

| 维度 | 单引擎多容器 | 多引擎（引擎组） |
|------|------------|----------------|
| 内存占用 | 最低 | 较高但可接受 |
| 实现复杂度 | 高（需要栈管理） | 低 |
| 页面隔离性 | 弱（共享状态） | 强（完全隔离） |
| Flutter 页面数量 | 大量 Flutter 页面 | 少量 Flutter 页面 |
| 推荐方案 | FlutterBoost / Thrio | 简单场景或纯新页面 |

选型时不能只看页面数量。如果需要共享登录态、路由栈和插件单例，单引擎通常更合适。如果更看重模块隔离、同屏展示多个 Flutter 区域或者独立入口，可以考虑 EngineGroup。最后还是把首帧耗时、峰值内存、插件兼容性和宿主复杂度放到真机上比一遍再决定。

该项目采用的是单引擎多容器（flutter_boost 5.0.2）。一方面 Flutter 页面占比超过一半，首页框架也交给了 Flutter，常驻一个引擎本来就是刚需。另一方面，引擎随 App 启动预热，用一份常驻内存换来后续 Flutter 页面的快速打开。

### 3. add-to-app：宿主工程怎么挂 Flutter module

确定容器方案之前，得把 Flutter module 接入双端宿主工程。很多教程会略过这一步，实际开发里反而最容易卡住新人。Flutter module 和普通 package 不同，它需要以源码依赖的方式参与双端构建，Android 侧走 Gradle 子工程，iOS 侧走 CocoaPods。首先在 module 的 `pubspec.yaml` 末尾声明双端标识。

```yaml
# flutter module 的 pubspec.yaml 末尾
module:
  androidX: true
  androidPackage: com.example.app.flutter_module
  iosBundleIdentifier: com.example.app.flutterModule
```

#### [Android] settings.gradle + include_flutter.groovy

执行 `flutter pub get` 后，module 目录下会生成隐藏的 `.android` 子工程。宿主工程可以用官方脚本把它以及所有插件子工程挂进构建图。

```groovy
// settings.gradle 末尾：setBinding 让 .android 子工程能访问宿主 gradle 上下文，
// 路径按宿主与 module 的实际相对位置调整
setBinding(new Binding([gradle: this]))
evaluate(new File(settingsDir.parentFile,
    '/flutter_module/.android/include_flutter.groovy'))
```

```groovy
// app/build.gradle：include_flutter.groovy 会注册 :flutter 及各插件子工程
dependencies {
    implementation project(':flutter')
}
```

#### [iOS] Podfile + podhelper.rb

```ruby
flutter_application_path = '../flutter_module'
load File.join(flutter_application_path, '.ios', 'Flutter', 'podhelper.rb')

target 'MyApp' do
  use_frameworks!
  install_all_flutter_pods(flutter_application_path) # module + 引擎 + 插件
end

post_install do |installer|
  flutter_post_install(installer) if defined?(flutter_post_install)
end
```

上面这套属于源码依赖。改完 Dart 就能生效，联调很省事，代价是每台宿主开发机都得装 Flutter 环境，CI 也得缓存 pub/gradle 产物。另一种做法是产物依赖，也就是 Android 打 AAR、iOS 打 framework。宿主侧可以脱离 Flutter 环境独立构建，不过每次发版都要额外打包产物，调试链路也会拉长。该项目双端都采用了源码依赖，因为 module 和宿主放在同一个仓库里协同开发，热修联调比较频繁。另外有个细节，flutter_boost 官方 pub 发版偶尔会滞后，所以工程里直接锁住了 gitee 镜像的指定 tag，让三端版本保持严格一致。

```yaml
dependencies:
  flutter_boost:
    git:
      url: 'https://gitee.com/mirrors/flutterboost.git'
      ref: '5.0.2'
```

### 4. 混合栈路由统一：三大方案

#### FlutterBoost

阿里开源，目前最成熟的混合栈方案，单引擎多容器架构。该项目就基于 flutter_boost 5.0.2。

它的基本思路是由原生端管整个页面栈（Activity/ViewController），Flutter 端只管自己的路由。要理解 FlutterBoost，得看懂它的路由分发规则。

```
Dart 侧 BoostNavigator.instance.push('xxx', withContainer: true)
        │
        ▼
'xxx' 是否注册在 Flutter 路由表中？（isFlutterPage）
   ├── 是 → pushFlutterRoute：原生 new 一个容器（Activity/VC）包住 Flutter 页面
   └── 否 → pushNativeRoute：交给原生 delegate 分发原生页面
```

Flutter 端采用集中路由表。该项目里的 100+ 条路由统一按“常量 + 工厂”两层管理，没有散落在各个页面中。`RouteConfigKey` 负责维护路由名，避免到处写裸字符串，`RouteMap.routerMap` 则集中注册页面工厂。

```dart
// lib/route/route_config_key.dart（100+ 条常量）+ lib/route/route_map.dart
class RouteMap {
  static Map<String, FlutterBoostRouteFactory> routerMap = {
    // 普通页面：CupertinoPageRoute 包业务 Widget
    RouteConfigKey.mineWallet: (settings, uniqueId) => CupertinoPageRoute(
        settings: settings, builder: (_) => const MineWalletView()),

    // 首页 base_main：无动画 PageRouteBuilder，见下方"启动衔接"
    RouteConfigKey.baseMain: (settings, uniqueId) => PageRouteBuilder(
        settings: settings,
        pageBuilder: (_, __, ___) => const BaseMainView(),
        transitionDuration: Duration.zero,        // 正向无动画
        reverseTransitionDuration: Duration.zero), // 返回也无动画
  };

  // 统一入口：未注册的名字返回 null → 转交原生 pushNativeRoute；
  // 外面包一层 FlutterSmartDialog.boostMonitor 适配 SmartDialog
  static Route<dynamic>? routeFactory(
      RouteSettings settings, String? uniqueId) {
    final factory = routerMap[settings.name];
    if (factory == null) return null;
    return FlutterSmartDialog.boostMonitor(factory.call(settings, uniqueId));
  }
}
```

看下 `main.dart` 的根节点结构（Binding 和生命周期初始化见第 5 节）。`FlutterBoostApp` 必须放在最外层，`GetMaterialApp` 包在 `appBuilder` 里。如果把顺序写反，boost 会拿错 Navigator，所有跳转都会失效。

```dart
return FlutterBoostApp(RouteMap.routeFactory,
    appBuilder: (home) => GetMaterialApp(
        home: OKToast(child: FlutterSmartDialog.init()(context, home))));
```

Android 宿主侧会在 `Application` 启动时预热引擎，而且只在主进程初始化，跳过推送这类子进程。所有 Flutter 容器统一继承 `FlutterBoostActivity`，路由名和参数都从 Intent 读取。

```kotlin
class AppApplication : Application() {
  override fun onCreate() {
    super.onCreate()
    if (!ActivityManager.isMainProcess(this)) return // 只在主进程初始化
    FlutterBoost.instance().setup(this, AndroidFlutterBoostDelegate()) { engine ->
      // 引擎就绪回调：注册自定义 Platform Channel（见第 6 节）
    }
  }
}

// 统一 Flutter 容器：缺省路由落到首页
class FlutterMainActivity : FlutterBoostActivity() {
  override fun getUrl() = intent?.getStringExtra("url") ?: "base_main"
  override fun getUrlParams() =
      intent?.getSerializableExtra("params") as? HashMap<String, Any> ?: mapOf()
}
```

iOS 宿主侧在 `didFinishLaunching` 里调用 `setup` 预热引擎，直接把 Flutter 容器设成根控制器，首页也就交给了 Flutter。

```objectivec
- (BOOL)application:(UIApplication *)application
    didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    // 只提取允许交给 Flutter 的远程通知 payload，不缓存完整 launchOptions
    _pendingRemoteNotification =
        launchOptions[UIApplicationLaunchOptionsRemoteNotificationKey];
    BoostDelegate *bd = [BoostDelegate sharedInstance];
    [[FlutterBoost instance] setup:application delegate:bd
        callback:^(FlutterEngine *engine) {
        FBFlutterViewContainer *vc = [[FBFlutterViewContainer alloc] init];
        [vc setName:@"base_main" uniqueId:nil params:nil opaque:YES];
        UINavigationController *navi =
            [[UINavigationController alloc] initWithRootViewController:vc];
        navi.navigationBarHidden = YES;
        self.window.rootViewController = navi;
        bd.navigationController = navi; // delegate 持有导航栈
        [NativeFlutterBridge.sharedInstance
            setupMethodChannelWithEngine:[FlutterBoost instance].engine];
    }];
    return YES;
}
```

启动图到 Flutter 首帧的衔接也得单独处理。即便引擎已经预热，首页首帧渲染还是需要一点时间。该项目让原生在 window 上盖一张和系统启动图完全一致的占位 `UIImageView`，用来遮住渲染耗时。同时 `base_main` 路由配置 `Duration.zero` 去掉转场动画，等 Flutter 首帧就绪后通过 `remLaunchBg`（MethodChannel）移除占位图。这样用户在画面上看到的是系统启动图切到同一张原生占位图，再直接落到 Flutter 首页，中间不会闪。

iOS delegate 负责原生路由分发，其中的 `pushNativeRoute` 是 Flutter 打开原生页面的统一入口。

```objectivec
- (void)pushNativeRoute:(NSString *)pageName arguments:(NSDictionary *)arguments {
    if ([pageName isEqualToString:@"short_video"]) {
        // 短视频保持原生（广告 SDK + 播放器深度绑定），不迁 Flutter
        NativeVideoViewController *vc = [[NativeVideoViewController alloc] init];
        [self.navigationController pushViewController:vc animated:YES];
    }
    if ([pageName isEqualToString:@"banner_jump"]) {
        // 服务端只下发稳定 routeId；客户端用白名单映射到具体 VC
        NSString *routeId = arguments[@"routeId"];
        UIViewController *target = nil;
        if ([routeId isEqualToString:@"content_detail"]) {
            target = [[NativeContentViewController alloc] init];
        } else if ([routeId isEqualToString:@"campaign_landing"]) {
            target = [[NativeCampaignViewController alloc] init];
        }
        if (target != nil) {
            [self.navigationController pushViewController:target animated:YES];
        } else {
            // 未知路由拒绝执行并上报，不能把任意类名交给 NSClassFromString
            [RouteMonitor reportRejectedRoute:routeId ?: @""];
        }
    }
}

// native → Flutter：FBFlutterViewContainer 包住 Flutter 页面再入栈
- (void)pushFlutterRoute:(FlutterBoostRouteOptions *)options {
    FBFlutterViewContainer *vc = [[FBFlutterViewContainer alloc] init];
    [vc setName:options.pageName uniqueId:options.uniqueId
         params:options.arguments opaque:options.opaque];
    [self.navigationController pushViewController:vc animated:YES];
}
```

如果让服务端下发 Objective-C 类名再直接调用 `NSClassFromString`，表面上很灵活，实际上等于把内部页面的实例化权限交给了运营配置和外部输入。一旦配置写错或者接口被篡改，就可能绕过路由守卫，打开未授权的页面。更稳妥的边界是让服务端只发稳定的业务 routeId，客户端用 allowlist 做映射，权限校验则在目标页面和服务端各做一次。

它的优势在于社区生态成熟，经过大量生产验证，该项目的 100+ 条路由上线半年一直运行稳定。同时它支持页面透明，生命周期回调也比较完整（见第 5 节）。

不足的地方也很明显。它对工程侵入较强，双端都得实现 delegate，而且和 Flutter 官方 Navigator 体系不兼容。加上版本升级经常带 Breaking Change，该项目干脆把版本锁在了 gitee 镜像的 5.0.2 tag。

#### Thrio

Thrio 由哈啰出行（hellobike）开源，设计上强调对原生路由体系零侵入。原仓库已经停止维护，目前由社区在 `flutter-thrio/thrio` fork 继续迭代，选型前最好确认它是否适配当前使用的 Flutter 版本。

```dart
// Thrio 跳转 / 返回：原生端无需修改路由逻辑，自动桥接
ThrioNavigator.push(url: '/detail', params: {'id': '123'});
ThrioNavigator.pop();
```

优点是对原生代码侵入小，支持多引擎，push / pop / popTo / replace 这些常见路由操作也都有覆盖。

短板是社区活跃度不如 FlutterBoost，文档偏少，多引擎场景下的内存也得自己控制。

#### 自建方案

自建方案通常基于 `FlutterEngineGroup` + 自定义路由管理，重点在于维护自己的引擎池，通过 `getEngine(entryPoint)` 按入口缓存派生引擎，再用 `releaseEngine` 显式销毁。这类方案比较适合对混合栈有定制需求的大型团队。

只有当 FlutterBoost 和 Thrio 都满足不了自定义转场、复杂栈同步策略这类需求，同时团队原生开发人力充足、要求完全掌控时，才值得考虑自建。它的风险也很现实，维护成本高，每次 Flutter 大版本升级都可能要自己跟进适配。

#### 三种方案对比

| 维度 | FlutterBoost | Thrio | 自建 |
|------|-------------|-------|------|
| 侵入性 | 高 | 低 | 可控 |
| 社区成熟度 | 最高 | 中 | 无 |
| 多引擎支持 | 不支持 | 支持 | 支持 |
| 学习成本 | 中 | 低 | 高 |
| 维护风险 | 版本升级 Breaking | 较低 | 自行承担 |
| 适用团队 | 大部分团队 | 侵入性敏感 | 有深度定制需求 |

### 5. 页面生命周期怎么统一

原生页面和 Flutter 页面的生命周期语义并不一致，这是混合栈里最容易出问题的地方之一，需要统一起来。

```
原生页面生命周期 (Android)      Flutter Widget 生命周期
─────────────────────      ──────────────────────
onCreate                    initState
onStart                     (无直接对应)
onResume                    AppLifecycleState.resumed
onPause                     AppLifecycleState.inactive
onStop                      AppLifecycleState.paused
onDestroy                   dispose
```

启动顺序上就藏着第一个坑。FlutterBoost 接管了引擎的 resume/pause 调度，Binding 必须换成混入 `BoostFlutterBinding` 的自定义类，并且在所有初始化操作之前调用。该项目把它放在 `main()` 初始化函数的第一行，旁边还专门留了一句注释，提醒此调用务必不可缺少。

```dart
/// 自定义 Binding：混入 BoostFlutterBinding，里面什么都不用写
class CustomFlutterBinding extends WidgetsFlutterBinding
    with BoostFlutterBinding {}

Future<void> appRunningInitialize() async {
  CustomFlutterBinding(); // 1. 必须最先初始化：控制 Boost 状态的 resume/pause
  // 2. 全局页面可见性观察者：页面级 + 应用级生命周期的统一入口
  PageVisibilityBinding.instance.addGlobalObserver(AppLifecycleObserver());
  WidgetsFlutterBinding.ensureInitialized();
  await GetStorage.init();
}
```

如果漏掉了这个 Binding 或者调用太晚，通常不会直接报错，只会表现成页面状态不同步。比如原生端已经 onResume 了，Dart 侧还停在 paused，页面就可能黑屏或者手势失灵。

页面级生命周期可以通过 with 混入 `GlobalPageVisibilityObserver` 来接。页面级回调（onPageShow/onPageHide/onPagePush/onPagePop）和应用级回调（onForeground/onBackground）都会经过这里，适合用来收敛混合栈的生命周期逻辑。该项目的前后台长连接管理和回主页按 tab 精确刷新，都是挂在这个观察者里的。

```dart
class AppLifecycleObserver with GlobalPageVisibilityObserver {
  // ── 应用级：切后台断开 MQTT 长连接 ──
  @override
  void onBackground(Route route) {
    super.onBackground(route);
    MqttService.instance().dispose();
  }

  // ── 应用级：回前台重连，并补拉离线期间的弹幕数据 ──
  @override
  void onForeground(Route route) {
    super.onForeground(route);
    if (MqttService.instance().isConnected) return;
    if (Get.isRegistered<HomeController>()) {
      Get.find<HomeController>().connectMqtt().then((_) {
        MqttService.instance().preCallWishReportApi().then((value) {
          if (value != null) Get.find<WishController>().handleWishData(
              value.map((e) => WishDanmuData.fromJson(e)).toList());
        });
      });
    }
  }

  @override
  void onPagePush(Route route) {
    RouterReportManager.reportCurrentRoute(route); // 同步 GetX 路由栈
  }

  // ── 页面级：回到主框架页时，按当前 tab 精确刷新 ──
  @override
  void onPageShow(Route route) {
    super.onPageShow(route);
    final title = BaseTabBarController.to?.getCurrentTitle();
    if (route.settings.name == RouteConfigKey.baseTabBar &&
        (title == '消息' || title == '我的')) {
      BaseTabBarController.to?.redyRefreshTabData(title!);
    }
  }
}
```

里面有两个可以直接借鉴的做法。一个是前后台断连重连，MQTT 在 `onBackground` 直接断开，`onForeground` 时重连并补拉离线数据。毕竟切到后台还维持长连接很费电，消息也容易丢，重连补拉比强行保活更可靠。另一个是回主页按 tab 刷新，`onPageShow` 里判断是否回到了 base_tab_bar，再根据当前 tab 决定是否刷新（只刷消息、我的这类时效性强的页面），避免一刀切刷新弄丢列表滚动位置。

这里有几个要点容易忽略。
- Flutter 的 `AppLifecycleState` 属于应用级回调，不是页面级。应用切到后台时，所有 Flutter 页面都会收到 `paused`，`WidgetsBindingObserver.didChangeAppLifecycleState` 也一样，放到混合栈里不够用。
- 不要把数据刷新放在 `initState` 里。页面从后台恢复时不会重新触发 `initState`，但会触发 `onPageShow`。
- 观察页面事件要注册 Global 级 observer（`PageVisibilityBinding.instance.addGlobalObserver`）。如果只挂在单个页面上，页面被原生容器盖住时可能收不到回调。

### 6. 原生与 Flutter 双向通信实战

在混合栈里，通信和路由同样关键。路由解决页面跳转，通信解决两边能力的互相调用。该项目自建了一套 MethodChannel 封装，Dart 侧是 `NativeInteractiveManager` 单例，iOS 侧是 `NativeFlutterBridge` 单例，下面拆开看看具体设计。

```
┌────────────── Flutter (Dart) ──────────────
│ NativeInteractiveManager（单例）
│  ├─ MethodChannel: com.example.app.method.channel
│  │    ├─ nativeInvokeMethod() ──主动调──▶ 原生能力
│  │    └─ setMethodCallHandler ◀──被动接── 原生调用
│  └─ BoostChannel 事件通道
│       ├─ 监听 api_req_to_flutter  ◀── 原生的网络代理请求
│       └─ 发送 api_resp_from_flutter ──▶ 回传响应
└────────────────────────────────────────────
        ▲ two-way ▲
   iOS: NativeFlutterBridge（Android 现状见 6.5）
```

#### 6.1 Channel 命名规范：包名前缀

自建 channel 统一按“应用包名 + 用途”的格式命名，和开源插件的命名空间隔开。方法名则用 enum 集中管理，直接取 `type.name` 当方法名，避免到处散落裸字符串，三端核对时也有一份明确的清单。

```dart
static const _methodChannelPlatform =
    MethodChannel('com.example.app.method.channel');
// 原生视频 PlatformView 的注册 id 同理：com.example.app.video

enum NativeMethodType {
  getDeviceInfo,          // 取设备标识
  remLaunchBg,            // 移除原生启动占位图
  getLaunchData,          // 拉取冷启动推送参数
  showVideo, hideVideo,   // 原生视频覆盖层显隐
  agreePrivacyPro, sendConnectivityStatus, setAdAsyncEnabled, // ...
}
```

#### 6.2 三端统一的 code/msg/data 响应协议

跨语言通信很容易出问题的地方在于返回值格式各说各话。该项目约定所有跨端调用都返回 `{code, msg, data}`，`code == 0` 表示成功，结构跟 HTTP 接口保持一致。Dart 侧定义了统一的 `BaseResModel<T>`，包含 `code/msg/data` 字段，用 `isSuccess => code == 0` 判成功，fromJson 支持通过 `fromJsonT/fromJsonList` 回调按 data 结构解析泛型。封装时还特意做了不抛异常的处理，遇到原生未实现（MissingPluginException）、返回 null 或者解析失败，都会折叠成 `code: -1` 的 BaseResModel，业务侧只需要统一判断 code。

```dart
Future<BaseResModel<T>> nativeInvokeMethod<T>({
  required NativeMethodType type,
  T Function(dynamic json)? fromJsonT,
  dynamic arguments,
}) async {
  try {
    final resData =
        await _methodChannelPlatform.invokeMethod(type.name, arguments);
    if (resData == null) return BaseResModel(code: -1, msg: "返回数据为空");
    return BaseResModel<T>.fromJson(resData, fromJsonT: fromJsonT);
  } catch (e) {
    return BaseResModel(code: -1, msg: "消息解析失败");
  }
}
```

iOS 侧的 handler 也按这套协议回包，节选如下。

```objectivec
- (void)handleMethodCall:(FlutterMethodCall *)call result:(FlutterResult)result {
    if ([call.method isEqualToString:@"getDeviceInfo"]) {
        result(@{ @"code": @0, @"msg": @"成功",
                  @"data": @{@"idfa": @"...", @"idfv": @"..."} });
    } // getLaunchData / remLaunchBg / agreePrivacyPro ... 同构
    else {
        result(FlutterMethodNotImplemented);
    }
}
```

#### 6.3 Flutter 被动接收：把原生 HTTP 请求"代理"给 Flutter

原生短视频页里的广告 SDK 回调和活动面板也要请求同一批业务接口，但加密、签名、鉴权和 token 刷新逻辑全在 Flutter 的网络栈里。如果让原生再照着写一套，双端长期同步的成本太高。该项目用了反向代理的做法。原生通过 `sendEventToFlutter("api_req_to_flutter", {api, param})` 发起代理请求，Dart 侧用自己的网络栈发真实 HTTP（加密、签名和 token 自动生效），拿到结果后再调用 `sendEventToNative("api_resp_from_flutter", {api, code, msg, data})` 回传，继续复用同一套 code/msg/data 协议。

Dart 侧的监听和执行逻辑如下。

```dart
void addListeners() {
  BoostChannel.instance.addEventListener("api_req_to_flutter",
      (key, args) async {
    final apiName = args['api'];
    switch (apiName) {
      case 'video_count_get': // 短视频剩余观看次数
        await requestAndSendToNative(
            apiName: apiName, apiPath: ApiPaths.getVideoCount);
        break;
      // get_city_count / video_report / video_account_config 同构，
      // 带 JSON 参数的接口从 args['param'] 取
    }
    return;
  });
}

Future<void> requestAndSendToNative(
    {required String apiName, required String apiPath, String? params}) async {
  try {
    final p = params?.isNotEmpty == true
        ? jsonDecode(params!) as Map<String, dynamic> : null;
    final res = await ApiClient.instance().get(apiPath, queryParameters: p);
    final data = res.data;
    BoostChannel.instance.sendEventToNative("api_resp_from_flutter", {
      'api': apiName,
      'code': data['code'] ?? -1,
      'data': data['data'] ?? {},
      'msg': data['msg'] ?? '',
    });
  } catch (e) {
    // 失败也必须回包，否则原生侧回调永远挂起
    BoostChannel.instance.sendEventToNative("api_resp_from_flutter",
        {'api': apiName, 'code': -1, 'data': {}, 'msg': 'request failed'});
  }
}
```

iOS 侧把对应逻辑收在了桥接单例里。初始化时监听 `api_resp_from_flutter` 回包事件并按 api 名匹配当前请求，业务方调用 `getInfoFromFlutterWithAPI:param:callback:` 就能拿到 `{code, msg, data}` 字典。不过工程里的 `strApiName/callback` 只存了一份，并发发出两个代理请求时会串包，后发的会把前面的回调覆盖掉。串行调用不受影响，如果要支持并发，得改成 requestId 到 callback 的字典映射。

该项目里两种通信模式都在用，适用场景的区别在下面这张表里。

| 模式 | 载体 | 返回值 | 适用场景 |
|------|------|--------|----------|
| 方法式 | MethodChannel invokeMethod | 有（result 回调） | 严格请求-响应，如原生代理请求（reqAction）、拉配置 |
| 事件式 | BoostChannel event | 无，需自定义回事件 | 广播类、多订阅方，如 api_req_to_flutter / 状态同步 |

#### 6.4 PlatformView：Flutter 页面里嵌原生播放器

因为广告 SDK 和播放器绑定很深，短视频模块留在了原生侧，入口和外层壳子则放在 Flutter。iOS 侧在引擎就绪回调里注册好 PlatformView 工厂后，Flutter 端就能把原生播放器当普通 Widget 来用。

```objectivec
// AppDelegate.m 的 setup 回调里 [iOS]
NSObject<FlutterPluginRegistrar> *registrar =
    [vc registrarForPlugin:@"NativeVideoPlatformView"];
NativeVideoPlatformViewFactory *factory =
    [[NativeVideoPlatformViewFactory alloc]
        initWithMessenger:vc.binaryMessenger];
[registrar registerViewFactory:factory withId:@"com.example.app.video"];
```

同屏分层还有另一种做法。主框架的视频 tab 不做整页跳转，直接在 Flutter 上面盖一层原生覆盖层。Flutter 切 tab 时调用 `showVideo/hideVideo` 两个 channel 方法控制显隐，原生侧发生切换视频下标这类事件时，再通过 `invokeFlutterMethod:` 回推给 Dart，双向消息都走同一条 channel。

```dart
void changeTabIndex(int index) {
  final prev = getSelectedTitle(tabIndex.value);
  final title = getSelectedTitle(index);
  // 离开视频 tab 隐藏原生覆盖层；进入视频 tab 显示
  if (prev == '视频' && title != '视频') {
    NativeInteractiveManager.instance().hideVideo();
  } else if (title == '视频') {
    NativeInteractiveManager.instance().showVideo();
  }
  tabIndex.value = index;
}
```

#### 6.5 真实教训：双端能力不对称

项目里踩过一个很实际的坑，双端能力不对称。截至写作时，Android 原生侧的 FlutterBoostDelegate 方法体长期是注释掉的空实现，MethodChannel 也没有注册任何 handler。当时 iOS 开发进度在前，Android 后来补齐，channel 契约只停留在两位开发者的口头约定里。

| channel 方法 | 作用 | iOS | Android |
|--------------|------|-----|---------|
| getDeviceInfo | 取 idfa/idfv | 已实现 | 未实现 |
| getLaunchData | 冷启动推送数据 | 已实现 | 未实现 |
| agreePrivacyPro | 隐私协议状态同步 | 已实现 | 未实现 |
| sendConnectivityStatus | 网络状态同步 | 已实现 | 未实现 |
| showVideo / hideVideo | 视频覆盖层显隐 | 已实现 | 未实现 |
| remLaunchBg | 移除启动占位图 | 已实现 | 不需要（无占位图机制） |

因为 Dart 端每个调用都用 try-catch 压成了 `code: -1`，Android 端不会崩溃，可功能其实在悄悄降级。设备信息拿不到，视频 tab 切换黑屏，隐私状态同步也跟着失效。放在测试覆盖不足的页面上，这类问题能潜伏好几个月。

问题拖这么久有几个原因。方法名、参数和返回值散落在两端代码里，没有成文的契约文档。不抛异常的保护机制又把缺实现变成了静默失败，表面上保住了稳定性，实际上也遮住了报错机会。加上缺少集成测试，Dart 调 Android 原生这条链路一直没人完整跑过。

避免这类问题可以抓几个地方。每个跨端方法都维护一份三端对照表，写清方法名、参数、返回结构和双端负责人，CR 时新增方法得改完表再提。Dart 侧的异常捕获在 debug 包里改成 assert 或者 toast，直接提示哪一端没实现对应方法，做到早暴露。integration_test 分别在双端宿主上跑一遍，遍历 channel 方法断言 `code == 0`。最后是禁止把空的 delegate 实现合入主干，哪怕暂未完成也要打日志并上报，让未实现的状态能被看到。

### 7. 内存管理：引擎复用与释放

#### 引擎的生命周期

```
App 启动 → 创建引擎（尽早 or 按需？）→ Flutter 页面开关 → 引擎销毁 or 常驻
```

**策略一 预热引擎（推荐）**

在 Application / AppDelegate 里启动时就创建并运行引擎，放进引擎缓存（`FlutterEngineCache` / 缓存属性），首次打开 Flutter 页面直接 attach。双端最小实现见第 4 节的 `AppApplication`（setup 即 run）和 `AppDelegate`（setup 回调里直接建根容器）。

首次创建引擎需要初始化 Dart VM 和加载 snapshot，耗时大概在 200-500ms。预热之后，首次打开 Flutter 页面能降到 50ms 以内。该项目直接采用了预热策略，因为首页本身就是 Flutter 容器（base_main），算不上可有可无的优化。Android 侧还要留意只在主进程调用 setup，在推送这类子进程里重复初始化引擎纯粹是浪费内存。

**策略二 按需创建**

不预热，用户第一次进 Flutter 页面时才创建引擎。省启动时间，代价是首次打开慢。

**策略三：引擎复用 + 动态释放**

```kotlin
// 这段必须在原生侧实现：Dart 没有任何管理引擎生命周期的公开 API，
// 引擎的创建/销毁只能由宿主 App 做（这也是混合栈"重原生"的体现之一）
class EngineManager(context: Context) {
    private val appContext = context.applicationContext
    // 同组引擎共享 Dart VM 与 JIT 预热数据，超时释放后重建的成本比冷启动低得多
    private val engineGroup = FlutterEngineGroup(appContext)
    private var engine: FlutterEngine? = null
    private val mainHandler = Handler(Looper.getMainLooper())
    private val releaseRunnable = Runnable { releaseIfIdle() }

    @Synchronized
    fun getEngine(): FlutterEngine =
        engine ?: engineGroup.createAndRunEngine(appContext).also { engine = it }

    /** 页面关闭时调用：重置 5 分钟空闲计时，期间再次 getEngine 会取消释放 */
    fun markIdle() {
        mainHandler.removeCallbacks(releaseRunnable)
        mainHandler.postDelayed(releaseRunnable, 5 * 60_000L)
    }

    @Synchronized
    private fun releaseIfIdle() {
        engine?.destroy()
        engine = null
    }
}
```

如果 Flutter 页面使用频率低，可以在长时间不用时释放引擎，把内存让出来。

#### 内存泄漏排查

混合栈里常见的内存泄漏大多集中在几处。EventChannel 忘了取消订阅或者 StreamController 没 close，原生静态变量持有了页面 Context，MethodChannel handler 没随引擎销毁一起清理，还有 FlutterBoost 容器没正确 close 导致引擎侧页面不 dispose。排查时可以结合 Android Profiler、Xcode Memory Graph 和 Flutter DevTools。

### 8. 原生页面与 Flutter 页面混跳的场景与坑

#### 场景一：原生→Flutter→原生

最常见的一种。打开 Flutter 页面后返回原生页面。

这种跳转很容易踩到一个坑，Flutter 页面的 `PopScope`（Flutter 3.12 起替代已废弃的 `WillPopScope`）可能把返回事件拦下来，导致原生端的 `onBackPressed` 不再触发。

处理方式是把返回逻辑统一交给混合栈方案，别把 Flutter 自带的 Navigator.pop 和原生返回混着用。

#### 场景二：Flutter 页面透明叠加

Flutter 页面半透明叠在原生页面上面（比如浮窗、底部弹窗）。

默认情况下 FlutterActivity 的背景不透明，会把底下的原生页面完全遮住。

需要把双端容器都改成透明模式。

```kotlin
// Android: 透明 Flutter 容器 [Android]
val intent = FlutterActivity.withCachedEngine("main")
  .transparentMode()  // 关键：透明模式
  .build(context)
startActivity(intent)
// iOS: flutterVC.isViewOpaque = false + view.backgroundColor = .clear [iOS]
```

#### 场景三：多 Flutter 页面间数据传递

在同一个引擎里，Flutter 页面之间靠 Dart 层状态管理就能传递数据。一旦换成多引擎方案，跨引擎通信就得走 Platform Channel 或者经由原生中转。

所以单引擎方案直接用 GetX、Provider 这类 Dart 层工具即可，多引擎方案则改用 `EventChannel` 或者原生中转 EventBus。

#### 场景四：页面转场动画不连续

原生跳 Flutter 的转场动画由原生端控制，反过来又由 Flutter 端控制，两边很难完全对齐。

混合栈方案通常提供了统一的转场配置，把动画逻辑统一收到原生端会更协调。

#### 场景五：Flutter 打开原生页面的双端差异（真实实践）

从 Flutter 打开原生内容聚合页这同一个需求，该项目的双端写法却完全不一样。

```dart
void pushNativeContainer() {
  if (Platform.isAndroid) {
    // Android：push 完整 Activity 类名（路由表未注册 → 转交 pushNativeRoute）
    BoostNavigator.instance.push(
        'com.example.app.ui.activity.ContentHubActivity', withContainer: true);
  } else {
    // iOS：push 约定路由名，delegate 里 switch 分发到原生 VC
    BoostNavigator.instance.push('short_video', withContainer: true);
  }
}
```

翻框架源码可以看到，`BoostNavigator.push` 会用 `isFlutterPage(name)` 看路由表能不能命中，未注册的名字一律转交给原生 `pushNativeRoute`。框架不会帮你反射启动 Activity，一旦 delegate 是空实现，跳转就会静默失效（见常见坑第 6 条）。而且双端语义不一致也是维护隐患，Android 写死类名字符串，重构挪包的时候很容易悄悄断掉。

## 常见坑

### 1. 黑屏/白屏闪烁

Flutter 引擎首次渲染要时间，第一帧出来之前容器显示的是黑屏。

除了预热引擎，渲染模式也建议优先沿用默认的 `RenderMode.surface`，性能表现更好。只有在需要透明背景、View 层级穿插或者特定转场时才改用 `texture`，它并不能用来提速。iOS 侧还可以叠加占位图等待首帧（见第 4 节启动衔接）。

### 2. 状态丢失

原生页面 A 打开 Flutter 页面 B，再打开原生页面 C，返回 B 的时候 B 的状态没了。

这通常是因为 Flutter 引擎被重建了。排查重点是让引擎不要被意外销毁，如果确实存在重建场景，就得在重建后把状态恢复回来。

### 3. 键盘弹出问题

Flutter 页面里的 TextField 在混合栈里可能弹不出键盘。

大多是因为原生端的 `softInputMode` 配错了。

在 AndroidManifest 里给 Flutter 容器 Activity 加上 `android:windowSoftInputMode="adjustResize"` 即可。

### 4. iOS 内存警告

iOS 上多个 Flutter 引擎很容易触发内存警告。

可以用 `FlutterEngineGroup` 压低内存占用，也可以监听 `UIApplication.didReceiveMemoryWarningNotification` 来释放空闲引擎。

### 5. 返回键拦截

Android 返回键在混合栈里可能被错误拦截（Flutter 的 `PopScope` 拦下来之后，原生 `onBackPressed` 就不触发了）。

把返回逻辑收口到原生端统一处理，尽量不要依赖 Flutter 的 `PopScope`。

### 6. [Android] delegate 空实现导致路由/回退异常（真实踩坑）

Flutter 调 `push` 打开原生页面时，iOS 表现正常，Android 却毫无反应，部分场景下 Flutter 容器的返回行为也不对。

原因出在该项目 Android 侧的 `FlutterBoostDelegate`。它的 `pushNativeRoute`/`pushFlutterRoute` 方法体长期是全部注释掉的空实现，当时 iOS 开发在前，Android 一直靠 push 完整 Activity 类名绕路（见第 8 节场景五）。框架本身只把 options 透传给 delegate，delegate 不处理，跳转也就静默消失了。

修复方向很明确，尽早实现 delegate 并对齐 iOS，没命中的路由打日志上报，不要静默吞掉。代码审查时把空 delegate 列为不能合入的问题，路由名也统一改用业务语义，把类名映射收在原生侧。

### 7. [iOS] 启动占位图不移除，用户"卡"在启动页（真实踩坑）

App 看起来像已经启动完成，画面却一直停在启动图，或者移除占位图的一瞬间闪出白屏，体感上就像卡死了。

原生为了遮住引擎首帧渲染耗时，在 window 上盖了和启动图一致的占位 `UIImageView`，指望 Flutter 首帧就绪后调 `remLaunchBg` 把它撤掉。可这条 channel 调用一旦失败，比如 handler 没注册或者调用时机太早太晚，占位图要么一直挂在屏幕上，要么撤掉时露出一片白屏。

Dart 侧应该等首页首帧回调后再调 `remLaunchBg`，失败了就重试。占位图和系统启动图要用同一张图，配合 `base_main` 的 `Duration.zero` 才不会有跳变。另外把启动图超过 3 秒仍未移除做成线上监控指标，方便第一时间发现。

### 8. [双端] 冷启动参数 Flutter 拿不到（真实踩坑）

点推送通知冷启动 App 时，Flutter 首页拿不到推送携带的跳转参数，热启动反而正常。

推送和 deeplink 数据藏在 `launchOptions` 里，产生时机早于引擎启动。等 Flutter 跑起来时，这部分参数已经过去了，如果原生不主动转交，Dart 侧就拿不到。

原生可以在 `didFinishLaunching` 里只从 `launchOptions` 提取 `UIApplicationLaunchOptionsRemoteNotificationKey` 对应的通知 payload，等 Flutter 初始化完成后通过 `getLaunchData` 拉取一次。原生返回前要把缓存清空，Flutter 消费完也同步清空业务模型，避免页面重建或者 setup 重试触发重复跳转。同时不要把完整的 `launchOptions` 原样跨 Channel 暴露给 Dart。

## 面试追问

### 为什么需要混合栈？

渐进式接入 Flutter 的时候，App 里原生页面和 Flutter 页面同时存在，两套路由体系各管各的，栈会乱、内存会漏、返回键会异常。混合栈方案把两套页面栈统一管起来，保证跳转、返回、生命周期是一致的。

### 单引擎和多引擎怎么选？

页面占比不是硬阈值。页面一多，又要共享登录态、插件单例和统一路由栈，一般都偏向单引擎多容器；需要模块隔离、独立入口，或者要同时展示多个 Flutter 区域，那就考虑 `FlutterEngineGroup`。最后还是在目标设备上用 release/profile 包把首帧耗时、峰值内存、插件兼容性和宿主复杂度比一遍再定。

### FlutterBoost 和 Thrio 的核心区别？

FlutterBoost 是单引擎方案，对原生路由侵入大，但生态成熟。Thrio 支持多引擎，对原生路由零侵入，但社区相对小。具体选哪个要看团队约束。如果原生路由体系不好动（比如已经接了其他路由框架），可以考虑 Thrio。想靠成熟方案快速落地，就选 FlutterBoost。

### 混合栈中 Flutter 页面的生命周期怎么管理？

Flutter 本身只有应用级生命周期（`AppLifecycleState`），缺少页面级回调。FlutterBoost 这类混合栈方案会把原生容器的 `onResume`/`onPause` 映射到 Flutter 的 `onPageShown`/`onPageHidden`，补齐页面级生命周期。尤其要注意别拿 `initState`/`dispose` 做数据刷新，它们只在 Widget 创建和销毁时触发，页面切换未必会走到。

### 混合栈的内存管理策略怎么设计？

可以从几个方面着手。启动时预热主引擎以保证首次打开速度，多引擎场景下用 `FlutterEngineGroup` 压低开销，给空闲引擎加超时释放机制（比如 5 分钟没用就自动 destroy），监听系统内存警告并优先释放空闲引擎，单引擎方案则尽量避免重建、复用同一个引擎切路由。总体思路就是引擎创建成本高就尽量复用，占内存大就在空闲时及时释放。

### 宿主工程怎么集成 Flutter module？两种方式怎么选？

源码依赖下，Android 在 settings.gradle 末尾通过 `setBinding` 和 `evaluate` 引入 module 的 `include_flutter.groovy`，再添加 `implementation project(':flutter')`。iOS 在 Podfile 里加载 module 的 `podhelper.rb`，然后调用 `install_all_flutter_pods`。产物依赖则是 Android 打 AAR、iOS 打 framework。怎么选主要看协作模式。如果同处一个仓库、联调频繁（就像前面提到的那个混合项目），源码依赖最方便，改完 Dart 就能生效。跨团队协作、宿主侧不方便装 Flutter 环境时，更适合用产物依赖，只是发版链路会多出一步打包。

### 原生页面如何复用 Flutter 的网络栈？

可以借助事件式网络代理。原生把接口名和参数通过 `api_req_to_flutter` 事件发给 Flutter，Flutter 用自带加密、签名、鉴权和 token 刷新的网络栈发真实请求，再把 `{api, code, msg, data}` 通过 `api_resp_from_flutter` 回传。这样加密签名只要维护 Dart 这一份，省得双端各写一套再费力对齐。落地时要注意，请求失败也必须回传事件，否则原生回调会一直挂起。返回结构沿用三端统一的 code/msg/data 协议，有并发请求的话还要带上 requestId 来区分回调。

### 混合栈的双端通信契约怎么管？

首先要契约文档化，维护一张三端对照表，记清楚方法名、参数、返回结构、双端实现状态和负责人，channel 命名加上包名前缀防冲突。其次失败必须可观测，Dart 侧统一封装把错误折叠成 code:-1 可以接受，但 debug 包里要做到早暴露，直接提示哪一端没实现，别让功能静默降级。前面那个项目 Android 侧长期没有 channel handler，全靠 Dart 异常捕获盖着，就是现成的反面教材。最后用 integration_test 在双端各跑一遍 channel 方法清单，断言 code == 0，放到 CI 里当门禁。

## 参考资源

- [FlutterBoost GitHub](https://github.com/alibaba/flutter_boost)
- [Thrio GitHub（社区延续版）](https://github.com/flutter-thrio/thrio)
- [Flutter 官方 Add Flutter to existing app](https://docs.flutter.dev/add-to-app)
- [Flutter 官方 Multiple Flutter screens or views](https://docs.flutter.dev/add-to-app/multiple-flutters)
- [Flutter 官方 Android RenderMode 选型](https://docs.flutter.dev/add-to-app/android/add-flutter-fragment)
- [FlutterEngineGroup API 文档](https://api.flutter.dev/javadoc/io/flutter/embedding/engine/FlutterEngineGroup.html)
- [混合栈实践 - 闲鱼技术博客](https://www.yuque.com/xytech/flutter)
