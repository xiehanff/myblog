# 04 ChangeNotifier：通知模型与重入防御

> Flutter 3.44.8 (058e0af2c2)。源码位于 `packages/flutter/lib/src/foundation/change_notifier.dart`（569 行）

## 一、问题

`ChangeNotifier` 用起来像一个回调列表。

```dart
class Counter extends ChangeNotifier {
  int _value = 0;
  int get value => _value;
  void increment() {
    _value++;
    notifyListeners();
  }
}
```

监听者可以在收到通知时修改监听列表。直接遍历 `List<VoidCallback>`，在通知过程中增删元素就会出问题。`ScrollController` 的监听者经常调用 `removeListener`，`AnimationController` 的监听者也可能再加一个监听者。

`ChangeNotifier` 有 5 个内部字段，用 `_count` 记录有效长度。它按通知是否正在进行选择两种移除路径，并记录递归通知的深度。

## 二、最小 Demo

```dart
import 'package:flutter/foundation.dart';

class Counter extends ChangeNotifier {
  int value = 0;

  void increment() {
    value++;
    notifyListeners();
  }
}

void main() {
  final Counter counter = Counter();

  // 1. 普通监听
  counter.addListener(() => debugPrint('A: ${counter.value}'));

  // 2. 在通知过程中再注册一个监听者：本轮不会被调用
  counter.addListener(() {
    debugPrint('B: ${counter.value}');
    counter.addListener(() => debugPrint('C（下一轮才会被调用）'));
  });

  counter.increment();
  counter.increment();
}
```

输出会发现 `C` 第一次出现是在第二次 `increment` 时。

## 三、入口锚点

| 锚点 | 说明 |
|---|---|
| `change_notifier.dart:139` | `mixin class ChangeNotifier implements Listenable` |
| `change_notifier.dart:140-153` | 五个内部字段，全部答案在这里 |
| `change_notifier.dart:272-291` | `addListener`：翻倍扩容 |
| `change_notifier.dart:293-323` | `_removeAt`：迭代外的移除与缩容策略 |
| `change_notifier.dart:339-363` | `removeListener`：两种路径的分叉点 |
| `change_notifier.dart:413-492` | `notifyListeners`：快照、占位、递归记账、事后压缩 |
| `change_notifier.dart:376-393` | `dispose`：两个断言 |
| `change_notifier.dart:495-518` | `_MergingListenable`，`Listenable.merge` 的实现 |

## 四、调用链

### 4.1 五个字段，各管一件事

```dart
// change_notifier.dart:140-153
int _count = 0;
static final List<VoidCallback?> _emptyListeners = List<VoidCallback?>.filled(0, null);
List<VoidCallback?> _listeners = _emptyListeners;
int _notificationCallStackDepth = 0;
int _reentrantlyRemovedListeners = 0;
bool _debugDisposed = false;
```

| 字段 | 作用 |
|---|---|
| `_listeners` | **定长**列表，元素可空。实际有效元素是前 `_count` 个 |
| `_count` | 有效监听者数量。`_listeners.length` 通常大于它 |
| `_notificationCallStackDepth` | 当前嵌套了几层 `notifyListeners` |
| `_reentrantlyRemovedListeners` | 通知期间被移除（置空）的数量，用于事后压缩 |
| `_debugDisposed` | 释放标记，只在 debug 下检查 |

`_listeners` 由 `List<VoidCallback?>.filled` 创建，是一个定长的 `List`。元素类型写成 `VoidCallback?`，这样可以在通知期间把监听者所在的槽位置为 `null`，其他元素的下标保持原样。源码注释解释了为何不用 `const []`。

```dart
// change_notifier.dart:141-148
// The _listeners is intentionally set to a fixed-length _GrowableList instead
// of const [].
//
// The const [] creates an instance of _ImmutableList which would be
// different from fixed-length _GrowableList used elsewhere in this class.
// keeping runtime type the same during the lifetime of this class lets the
// compiler to infer concrete type for this property, and thus improves
// performance.
```

`const []` 会让列表的 runtime type 在生命周期中发生变化，破坏编译器的具体类型推断。这是一个纯粹的性能考虑。

### 4.2 `addListener`：摊还 O(1)

