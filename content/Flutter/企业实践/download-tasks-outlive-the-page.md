---
title: 退出页面以后，下载还该继续吗？一次动画资源重构
date: 2026-12-14
---

# 退出页面以后，下载还该继续吗？一次动画资源重构

这是某个线上 Flutter 项目里角色动画资源下载层的重构记录。文中的 `PackDownloadService` 从生产实现脱敏精简而来，省去了接口域名、日志上报和老数据迁移，只保留任务调度、超时判定和缓存发布的代码。

## 为什么动画包要按需下载

App 里有角色主页和好友访问页。1 阶角色动效体积小，直接打进安装包的 `assets/` 目录；高阶角色每个对应一个带版本号的 `.zip` 动画资源包，里面有静态备用图、透明动作视频、全屏过场视频和悬浮窗 Lottie JSON，单包常在几十 MB。

把所有高阶包都放进安装包不现实，只能按需从 CDN 拉取，校验 MD5 后解压到本地沙盒缓存。打开角色主页或好友页时页面要立刻可操作，不能停在全屏加载页等下载，所以先展示静态图，后台拉完解压好再切到动画。

本地目录按临时区和正式区两层存放。下载中的 `.zip` 和解压中间目录暂存在 `.incoming/<taskId>/` 里，校验和解压都通过后再原子重命名迁入 `<packName>/<md5>/` 正式目录。

```text
<Documents>/anim_packs/
  ├── .incoming/<taskId>/      # 临时目录：下载中的 ZIP、.abandoned 标记、extracted/
  └── <packName>/<md5>/        # 正式缓存目录：校验与解压完成后原子 rename 迁入
```

## 下载绑在页面上为什么两头落空

早期写法比较直接，进入页面时在 `initState` 启动下载，回调和任务状态都留在 `State` 里：

```dart
// 重构前的典型写法：下载生命周期直接绑在页面 State 上
class _OldRolePageState extends State<OldRolePage> {
  String? _taskId;
  bool _ready = false;

  @override
  void initState() {
    super.initState();
    _taskId = LegacyDownloader.start(
      url: widget.pack.url,
      onComplete: (dir) {
        // 隐患 1：退页后没取消，回调可能打到已销毁的页面
        // 隐患 2：切到新角色后，旧回调可能把正在播的动画顶掉
        setState(() => _ready = true);
      },
    );
  }

  @override
  void dispose() {
    // 选择 A：退页就取消，用户返回列表再点进来，前面传了 60% 全白费
    // 选择 B：退页不取消，就会撞上上面两条回调隐患
    LegacyDownloader.cancel(_taskId);
    super.dispose();
  }
}
```

退页时取消下载，用户返回列表再点进来，前面传了大半的包全作废，还得从头再等一遍。退页时放着不管，等文件下完，回调可能打到已经销毁的页面上，碰上用户早就切去了别的角色，甚至会把正在播放的内容顶掉。

绑定到页面还会顺带引出别的问题。角色主页和好友主页同时打开同一个版本的包，会各自发起下载，白耗带宽和磁盘。用户连续快速切页时，多个大包一起抢带宽，当前正在看的页面反而加载变慢。排队等待和传输停滞共用同一个短超时，排在后面的正常任务会被前面的慢包拖成失败。用户点了清缓存后，已经交给原生的下载任务没立刻停住，过一会儿文件落盘又把旧版本写回了正式缓存。

说到底，就是页面展示和资源下载耦合太紧了。重构时把它们拆开，下载归全局服务管，页面只订阅眼下要看的那个包。

## 把页面订阅和下载服务拆开

改完后的结构分三层。页面层只管画静态图、显示进度和切走时取消监听。全局 `PackDownloadService` 按 `(fileName, md5)` 合并请求，维护状态机、超时看门狗和缓存目录。底层的 `background_downloader` 负责实际传输并限制并发槽位。

