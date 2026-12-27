# extended_tabs link 联动：同一次触摸内的边界热交接

> 对应源码: sync_scroll_library 1.1.0 `lib/src/link/link_scroll_state.dart`、`lib/src/link/link_controller.dart`；extended_tabs 5.0.0 `lib/src/extended/tabs.dart`（pub 缓存，行号以此版本为准）
> 核对日期: 2026-08-28；extended_tabs 5.0.0 为 pub.dev 当前最新版
> 业务源码边界: `lib/app/modules/tribe/` 属于外部 slsw 项目，本仓库不包含该目录；本文的 link 结论来自三方包源码与通用嵌套模型，项目层级需在业务工程中另行验证
> 关联实践: slsw 部落首页两层 TabBarView 嵌套（`lib/app/modules/tribe/`）

## 本章目标

这里跟踪一次横向拖动从子级交给父级的过程，可以对照源码检查下面几个细节。

1. 能写出 `linkActivedParent` 的边界判定条件（delta 方向与 `extentBefore`/`extentAfter` 的对应关系），并解释 RTL 下的差异；
2. 能说清"热交接"补发的两个调用及其必要性；
3. 能解释 fling 速度如何随 `DragEndDetails` 透传给父级，以及一次手势不回切的设计取舍；
4. 用 `LinkScrollState` 让普通横滑组件参与 ExtendedTabBarView 联动，并说清为什么封装型轮播组件 Swiper 无法直接接入。

本文分析的源码位置如下。

- `sync_scroll_library/lib/src/link/link_scroll_state.dart`（父子链建立、delta 入口）
- `sync_scroll_library/lib/src/link/link_controller.dart`（转发与边界判定核心）
- `extended_tabs/lib/src/extended/tabs.dart:136`（类型限定的 linkParent）

## 机制三件套

`link` 通过一条父子链找到能继续滚动的祖先，再把后续的手势事件交给它。

```
① 建链   didChangeDependencies → linkParent → findAncestorStateOfType
              内层 controller 持有最近的 ExtendedTabBarView 祖先的 controller
② 判界   每次 drag update → linkActivedParent(delta)
              自己在边界且父级有余量 → 激活父级
③ 转发   激活后的后续 update/end 先转发给父级，再结束当前 controller 的 drag
```

## ① 建链：findAncestorStateOfType 找爸爸

`didChangeDependencies` 调用 `linkParent` 建链，见 `sync_scroll_library/lib/src/link/link_scroll_state.dart:66`。

```dart
@override
@mustCallSuper
void didChangeDependencies() {
  linkParent();
  super.didChangeDependencies();
}

@mustCallSuper
void linkParent<S extends StatefulWidget, T extends LinkScrollState<S>>() {
  linkScrollController.unlinkParent();
  if (link) {
    linkScrollController.linkParent<S, T>(context);
  }
}
```

父级查找在 controller 里完成，见 `sync_scroll_library/lib/src/link/link_controller.dart:74`。

```dart
void linkParent<S extends StatefulWidget, T extends LinkScrollState<S>>(
    BuildContext context) {
  _parent = context.findAncestorStateOfType<T>()?.linkScrollController;
}
```

`ExtendedTabBarViewState` 对类型做了限定（`extended_tabs/lib/src/extended/tabs.dart:136`）。

```dart
@override
void linkParent<S extends StatefulWidget, T extends LinkScrollState>() {
  super.linkParent<ExtendedTabBarView, ExtendedTabBarViewState>();
}
```


- 建链发生在 `didChangeDependencies`（依赖变化、页面结构变化时重建），不发生在 build，避免每帧查找；
- `findAncestorStateOfType<ExtendedTabBarViewState>()` 从当前 context 向上找**最近的** `ExtendedTabBarViewState`。中间隔多少普通 widget 都不影响。三层嵌套自然形成链表（C 的 parent 是 B，B 的 parent 是 A），`_findParent` 沿链递归。
- 类型限定意味着，**父级必须是 ExtendedTabBarView**。向上最近一层若是普通 `TabBarView`，查找会跳过它继续向上，可能挂到一个"更外层"的 ExtendedTabBarView 上，中间那层普通 TabBarView 不参与联动。