```dart
// change_notifier.dart:272-291
void addListener(VoidCallback listener) {
  assert(ChangeNotifier.debugAssertNotDisposed(this));

  if (kFlutterMemoryAllocationsEnabled) {
    maybeDispatchObjectCreation(this);
  }

  if (_count == _listeners.length) {
    if (_count == 0) {
      _listeners = List<VoidCallback?>.filled(1, null);
    } else {
      final newListeners = List<VoidCallback?>.filled(_listeners.length * 2, null);
      for (var i = 0; i < _count; i++) {
        newListeners[i] = _listeners[i];
      }
      _listeners = newListeners;
    }
  }
  _listeners[_count++] = listener;
}
```

容量不够时**翻倍**（第一次是 1），所以 `addListener` 是摊还 O(1)。文档里写的就是"You can add a listener in O(1)"。

### 4.3 `some.notifyListeners()` 的完整流程

```text
notifyListeners()                                    // 413
    ↓
assert(debugAssertNotDisposed(this))                 // 414
    ↓
if (_count == 0) return;                             // 415-417  没有任何监听者，直接返回
    ↓
_notificationCallStackDepth++                        // 430
    ↓
final int end = _count;                              // 432  ← 快照！
    ↓
for (i = 0; i < end; i++)                            // 433
    _listeners[i]?.call()                            // 435  ← 空槽跳过
        ↓ 抛异常？
        FlutterError.reportError(...)                // 437-451  吞掉，继续下一个
    ↓
_notificationCallStackDepth--                        // 455
    ↓
if (depth == 0 && _reentrantlyRemovedListeners > 0)  // 457
    压缩列表，_count = newLength，清零计数              // 459-490
```

循环上界 `end` 取进入本次通知时的 `_count`，跟实时的 `_listeners.length` 分开。即使新监听者被写进 `_count` 之后的槽位，本轮也访问不到它。

`removeListener` 在通知期间会置空槽位。

```dart
// change_notifier.dart:339-363（节选）
void removeListener(VoidCallback listener) {
  // 注意：这个方法允许在 dispose 之后调用
  for (var i = 0; i < _count; i++) {
    final VoidCallback? listenerAtIndex = _listeners[i];
    if (listenerAtIndex == listener) {
      if (_notificationCallStackDepth > 0) {
        // 通知过程中：不移动元素，只置空
        _listeners[i] = null;
        _reentrantlyRemovedListeners++;
      } else {
        _removeAt(i);       // 不在通知过程中：真正移除并可能缩容
      }
      break;
    }
  }
}
```

循环用下标 `i` 遍历 `_listeners` 时，如果移动元素，后面的监听者可能被跳过或重复调用。置空能保住下标，列表里的空槽暂时留着。

监听者内部可以再调用 `notifyListeners`。如果内层调用一结束就压缩列表，外层保存的 `i` 和 `end` 就会失效。列表因此要等最外层通知结束后才压缩。

监听者抛出的异常会在通知循环里捕获，包装成 `FlutterErrorDetails` 后交给 `FlutterError.reportError`。

```dart
// change_notifier.dart:433-453
for (var i = 0; i < end; i++) {
  try {
    _listeners[i]?.call();
  } catch (exception, stack) {
    FlutterError.reportError(
      FlutterErrorDetails(
        exception: exception,
        stack: stack,
        library: 'foundation library',
        context: ErrorDescription('while dispatching notifications for $runtimeType'),
        ...
      ),
    );
  }
}
```

`try { controller.notifyListeners(); } catch (...)` 捕获不到监听者里的异常。要接收这类错误，可以通过 `FlutterError.onError` 处理报告。

第六节的实验可以看到，回调里的断言异常也走这条上报路径。

### 4.4 `dispose` 的两个断言

```dart
// change_notifier.dart:376-393（节选）
void dispose() {
  assert(ChangeNotifier.debugAssertNotDisposed(this));
  assert(
    _notificationCallStackDepth == 0,
    'The "dispose()" method on $this was called during the call to '
    '"notifyListeners()". This is likely to cause errors since it modifies '
    'the list of listeners while the list is being used.',
  );
  ...
  _listeners = _emptyListeners;
  _count = 0;
}
```

这两个断言会阻止重复释放，也会阻止通知进行时释放对象。

`removeListener` 的源码注释说明了释放后的例外。

```dart
// change_notifier.dart:340-344
// This method is allowed to be called on disposed instances for usability
// reasons. Due to how our frame scheduling logic between render objects and
// overlays, it is common that the owner of this instance would be disposed a
// frame earlier than the listeners. Allowing calls to this method after it
// is disposed makes it easier for listeners to properly clean up.
```