```text
页面层（角色主页 / 好友主页）
  ├── 进入时订阅 requestInstall(pack) 或等待 ensureInstalled(pack)
  └── 退出时只摘掉监听，不取消下载
        │
        ▼
PackDownloadService（进程内全局单例）
  ├── 按 (fileName, md5) 在 _requests 里合并重复请求
  ├── 维护 queued / downloading / installing / ready / failed / cancelled
  └── 管理 .incoming/ 临时区、MD5 校验、解压与原子发布
        │
        ▼
原生后台下载器（background_downloader）
  └── holdingQueue = 2 路网络传输，独立于页面生命周期
```

### 服务层入口与状态模型

对外提供了三个入口。要画进度条或重试按钮的页面调用 `requestInstall(pack)`，拿回一个 `ValueListenable<PackInstallState>`。只需要等最终结果的调用方用 `ensureInstalled(pack)`。只想检查本地装没装好、绝不触发下载的地方（比如判断升级动效能不能立刻播）调 `findInstalled(pack)`。

```dart
enum PackInstallPhase {
  queued,
  downloading,
  installing,
  ready,
  failed,
  cancelled,
}

class PackInstallState {
  const PackInstallState(
    this.phase, {
    this.progress,
    this.installed,
    this.error,
  });

  final PackInstallPhase phase;
  final double? progress;
  final InstalledPack? installed;
  final Object? error;
}

class PackDownloadService extends ChangeNotifier {
  final _requests = <(String, String), _PackJob>{};
  final _downloads = <String, _PackJob>{};
  int _clearGeneration = 0;
  int? _cacheReadyGeneration;
  Future<void>? _clearing;

  /// 页面展示进度或重试时使用；退页只解除监听，不取消下载。
  ValueListenable<PackInstallState> requestInstall(ResourcePack pack) =>
      _requestInstall(pack).state;

  /// 只需要最终安装结果的调用方使用。
  Future<InstalledPack> ensureInstalled(ResourcePack pack) async =>
      (await _requestInstall(pack).result.future) ??
      (throw const PackInstallCancelled());

  /// 只查本地正式缓存目录，不触发下载。
  Future<InstalledPack?> findInstalled(ResourcePack pack) async {
    final generation = _clearGeneration;
    if (_clearing != null) return null;
    await _prepareLocalCache();
    if (generation != _clearGeneration || _clearing != null) return null;
    final installed = _installedPack(pack.fileName, pack.md5);
    return Directory(installed.directoryPath).existsSync() ? installed : null;
  }

  _PackJob _requestInstall(ResourcePack pack) {
    final key = (_zipFileName(pack.fileName), _requireMd5(pack.md5));
    final active = _requests[key];
    // 同一份 (fileName, md5) 在途且仍有效，直接复用同一个任务。
    if (_clearing == null && active != null && !_invalid(active)) {
      return active;
    }

    final job = _PackJob(key.$1, generation: _clearGeneration)
      ..md5 = key.$2
      ..key = key;
    if (_clearing != null) {
      _settle(job, cancelled: true);
      return job;
    }

    // 本地已装好时直接结算为 ready，避免界面闪一下 queued。
    if (_cacheReadyGeneration == _clearGeneration) {
      final installed = _installedPack(key.$1, key.$2);
      if (Directory(installed.directoryPath).existsSync()) {
        _settle(job, installed: installed);
        return job;
      }
    }

    _requests[key] = job;
    _arm(job, _preparationTimeout);
    scheduleMicrotask(() {
      if (_invalid(job)) return;
      notifyListeners();
      unawaited(_run(job, pack));
    });
    return job;
  }
}
```

`_cacheReadyGeneration == _clearGeneration` 命中本地目录时会直接结算成 `ready`，页面切回来不会闪一帧等待状态。新建的 `_PackJob` 都带着创建时的 `_clearGeneration`，清缓存拦截旧任务靠的就是这个代次。

### 页面订阅与切页防串台

页面用 `ValueListenableBuilder` 绑定 `_task`，`State` 销毁时 Flutter 会自动摘掉监听，不用在 `dispose` 里去动下载任务。

