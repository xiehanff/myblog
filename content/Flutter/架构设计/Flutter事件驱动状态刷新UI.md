---
date: 2027-01-03
---

# Flutter 页面状态机实战：sealed class + 事件驱动状态 + 状态驱动 UI

> 适合读者：已经能写 Flutter 页面，但在复杂页面中经常遇到 `isLoading`、`hasError`、`data`、`isRefreshing`、`isLoadingMore` 等状态混乱问题的开发者。  
> 核心目标：用 Dart 3 的 `sealed class` 建模页面事件与页面状态，让 UI 不再直接修改业务状态，而是通过事件驱动状态迁移，再由状态驱动 UI 渲染。

---

想直接看实战，可以先看[第五章的列表页建模](#五文章列表页状态机建模)，再运行[第六章的完整示例](#六完整可运行-flutter-示例)，最后对照[第八章的状态流转表](#八状态流转图与状态流转表)检查加载、刷新和重试的结果。

## 目录

- [零、本文解决什么问题](#零本文解决什么问题)
- [一、普通写法为什么会失控](#一普通写法为什么会失控)
- [二、状态机的基本思想](#二状态机的基本思想)
- [三、Event、State、Controller、UI 分别负责什么](#三eventstatecontrollerui-分别负责什么)
- [四、先用最小示例理解状态机闭环](#四先用最小示例理解状态机闭环)
- [五、文章列表页状态机建模](#五文章列表页状态机建模)
- [六、完整可运行 Flutter 示例](#六完整可运行-flutter-示例)
- [七、逐段源码讲解](#七逐段源码讲解)
- [八、状态流转图与状态流转表](#八状态流转图与状态流转表)
- [九、为什么这种写法比多个 bool 更稳定](#九为什么这种写法比多个-bool-更稳定)
- [十、如何验证示例可运行](#十如何验证示例可运行)
- [十一、如何做单元测试](#十一如何做单元测试)
- [十二、真实项目中如何继续升级](#十二真实项目中如何继续升级)
- [十三、GetX 中如何使用同样的状态机思想](#十三getx-中如何使用同样的状态机思想)
- [十四、和 Bloc / Cubit / Redux / MVI / Elm 的关系](#十四和-bloc-cubit-redux-mvi-elm-的关系)
- [十五、GitHub 上值得参考的开源项目](#十五github-上值得参考的开源项目)
- [十六、什么时候不建议使用状态机](#十六什么时候不建议使用状态机)
- [十七、常见错误与反模式](#十七常见错误与反模式)
- [十八、练习题](#十八练习题)
- [十九、总结](#十九总结)

---

# 零、本文解决什么问题

很多 Flutter 页面一开始都很简单：

- 进入页面，请求数据；
- 请求中显示 loading；
- 请求成功显示列表；
- 请求失败显示错误；
- 没有数据显示空页面。

刚开始你可能会这么写：

```dart
bool isLoading = false;
bool hasError = false;
bool isEmpty = false;
List<Article> articles = [];
String? errorMessage;
```

页面少的时候，这种写法看起来没有问题。

但是随着业务继续增加：

- 下拉刷新；
- 上拉加载更多；
- 搜索；
- 筛选；
- 删除；
- 重新加载；
- 局部更新；
- 提交中；
- 失败后保留旧数据；
- 请求返回顺序错乱；
- 多个按钮同时触发请求。

状态变量会越来越多：

```dart
bool isLoading = false;
bool isRefreshing = false;
bool isLoadingMore = false;
bool hasError = false;
bool isEmpty = false;
bool hasMore = true;
bool isSubmitting = false;

List<Article> articles = [];
String? errorMessage;
String keyword = '';
int page = 1;
```

这时候页面就不再是“简单页面”，而是一个隐含的状态机。

问题在于：

> 你明明在写状态机，但代码里没有显式表达状态机。

本文要解决的就是这个问题：

> 用 `sealed class` 明确建模页面事件和页面状态，让页面状态从“零散变量”升级为“有限状态集合”。

最终目标是形成这样的单向数据流：

```text
UI -> Event -> Controller -> State -> UI
```

也就是：

1. UI 不直接修改业务状态；
2. UI 只分发事件；
3. Controller 接收事件；
4. Controller 决定状态如何变化；
5. UI 只根据当前 State 渲染界面。

## 哪些页面适合用状态机？

如果同一个操作在不同状态下有不同的处理规则，可以先把这些规则列出来。

| 页面 | 需要明确的规则 |
| --- | --- |
| 文章列表 | 首次加载失败时显示错误页。下拉刷新失败时保留已有文章，结束刷新动画。 |
| 登录表单 | 校验通过后才能提交。提交中忽略重复点击，失败后允许修改并重试。 |
| 文件上传 | 等待上传时可以开始，上传中可以取消，失败后可以重试。取消后收到的旧进度回调应当忽略。 |

本文用文章列表演示。用户看到“加载失败”时，页面上是否还有文章可读，决定了我们需要在状态里保存哪些数据。

---

# 一、普通写法为什么会失控

## 1. 多个 bool 会产生非法状态组合

假设一个页面用多个 bool 表达状态：

```dart
bool isLoading = false;
bool hasError = false;
bool isEmpty = false;
List<Article> articles = [];
String? errorMessage;
```

理论上你希望页面只有下面几种状态：

| 业务状态 | isLoading | hasError | isEmpty | articles |
|---|---:|---:|---:|---|
| 加载中 | true | false | false | 空 |
| 加载成功 | false | false | false | 有数据 |
| 空数据 | false | false | true | 空 |
| 加载失败 | false | true | false | 空 |

但是代码并不会阻止你写出这种状态：

```dart
isLoading = true;
hasError = true;
articles = [article1, article2];
```

这时候页面到底应该显示什么？

- Loading？
- Error？
- List？
- 还是三者叠在一起？

多个 bool 最大的问题不是“变量多”，而是：

> 它允许业务上不应该存在的非法状态组合。

---

## 2. 状态修改分散，问题难以定位

常见代码可能是这样：

```dart
Future<void> loadData() async {
  setState(() {
    isLoading = true;
    hasError = false;
  });

  try {
    final result = await repository.fetchArticles();

    setState(() {
      articles = result;
      isEmpty = result.isEmpty;
      isLoading = false;
    });
  } catch (e) {
    setState(() {
      hasError = true;
      errorMessage = e.toString();
      isLoading = false;
    });
  }
}
```

如果后面又加上下拉刷新：

```dart
Future<void> refresh() async {
  setState(() {
    isRefreshing = true;
  });

  try {
    final result = await repository.fetchArticles();

    setState(() {
      articles = result;
      isEmpty = result.isEmpty;
      isRefreshing = false;
      hasError = false;
    });
  } catch (e) {
    setState(() {
      isRefreshing = false;
      errorMessage = e.toString();
    });
  }
}
```

再加分页：

```dart
Future<void> loadMore() async {
  if (isLoadingMore || !hasMore) return;

  setState(() {
    isLoadingMore = true;
  });

  try {
    final result = await repository.fetchNextPage();

    setState(() {
      articles.addAll(result);
      hasMore = result.isNotEmpty;
      isLoadingMore = false;
    });
  } catch (e) {
    setState(() {
      isLoadingMore = false;
      errorMessage = e.toString();
    });
  }
}
```

问题开始出现：

- 首次加载失败后，下拉刷新应该如何表现？
- 刷新失败是否要清空旧数据？
- 加载更多失败是否影响主列表？
- 搜索时是否重置分页？
- 连续点击重试是否会触发多次请求？
- 请求 A 后发出，请求 B 后发出，但 A 最后返回，应该如何处理？

这些问题本质上都是状态机问题。

---

## 3. 复杂页面需要的是“状态建模”，不是继续加变量

初级写法通常是：

```text
页面缺什么状态，就加什么变量。
```

成熟写法应该是：

```text
先定义页面有哪些业务状态；
再定义哪些事件会触发状态迁移；
最后让 UI 只根据状态渲染。
```

这就是状态机的思路。

---

# 二、状态机的基本思想

## 1. 什么是有限状态机

有限状态机，英文是 Finite State Machine，简称 FSM。

它包含几个核心概念：

| 概念 | 含义 |
|---|---|
| State | 当前状态 |
| Event | 外部输入事件 |
| Transition | 状态迁移 |
| Action | 状态迁移过程中执行的动作 |

一个页面状态机可以理解为：

```text
当前状态 + 收到事件 = 下一个状态
```

例如：

```text
当前状态：Initial
收到事件：LoadRequested
下一个状态：Loading
```

再例如：

```text
当前状态：Loading
请求成功且有数据
下一个状态：Success
```

---

## 2. Flutter 页面天然适合状态机

Flutter 的 UI 本质上就是状态的函数：

```text
UI = f(State)
```

也就是说：

> 给定一个状态，就应该能确定页面长什么样。

例如：

```dart
Widget buildBody(ArticleState state) {
  return switch (state) {
    ArticleLoading() => const LoadingView(),
    ArticleEmpty() => const EmptyView(),
    ArticleFailure() => const ErrorView(),
    ArticleSuccess() => const ArticleListView(),
    ArticleInitial() => const SizedBox.shrink(),
  };
}
```

这就是“状态驱动 UI”。

---

## 3. 为什么 Dart 3 的 sealed class 很适合状态机

`sealed class` 可以用来表达“有限集合”。

例如：

```dart
sealed class ArticleState {
  const ArticleState();
}

class ArticleInitial extends ArticleState {
  const ArticleInitial();
}

class ArticleLoading extends ArticleState {
  const ArticleLoading();
}

class ArticleSuccess extends ArticleState {
  final List<Article> articles;
  const ArticleSuccess(this.articles);
}

class ArticleFailure extends ArticleState {
  final String message;
  const ArticleFailure(this.message);
}
```

这段代码表达的是：

> `ArticleState` 只能是 `ArticleInitial`、`ArticleLoading`、`ArticleSuccess`、`ArticleFailure` 等有限类型之一。

配合 Dart 的 pattern matching，可以写出非常清晰的 UI 分发逻辑：

```dart
return switch (state) {
  ArticleInitial() => const SizedBox.shrink(),
  ArticleLoading() => const CircularProgressIndicator(),
  ArticleSuccess(articles: final articles) => ArticleListView(articles: articles),
  ArticleFailure(message: final message) => ErrorView(message: message),
};
```

优点是：

1. 状态边界清楚；
2. 状态类型安全；
3. UI 分支清晰；
4. 不容易遗漏状态；
5. 不容易产生非法状态组合。

---

# 三、Event、State、Controller、UI 分别负责什么

在本文的设计中，一个页面主要由四部分构成：

```text
Event       发生了什么
State       页面现在是什么状态
Controller 事件如何改变状态
UI          状态如何渲染成界面
```

---

## 1. Event：描述发生了什么

Event 表示用户行为、生命周期行为、异步结果触发行为等。

例如：

```dart
sealed class ArticleEvent {
  const ArticleEvent();
}

class LoadRequested extends ArticleEvent {
  const LoadRequested();
}

class RefreshRequested extends ArticleEvent {
  const RefreshRequested();
}

class RetryRequested extends ArticleEvent {
  const RetryRequested();
}

class ItemTapped extends ArticleEvent {
  final Article article;
  const ItemTapped(this.article);
}
```

事件命名应该使用业务语言，而不是 UI 细节语言。

推荐命名：

```text
LoadRequested
RefreshRequested
RetryRequested
KeywordChanged
FilterApplied
DeleteConfirmed
SubmitRequested
```

不推荐命名：

```text
ButtonClicked
OnTap1
DoSomething
ChangeData
UpdateUI
```

好的事件命名应该让读者知道：

> 业务上发生了什么。

---

## 2. State：描述页面当前是什么

State 表示页面当前处于什么业务状态。

例如：

```dart
sealed class ArticleState {
  const ArticleState();
}

class ArticleInitial extends ArticleState {
  const ArticleInitial();
}

class ArticleLoading extends ArticleState {
  const ArticleLoading();
}

class ArticleSuccess extends ArticleState {
  final List<Article> articles;
  final bool isRefreshing;

  const ArticleSuccess({
    required this.articles,
    this.isRefreshing = false,
  });
}

class ArticleEmpty extends ArticleState {
  const ArticleEmpty();
}

class ArticleFailure extends ArticleState {
  final String message;
  const ArticleFailure(this.message);
}
```

注意：

> State 不只是视觉状态，它更应该表达业务状态。

例如：

- `ArticleLoading` 不只是显示菊花，而是“页面正在首次加载”；
- `ArticleEmpty` 不只是显示空页面，而是“请求成功但没有数据”；
- `ArticleFailure` 不只是显示错误 UI，而是“请求失败且当前没有可展示数据”；
- `ArticleSuccess(isRefreshing: true)` 表示“已有数据，但正在刷新”。

---

## 3. Controller：接收事件并推进状态

Controller 是状态机核心。

它负责：

1. 接收 Event；
2. 调用 Repository；
3. 决定 State 如何变化；
4. 通知 UI 更新。

示意：

```dart
Future<void> dispatch(ArticleEvent event) async {
  switch (event) {
    case LoadRequested():
      await _onLoadRequested();

    case RefreshRequested():
      await _onRefreshRequested();

    case RetryRequested():
      await _onRetryRequested();

    case ItemTapped(article: final article):
      _onItemTapped(article);
  }
}
```

Controller 不应该负责构建 UI。

UI 也不应该负责业务流转。

---

## 4. UI：分发事件并渲染状态

UI 只做两件事：

1. 用户操作时分发事件；
2. 根据当前状态渲染对应界面。

例如：

```dart
IconButton(
  onPressed: () {
    controller.dispatch(const RefreshRequested());
  },
  icon: const Icon(Icons.refresh),
)
```

渲染状态：

```dart
Widget _buildBody(ArticleState state) {
  return switch (state) {
    ArticleInitial() => const SizedBox.shrink(),
    ArticleLoading() => const LoadingView(),
    ArticleEmpty() => const EmptyView(),
    ArticleFailure(message: final message) => ErrorView(message: message),
    ArticleSuccess(articles: final articles) => ArticleListView(articles: articles),
  };
}
```

理想情况下，Widget 层不要出现复杂业务判断。

---

# 四、先用最小示例理解状态机闭环

在进入完整列表页面之前，先看一个最小状态机：计数器。

它只有一个事件：

```text
IncrementPressed
```

它只有一个状态：

```text
CounterValue(count)
```

这个示例非常小，但它能帮助你理解完整闭环：

```text
点击按钮 -> 发出事件 -> Controller 修改状态 -> UI 重建
```

---

## 1. 最小可运行代码

可以直接复制到 `main.dart` 运行。

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(const CounterApp());
}

class CounterApp extends StatelessWidget {
  const CounterApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      home: CounterPage(),
    );
  }
}

/// =========================
/// Event
/// =========================
sealed class CounterEvent {
  const CounterEvent();
}

class IncrementPressed extends CounterEvent {
  const IncrementPressed();
}

/// =========================
/// State
/// =========================
sealed class CounterState {
  const CounterState();
}

class CounterValue extends CounterState {
  final int count;

  const CounterValue(this.count);
}

/// =========================
/// Controller
/// =========================
class CounterController extends ChangeNotifier {
  CounterState _state = const CounterValue(0);

  CounterState get state => _state;

  void dispatch(CounterEvent event) {
    switch (event) {
      case IncrementPressed():
        final current = _state;

        if (current is CounterValue) {
          _setState(CounterValue(current.count + 1));
        }
    }
  }

  void _setState(CounterState newState) {
    _state = newState;
    notifyListeners();
  }
}

/// =========================
/// Page
/// =========================
class CounterPage extends StatefulWidget {
  const CounterPage({super.key});

  @override
  State<CounterPage> createState() => _CounterPageState();
}

class _CounterPageState extends State<CounterPage> {
  late final CounterController controller;

  @override
  void initState() {
    super.initState();
    controller = CounterController();
  }

  @override
  void dispose() {
    controller.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return AnimatedBuilder(
      animation: controller,
      builder: (context, _) {
        final state = controller.state;

        return Scaffold(
          appBar: AppBar(
            title: const Text('最小状态机示例'),
          ),
          body: Center(
            child: switch (state) {
              CounterValue(count: final count) => Text(
                  'count = $count',
                  style: const TextStyle(fontSize: 32),
                ),
            },
          ),
          floatingActionButton: FloatingActionButton(
            onPressed: () {
              controller.dispatch(const IncrementPressed());
            },
            child: const Icon(Icons.add),
          ),
        );
      },
    );
  }
}
```

---

## 2. 这个最小示例说明了什么

它说明了三件事：

第一，UI 不直接改状态。

```dart
controller.dispatch(const IncrementPressed());
```

第二，Controller 统一处理事件。

```dart
switch (event) {
  case IncrementPressed():
    // 改状态
}
```

第三，UI 根据 State 渲染。

```dart
switch (state) {
  CounterValue(count: final count) => Text('count = $count'),
}
```

这就是状态机的最小闭环。

---

# 五、文章列表页状态机建模

接下来进入真实一点的场景：文章列表页。

这个页面支持：

1. 首次加载；
2. 成功显示列表；
3. 空数据；
4. 加载失败；
5. 点击重试；
6. 下拉刷新；
7. 刷新失败时保留旧数据；
8. 点击 item。

---

## 1. 事件建模

页面可能接收的事件：

| 事件 | 含义 |
|---|---|
| `LoadRequested` | 页面首次加载 |
| `RefreshRequested` | 用户触发刷新 |
| `RetryRequested` | 用户点击重试 |
| `ItemTapped` | 用户点击文章 |

代码：

```dart
sealed class ArticleEvent {
  const ArticleEvent();
}

class LoadRequested extends ArticleEvent {
  const LoadRequested();
}

class RefreshRequested extends ArticleEvent {
  const RefreshRequested();
}

class RetryRequested extends ArticleEvent {
  const RetryRequested();
}

class ItemTapped extends ArticleEvent {
  final Article article;

  const ItemTapped(this.article);
}
```

---

## 2. 状态建模

页面可能处于以下状态：

| 状态 | 含义 |
|---|---|
| `ArticleInitial` | 初始状态，尚未加载 |
| `ArticleLoading` | 首次加载中 |
| `ArticleSuccess` | 有数据 |
| `ArticleEmpty` | 请求成功但没有数据 |
| `ArticleFailure` | 请求失败，且当前没有可展示数据 |

代码：

```dart
sealed class ArticleState {
  const ArticleState();
}

class ArticleInitial extends ArticleState {
  const ArticleInitial();
}

class ArticleLoading extends ArticleState {
  const ArticleLoading();
}

class ArticleSuccess extends ArticleState {
  final List<Article> articles;
  final bool isRefreshing;

  const ArticleSuccess({
    required this.articles,
    this.isRefreshing = false,
  });
}

class ArticleEmpty extends ArticleState {
  const ArticleEmpty();
}

class ArticleFailure extends ArticleState {
  final String message;

  const ArticleFailure(this.message);
}
```

注意这里把“刷新中”放在了 `ArticleSuccess` 里：

```dart
final bool isRefreshing;
```

这是因为刷新时页面仍然有旧数据可展示。

也就是说：

```text
首次加载中：没有旧数据，所以用 ArticleLoading
下拉刷新中：有旧数据，所以仍然是 ArticleSuccess，只是 isRefreshing = true
```

这个区别非常重要。

---

# 六、完整可运行 Flutter 示例

下面代码可以直接复制到 `main.dart` 中运行。

要求：

```yaml
environment:
  sdk: ">=3.0.0 <4.0.0"
```

完整代码：

```dart
import 'dart:async';
import 'dart:math';

import 'package:flutter/material.dart';

void main() {
  runApp(const MyApp());
}

/// =========================
/// App
/// =========================
class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'State Machine Demo',
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(seedColor: Colors.blue),
        useMaterial3: true,
      ),
      home: const ArticlePage(),
    );
  }
}

/// =========================
/// Entity
/// =========================
class Article {
  final int id;
  final String title;
  final String subtitle;

  const Article({
    required this.id,
    required this.title,
    required this.subtitle,
  });
}

/// =========================
/// Repository
/// 模拟网络请求层
/// =========================
class ArticleRepository {
  final Random _random = Random();

  Future<List<Article>> fetchArticles() async {
    await Future.delayed(const Duration(milliseconds: 1200));

    final value = _random.nextInt(10);

    // 模拟失败
    if (value < 2) {
      throw Exception('网络请求失败，请稍后重试');
    }

    // 模拟空数据
    if (value < 4) {
      return const [];
    }

    return List.generate(
      12,
      (index) => Article(
        id: index + 1,
        title: '文章标题 ${index + 1}',
        subtitle: '这是一段用于演示状态驱动 UI 的副标题 ${index + 1}',
      ),
    );
  }
}

/// =========================
/// Event
/// 页面只负责分发事件
/// =========================
sealed class ArticleEvent {
  const ArticleEvent();
}

class LoadRequested extends ArticleEvent {
  const LoadRequested();
}

class RefreshRequested extends ArticleEvent {
  const RefreshRequested();
}

class RetryRequested extends ArticleEvent {
  const RetryRequested();
}

class ItemTapped extends ArticleEvent {
  final Article article;

  const ItemTapped(this.article);
}

/// =========================
/// State
/// UI 只根据状态渲染
/// =========================
sealed class ArticleState {
  const ArticleState();
}

class ArticleInitial extends ArticleState {
  const ArticleInitial();
}

class ArticleLoading extends ArticleState {
  const ArticleLoading();
}

class ArticleSuccess extends ArticleState {
  final List<Article> articles;
  final bool isRefreshing;

  const ArticleSuccess({
    required this.articles,
    this.isRefreshing = false,
  });

  ArticleSuccess copyWith({
    List<Article>? articles,
    bool? isRefreshing,
  }) {
    return ArticleSuccess(
      articles: articles ?? this.articles,
      isRefreshing: isRefreshing ?? this.isRefreshing,
    );
  }
}

class ArticleEmpty extends ArticleState {
  const ArticleEmpty();
}

class ArticleFailure extends ArticleState {
  final String message;

  const ArticleFailure(this.message);
}

/// =========================
/// Controller
/// 真正的状态机核心
/// - 接收事件
/// - 决定状态如何流转
/// - 通知 UI 重建
/// =========================
class ArticleController extends ChangeNotifier {
  final ArticleRepository repository;

  ArticleState _state = const ArticleInitial();

  ArticleState get state => _state;

  bool _disposed = false;

  /// 用于最基础的并发保护。
  /// 真实项目中可以升级为 droppable / restartable / sequential 等策略。
  bool _isRequesting = false;

  ArticleController({
    required this.repository,
  });

  Future<void> dispatch(ArticleEvent event) async {
    if (_disposed) return;

    switch (event) {
      case LoadRequested():
        await _guardRequest(_onLoadRequested);

      case RefreshRequested():
        await _guardRequest(_onRefreshRequested);

      case RetryRequested():
        await _guardRequest(_onRetryRequested);

      case ItemTapped(article: final article):
        _onItemTapped(article);
    }
  }

  Future<void> _guardRequest(Future<void> Function() task) async {
    if (_isRequesting) return;

    _isRequesting = true;
    try {
      await task();
    } finally {
      _isRequesting = false;
    }
  }

  Future<void> _onLoadRequested() async {
    _setState(const ArticleLoading());

    try {
      final articles = await repository.fetchArticles();

      if (articles.isEmpty) {
        _setState(const ArticleEmpty());
      } else {
        _setState(ArticleSuccess(articles: articles));
      }
    } catch (e) {
      _setState(ArticleFailure(e.toString()));
    }
  }

  Future<void> _onRefreshRequested() async {
    final current = _state;

    if (current is ArticleSuccess) {
      _setState(current.copyWith(isRefreshing: true));

      try {
        final articles = await repository.fetchArticles();

        if (articles.isEmpty) {
          _setState(const ArticleEmpty());
        } else {
          _setState(ArticleSuccess(articles: articles));
        }
      } catch (e) {
        // 刷新失败时，通常保留旧数据更合理。
        _setState(current.copyWith(isRefreshing: false));
      }

      return;
    }

    // 非 Success 状态下刷新，退化为普通加载。
    await _onLoadRequested();
  }

  Future<void> _onRetryRequested() async {
    await _onLoadRequested();
  }

  void _onItemTapped(Article article) {
    debugPrint('点击了文章: id=${article.id}, title=${article.title}');
  }

  void _setState(ArticleState newState) {
    if (_disposed) return;

    _state = newState;
    notifyListeners();
  }

  @override
  void dispose() {
    _disposed = true;
    super.dispose();
  }
}

/// =========================
/// Page
/// 页面层只做三件事：
/// 1. 创建 controller
/// 2. 分发 event
/// 3. 根据 state 渲染 UI
/// =========================
class ArticlePage extends StatefulWidget {
  const ArticlePage({super.key});

  @override
  State<ArticlePage> createState() => _ArticlePageState();
}

class _ArticlePageState extends State<ArticlePage> {
  late final ArticleController controller;

  @override
  void initState() {
    super.initState();

    controller = ArticleController(
      repository: ArticleRepository(),
    );

    unawaited(controller.dispatch(const LoadRequested()));
  }

  @override
  void dispose() {
    controller.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return AnimatedBuilder(
      animation: controller,
      builder: (context, _) {
        final state = controller.state;

        return Scaffold(
          appBar: AppBar(
            title: const Text('事件驱动 + 状态机页面'),
            actions: [
              IconButton(
                onPressed: () {
                  unawaited(controller.dispatch(const RefreshRequested()));
                },
                icon: const Icon(Icons.refresh),
              ),
            ],
          ),
          body: AnimatedSwitcher(
            duration: const Duration(milliseconds: 250),
            child: _buildBody(state),
          ),
        );
      },
    );
  }

  Widget _buildBody(ArticleState state) {
    return switch (state) {
      ArticleInitial() => const SizedBox.shrink(),

      ArticleLoading() => const Center(
          key: ValueKey('loading_view'),
          child: CircularProgressIndicator(),
        ),

      ArticleEmpty() => _EmptyView(
          key: const ValueKey('empty_view'),
          onRetry: () {
            unawaited(controller.dispatch(const RetryRequested()));
          },
        ),

      ArticleFailure(message: final message) => _ErrorView(
          key: const ValueKey('error_view'),
          message: message,
          onRetry: () {
            unawaited(controller.dispatch(const RetryRequested()));
          },
        ),

      ArticleSuccess(
        articles: final articles,
        isRefreshing: final isRefreshing,
      ) =>
        Stack(
          key: const ValueKey('success_view'),
          children: [
            RefreshIndicator(
              onRefresh: () {
                return controller.dispatch(const RefreshRequested());
              },
              child: ListView.separated(
                physics: const AlwaysScrollableScrollPhysics(),
                itemCount: articles.length,
                separatorBuilder: (_, __) => const Divider(height: 1),
                itemBuilder: (context, index) {
                  final article = articles[index];

                  return ListTile(
                    title: Text(article.title),
                    subtitle: Text(article.subtitle),
                    trailing: const Icon(Icons.chevron_right),
                    onTap: () {
                      unawaited(controller.dispatch(ItemTapped(article)));

                      ScaffoldMessenger.of(context).showSnackBar(
                        SnackBar(
                          content: Text('点击了：${article.title}'),
                          duration: const Duration(milliseconds: 800),
                        ),
                      );
                    },
                  );
                },
              ),
            ),

            if (isRefreshing)
              const Positioned(
                top: 12,
                left: 0,
                right: 0,
                child: Center(
                  child: SizedBox(
                    width: 24,
                    height: 24,
                    child: CircularProgressIndicator(strokeWidth: 2),
                  ),
                ),
              ),
          ],
        ),
    };
  }
}

/// =========================
/// Error View
/// =========================
class _ErrorView extends StatelessWidget {
  final String message;
  final VoidCallback onRetry;

  const _ErrorView({
    super.key,
    required this.message,
    required this.onRetry,
  });

  @override
  Widget build(BuildContext context) {
    return Center(
      child: Padding(
        padding: const EdgeInsets.all(24),
        child: Column(
          mainAxisSize: MainAxisSize.min,
          children: [
            const Icon(Icons.error_outline, size: 48),
            const SizedBox(height: 12),
            const Text(
              '加载失败',
              style: TextStyle(
                fontSize: 18,
                fontWeight: FontWeight.bold,
              ),
            ),
            const SizedBox(height: 8),
            Text(
              message,
              textAlign: TextAlign.center,
            ),
            const SizedBox(height: 16),
            FilledButton(
              onPressed: onRetry,
              child: const Text('重试'),
            ),
          ],
        ),
      ),
    );
  }
}

/// =========================
/// Empty View
/// =========================
class _EmptyView extends StatelessWidget {
  final VoidCallback onRetry;

  const _EmptyView({
    super.key,
    required this.onRetry,
  });

  @override
  Widget build(BuildContext context) {
    return Center(
      child: Column(
        mainAxisSize: MainAxisSize.min,
        children: [
          const Icon(Icons.inbox_outlined, size: 48),
          const SizedBox(height: 12),
          const Text(
            '暂无数据',
            style: TextStyle(
              fontSize: 18,
              fontWeight: FontWeight.bold,
            ),
          ),
          const SizedBox(height: 16),
          OutlinedButton(
            onPressed: onRetry,
            child: const Text('重新加载'),
          ),
        ],
      ),
    );
  }
}
```

---

# 七、逐段源码讲解

## 1. Article 是业务实体

```dart
class Article {
  final int id;
  final String title;
  final String subtitle;

  const Article({
    required this.id,
    required this.title,
    required this.subtitle,
  });
}
```

`Article` 是页面展示的数据模型。

它不应该关心页面状态，也不应该知道 UI 怎么渲染。

它只是一个业务实体。

---

## 2. ArticleRepository 模拟数据来源

```dart
class ArticleRepository {
  final Random _random = Random();

  Future<List<Article>> fetchArticles() async {
    await Future.delayed(const Duration(milliseconds: 1200));

    final value = _random.nextInt(10);

    if (value < 2) {
      throw Exception('网络请求失败，请稍后重试');
    }

    if (value < 4) {
      return const [];
    }

    return List.generate(...);
  }
}
```

这里模拟三种结果：

| 随机值 | 结果 |
|---|---|
| 小于 2 | 请求失败 |
| 小于 4 | 空数据 |
| 其他 | 返回文章列表 |

这样运行多次就能看到不同状态。

真实项目中，Repository 通常会调用：

- Dio；
- http；
- GraphQL client；
- 本地数据库；
- cache service。

---

## 3. Event 是页面输入

```dart
sealed class ArticleEvent {
  const ArticleEvent();
}
```

所有事件都继承自 `ArticleEvent`。

这表示页面能接收的输入是有限的。

```dart
class LoadRequested extends ArticleEvent {
  const LoadRequested();
}
```

表示页面请求首次加载。

```dart
class RefreshRequested extends ArticleEvent {
  const RefreshRequested();
}
```

表示用户请求刷新。

```dart
class RetryRequested extends ArticleEvent {
  const RetryRequested();
}
```

表示用户点击重试。

```dart
class ItemTapped extends ArticleEvent {
  final Article article;

  const ItemTapped(this.article);
}
```

表示用户点击某篇文章。

---

## 4. State 是页面输出

```dart
sealed class ArticleState {
  const ArticleState();
}
```

所有页面状态都继承自 `ArticleState`。

```dart
class ArticleInitial extends ArticleState {
  const ArticleInitial();
}
```

初始状态，通常不展示实际内容。

```dart
class ArticleLoading extends ArticleState {
  const ArticleLoading();
}
```

首次加载中。

```dart
class ArticleSuccess extends ArticleState {
  final List<Article> articles;
  final bool isRefreshing;

  const ArticleSuccess({
    required this.articles,
    this.isRefreshing = false,
  });
}
```

加载成功状态。

这里包含：

- 当前文章列表；
- 是否正在刷新。

```dart
class ArticleEmpty extends ArticleState {
  const ArticleEmpty();
}
```

请求成功，但没有数据。

```dart
class ArticleFailure extends ArticleState {
  final String message;

  const ArticleFailure(this.message);
}
```

请求失败。

注意：

> Failure 表示“当前没有可展示数据，并且请求失败”。  
> 如果刷新失败但旧数据仍然存在，则不应该进入 Failure，而应该回到旧的 Success。

---

## 5. Controller 是状态机核心

```dart
class ArticleController extends ChangeNotifier {
  final ArticleRepository repository;

  ArticleState _state = const ArticleInitial();

  ArticleState get state => _state;
}
```

Controller 持有当前状态。

UI 通过 `state` 读取状态。

Controller 通过 `notifyListeners()` 通知 UI 更新。

---

## 6. dispatch 是统一事件入口

```dart
Future<void> dispatch(ArticleEvent event) async {
  if (_disposed) return;

  switch (event) {
    case LoadRequested():
      await _guardRequest(_onLoadRequested);

    case RefreshRequested():
      await _guardRequest(_onRefreshRequested);

    case RetryRequested():
      await _guardRequest(_onRetryRequested);

    case ItemTapped(article: final article):
      _onItemTapped(article);
  }
}
```

这段代码非常关键。

它的意义是：

> 所有事件必须经过统一入口，不允许页面到处直接改状态。

这样做的好处是：

1. 可以统一加日志；
2. 可以统一做埋点；
3. 可以统一做并发控制；
4. 可以统一做权限判断；
5. 可以统一追踪状态变化。

---

## 7. _guardRequest 是基础并发保护

```dart
Future<void> _guardRequest(Future<void> Function() task) async {
  if (_isRequesting) return;

  _isRequesting = true;
  try {
    await task();
  } finally {
    _isRequesting = false;
  }
}
```

它的作用是：

> 当前已经有请求在执行时，忽略新的请求事件。

这相当于一个非常简化的 `droppable` 策略。

真实项目中，你可以进一步升级为：

| 策略 | 含义 | 适合场景 |
|---|---|---|
| droppable | 正在执行时丢弃新事件 | 防止按钮连点 |
| restartable | 新事件来时取消旧任务 | 搜索输入 |
| sequential | 事件排队执行 | 订单流程、上传队列 |
| debounce | 一段时间内只响应最后一次 | 搜索框 |
| throttle | 固定时间内只响应一次 | 滚动触发、按钮防抖 |

本文示例为了保持代码可读，只实现了最基础的并发保护。

---

## 8. _onLoadRequested 处理首次加载

```dart
Future<void> _onLoadRequested() async {
  _setState(const ArticleLoading());

  try {
    final articles = await repository.fetchArticles();

    if (articles.isEmpty) {
      _setState(const ArticleEmpty());
    } else {
      _setState(ArticleSuccess(articles: articles));
    }
  } catch (e) {
    _setState(ArticleFailure(e.toString()));
  }
}
```

状态变化：

```text
Initial -> Loading -> Success
Initial -> Loading -> Empty
Initial -> Loading -> Failure
```

这段代码把首次加载的所有结果收敛在一个方法中。

---

## 9. _onRefreshRequested 处理下拉刷新

```dart
Future<void> _onRefreshRequested() async {
  final current = _state;

  if (current is ArticleSuccess) {
    _setState(current.copyWith(isRefreshing: true));

    try {
      final articles = await repository.fetchArticles();

      if (articles.isEmpty) {
        _setState(const ArticleEmpty());
      } else {
        _setState(ArticleSuccess(articles: articles));
      }
    } catch (e) {
      _setState(current.copyWith(isRefreshing: false));
    }

    return;
  }

  await _onLoadRequested();
}
```

这里有一个非常重要的设计：

> 刷新失败时保留旧数据。

如果当前是 `ArticleSuccess`，说明页面已经有数据。刷新失败时，用户更希望继续看到旧数据，而不是突然变成错误页。

所以刷新失败时：

```dart
_setState(current.copyWith(isRefreshing: false));
```

而不是：

```dart
_setState(ArticleFailure(e.toString()));
```

这就是业务语义对状态建模的影响。

---

## 10. UI 只根据状态渲染

```dart
Widget _buildBody(ArticleState state) {
  return switch (state) {
    ArticleInitial() => const SizedBox.shrink(),
    ArticleLoading() => const Center(child: CircularProgressIndicator()),
    ArticleEmpty() => _EmptyView(...),
    ArticleFailure(message: final message) => _ErrorView(...),
    ArticleSuccess(articles: final articles, isRefreshing: final isRefreshing) => ...,
  };
}
```

UI 不需要关心：

- 数据从哪里来；
- 请求怎么发；
- 错误怎么处理；
- 刷新失败怎么恢复；
- 状态怎么迁移。

UI 只关心：

> 当前 State 应该长什么样。

这就是状态驱动 UI。

---

# 八、状态流转图与状态流转表

## 1. 状态流转图

```text
ArticleInitial
  |
  | LoadRequested
  v
ArticleLoading
  |
  | fetch success with data
  v
ArticleSuccess
  |
  | RefreshRequested
  v
ArticleSuccess(isRefreshing: true)
  |
  | refresh success with data
  v
ArticleSuccess
  |
  | refresh failed
  v
ArticleSuccess(isRefreshing: false)


ArticleLoading
  |
  | fetch success with empty list
  v
ArticleEmpty


ArticleLoading
  |
  | fetch failed
  v
ArticleFailure


ArticleEmpty
  |
  | RetryRequested
  v
ArticleLoading


ArticleFailure
  |
  | RetryRequested
  v
ArticleLoading
```

---

## 2. 状态流转表

| 当前状态 | 事件 / 结果 | 下一个状态 | 说明 |
|---|---|---|---|
| `ArticleInitial` | `LoadRequested` | `ArticleLoading` | 页面首次加载 |
| `ArticleLoading` | 请求成功且有数据 | `ArticleSuccess` | 展示文章列表 |
| `ArticleLoading` | 请求成功但为空 | `ArticleEmpty` | 展示空页面 |
| `ArticleLoading` | 请求失败 | `ArticleFailure` | 展示错误页面 |
| `ArticleSuccess` | `RefreshRequested` | `ArticleSuccess(isRefreshing: true)` | 保留旧数据，同时展示刷新中 |
| `ArticleSuccess(isRefreshing: true)` | 刷新成功且有数据 | `ArticleSuccess` | 用新数据替换旧数据 |
| `ArticleSuccess(isRefreshing: true)` | 刷新成功但为空 | `ArticleEmpty` | 新结果为空 |
| `ArticleSuccess(isRefreshing: true)` | 刷新失败 | `ArticleSuccess(isRefreshing: false)` | 保留旧数据 |
| `ArticleEmpty` | `RetryRequested` | `ArticleLoading` | 重新请求 |
| `ArticleFailure` | `RetryRequested` | `ArticleLoading` | 重新请求 |

状态流转表是设计状态机时非常重要的工具。

它能帮助你检查：

1. 有没有漏掉状态；
2. 有没有非法状态；
3. 有没有事件没有处理；
4. 某个失败场景应该如何恢复；
5. 是否存在不符合业务预期的状态跳转。

---

# 九、为什么这种写法比多个 bool 更稳定

## 1. 避免非法状态组合

多个 bool 允许这种情况：

```dart
isLoading = true;
hasError = true;
articles = [article];
```

但 sealed class 状态不允许。

因为当前状态只能是：

```text
ArticleLoading
ArticleSuccess
ArticleEmpty
ArticleFailure
```

其中之一。

它天然排除了大量非法状态组合。

---

## 2. 业务语义更强

下面这种代码语义弱：

```dart
isLoading = false;
hasError = true;
```

下面这种代码语义强：

```dart
_setState(ArticleFailure('网络请求失败'));
```

前者只是变量组合。

后者表达的是明确业务状态。

---

## 3. UI 分支更清晰

多个 bool 的 UI 经常是这样：

```dart
if (isLoading) {
  return const LoadingView();
}

if (hasError) {
  return ErrorView(message: errorMessage);
}

if (articles.isEmpty) {
  return const EmptyView();
}

return ArticleListView(articles: articles);
```

这种代码依赖分支顺序。

如果 `isLoading == true` 且 `hasError == true`，显示什么完全取决于哪个 if 写在前面。

状态机写法则是：

```dart
return switch (state) {
  ArticleLoading() => const LoadingView(),
  ArticleFailure() => const ErrorView(),
  ArticleEmpty() => const EmptyView(),
  ArticleSuccess() => const ArticleListView(),
  ArticleInitial() => const SizedBox.shrink(),
};
```

这不是靠顺序掩盖冲突，而是从模型层避免冲突。

---

## 4. 更容易测试

你可以直接测试：

```text
给定某个事件
当 Repository 返回某种结果
Controller 最终应该进入某个状态
```

例如：

```text
LoadRequested + 返回非空列表 -> ArticleSuccess
LoadRequested + 返回空列表 -> ArticleEmpty
LoadRequested + 抛异常 -> ArticleFailure
RefreshRequested + 抛异常 -> 保留旧 ArticleSuccess
```

测试目标非常明确。

---

## 5. 更容易扩展

以后增加分页，可以扩展 `ArticleSuccess`：

```dart
class ArticleSuccess extends ArticleState {
  final List<Article> articles;
  final bool isRefreshing;
  final bool isLoadingMore;
  final bool hasMore;

  const ArticleSuccess({
    required this.articles,
    this.isRefreshing = false,
    this.isLoadingMore = false,
    this.hasMore = true,
  });
}
```

以后增加搜索，可以增加事件：

```dart
class KeywordChanged extends ArticleEvent {
  final String keyword;

  const KeywordChanged(this.keyword);
}
```

以后增加筛选，可以增加事件：

```dart
class FilterApplied extends ArticleEvent {
  final ArticleFilter filter;

  const FilterApplied(this.filter);
}
```

整体结构仍然清晰。

---

# 十、如何验证示例可运行

## 1. Flutter / Dart 版本要求

因为示例使用了：

- `sealed class`
- pattern matching `switch`

所以需要 Dart 3。

`pubspec.yaml` 建议：

```yaml
environment:
  sdk: ">=3.0.0 <4.0.0"
```

Flutter 版本建议使用 Flutter 3.10 及以上。

---

## 2. 不依赖第三方状态管理库

示例只使用：

- Flutter SDK；
- `ChangeNotifier`；
- `AnimatedBuilder`；
- Dart 3 sealed class；
- Dart pattern matching。

没有依赖：

- GetX；
- Bloc；
- Riverpod；
- Provider；
- Redux。

所以复制到 `main.dart` 即可运行。

---

## 3. 如何观察不同状态

因为 Repository 内部用了随机数：

```dart
final value = _random.nextInt(10);
```

所以你可以多运行几次，或者多点击刷新按钮，就会看到：

- Loading；
- Success；
- Empty；
- Failure；
- Refreshing。

如果你想固定某种结果，可以临时修改 Repository。

固定成功：

```dart
Future<List<Article>> fetchArticles() async {
  await Future.delayed(const Duration(milliseconds: 1200));

  return List.generate(
    12,
    (index) => Article(
      id: index + 1,
      title: '文章标题 ${index + 1}',
      subtitle: '副标题 ${index + 1}',
    ),
  );
}
```

固定空数据：

```dart
Future<List<Article>> fetchArticles() async {
  await Future.delayed(const Duration(milliseconds: 1200));
  return const [];
}
```

固定失败：

```dart
Future<List<Article>> fetchArticles() async {
  await Future.delayed(const Duration(milliseconds: 1200));
  throw Exception('模拟失败');
}
```

---

# 十一、如何做单元测试

状态机写法最大的优势之一是：Controller 可以脱离 Widget 单独测试。

为了让测试更好写，真实项目中建议让 Repository 成为抽象类或接口。

---

## 1. 抽象 Repository

```dart
abstract class ArticleRepository {
  Future<List<Article>> fetchArticles();
}
```

然后实现一个真实 Repository：

```dart
class RemoteArticleRepository implements ArticleRepository {
  @override
  Future<List<Article>> fetchArticles() async {
    // 真实项目里这里调用 Dio / http
    return [];
  }
}
```

---

## 2. 测试成功场景

```dart
import 'package:flutter_test/flutter_test.dart';

class FakeSuccessArticleRepository implements ArticleRepository {
  @override
  Future<List<Article>> fetchArticles() async {
    return const [
      Article(
        id: 1,
        title: '测试标题',
        subtitle: '测试副标题',
      ),
    ];
  }
}

void main() {
  test('LoadRequested 成功后应该进入 ArticleSuccess', () async {
    final controller = ArticleController(
      repository: FakeSuccessArticleRepository(),
    );

    await controller.dispatch(const LoadRequested());

    expect(controller.state, isA<ArticleSuccess>());

    final state = controller.state as ArticleSuccess;
    expect(state.articles.length, 1);
    expect(state.articles.first.title, '测试标题');
  });
}
```

---

## 3. 测试空数据场景

```dart
class FakeEmptyArticleRepository implements ArticleRepository {
  @override
  Future<List<Article>> fetchArticles() async {
    return const [];
  }
}

void main() {
  test('LoadRequested 返回空列表后应该进入 ArticleEmpty', () async {
    final controller = ArticleController(
      repository: FakeEmptyArticleRepository(),
    );

    await controller.dispatch(const LoadRequested());

    expect(controller.state, isA<ArticleEmpty>());
  });
}
```

---

## 4. 测试失败场景

```dart
class FakeFailureArticleRepository implements ArticleRepository {
  @override
  Future<List<Article>> fetchArticles() async {
    throw Exception('测试异常');
  }
}

void main() {
  test('LoadRequested 失败后应该进入 ArticleFailure', () async {
    final controller = ArticleController(
      repository: FakeFailureArticleRepository(),
    );

    await controller.dispatch(const LoadRequested());

    expect(controller.state, isA<ArticleFailure>());

    final state = controller.state as ArticleFailure;
    expect(state.message, contains('测试异常'));
  });
}
```

---

## 5. 测试刷新失败时保留旧数据

```dart
class FakeRefreshFailureRepository implements ArticleRepository {
  int count = 0;

  @override
  Future<List<Article>> fetchArticles() async {
    count++;

    if (count == 1) {
      return const [
        Article(
          id: 1,
          title: '旧数据',
          subtitle: '旧副标题',
        ),
      ];
    }

    throw Exception('刷新失败');
  }
}

void main() {
  test('RefreshRequested 失败后应该保留旧的 ArticleSuccess', () async {
    final repository = FakeRefreshFailureRepository();

    final controller = ArticleController(
      repository: repository,
    );

    await controller.dispatch(const LoadRequested());

    expect(controller.state, isA<ArticleSuccess>());

    await controller.dispatch(const RefreshRequested());

    expect(controller.state, isA<ArticleSuccess>());

    final state = controller.state as ArticleSuccess;
    expect(state.articles.first.title, '旧数据');
    expect(state.isRefreshing, false);
  });
}
```

这个测试能证明：

> 刷新失败时，不应该把页面打到 Failure，而是保留旧数据。

这就是状态机建模带来的清晰性。

---

# 十二、真实项目中如何继续升级

## 1. 引入 Effect 处理一次性副作用

State 应该描述可持续存在的页面状态。

但有些行为是一次性的，比如：

- Toast；
- Dialog；
- SnackBar；
- 页面跳转；
- 埋点；
- 复制成功提示。

这些行为不适合长期放在 State 中。

比如点击文章跳转详情页：

```dart
class ItemTapped extends ArticleEvent {
  final Article article;
  const ItemTapped(this.article);
}
```

如果你把 `NavigateToDetail` 放进 State，可能会导致页面重建后重复跳转。

更好的做法是引入 Effect：

```dart
sealed class ArticleEffect {
  const ArticleEffect();
}

class ShowToast extends ArticleEffect {
  final String message;

  const ShowToast(this.message);
}

class NavigateToDetail extends ArticleEffect {
  final int articleId;

  const NavigateToDetail(this.articleId);
}
```

Controller 可以额外维护一个 effect stream：

```dart
class ArticleController extends ChangeNotifier {
  final _effectController = StreamController<ArticleEffect>.broadcast();

  Stream<ArticleEffect> get effects => _effectController.stream;

  void _emitEffect(ArticleEffect effect) {
    _effectController.add(effect);
  }

  void _onItemTapped(Article article) {
    _emitEffect(NavigateToDetail(article.id));
  }

  @override
  void dispose() {
    _effectController.close();
    super.dispose();
  }
}
```

UI 监听 effect：

```dart
late final StreamSubscription<ArticleEffect> effectSubscription;

@override
void initState() {
  super.initState();

  effectSubscription = controller.effects.listen((effect) {
    switch (effect) {
      case ShowToast(message: final message):
        ScaffoldMessenger.of(context).showSnackBar(
          SnackBar(content: Text(message)),
        );

      case NavigateToDetail(articleId: final articleId):
        Navigator.of(context).push(
          MaterialPageRoute(
            builder: (_) => ArticleDetailPage(articleId: articleId),
          ),
        );
    }
  });
}

@override
void dispose() {
  effectSubscription.cancel();
  super.dispose();
}
```

这样：

```text
State 负责长期状态
Effect 负责一次性行为
```

职责会更清楚。

---

## 2. 增加分页加载

真实列表页一般需要分页。

可以增加事件：

```dart
class LoadMoreRequested extends ArticleEvent {
  const LoadMoreRequested();
}
```

扩展状态：

```dart
class ArticleSuccess extends ArticleState {
  final List<Article> articles;
  final bool isRefreshing;
  final bool isLoadingMore;
  final bool hasMore;
  final int page;

  const ArticleSuccess({
    required this.articles,
    this.isRefreshing = false,
    this.isLoadingMore = false,
    this.hasMore = true,
    this.page = 1,
  });
}
```

分页加载的原则：

1. 加载更多时，不清空旧数据；
2. 加载更多失败时，不进入全屏错误页；
3. 只在底部显示错误或重试入口；
4. `hasMore == false` 时不再请求；
5. 正在加载更多时忽略重复请求。

---

## 3. 增加搜索

搜索可以增加事件：

```dart
class KeywordChanged extends ArticleEvent {
  final String keyword;

  const KeywordChanged(this.keyword);
}
```

搜索要特别注意并发问题：

```text
用户输入 a
发出请求 A

用户输入 ab
发出请求 B

用户输入 abc
发出请求 C

如果 A 最后返回，不应该覆盖 C 的结果。
```

常见处理策略：

| 策略 | 说明 |
|---|---|
| debounce | 用户停止输入一段时间后再请求 |
| restartable | 新请求发出时取消旧请求 |
| requestId | 只接受最后一次请求结果 |
| CancelToken | 使用 Dio 取消旧请求 |

---

## 4. 增加不可变数据类

本文为了降低复杂度，手写了 `copyWith`。

真实项目中可以考虑使用：

- `freezed`
- `equatable`
- `built_value`

例如用 `freezed` 可以更优雅地定义 union state：

```dart
@freezed
sealed class ArticleState with _$ArticleState {
  const factory ArticleState.initial() = ArticleInitial;
  const factory ArticleState.loading() = ArticleLoading;
  const factory ArticleState.success({
    required List<Article> articles,
    @Default(false) bool isRefreshing,
  }) = ArticleSuccess;
  const factory ArticleState.empty() = ArticleEmpty;
  const factory ArticleState.failure(String message) = ArticleFailure;
}
```

优点：

1. 自动生成 `copyWith`；
2. 自动生成 `==` 和 `hashCode`；
3. union 类型表达更紧凑；
4. 对复杂状态更友好。

缺点：

1. 需要代码生成；
2. 初学者理解成本更高；
3. 工程配置稍重。

---

## 5. 推荐真实项目文件结构

Demo 可以放在一个文件里。

真实项目不建议这样做。

推荐结构：

```text
article/
  data/
    article_repository.dart
    remote_article_repository.dart
    article_dto.dart

  domain/
    article.dart

  presentation/
    article_event.dart
    article_state.dart
    article_effect.dart
    article_controller.dart
    article_page.dart

    widgets/
      article_list_view.dart
      article_empty_view.dart
      article_error_view.dart
      article_loading_view.dart
```

职责说明：

| 目录 | 职责 |
|---|---|
| data | 数据来源、DTO、接口实现 |
| domain | 业务实体、业务规则 |
| presentation | 页面状态、事件、控制器、UI |
| widgets | 页面内部组件 |

---

# 十三、GetX 中如何使用同样的状态机思想

状态机不是 Bloc 专属，也不是 Riverpod 专属。

它是一种建模方式。

GetX 也可以实现这种模式。

---

## 1. GetX 版本的核心思路

对应关系：

| 本文写法 | GetX 写法 |
|---|---|
| `ChangeNotifier` | `GetxController` |
| `ArticleState _state` | `Rx<ArticleState>` |
| `AnimatedBuilder` | `Obx` |
| `dispatch(event)` | `controller.dispatch(event)` |

---

## 2. GetX Controller 示例

```dart
import 'package:get/get.dart';

class ArticleGetxController extends GetxController {
  final ArticleRepository repository;

  ArticleGetxController({
    required this.repository,
  });

  final Rx<ArticleState> state = const ArticleInitial().obs;

  bool _isRequesting = false;

  @override
  void onInit() {
    super.onInit();
    dispatch(const LoadRequested());
  }

  Future<void> dispatch(ArticleEvent event) async {
    switch (event) {
      case LoadRequested():
        await _guardRequest(_onLoadRequested);

      case RefreshRequested():
        await _guardRequest(_onRefreshRequested);

      case RetryRequested():
        await _guardRequest(_onRetryRequested);

      case ItemTapped(article: final article):
        _onItemTapped(article);
    }
  }

  Future<void> _guardRequest(Future<void> Function() task) async {
    if (_isRequesting) return;

    _isRequesting = true;
    try {
      await task();
    } finally {
      _isRequesting = false;
    }
  }

  Future<void> _onLoadRequested() async {
    state.value = const ArticleLoading();

    try {
      final articles = await repository.fetchArticles();

      if (articles.isEmpty) {
        state.value = const ArticleEmpty();
      } else {
        state.value = ArticleSuccess(articles: articles);
      }
    } catch (e) {
      state.value = ArticleFailure(e.toString());
    }
  }

  Future<void> _onRefreshRequested() async {
    final current = state.value;

    if (current is ArticleSuccess) {
      state.value = current.copyWith(isRefreshing: true);

      try {
        final articles = await repository.fetchArticles();

        if (articles.isEmpty) {
          state.value = const ArticleEmpty();
        } else {
          state.value = ArticleSuccess(articles: articles);
        }
      } catch (_) {
        state.value = current.copyWith(isRefreshing: false);
      }

      return;
    }

    await _onLoadRequested();
  }

  Future<void> _onRetryRequested() async {
    await _onLoadRequested();
  }

  void _onItemTapped(Article article) {
    Get.snackbar('点击文章', article.title);
  }
}
```

---

## 3. GetX 页面示例

```dart
class ArticleGetxPage extends StatelessWidget {
  const ArticleGetxPage({super.key});

  @override
  Widget build(BuildContext context) {
    final controller = Get.put(
      ArticleGetxController(
        repository: ArticleRepository(),
      ),
    );

    return Scaffold(
      appBar: AppBar(
        title: const Text('GetX 状态机页面'),
        actions: [
          IconButton(
            onPressed: () {
              controller.dispatch(const RefreshRequested());
            },
            icon: const Icon(Icons.refresh),
          ),
        ],
      ),
      body: Obx(() {
        final state = controller.state.value;

        return switch (state) {
          ArticleInitial() => const SizedBox.shrink(),
          ArticleLoading() => const Center(child: CircularProgressIndicator()),
          ArticleEmpty() => _EmptyView(
              onRetry: () => controller.dispatch(const RetryRequested()),
            ),
          ArticleFailure(message: final message) => _ErrorView(
              message: message,
              onRetry: () => controller.dispatch(const RetryRequested()),
            ),
          ArticleSuccess(
            articles: final articles,
            isRefreshing: final isRefreshing,
          ) =>
            Stack(
              children: [
                RefreshIndicator(
                  onRefresh: () {
                    return controller.dispatch(const RefreshRequested());
                  },
                  child: ListView.builder(
                    itemCount: articles.length,
                    itemBuilder: (context, index) {
                      final article = articles[index];

                      return ListTile(
                        title: Text(article.title),
                        subtitle: Text(article.subtitle),
                        onTap: () {
                          controller.dispatch(ItemTapped(article));
                        },
                      );
                    },
                  ),
                ),
                if (isRefreshing)
                  const Positioned(
                    top: 12,
                    left: 0,
                    right: 0,
                    child: Center(
                      child: CircularProgressIndicator(strokeWidth: 2),
                    ),
                  ),
              ],
            ),
        };
      }),
    );
  }
}
```

---

## 4. GetX 中需要注意什么

第一，不要把状态拆成太多 `.obs`。

不推荐：

```dart
final isLoading = false.obs;
final hasError = false.obs;
final articles = <Article>[].obs;
final errorMessage = ''.obs;
```

更推荐：

```dart
final Rx<ArticleState> state = const ArticleInitial().obs;
```

第二，不要让 UI 直接改状态。

不推荐：

```dart
controller.state.value = const ArticleLoading();
```

更推荐：

```dart
controller.dispatch(const LoadRequested());
```

第三，GetX 负责响应式更新，状态机负责业务建模。

二者不是冲突关系。

---

# 十四、和 Bloc / Cubit / Redux / MVI / Elm 的关系

## 1. 和 Bloc 的关系

Bloc 是 Flutter 中非常典型的事件驱动状态管理方案。

Bloc 的结构：

```text
Event -> Bloc -> State -> UI
```

本文结构：

```text
Event -> Controller -> State -> UI
```

本质非常接近。

区别是：

| 对比项 | 本文示例 | Bloc |
|---|---|---|
| 状态容器 | ChangeNotifier | Bloc |
| 事件处理 | dispatch + switch | on<Event> |
| UI 监听 | AnimatedBuilder | BlocBuilder |
| 副作用 | 可自定义 Effect Stream | BlocListener |
| 并发策略 | 手写 | bloc_concurrency |

可以理解为：

> 本文示例是一个轻量版 Bloc 思想实现。

---

## 2. 和 Cubit 的关系

Cubit 没有显式 Event。

Cubit 通常是这样：

```dart
controller.load();
controller.refresh();
controller.retry();
```

它更像“方法驱动状态”。

Bloc 更像“事件驱动状态”。

对比：

| 方案 | 特点 |
|---|---|
| Cubit | 简洁，适合中小页面 |
| Bloc | 事件显式，适合复杂业务流 |
| 本文写法 | 不依赖第三方库，但保留 Event 思想 |

如果页面很简单，Cubit 风格也很好。

如果你非常强调事件、状态流转、可追踪性，Event 显式建模更合适。

---

## 3. 和 Redux 的关系

Redux 的核心数据流：

```text
View -> Action -> Reducer -> State -> View
```

本文的数据流：

```text
UI -> Event -> Controller -> State -> UI
```

对应关系：

| Redux | 本文 |
|---|---|
| Action | Event |
| Reducer | Controller 中的状态迁移逻辑 |
| Store | Controller 持有的 State |
| View | UI |

Redux 更严格，强调纯函数 Reducer 和全局 Store。

本文更适合 Flutter 页面级状态管理。

---

## 4. 和 MVI 的关系

MVI 是：

```text
Model - View - Intent
```

对应关系：

| MVI | 本文 |
|---|---|
| Intent | Event |
| Model | State |
| View | UI |

MVI 和本文思想非常接近。

UI 发出 Intent，逻辑层处理 Intent，输出新的 Model，View 根据 Model 渲染。

---

## 5. 和 Elm Architecture 的关系

Elm Architecture 通常是：

```text
Model
Update
View
```

对应关系：

| Elm | 本文 |
|---|---|
| Model | State |
| Msg | Event |
| Update | Controller / 状态迁移 |
| View | UI |

它们共同强调：

> 单向数据流、状态集中、UI 由状态驱动。

---

# 十五、GitHub 上值得参考的开源项目

下面这些项目适合继续学习状态建模、单向数据流和 Flutter 架构。

---

## 1. bloclibrary/bloc

GitHub 项目：

```text
bloclibrary/bloc
```

适合学习：

- Event / State 分层；
- `BlocBuilder`；
- `BlocListener`；
- `BlocProvider`；
- 状态监听；
- 副作用处理；
- `bloc_concurrency` 并发策略。

它是 Flutter 生态中最典型的事件驱动状态管理方案之一。

---

## 2. rrousselGit/riverpod

GitHub 项目：

```text
rrousselGit/riverpod
```

适合学习：

- Provider 组合；
- 依赖注入；
- 异步状态；
- 状态缓存；
- 页面与业务逻辑解耦。

Riverpod 不是典型的“Event -> State”框架，但非常适合承载状态机建模。

---

## 3. rrousselGit/freezed

GitHub 项目：

```text
rrousselGit/freezed
```

适合学习：

- sealed union；
- 不可变数据类；
- `copyWith`；
- 自动生成 `==` 和 `hashCode`；
- 模式匹配风格建模。

如果你的状态越来越复杂，`freezed` 非常值得考虑。

---

## 4. felangel/equatable

GitHub 项目：

```text
felangel/equatable
```

适合学习：

- 值相等；
- 状态比较；
- 减少无效重建；
- Bloc 状态类常见写法。

---

## 5. brianegan/flutter_redux

GitHub 项目：

```text
brianegan/flutter_redux
```

适合学习：

- Action；
- Reducer；
- Store；
- Middleware；
- 严格单向数据流。

Redux 比较重，但它的思想非常值得学习。

---

# 十六、什么时候不建议使用状态机

状态机不是银弹。

以下场景不一定需要上这套结构。

---

## 1. 页面非常简单

例如：

- 一个开关；
- 一个本地计数器；
- 一个只影响 UI 的展开收起；
- 一个简单输入框。

这种情况下直接 `setState` 更清晰。

不要为了模式而模式。

---

## 2. 状态没有明显业务流转

如果页面只是局部 UI 效果，比如：

- hover；
- 动画展开；
- tab 切换；
- 临时选中态。

不一定需要完整 Event / State / Controller。

---

## 3. 团队成员不熟悉这种模式

如果团队没有状态机、单向数据流经验，直接引入复杂写法可能会降低短期效率。

更好的方式是：

1. 先在复杂页面试点；
2. 写出团队模板；
3. 统一命名规范；
4. 再逐步推广。

---

## 4. 业务短期不会扩展

如果只是一次性页面，后续不会维护，也没有复杂状态，简单写法可能性价比更高。

工程设计要服务于复杂度，不要制造复杂度。

---

# 十七、常见错误与反模式

## 1. 把所有变量都塞进 State

错误理解：

> 既然用了状态机，那所有变量都应该进入 State。

不一定。

应该进入 State 的通常是：

- 业务数据；
- 页面业务状态；
- 当前筛选条件；
- 当前分页信息；
- 是否正在刷新；
- 是否正在加载更多。

不一定进入 State 的通常是：

- TextEditingController；
- ScrollController；
- AnimationController；
- FocusNode；
- 临时动画状态；
- 只属于 Widget 生命周期的对象。

---

## 2. State 中混入一次性副作用

不推荐：

```dart
class ArticleSuccess extends ArticleState {
  final bool shouldShowToast;
}
```

因为页面重建可能导致 Toast 重复弹出。

更推荐：

```text
State 表达页面长期状态
Effect 表达一次性行为
```

---

## 3. Event 命名太随意

不推荐：

```dart
class ButtonClicked extends ArticleEvent {}
class DoRefresh extends ArticleEvent {}
class UpdateData extends ArticleEvent {}
```

推荐：

```dart
class RefreshRequested extends ArticleEvent {}
class DeleteConfirmed extends ArticleEvent {}
class FilterApplied extends ArticleEvent {}
```

事件要表达业务语义。

---

## 4. UI 绕过 dispatch 直接改状态

不推荐：

```dart
controller.state = const ArticleLoading();
```

推荐：

```dart
controller.dispatch(const LoadRequested());
```

一旦 UI 可以随便改状态，状态机的约束就被破坏了。

---

## 5. Controller 里塞太多 UI 逻辑

不推荐在 Controller 里直接写：

```dart
showDialog(...);
Navigator.push(...);
ScaffoldMessenger.of(context).showSnackBar(...);
```

Controller 不应该依赖 `BuildContext`。

更推荐用 Effect 通知 UI：

```dart
_emitEffect(NavigateToDetail(article.id));
```

然后 UI 负责真正跳转。

---

# 十八、练习题

## 练习一：增加分页加载

要求：

1. 增加 `LoadMoreRequested` 事件；
2. `ArticleSuccess` 增加 `isLoadingMore`、`hasMore`、`page`；
3. 滚动到底部时触发加载更多；
4. 加载更多失败时不进入全屏错误；
5. 加载更多时底部显示 loading。

建议状态：

```dart
class ArticleSuccess extends ArticleState {
  final List<Article> articles;
  final bool isRefreshing;
  final bool isLoadingMore;
  final bool hasMore;
  final int page;

  const ArticleSuccess({
    required this.articles,
    this.isRefreshing = false,
    this.isLoadingMore = false,
    this.hasMore = true,
    this.page = 1,
  });
}
```

---

## 练习二：增加搜索

要求：

1. 增加 `KeywordChanged` 事件；
2. 输入变化后 500ms 再请求；
3. 新搜索开始时重置分页；
4. 旧请求不能覆盖新请求结果。

建议事件：

```dart
class KeywordChanged extends ArticleEvent {
  final String keyword;

  const KeywordChanged(this.keyword);
}
```

---

## 练习三：增加筛选

要求：

1. 增加 `FilterApplied` 事件；
2. State 中保存当前 filter；
3. 切换 filter 后重新加载第一页；
4. 刷新时保留当前 filter。

示例：

```dart
class FilterApplied extends ArticleEvent {
  final ArticleFilter filter;

  const FilterApplied(this.filter);
}
```

---

## 练习四：增加 Effect

要求：

1. 增加 `ArticleEffect`；
2. 点击文章后发出 `NavigateToDetail`；
3. 请求失败时发出 `ShowToast`；
4. UI 监听 effect；
5. 避免页面重建导致重复触发。

---

## 练习五：改造成 GetX 版本

要求：

1. 使用 `GetxController` 替代 `ChangeNotifier`；
2. 使用 `Rx<ArticleState>` 保存状态；
3. 使用 `Obx` 渲染 UI；
4. 保留 Event / State 建模方式；
5. 不要拆成多个 bool `.obs`。

---

# 十九、总结

本文的核心不是某个具体库，也不是某种固定代码模板。

真正重要的是一种建模方式：

```text
不要让 UI 直接修改业务状态。
让 UI 发事件。

不要用一堆 bool 拼接页面状态。
用 sealed class 表达有限业务状态。

不要让状态变化散落在 Widget 中。
把状态迁移收敛到 Controller。

不要让 UI 判断业务流程。
让 UI 只根据 State 渲染。
```

最终形成稳定的数据流：

```text
UI -> Event -> Controller -> State -> UI
```

这套写法最适合：

1. 异步请求密集型页面；
2. 有加载、空、失败、重试的页面；
3. 有刷新、分页、搜索、筛选的页面；
4. 状态组合容易混乱的页面；
5. 后续会持续扩展的业务页面。

一句话概括：

> 状态机的价值，不是让简单页面变复杂，而是让复杂页面仍然保持清晰。

如果页面未来只会越来越复杂，那么越早把状态建模清楚，后期维护成本就越低。