用户还可以不走隐式查找，直接通过 `LinkPageController(parent: 外层controller)` 显式指定父级（`link_controller.dart:65`，`_internalParent => parent ?? _parent`，显式优先）。

## ② 判界：每次增量都要过一遍边界检查

拖动增量到达时的路径，`link_scroll_state.dart:88`。

```dart
@override
void handleDragUpdate(DragUpdateDetails details) {
  _handleParentController(details);
  super.handleDragUpdate(details);   // 自己照常滚（DragHoldController）
}

void _handleParentController(DragUpdateDetails details) {
  if (linkScrollController.parentIsNotNull) {
    final double delta = scrollDirection == Axis.horizontal
        ? details.delta.dx
        : details.delta.dy;

    linkScrollController.linkActivedParent(
      delta,
      details,
      textDirection ?? TextDirection.ltr,
    );
  }
}
```

判定方向时，要把手指位移和滚动位置的剩余空间对应起来。

- `DragUpdateDetails.delta.dx` 是**手指**位移。向左滑为负，向右滑为正；
- `ScrollPosition` 的 `extentBefore` 是当前页之前还剩多少可滚（第一页时为 0），`extentAfter` 是之后还剩多少（最后一页时为 0）。

`link_controller.dart:160` 会按方向检查父级有没有剩余空间。

```dart
void linkActivedParent(
  double delta,
  DragUpdateDetails details,
  TextDirection textDirection,
) {
  if (_activedLinkParent != null) {
    return;                                  // 已激活，不再重复判定
  }
  LinkScrollControllerMixin? activedParent;
  if (textDirection == TextDirection.rtl) {
    delta = -delta;                          // RTL 下方向语义取反
  }

  if (delta < 0 && _extentAfter == 0) {
    // 向左滑（想看下一页），自己已是最后一页
    activedParent = _findParent(
        (LinkScrollControllerMixin parent) => parent._extentAfter != 0);
  } else if (delta > 0 && _extentBefore == 0) {
    // 向右滑（想看上一页），自己已是第一页
    activedParent = _findParent(
        (LinkScrollControllerMixin parent) => parent._extentBefore != 0);
  }

  if (activedParent != null) {
    _activedLinkParent = activedParent;
    activedParent.handleDragDown(null);      // ┐
    activedParent.handleDragStart(           // │ 热交接：补发按下与开始
      DragStartDetails(                      // │
        globalPosition: details.globalPosition,
        localPosition: details.localPosition,
        sourceTimeStamp: details.sourceTimeStamp,
      ),
    );                                       // ┘
  }
}
```

`_findParent` 沿父子链递归上溯（`link_controller.dart:148`），跳过"同样在边界"的祖先，找到第一个**对应方向还有余量**的 controller。三层嵌套时最内层可以直接把滚动交给最外层，中间层不够滑就跳过它。

`handleDragUpdate` 先做父级判界，再进入 `super` 的常规处理；触发交接的这个 update 会被直接用于启动父级，不能把代码中的 `super.handleDragUpdate` 解读成"子级一定先完整消费本次 delta"。如果上一帧才刚跨过边界，物理层已经丢掉的越界余量也不会由 link 追溯补回。

一个 controller 可以挂载多个 position。同步层会把 update 广播给它们，但 `_extentBefore`/`_extentAfter` 的边界代表和 attach 时的像素校正取的是 `keys.first`。因此这里的"自己已在边界"是当前实现选出的代表 position，不应理解为每个已挂载 position 都逐一通过了边界检查。

## ③ 转发：激活后的增量与结束事件交给父级

激活父级之后，`link_controller.dart:94` 里的转发分支开始接管后续事件。