```dart
class _RolePackViewState extends State<RolePackView> {
  late ValueListenable<PackInstallState> _task;

  @override
  void initState() {
    super.initState();
    _task = PackDownloadService.instance.requestInstall(widget.pack);
  }

  @override
  void didUpdateWidget(covariant RolePackView oldWidget) {
    super.didUpdateWidget(oldWidget);
    if (oldWidget.pack.fileName != widget.pack.fileName ||
        oldWidget.pack.md5 != widget.pack.md5) {
      _task = PackDownloadService.instance.requestInstall(widget.pack);
    }
  }

  @override
  Widget build(BuildContext context) {
    return ValueListenableBuilder<PackInstallState>(
      valueListenable: _task,
      builder: (context, state, _) {
        if (state.installed case final installed?) {
          return RoleAnimationStage(pack: installed);
        }
        final canRetry = state.phase == PackInstallPhase.failed ||
            state.phase == PackInstallPhase.cancelled;
        return Column(
          children: [
            RoleStaticFallback(pack: widget.pack), // 未就绪时先垫静态图，不阻塞操作
            if (canRetry)
              TextButton(
                onPressed: () => setState(() {
                  _task = PackDownloadService.instance.requestInstall(widget.pack);
                }),
                child: const Text('重试'),
              )
            else if (state.progress case final progress?)
              LinearProgressIndicator(value: progress),
          ],
        );
      },
    );
  }
}
```

如果某个业务控制器走的是 `await service.ensureInstalled(pack)` 这种异步等待路线，拿到 `installed` 后切换动画之前，一定要核对页面是否还在，以及当前展示的角色和版本键对不对得上。

```dart
final expectedKey = '${target.roleId}:${target.grade}';
final installed = await PackDownloadService.instance.ensureInstalled(pack);
// 异步回来时，用户可能已经退页，或者切到了别的角色。
if (!mounted || _currentTargetKey != expectedKey) return;
setState(() => _activePack = installed);
```

就算任务在后台继续跑完了，结果也只会写入对应版本的正式缓存目录。用户切回这个角色时直接命中本地文件，不会把别的角色画面顶掉。

## 为什么留两个并发名额

完全串行的话，前面撞上一个很慢的大包，后面的小包只能跟着干等。完全不限并发，用户连着快速切换几个角色页，一堆任务同时抢带宽和磁盘，当前正在看的页面反而加载得更慢。

折中下来，底层传输队列留了 2 个并发名额。大包 A 和小包 B 可以同时传，B 不用等 A，第三个包 C 在队列里排着。这个名额只限制网络下载调度，不管解压；同一版本的重复请求在 `_requests` 里已经合并，只占一个名额。至于 2 这个数字以后要不要调，得看当前页等待时长、队列积压和弱网重试率，单看某个文件的峰值下载速度意义不大。

超时判断也拆开了。任务还在排队时连名额都没拿到，真正开始传输之后才谈得上下载停滞。混用同一个短超时，很容易把排队中的正常任务误判成失败。

### 2 路传输队列和分段超时

初始化下载服务时给 `background_downloader` 配置 2 个传输槽位，再配合 `_arm` 和 `_onDeadline` 分阶段检查超时。

