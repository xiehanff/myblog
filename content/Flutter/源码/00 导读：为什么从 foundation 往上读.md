# 00 导读：为什么从 foundation 往上读

> Flutter 3.44.8 (058e0af2c2)，Dart 3.12.2。源码位于 `packages/flutter/lib/src`。

## 一、问题

大部分人第一次读 Flutter 源码，都从 `Container` 或 `setState` 开始。

接着就要翻别的文件。`Container` 用到了 `Padding`、`ColoredBox` 和 `ConstrainedBox`，读 `setState` 又得认识 `Element`、`BuildOwner` 和 `SchedulerBinding`。卡住通常是因为要同时弄清几个陌生的概念。

这个系列从底层开始读。等你翻到上面几百个文件时，已经认识了它们反复用到的类型。

## 二、为什么要反过来读

扫一遍 `packages/flutter/lib/src` 下 681 个文件的 import，就能看出 Flutter framework 的分层，依赖大体朝一个方向走。仓库没有阻止下层 import 上层的分析器规则，这条边界靠各层库文档里的约定和代码评审维持。

下图按实际的 import 关系画出各层依赖。

```text
foundation
    ↓  42 文件，11.4k 行
physics ── painting ── scheduler ── animation ── gestures ── services ── semantics
    ↓  并列的第一层
rendering
    ↓  48 文件，52.0k 行
widgets
    ↓  186 文件，156.3k 行
material / cupertino
       250 文件，259.1k 行
```

换个方向读，碰到陌生类型时回头补课的次数就不一样了。

| 读法 | 一次投入 | 收益面 |
|---|---|---|
| 从上往下（Container → 底层） | 每碰到一个新概念就要回头补 | 收益只覆盖你碰到的那个组件 |
| 从下往上（foundation → widgets） | 每层的契约读过一次就够了 | 上层代码里出现的下层类型你都已经认识 |

例如，`widgets/framework.dart` 里的 `InheritedElement` 有这么一行。

```dart
// widgets/framework.dart:6263
_inheritedElements = incomingWidgets.put(widget.runtimeType, this);
```

第一次看到这行，可能会问为什么用不可变 Map，以及每个 Element 存一份会占多少空间。答案在 `foundation/persistent_hash_map.dart` 里。

`PersistentHashMap.put` 返回一个新版本，新旧版本共享绝大部分结构。每个节点都能保留自己的完整快照，实际开销却很小。这就解释了上层为什么会选这个类型。

先读这些会反复用到的类型，再读上层的一段代码时，就不用一口气学三个新概念。

## 三、分层地图怎么来的

README 里的表来自对所有 import 的分类统计。可以在本地重跑这些命令。

```bash
cd $(dirname $(dirname $(which flutter)))/packages/flutter/lib/src
for d in */; do
  n=$(find "$d" -name '*.dart' | wc -l)
  l=$(find "$d" -name '*.dart' -exec cat {} + | wc -l)
  printf "%-14s files=%-4s lines=%s\n" "${d%/}" "$n" "$l"
done
```

把 import 语句归一化为层名，就能统计层间依赖。结果里有几项容易看漏。

1. **`foundation` 几乎没有依赖。** 42 个文件里只有 5 个 import `dart:ui`，只有 1 个跨出 `foundation` 目录（还是 web 专用实现）。它是名副其实的最底层。
2. **`scheduler`、`painting`、`gestures`、`services`、`semantics`、`animation` 是并列的。** 它们之间没有互相引用（`painting` 依赖 `services` 和 `gestures`，但都是单向的；`services`、`gestures` 都不回头依赖 `painting`），所以第一层内部其实是一张 DAG。全图唯一一个技术性的环来自 `animation/curves.dart:11`。这里为了 dartdoc 链接写了 `import 'package:flutter/cupertino.dart'`，实际代码没有用到这条 import，而 cupertino 又经 widgets 依赖回 animation。卷次顺序仍按依赖强度排，不按字母排。
3. **`widgets` 依赖 9 个层。** 这一层有 156k 行，又依赖多个下层库，所以放在最后一卷读。
4. **`material` / `cupertino` 占了全部代码量的 55%，但不进入主干。** 这两层主要由具体组件的用法组成，本系列只在收尾卷挑一个例子往下追。

## 四、这套路线怎么走

每篇固定八节。第一次读某一层，可以按顺序读，用第三节的锚点表和 grep 找到源码，再跟着第四节走一遍调用链。

写业务时碰到某个机制，可以直接看第五节的职责对比或第七节的结论。第八节有相关篇目的索引。如果要验证行为，就沿第四节的调用链选几个节点，写 Demo、打断点。

第三节的锚点表格式如下。

| 锚点 | 说明 |
|---|---|
| `foundation/change_notifier.dart:413` | `notifyListeners`，通知的唯一出口 |
| `foundation/change_notifier.dart:339` | `removeListener`，通知期间的移除走置空占位 |
| `foundation/change_notifier.dart:457` | 递归通知结束后才真正压缩列表 |

行号可能随版本变动，每篇的结论因此都写明谁在什么条件下调用谁。比如这里的第 413 行只用来查找位置，升级 SDK 后可以按 README 里的 grep 命令重新核对。

## 五、核心对象：这个系列会反复出现的那几个

后面的文章会反复提到这些对象。

| 对象 | 所在层 | 一句话职责 |
|---|---|---|
| `Element` | widgets | 树上的常驻节点，身份和生命周期的持有者 |
| `Widget` | widgets | 不可变的配置描述，每次 build 都可能换新 |
| `RenderObject` | rendering | 负责 layout / paint / hitTest 的实际对象 |
| `BuildOwner` | widgets | 收集脏 Element，并在一个 buildScope 里统一重建 |
| `PipelineOwner` | rendering | 收集脏 RenderObject，驱动 layout / paint / semantics |
| `BindingBase` 及其 mixin | foundation → widgets | 把 dart:ui 的一次性回调接线到框架的各层 |

第五卷之前的每一步，实际上都是在给这张表里的角色补前置知识。

## 六、源码实验：先证明你在读的确实是这份源码

在 SDK 根目录执行下面三条命令，后面核对锚点时可以用这些输出确定版本和路径。

```bash
# 1. 确认版本
flutter --version

# 2. 确认 foundation 确实是最底层：42 个文件里只有 5 个碰 dart:ui
grep -rl "import 'dart:ui'" packages/flutter/lib/src/foundation | wc -l

# 3. 确认某个锚点存在（第三篇会用到）
grep -n "class AbstractNode" packages/flutter/lib/src/foundation/node.dart
```

第 3 条命令定位 `AbstractNode` 的定义。它在 3.44.8 里已标记为 `@Deprecated`，框架内部也没有再引用它。第三篇会追踪原来由它承担的职责去了哪里。

## 七、结论

1. Flutter framework 当前的分层可以从 import 关系看出来，靠各层的约定与评审维持。
2. 按依赖顺序读，到上层时就已经认识了代码里反复出现的下层类型。
3. 锚点行号会随版本变动，阅读时着重看调用方、被调用方以及触发条件。

可以从依赖最少的 foundation 开始。

## 八、边界声明

- Engine（C++）、Impeller、Dart VM / GC / JIT 只在收尾卷提供概览。
- 结论来自 SDK 源码，文中的 Demo 用于对照调用栈。系列不提供单元测试。
- 每篇只追一条调用链，第八节会交代哪些相关路径留给别篇。