```dart
@override
void handleDragUpdate(DragUpdateDetails details) {
  if (_activedLinkParent != null && _activedLinkParent!.hasDrag) {
    _activedLinkParent!.handleDragUpdate(details);   // 转发给父级
  } else {
    _syncHandler.handleDragUpdate(details);          // 自己滚
  }
}

@override
void handleDragEnd(DragEndDetails details) {
  _activedLinkParent?.handleDragEnd(details);        // 速度随 details 透传
  _syncHandler.handleDragEnd(details);
}
```

1. 用户快速切页时，父级页面可能在中途释放。controller 一旦分离，`hasDrag` 就会阻止向已消失的 drag 句柄转发，delta 回到当前 controller 处理。这样可以避免崩溃或丢失事件。
2. `DragEndDetails.velocity` 由手势识别器按位移随时间的变化算出。父级收到 `handleDragEnd(details)` 后，用原来的速度结束自己的 drag 并创建 ballistic。当前 controller 随后也会结束自己所有 position 上的 drag。
3. 激活 `_activedLinkParent` 后，一次手势内会持续交给父级，直到 `handleDragCancel`/`forceCancel` 才清空。中途反向滑，父级只能退回自己的边界，抬手后才能切回子级。这个限制避免了手指在边界附近抖动时，父子反复切换造成画面抖动。

## 完整时序

```
手指                内层 ExtendedTabBarView                    外层 ExtendedTabBarView
 │                        │                                        │
 │ down ────────────────► │ position.hold()（按停上一场惯性）        │
 │ start ───────────────► │ position.drag()                        │
 │ update(dx=-10) ──────► │ ├ 自己 update(-10)：正常滚动             │
 │                        │ └ 判界：extentAfter > 0，不动作           │
 │        …内层滚到最后一页，extentAfter == 0…                        │
 │ update(dx=-15) ──────► │ ├ 自己 update(-15)：顶在边界             │
 │                        │ └ 判界：extentAfter==0，向上找           │
 │                        │   外层 extentAfter != 0 → 命中           │
 │                        │ ════════ 热交接 ════════                 │
 │                        │ handleDragDown(null) ──────────────►   │ position.hold()
 │                        │ handleDragStart(当前坐标/时间) ──────►   │ position.drag()
 │                        │ _activedLinkParent = 外层               │
 │ update(dx=-20) ──────► │ 转发 ──────────────────────────────►   │ drag().update(-20)
 │                        │                                        │ 外层翻页开始
 │ end(v=-1800) ────────► │ 转发(带速度) ───────────────────────►   │ drag().end(v)
 │                        │                                        │ ballistic → snap 整页
```

交接发生在**检测到边界后的 update** 上；从交接点开始不需要新的 down/start，后续 update 和 end 仍属于同一次触摸。若边界前某个 update 已被 Clamping 物理层丢弃，其越界余量不会被 link 事后补回，所以"连续"指手势生命周期连续，不保证每一个物理 delta 都无损。

## 官方竞技场与 link 机制对照

| 交接动作 | 竞技场机制（官方） | link 机制（extended_tabs） |
|---|---|---|
| 滚动权转移时机 | 不存在转移，胜者通吃 | 拖动过程中按边界条件触发 |
| 手指是否抬起 | 必须抬手重新发起手势 | 全程不抬手 |
| delta 连续性 | 断裂，新手势重新计 touch slop | 触摸生命周期不重启，触发交接后的 update 原样转发；边界前已被物理层丢弃的余量不会补回 |
| fling 惯性传递 | 无法传递，速度归零重来 | 父级收到同一个 `DragEndDetails`，随后当前 controller 也结束自己的 drag |
| 跨层交接 | 无 | _findParent 沿链上溯，可跳过同样在边界的中间层 |

## 扩展接入：让任意横滑组件参与联动

建链的类型限定是 `ExtendedTabBarViewState`，TabBarView 之外的横滑组件（banner 轮播、横向列表）滑到边界后仍会被自己的 physics 钳住。它们的手势走竞技场、delta 出不去，与原生嵌套卡顿同构。

