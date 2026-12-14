---
title: 退出页面以后，下载还该继续吗？一次动画资源重构
date: 2026-12-14
---

# 退出页面以后，下载还该继续吗？一次动画资源重构

角色主页通常先展示一张静态图，同时异步下载体积较大的动画包。如果用户退回列表再重新点进来，此前退页时直接取消下载，已传完的部分就白费了，还得重新等；如果退页时什么都不处理，下载完成后可能把结果回调给已经销毁的页面，甚至覆盖掉别的页面正在展示的角色。

根源在于页面展示和资源下载绑在了一起。重构的思路很简单：把这两件事拆开。

## 退页只取消订阅，不取消下载

页面只管当前界面的状态：先显示静态图，有下载进度就展示进度，资源就绪后再切到动画。页面退出时，停掉播放器并解除对下载任务的监听，只要应用和底层传输仍在运行，下载不因退页而取消。用户再次进入这个页面，或者从其他入口访问同一个版本的动画包，都可以直接复用正在进行的任务，不用重新下载。

下载服务按“包名 + 版本”统一管理资源，负责排队、下载、校验、解压和缓存状态。哪怕用户切到了别的角色，旧任务下完也只会写入对应资源的缓存；页面收到回调前会核对当前展示的角色和请求是否匹配，不匹配就不切换动画。

清缓存是另一回事。用户主动清理缓存时，之前发起的安装任务即使已经拿到了完整文件，也不能再写回正式缓存。所以退页和清缓存分开处理：退页只解除监听，清缓存则直接作废这批任务。

## 为什么留两个并发名额

串行下载最省事，但如果排在前面的大包很慢，后面的小包也只能干等。完全不限并发也不行，用户快速切几个页面时，多个任务一起抢带宽和磁盘，当前页反而更慢播出来。

这次先设了 2 个网络传输并发名额。大包 A 和小包 B 可以同时传，B 不用等 A，第三个包 C 进队列等待。这个名额只限制下载调度，不管解压；同版本的重复请求会合并成一个任务，只占一个名额。2 个名额是初始值，后续要不要调，看当前页等待时长、队列积压和弱网重试率，而不是单文件峰值速度。

超时也要拆开算：排队阶段任务还没拿到名额，开始传输后才涉及下载停滞。混用同一个短超时，会把正在排队的正常任务误判为失败。另外，单次调用的结果仍然可以用 Dart 的 `Future` 去等，但排队、进度、重试和作废这些跨页面的状态，统一由下载服务维护。

## 超时和清缓存后的迟到回调

普通的网络报错很好测，让下载器返回失败，确认页面回退到静态图就行。麻烦的是时序问题：上层已经超时或清了缓存，底层过了一会儿才把旧结果回调回来。测试除了看页面有没有报错，还要确认旧文件不会混进正式缓存，也不会影响下一次恢复。

用可控时序的假下载器，可以稳定复现这两种边界：

- **入队回复迟到**：先卡住底层的入队回复，让上层触发超时，再让底层返回拒绝入队。在这条链路里，拒绝入队后不会再触发“下载结束”回调，如果清理逻辑依赖结束回调，临时目录就会泄漏。测试需要验证临时目录和旧任务记录都能正常回收。
- **清缓存后旧文件才落盘**：先作废旧任务并清空缓存，再把旧任务的文件落盘和完成回调放进服务重新初始化的窗口里，同时发起一个新任务。测试需要验证旧版本查不到，新包能正常安装，确保清理逻辑既拦住了旧数据，也没影响后续任务。

这里需要区分两个标识：包名加版本用来判断是否同一个资源（决定能否复用），单次下载的任务 ID 用来判断是否同一次尝试（决定能否发布结果）。比如包 A 第一次下载超时，重试已经开始了，这时第一次的结果才到达，服务只会删掉第一次的临时文件，不会改动重试任务的状态。资源安装前会依次做校验、解压，最后再确认当前任务 ID 依然有效；服务启动恢复时也会跳过已经作废的临时文件。

### 用 Dart 把“旧任务最后回来”跑一遍

下面是独立的 Dart 3 示例，保存成 `download_demo.dart`，运行 `dart run download_demo.dart`。它只模拟**两个传输名额和正式资源的写入规则**。用 `Completer` 控制传输先后，用字符串代替临时文件名，不依赖 Flutter、下载插件或网络，也不拿延时碰运气。