`dispose` 之后仍允许调用 `removeListener`，以便监听者在 owner 早一帧释放时正常清理。此时调用 `addListener` 会抛错。

## 五、核心对象：`ChangeNotifier` vs `ObserverList`

框架里有两套观察者实现，容易混淆。

| | `ChangeNotifier`（`change_notifier.dart`） | `ObserverList`（`observer_list.dart`） |
|---|---|---|
| 对外形态 | 公开 API，业务可直接继承 | 框架内部工具，上层几乎不用 |
| 存储 | 定长列表 + `_count` 计数 | 普通 `List` + 惰性 `HashSet` 索引 |
| 重复注册 | 保留重复项，会调用多次 | `ObserverList` 保留重复项；`HashedObserverList` 用计数 |
| 通知期间移除 | 置空占位，通知结束后压缩 | 无特殊处理 |
| 异常处理 | 捕获并 `FlutterError.reportError` | 无，由调用方负责 |
| 空值支持 | 不支持（`addListener` 不接受 null） | 不支持 |

需要向外提供监听接口时，可以用 `ChangeNotifier`。它实现了 `Listenable`，能交给 `ListenableBuilder` 使用。如果只在内部维护一份观察者名单，用 `ObserverList` 即可。第五篇会展开后者。

## 六、源码实验

### 实验 1：通知期间新增的监听者，本轮不生效

```dart
final ChangeNotifier notifier = ChangeNotifier();
final List<String> log = <String>[];

notifier.addListener(() {
  log.add('first');
  notifier.addListener(() => log.add('late'));
});

notifier.notifyListeners();
debugPrint('$log');   // [first]

notifier.notifyListeners();
debugPrint('$log');   // [first, first, late]
```

如果循环用实时的 `_count` 做上界，`late` 会在第一次就被调用。

**实际**：第一次只输出 `[first]`。因为循环上界是进入时的快照 `end`。

### 实验 2：通知期间移除的监听者，立刻不再被调用

```dart
final ChangeNotifier notifier = ChangeNotifier();
final List<String> log = <String>[];
late VoidCallback later;
later = () => log.add('later');

notifier.addListener(() {
  log.add('first');
  notifier.removeListener(later);   // 移除排在后面的监听者
});
notifier.addListener(later);

notifier.notifyListeners();
debugPrint('$log');   // [first]
```

既然移除只是"置空占位"，那 `later` 的槽位已经变成 `null`，循环走到它时会跳过。

实际只输出了 `[first]`。循环体里的 `_listeners[i]?.call()` 用 `?.` 调用，正是为跳过这些空槽。

### 实验 3：同一个监听者注册两次、移除一次，它仍会被调用

`addListener` 的文档也提到了重复注册后的移除行为。

```dart
final ChangeNotifier notifier = ChangeNotifier();
int calls = 0;
final VoidCallback dup = () => calls++;

notifier.addListener(dup);
notifier.addListener(dup);
notifier.notifyListeners();
debugPrint('$calls');    // 2

notifier.removeListener(dup);   // 只移除一个匹配项
notifier.notifyListeners();
debugPrint('$calls');    // 3，还剩一次注册
```

`removeListener` 找到第一个匹配项就 `break`。两个闭包相等，框架无法区分调用方想移除的是哪一次注册，于是剩下的那一项仍会收到通知。

### 实验 4：`dispose` 的断言被 `notifyListeners` 吃掉了

这个实验揭示了 4.3 节 ④ 那条设计的连带后果。

```dart
final ChangeNotifier notifier = ChangeNotifier();
late VoidCallback self;
self = () => notifier.dispose();      // 在通知过程中释放自己
notifier.addListener(self);

try {
  notifier.notifyListeners();
  debugPrint('notifyListeners 正常返回了');
} catch (error) {
  debugPrint('捕获到 ${error.runtimeType}');
}
```

**预测**：`dispose` 里那条 `_notificationCallStackDepth == 0` 的断言会抛出 `AssertionError`，所以应该被 `catch` 捕获。

运行后的输出如下。

```text
notifyListeners 正常返回了
reported=1 first=_AssertionError
```

`AssertionError` 从监听者的调用栈抛出时，被 `notifyListeners` 的 `try` 块捕获。方法通过 `FlutterError.reportError` 上报后正常返回。

这条 `dispose` 断言最终表现为开发期的错误报告。换成监听者主动抛异常，外部调用方同样收不到异常。