`LinkScrollState` 是 sync_scroll_library 留给任意组件的扩展基类，其源码顶部文档注释给出了官方接入姿势（`link_scroll_state.dart:8-54`）。

```dart
/// class _MyWidgetState extends LinkScrollState<MyWidget> {
///   @override
///   Widget build(BuildContext context) {
///     return buildGestureDetector(child: Container());
///   }
///
///   @override
///   LinkScrollControllerMixin get linkScrollController =>
///       throw UnimplementedError();
///
///   @override
///   ScrollPhysics? get physics => throw UnimplementedError();
///
///   @override
///   Axis get scrollDirection => throw UnimplementedError();
///
///   @override
///   void didChangeDependencies() {
///     // to something
///     // call super after linkScrollController is ready
///     super.didChangeDependencies();
///   }
///
///   @override
///   bool get link => true;
///
///   // must override this method
///   @override
///   void linkParent<S extends StatefulWidget, T extends LinkScrollState<S>>() {
///     // link parent base on your case
///     super.linkParent<ExtendedTabBarView, ExtendedTabBarViewState>();
///   }
/// }
```

自定义组件要复用这条路径，需要接管手势、建链，再沿用 ExtendedTabBarView 的边界判断和转发。

1. controller 换成 `LinkScrollController`（列表类）/ `LinkPageController`（翻页类），传给内部滚动组件，使其 attach 到真实 ScrollPosition；
2. 内部滚动组件的 physics 设为 NeverScrollable 链（手势上死，滚动与边界物理保留）；
3. State 继承 `LinkScrollState`，覆写 `linkScrollController` / `physics` / `scrollDirection` / `link` 与 `linkParent`（指向 `ExtendedTabBarView, ExtendedTabBarViewState`），build 用 `buildGestureDetector` 包裹。

extended_tabs 已通过 `export 'package:sync_scroll_library/sync_scroll_library.dart'` 转出 sync_scroll_library 的公开符号，业务工程导入 extended_tabs 就能使用。

下面是 slsw 用于横向列表的组件，文件为 `lib/widgets/ym_link_horizontal_scroll.dart`，`dart analyze` 零告警。

```dart
/// 作者: Hax | 日期: 2026-08-28
/// 类描述: 可与 ExtendedTabBarView 联动的横向滚动容器。
/// 基于 sync_scroll_library 的 LinkScrollState 实现手势接管:
/// 内部 SingleChildScrollView 禁用手势(NeverScrollable 链, 滚动物理保留),
/// 由外层 RawGestureDetector 统一驱动; 滑到边界后把余量拖动连同 fling
/// 速度热交接给 widget 树上最近的 ExtendedTabBarView 祖先(如部落首页外层大 Tab)。
class YMLinkHorizontalScroll extends StatefulWidget {
  const YMLinkHorizontalScroll({required this.child, super.key});

  final Widget child;

  @override
  State<YMLinkHorizontalScroll> createState() => _YMLinkHorizontalScrollState();
}

class _YMLinkHorizontalScrollState
    extends LinkScrollState<YMLinkHorizontalScroll> {
  /// late final 惰性初始化: linkParent 在 didChangeDependencies 触发时
  /// 才会经 linkScrollController 访问, 满足"controller 先于 super 就绪"的时序要求。
  late final LinkScrollController _controller = LinkScrollController();

  @override
  bool get link => true;

  @override
  LinkScrollControllerMixin get linkScrollController => _controller;

  /// null = 可拖动, 供外层手势识别器判定 canDrag 与 fling 阈值。
  @override
  ScrollPhysics? get physics => null;

  @override
  Axis get scrollDirection => Axis.horizontal;

  @override
  void linkParent<S extends StatefulWidget, T extends LinkScrollState<S>>() {
    // 挂入 ExtendedTabBarView 的父子链, 获得边界联动能力
    super.linkParent<ExtendedTabBarView, ExtendedTabBarViewState>();
  }

  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return buildGestureDetector(
      child: SingleChildScrollView(
        controller: _controller,
        scrollDirection: Axis.horizontal,
        // 手势上死(不参与竞技场)、动画与边界物理保留(到边即停),
        // 同时屏蔽 EasyRefresh 下发的 Bouncing 弹簧
        physics: NeverScrollableScrollPhysics()
            .applyTo(const ClampingScrollPhysics()),
        child: widget.child,
      ),
    );
  }
}
```