```dart
import 'dart:async';
import 'dart:collection';

class TransferQueue {
  final _waiting = Queue<Future<void> Function()>();
  int _running = 0;

  Future<T> run<T>(Future<T> Function() transfer) {
    final result = Completer<T>();
    _waiting.add(() async {
      try {
        result.complete(await transfer());
      } catch (error, stack) {
        result.completeError(error, stack);
      } finally {
        _running--;
        _drain(); // 一个传输结束，才让排队任务接上。
      }
    });
    _drain();
    return result.future;
  }

  void _drain() {
    while (_running < 2 && _waiting.isNotEmpty) {
      _running++;
      unawaited(_waiting.removeFirst()());
    }
  }
}

class Installer {
  final _queue = TransferQueue();
  final _current = <String, Object>{};
  final installed = <String, String>{};
  final discarded = <String>[];

  // 超时也要携带尝试身份，旧超时不能取消已经开始的重试。
  void invalidate(String key, Object attempt) {
    if (identical(_current[key], attempt)) _current.remove(key);
  }

  ({Object attempt, Future<void> done}) start(
    String key,
    Future<String> Function() transfer,
  ) {
    final attempt = Object();
    _current[key] = attempt;
    return (attempt: attempt, done: _install(key, attempt, transfer));
  }

  Future<void> _install(
    String key,
    Object attempt,
    Future<String> Function() transfer,
  ) async {
    try {
      final staged = await _queue.run(transfer);
      // 实际项目会先校验和解压，再在最终写入前检查身份。
      if (!identical(_current[key], attempt)) {
        discarded.add(staged);
        return;
      }
      installed[key] = staged;
    } finally {
      if (identical(_current[key], attempt)) _current.remove(key);
    }
  }
}

void check(bool ok, String reason) {
  if (!ok) throw StateError(reason);
}

Future<void> main() async {
  final service = Installer();
  final started = <String>[];

  ({Object attempt, Future<void> done}) enqueue(
    String key,
    String label,
    Completer<String> gate,
  ) {
    return service.start(key, () {
      started.add(label);
      return gate.future;
    });
  }

  final a1 = Completer<String>();
  final a2 = Completer<String>();
  final b = Completer<String>();
  final c = Completer<String>();

  final firstA = enqueue('A@1', 'A 第一次', a1);
  final runB = enqueue('B@1', 'B', b);
  final runC = enqueue('C@1', 'C', c);
  check(started.length == 2, 'A 和 B 在传时，C 应排队');

  b.complete('b.tmp');
  await runB.done;
  check(started.last == 'C', 'B 传完后 C 应开始，不必等 A');
  c.complete('c.tmp');
  await runC.done;

  service.invalidate('A@1', firstA.attempt);
  final retryA = enqueue('A@1', 'A 重试', a2);
  service.invalidate('A@1', firstA.attempt); // 模拟旧超时通知再次到达。
  a2.complete('a-new.tmp');
  await retryA.done;
  check(service.installed['A@1'] == 'a-new.tmp', '旧超时作废了新任务');

  a1.complete('a-old.tmp'); // 故意让第一次尝试最后才完成。
  await firstA.done;
  check(service.installed['A@1'] == 'a-new.tmp', '旧结果覆盖了正式资源');
  check(service.discarded.contains('a-old.tmp'), '旧结果应进入清理路径');
  print('通过：C 等到了空位，A 的迟到结果没有覆盖重试');
}
```

这段代码最值得试的一步：临时删掉 `installed[key] = staged` 前的身份判断，再运行一次。最后完成的旧任务就会把 `a-new.tmp` 换回 `a-old.tmp`，检查会失败。同一个资源键并不能证明这就是同一次下载，超时处理也一样：如果把 `invalidate` 改成只检查资源键，重试就会被迟到的旧通知作废。

这个示例刻意不实现页面订阅、同包合并、真实解压、文件删除和重启恢复。如果底层一直没有终态，这个示例也不会强行归还它的传输名额；生产里需要单独处理停滞、取消和回收。生产里如果写正式目录本身是异步的，不能只在更早的地方检查一次身份；要把**最终有权写入的判定和发布**放到同一个串行化区间，清缓存也遵守同一个边界。若有系统级任务恢复，还要能辨认已经作废的历史任务。

这些单测覆盖的是指定时序下的状态流转，弱网、杀进程和系统后台调度还是需要真机另外验证。重构之后，不管资源在排队、失败还是回调迟到，页面都有静态图兜底、不阻塞操作，后续的正常下载也能继续走完。
