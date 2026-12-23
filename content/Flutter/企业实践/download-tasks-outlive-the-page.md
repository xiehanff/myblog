---
title: 退出页面以后，下载还该继续吗？一次动画资源重构
date: 2026-12-14
---

# 退出页面以后，下载还该继续吗？一次动画资源重构

角色主页打开时，画面上会先垫一张静态图，同时在后台把体积比较大的动画包拉下来。之前一直有个两难的地方。要是退页就取消下载，用户返回列表再点进来，前面传的部分全白费，还得重新等一遍；可要是退页什么都不管，等动画下完，回调可能打到已经销毁的页面上，碰上用户切去别的角色了，甚至会把正在播放的内容顶掉。

说到底，就是把页面展示和资源下载耦合太紧了。后来干脆把这两件事拆开，各管各的。

## 退页只取消订阅，不取消下载

解耦之后，页面只关心眼下要画什么。没就绪时显示静态图，有进度就更新进度，资源齐了再切到动画。退页时停掉播放器，顺带把下载监听摘掉就行了。只要 App 没被杀掉、底层传输还在跑，下载任务照常继续。用户再点回这个角色，或者从别的入口打开同版本的动画包，直接复用正在跑的任务，不用重下。

下载本身交给下载服务统一管，按包名和版本建索引，排队、下载、校验、解压和缓存状态都在这一层收口。就算用户早切到了别的角色，旧任务下完也只会写入对应资源的缓存目录。页面收到回调前，还会核对一遍当前展示的角色和请求对不对得上，对不上就不切动画。

不过清缓存得单独处理。用户主动点了清缓存，之前发起的安装任务哪怕已经拿到了完整文件，也不允许再写回正式缓存。所以退页和清缓存走了两条路，退页只是解除监听，清缓存会直接把这一批旧任务作废。

## 为什么留两个并发名额

完全串行的话，前面撞上一个很慢的大包，后面的小包只能跟着干等。但要是完全不限并发，用户连着快速切几个页面，一堆任务一起抢带宽和磁盘，当前正在看的页面反而播得更慢。

折中下来，这次给网络传输留了 2 个并发名额。大包 A 和小包 B 可以同时传，B 不用等 A，第三个包 C 在队列里排着。这个名额只限制下载调度，不管解压；同一个版本的重复请求会合并成一个任务，只占一个名额。至于 2 这个数字后面要不要调，得看当前页等待时长、队列积压和弱网重试率，单看某个文件的峰值下载速度意义不大。

超时判断也分开了。任务还在排队时连名额都没拿到，真正开始传输之后才谈得上下载停滞。混用同一个短超时，很容易把排队中的正常任务误判成失败。另外，单次调用的结果照样拿 Dart 的 `Future` 等着，排队、进度、重试、作废这些跨页面的状态，统一由下载服务维护。

## 超时和清缓存后的迟到回调

普通的网络报错很好测，让下载器返回失败，确认页面回退到静态图就行。真正折腾人的是时序。上层已经超时或者把缓存清掉了，底层过了半天又把旧结果回调回来。除了看页面有没有报错，还得确认旧文件不会混进正式缓存，也别影响下一次恢复。

用可控时序的假下载器，可以把两种容易踩坑的边界复现出来。

一种是入队回复迟到。测试里把底层的入队回复卡住，等上层触发超时以后，再让底层返回拒绝入队。这条链路有个隐蔽的坑，拒绝入队之后不会再触发下载结束回调，如果清理逻辑依赖结束回调，临时目录就会漏掉。用例会专门检查临时目录和旧任务记录有没有正常回收。

另一种是清缓存后旧文件才落盘。测试里作废旧任务并清空缓存，把旧任务的文件落盘和完成回调放进服务重新初始化的窗口里，同时再发起一个新任务。最后核对两件事，旧版本查不到，新包能正常装上，保证拦住旧数据的同时没影响后面的任务。

这里得把两个标识分开看。包名加版本负责判断是不是同一个资源，决定能不能复用；单次下载的任务 ID 负责判断是不是同一次尝试，决定结果还能不能发布。举个例子，包 A 第一次下载超时，重试已经开始了，第一次的结果这时候才到达。服务核对任务 ID 对不上，只会删掉第一次的临时文件，不会改动重试任务的状态。资源安装前会依次做校验和解压，最终写入前再确认一遍当前任务 ID 依然有效；服务启动恢复时，也会跳过已经作废的临时文件。

### 用 Dart 模拟旧任务最后回来

下面这段独立的 Dart 3 示例保存成 `download_demo.dart`，运行 `dart run download_demo.dart` 就能看效果。它只演示两个传输名额和正式资源的写入规则，用 `Completer` 控制先后顺序，用字符串代替临时文件名，不依赖 Flutter、下载插件和网络，也不用延时去赌时序。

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

跑通以后，可以试着把 `installed[key] = staged` 前面那层身份判断删掉再跑一次。最后完成的旧任务会把 `a-new.tmp` 覆盖回 `a-old.tmp`，后面的检查就会报错。光靠资源键，分不清回来的到底是哪一次下载。超时处理也一样，把 `invalidate` 改成只检查资源键，新启动的重试转头就会被迟到的旧超时通知作废。

这个例子省掉了页面订阅、同包合并、真实解压、文件删除和重启恢复。如果底层一直没有终态，传输名额也不会强行归还，生产环境里得单独处理停滞、取消和回收。还有一点，生产代码里写正式目录往往是异步的，不能只在前面的步骤查一次身份就放心，要把最终判定和发布放进同一个串行区间里，清缓存也守同一条边界。要是有系统级任务恢复，还得能认出已经作废的历史任务。

不过这些单测覆盖的只是指定时序下的状态流转，弱网、杀进程和系统后台调度还是得拿真机另外测。好在改完之后，哪怕下载还在排队、失败了或者回调来晚了，页面有静态图顶着不会卡住操作，后面的任务也能接着往下走。