- `LinkScrollState.didChangeDependencies` 调用 `linkParent()` 时会读 `linkScrollController`。这里把 controller 声明为 `late final` 并在声明处赋值，首次读取时就能初始化，满足文档中 call super after linkScrollController is ready 的要求。
- State 的 `physics` getter 给外层手势识别器使用，null 表示可拖，用于 canDrag 判定与 fling 阈值。`SingleChildScrollView` 的 physics 才作用于内部 Scrollable，通过 NeverScrollable 链关闭内部手势。这和 ExtendedTabBarView 使用两份 physics 的方式相同。
- NestedScrollView 的 headerSliver 和内层子 tab 所在的 body 是兄弟分支。组件在 headerSliver 里时，找到的最近 `ExtendedTabBarViewState` 祖先是外层大 tab，因此滑到边界时也会切到外层。需要绑定指定层级时，可用 `LinkPageController(parent: 目标controller)` 覆盖隐式查找结果。
- 外层 detector 只注册 `HorizontalDragGestureRecognizer`。位移超过 touch slop 时由它处理横滑，轻点仍可交给 child 中 InkWell 的 tap 识别器。

flutter_swiper_view 的 Swiper 不暴露 physics，也不接受外部 PageController，SwiperController 是它的私有封装。要接入联动，需要按 `ExtendedPageView + LinkPageController` 的结构自建翻页组件。暂时保留 Swiper 时，可以打开循环轮播（`loop: true`），让用户从最后一张继续滑到第一张。flutter_swiper_view 用 `_getRenderIndexFromRealIndex` 对真实 index 取模，`itemBuilder` 收到的还是业务 index，点击取值与指示器都无须修改。只有一条数据时（`itemCount <= 1`），库会自动关闭循环。slsw 的 banner、热聊话题、问答求助三处都采用了这个设置。

## 实际执行过程

在嵌套 demo 中，外层和内层都使用 `ExtendedTabBarView`，再把内层 `link: false` 改为 `link: true`。如果外层仍是普通 `TabBarView`，隐式 `findAncestorStateOfType<ExtendedTabBarViewState>()` 不会建立这条 link，需要改用显式 `LinkPageController(parent: ...)`。

```dart
Expanded(
  child: ExtendedTabBarView(
    link: true,
    children: const [
      Center(child: Text('推荐')),
      Center(child: Text('最新')),
      Center(child: Text('问答')),
    ],
  ),
)
```

逐项验证以下内容。

1. 在内层第一个子 tab，也就是推荐页按住向右滑。内层顶到边界时，外层关注 tab 开始翻页，中间没有停顿。
2. 在内层最后一个子 tab，也就是问答页继续向左滑。外层会向发现 tab 翻页。
3. 在内层最后一页快速甩动（fling），外层会以惯性速度翻页并吸附，感觉不到速度衰减。
4. 外层接管后不抬手，直接反向滑。外层回到边界就顶住，抬手后恢复常规操作。

## 常见错误

**传入外层 controller 才会联动吗？**
隐式建链靠 `findAncestorStateOfType` 自动完成。只有当父子在 widget 树上不构成祖先后代关系（如用 Stack 叠放）时，才需要 `LinkPageController(parent: ...)` 显式指定。

**普通 `TabBarView` 能当父级吗？**
建链的类型是 `ExtendedTabBarViewState`，普通 TabBarView 的 State 类型不匹配，会被查找跳过。参与联动的每一层都必须是 ExtendedTabBarView。