### 实验 5：极简复刻

把三个机制都保留下来，去掉诊断与内存跟踪，就是可运行的 `MiniChangeNotifier`。

```dart
import 'dart:ui' show VoidCallback;

class MiniChangeNotifier {
  static final List<VoidCallback?> _empty = List<VoidCallback?>.filled(0, null);

  List<VoidCallback?> _listeners = _empty;
  int _count = 0;
  int _depth = 0;                 // 递归通知层数
  int _removedDuringNotify = 0;   // 通知期间被置空的数量

  bool get hasListeners => _count > 0;

  void addListener(VoidCallback listener) {
    // 1. 容量不够就翻倍
    if (_count == _listeners.length) {
      if (_count == 0) {
        _listeners = List<VoidCallback?>.filled(1, null);
      } else {
        final List<VoidCallback?> next =
            List<VoidCallback?>.filled(_listeners.length * 2, null);
        for (var i = 0; i < _count; i++) {
          next[i] = _listeners[i];
        }
        _listeners = next;
      }
    }
    _listeners[_count++] = listener;
  }

  void removeListener(VoidCallback listener) {
    for (var i = 0; i < _count; i++) {
      if (_listeners[i] == listener) {
        if (_depth > 0) {
          // 2. 通知过程中：置空占位，等最外层结束后统一压缩
          _listeners[i] = null;
          _removedDuringNotify++;
        } else {
          _count -= 1;
          for (var j = i; j < _count; j++) {
            _listeners[j] = _listeners[j + 1];
          }
          _listeners[_count] = null;
        }
        break;
      }
    }
  }

  void notifyListeners() {
    if (_count == 0) {
      return;
    }
    _depth++;
    final int end = _count;                  // 3. 上界快照
    for (var i = 0; i < end; i++) {
      _listeners[i]?.call();                 // 4. 空槽跳过
    }
    _depth--;
    if (_depth == 0 && _removedDuringNotify > 0) {
      final int newLength = _count - _removedDuringNotify;
      var write = 0;
      for (var i = 0; i < _count; i++) {
        final VoidCallback? listener = _listeners[i];
        if (listener != null) {
          _listeners[write++] = listener;
        }
      }
      for (var i = newLength; i < _count; i++) {
        _listeners[i] = null;
      }
      _count = newLength;
      _removedDuringNotify = 0;
    }
  }
}
```

用它跑一遍实验 1～3，会得到和框架实现完全相同的调用序列。

这个版本省略了框架的两个内存优化。`_removeAt` 会等到有效元素数量降到列表长度的一半才重新分配，通知结束后压缩列表时也省略了可以只交换错位元素的分支。这两处省略只影响内存占用，调用序列相同。

用这个例子可以把前面讨论的四个机制同 569 行源码里的对应实现联系起来。

## 七、结论

1. `_listeners` 是定长列表，`_count` 是有效长度；`addListener` 摊还 O(1)（翻倍扩容），`removeListener` 是 O(N) 线性查找。
2. 通知循环用进入时的长度作为上界，所以新增监听者不会在本轮生效。移除时留空槽，等最外层通知结束再压缩。监听者抛出的异常在循环内捕获并上报。
3. 通知过程中 `dispose` 会触发断言，但断言异常同样会被 `notifyListeners` 的 `try` 吃掉，因此调用方只会看到错误上报，外层的捕获逻辑收不到这个异常。`removeListener` 允许在 `dispose` 后调用，`addListener` 不允许。

这 569 行主要解决如何在遍历监听列表时安全地修改它。

## 八、边界声明

- 本文只讲同步通知机制。把 `Listenable` 接到 Widget 重建上的部分（`ListenableBuilder`、`ValueListenableBuilder` 的 `initState` / `didUpdateWidget` / `dispose` 三处配对）留到第九卷。
- `Animation` / `AnimationController` 也是 `Listenable`，但它们的"值"由 Ticker 驱动，留到第五卷篇 21。
- `memory_allocations.dart` 的对象创建/释放事件只在 `kFlutterMemoryAllocationsEnabled` 为真时启用，属于 DevTools 与 leak_tracker 的数据链，这个系列不展开。
- `Listenable.merge` 的实现是 `_MergingListenable`（`change_notifier.dart:495-518`），把增删转发给一组子 `Listenable`。注意它自己不做去重。同一个监听者加进两个子对象，就会被调用两次。