```dart
static const _transferSlots = 2;
static const _queueTimeout = Duration(minutes: 3);
static const _maxQueueWait = Duration(minutes: 45);
static const _transferStallTimeout = Duration(minutes: 2);
static const _installTimeout = Duration(minutes: 2);

// 初始化原生下载器时限制同时传输的任务数。
await downloader.configure(
  globalConfig: [(Config.holdingQueue, (_transferSlots, null, null))],
);

void _arm(_PackJob job, Duration timeout) {
  job.watchdog?.cancel();
  job.watchdog = Timer(timeout, () => unawaited(_onDeadline(job)));
}

Future<void> _onDeadline(_PackJob job) async {
  if (_invalid(job) || job.finishing) return;
  final phase = job.state.value.phase;
  final id = job.taskId;

  // 排队阶段到期时，先回查原生数据库里是否已经有了终态。
  if (id != null && !job.extracting) {
    final record = await FileDownloader().database.recordForId(id);
    if (record != null && record.status.isFinalState) {
      _onStatus(TaskStatusUpdate(record.task, record.status));
      return;
    }
  }

  // 如果还在排队且 2 个传输槽位都被活跃任务占满，说明只是在等名额，继续续期。
  if (phase == PackInstallPhase.queued && id != null) {
    final busySlots = _downloads.values
        .where(
          (other) =>
              !identical(other, job) &&
              !_invalid(other) &&
              other.state.value.phase == PackInstallPhase.downloading &&
              other.watchdog?.isActive == true,
        )
        .length;
    final remaining = _maxQueueWait - job.queueAge.elapsed;
    if (busySlots >= _transferSlots && remaining > Duration.zero) {
      _arm(job, remaining < _queueTimeout ? remaining : _queueTimeout);
      return;
    }
  }

  _markAbandoned(job);
  _settle(job, error: TimeoutException('资源等待超时，请重试'));
  if (!job.extracting && id != null) {
    await _cancelAbandoned(job, id);
  }
}

void _onProgress(TaskProgressUpdate update) {
  // 负值是插件的状态标记，不是收到字节的证据。
  if (update.progress <= 0 || update.progress >= 1) return;
  final job = _downloads[update.task.taskId];
  if (job == null || _invalid(job) || job.extracting || job.finishing) return;
  if (update.progress <= (job.progress ?? -1)) return;

  job.progress = update.progress;
  _setPhase(job, PackInstallPhase.downloading, progress: update.progress);
  // 拿到单调递增的进度后，切到较短的传输停滞超时。
  _arm(job, _transferStallTimeout);
  notifyListeners();
}
```

排队阶段在两个槽位都被占满时可以继续续期，不会被前面两个慢包拖成失败。收到 `0 < progress < 1` 的有效增量进度后，看门狗切到较短的停滞超时；进入解压后再切到 `_installTimeout`。

单次调用的结果照样拿 Dart 的 `Future` 等着，排队、进度、重试、作废这些跨页面的状态，统一由 `PackDownloadService` 维护。

## 清缓存、超时重试和迟到回调

普通的网络报错很好测，让下载器返回失败，确认页面退回静态图就行。真正折腾人的是时序。上层已经超时或者把缓存清掉了，底层过了半天又把旧结果回调回来。除了看页面有没有报错，还得确认旧文件不会混进正式缓存，也别影响下一次恢复。

这里有两个标识要分开看。资源键 `(fileName, md5)` 用来判断是不是同一个资源，决定能不能合并复用。单次尝试的身份（`taskId` 加上清缓存代次 `_clearGeneration`）用来判断是不是同一次有效尝试，决定结果还能不能发布进正式目录。比如包 A 第一次下载超时，用户已经触发了重试，第一次的结果这时候才到达。服务核对身份对不上，只会删掉第一次的临时文件，不会改动重试任务的状态。

### 清缓存作废与原子发布

退页只是解除监听，清缓存走了另一条路。用户主动点清缓存后，之前发起的安装任务哪怕已经拿到了完整 `.zip`，也不允许再写回正式缓存。