**参与联动的 TabBarView 可以换成 `BouncingScrollPhysics` 吗？**
Bouncing 允许 position 暂时超出边界，子级可能在父级开始接管后继续创建自己的回弹 ballistic。Flutter 3.44.8 的 `ScrollMetrics.extentBefore/extentAfter` 会把结果截断为不小于 0，因此不能简单归结为"extentAfter 变负"，需要留意越界期间的边界时序与 Clamping 不同，联动行为也更难预测。extended_tabs 默认使用 Clamping 正是为了让边界状态确定可判；参与联动的层保持默认 physics。

**一次拖动能滑出去再滑回来吗？**
`_activedLinkParent` 激活后会保持联动方向，避免在边界反复切换。想反向跨层，要滑回父级边界，抬手再滑。如果产品强依赖单次手势内反向跨层，可以重新考虑 tab 的层级。

## 检查题

**1. `linkActivedParent` 中 `delta < 0` 与 `delta > 0` 分别检查哪个 extent？为什么？**

在水平 LTR 场景中，`delta < 0`（手指向左滑，想看下一页）检查自己的 `_extentAfter == 0`（是否已是最后一页）。`delta > 0`（向右滑，想看上一页）检查自己的 `_extentBefore == 0`（是否已是第一页）。RTL 下源码会先对传入 delta 取反再套用判断。这套左右解释不能直接套到纵向场景。

**2. 热交接时补发了哪两个调用？为什么必须补发？**

向父级 controller 补发 `handleDragDown(null)` 与 `handleDragStart(DragStartDetails)`。父级此前未参与本次触摸，其 DragHoldController 还没有 hold/drag 句柄；不补发，后续转发的 update 在父级侧没有可驱动的 drag 活动，滚动无法开始。补发用的坐标与时间戳取自当前 update 事件，保证时间线连续。

**3. `handleDragEnd` 转发给父级有什么意义？不转会怎样？**

`DragEndDetails` 携带手势速度（velocity），父级先收到同一个 `DragEndDetails`，以该速度结束自己的 drag 并进入 ballistic；当前 controller 随后也会结束自己的 drag。不转发的话父级的 drag 活动收不到 end，跨层甩动会失去父级惯性，甚至留下未结束的 drag 状态。

**4. 内层第三层嵌套、中间层也在边界时，滚动交给谁？**

`_findParent` 沿链递归上溯，逐个检查 `_extentAfter != 0`（或 Before），跳过同样在边界的中间层，把滚动交给第一个对应方向还有余量的祖先，可能是最外层。

**5. 一个横向 SingleChildScrollView 要接入 link 联动，需要满足哪三个条件？**

controller 换成 `LinkScrollController` 并传给滚动组件（attach 到真实 ScrollPosition）。内部 physics 设 NeverScrollable 链禁掉自身手势。外层 State 继承 `LinkScrollState`，覆写 `linkScrollController` / `physics` / `scrollDirection` / `link` 与 `linkParent`（指向 `ExtendedTabBarViewState`），build 用 `buildGestureDetector` 包裹接管手势。

**6. 为什么 flutter_swiper_view 的 Swiper 无法用 LinkScrollState 接入？**

接入要求把 LinkController attach 到组件内部的 ScrollPosition，并把内部 physics 设为 NeverScrollable；Swiper 不暴露 physics 参数、不接受外部 PageController（SwiperController 是它私有的封装），两个条件都无法满足。要接入只能自建翻页组件替换。

## 总结


`findAncestorStateOfType` 自动建立父子链。每次收到 update 时，控制器检查 `extentBefore/After == 0`，沿链找仍有滚动余量的祖先。找到后，补发 down/start，把后续增量和同一个 `DragEndDetails` 转给父级，同时结束当前 controller 的拖动。交接延续的是同一次触摸，物理层已经丢弃的越界余量不会补回。一次手势内也保持由父级接管，避免反复切换造成抖动。slsw 的 `YMLinkHorizontalScroll` 通过 `LinkScrollState` 复用了这条路径。Swiper 要做到同样的联动，还需要能够配置 physics 和 PageController。