```dart
bool _invalid(_PackJob job) =>
    job.terminal || job.generation != _clearGeneration || _clearing != null;

void _markAbandoned(_PackJob job) {
  job.abandoned = true;
  if (!job.extracting && job.taskId != null) {
    _retiredTransfers[job.taskId!] = job;
  }
  final staging = job.staging;
  if (staging == null || !staging.existsSync()) return;
  // 落盘 .abandoned 标记，防止冷启动恢复时把作废目录当成待安装资源。
  File('${staging.path}/.abandoned').createSync();
}

Future<void> _clearAllCache() async {
  // _clearGeneration 在入口 clearAllCache() 中已递增，所有旧代次任务立即失效。
  final jobs = {..._requests.values, ..._downloads.values, ..._installations.keys};
  for (final job in jobs) {
    _markAbandoned(job);
    _settle(job, cancelled: true);
  }
  _requests.clear();
  _downloads.clear();

  // 取消原生队列并等待仍在解压的 isolate 收尾，清理目录树时避开仍被占用的 staging。
  final activeIds = await FileDownloader().allTaskIds(group: _group);
  if (activeIds.isNotEmpty) {
    await FileDownloader().cancelTasksWithIds(activeIds);
  }
  await FileDownloader().database.deleteAllRecords(group: _group);
  await _clearCacheTree(
    cacheDir,
    _installations.keys.map((job) => job.staging?.path).nonNulls.toSet(),
  );
}

Future<void> _installDownloaded(_PackJob job, TaskStatusUpdate? update) async {
  try {
    final staging = job.staging!;
    final zipPath = '${staging.path}/${job.fileName}';
    // 校验错误 JSON 与文件 MD5，必要时核对远端版本（此处略）。
    final version = await _verifyArchiveAndResolveVersion(zipPath, job, update);
    if (_invalid(job)) return;

    final destination = Directory(_installedPack(job.fileName, version).directoryPath);
    if (!destination.existsSync()) {
      final extracted = Directory('${staging.path}/extracted');
      await _extract(zipFilePath: zipPath, targetDirPath: extracted.path);
      // 解压完成后、最终落盘前再核对一次任务是否依然有效。
      if (_invalid(job)) return;
      destination.parent.createSync(recursive: true);
      if (!destination.existsSync()) extracted.renameSync(destination.path);
    }
    if (!_invalid(job)) await _finish(job, installed: _installedPack(job.fileName, version));
  } finally {
    // 已被作废的任务在解压退出后自己负责回收临时目录。
    if (job.abandoned) await _cleanStaging(job.staging, job.taskId);
  }
}
```

清缓存时会跳过 `_installations` 仍占用的 `staging` 路径，等解压 isolate 退出后在 `finally` 里自行删掉。正式缓存目录 `<packName>/<md5>/` 只接受 `extracted.renameSync(destination.path)` 这一步迁入，不会把半个解压目录露在外面。

### 用假下载器复现两种时序边界

线上偶发的竞态很难靠手动弱网重现。我们在测试里用假下载器控制每一步回复的时机，测了两种容易出问题的时序。

一种是入队回复迟到。测试里把底层的入队回复卡住，等上层触发超时把任务标记成 `abandoned` 之后，再让底层返回拒绝入队（`accepted == false`）。拒绝入队之后不会再触发下载结束回调，如果清理逻辑只等结束回调，临时目录就会漏在磁盘上。所以在 `await enqueued` 回来后要显式收尾：

```dart
final accepted = await enqueued;
if (_invalid(job)) {
  if (job.abandoned) {
    if (accepted) {
      await _cancelAbandoned(job, task.taskId);
    } else {
      // 底层明确拒绝入队，不会再有终态回调，立刻回收临时目录和记录。
      await _reapRetiredTransfer(job, task.taskId);
    }
  }
  return;
}
```

另一种是清缓存后旧文件才落盘。测试里作废旧任务并清空缓存，故意让旧任务恰好卡在原生队列移交的间隙里，然后把旧文件的落盘和完成回调放进服务重新初始化的窗口里，同时再发起一个新任务。借助 `_retiredTransfers` 和落盘的 `.abandoned` 标记，最后核对两件事：旧版本查不到，新包能正常装上，保证拦住旧数据的同时没影响后面的任务。

## 用 Dart 模拟并发排队与旧任务最后回来

下面这段独立的 Dart 3 示例保存成 `download_demo.dart`，运行 `dart run download_demo.dart` 就能直接验证。它省去了 Flutter、原生插件和磁盘操作，只用 `Completer` 精确控制先后顺序，演示 2 路传输队列和 `attempt` 尝试身份如何拦住迟到的旧超时与旧结果。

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

不过单测覆盖的只是指定时序下的状态流转，弱网、杀进程和系统后台调度还是得拿真机另外测。好在改完之后，哪怕下载还在排队、失败了或者回调来晚了，页面有静态图顶着不会卡住操作，后面的任务也能接着往下走。
