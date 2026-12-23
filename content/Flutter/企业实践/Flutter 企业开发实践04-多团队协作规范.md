---
title: Flutter 企业开发实践04-多团队协作规范
date: 2026-05-18
tags:
  - Flutter
  - 协作规范
  - Git 工作流
  - 代码审查
  - 企业级
  - 多团队
---

# 多团队协作规范

## 概述

一个人写项目时代码全在脑子里，有没有规范影响不大。但到了 5 个、10 个甚至 20 个人同时改一个 Flutter 仓库，缺乏约定很快就会失控。PR 风格五花八门，合并冲突解不完，代码审查流于形式只点个 LGTM，依赖版本也各自为战。

规范说到底就是为了降低沟通成本。制定合理的话，大家不用反复问这里该怎么写，自然能保持一致。定得太僵化，要么没人愿意遵守，要么照着做反而拖慢进度。

下文不会罗列一堆干巴巴的条文，重点聊聊每条规范解决了什么问题、不遵守会踩什么坑，以及怎么在团队里推下去。

---

## 一、代码规范与 lint 配置

### 1.1 为什么非得有 lint

没有 lint 帮忙把关的话，代码审查很容易退化成挑格式错。审查者花 80% 的精力在提醒命名不规范、漏写 const、单行太长，真正用来看业务逻辑的时间只剩 20%。格式检查应该交给工具自动完成，人才能集中精力看需要判断的问题。

### 1.2 Flutter 项目的 lint 配置

```yaml
# analysis_options.yaml
include: package:very_good_analysis/analysis_options.yaml

analyzer:
  exclude:
    - "**/*.g.dart"
    - "**/*.freezed.dart"
    - "lib/l10n/**"
  errors:
    invalid_annotation_target: ignore
  language:
    strict-casts: true
    strict-inference: true
    strict-raw-types: true

linter:
  rules:
    # 在 very_good_analysis 基础上调整
    public_member_api_docs: false  # 企业项目不强求文档注释
    prefer_single_quotes: true
    always_declare_return_types: true
    avoid_print: true
    avoid_unnecessary_containers: true
    sized_box_for_whitespace: true
    use_key_in_widget_constructors: true
```

### 1.3 very_good_analysis vs flutter_lints

| 维度 | very_good_analysis | flutter_lints |
|---|---|---|
| 规则数 | 100+ | ~30 |
| 严格程度 | 高（很多强制规则） | 低（推荐为主） |
| 适合项目 | 企业级、多人协作 | 个人项目、快速原型 |
| 维护方 | Very Good Ventures | Flutter 官方 |

企业级项目推荐直接用 very_good_analysis。刚接入时肯定会被一堆报错烦到，但严格执行两周左右，大家的代码风格基本就统一了，审查阶段也不用再为格式拌嘴。

### 1.4 lint 规则怎么渐进引入

老项目如果一口气上 very_good_analysis，瞬间会冒出几百条警告，短期根本改不完，更现实的做法是渐进式引入。

```yaml
# 第一步：只开启 error 级别的规则
analyzer:
  errors:
    # 把部分 warning 降级为 info，不阻塞 CI
    avoid_print: info
    prefer_single_quotes: info
```

```bash
# CI 静态分析（按档位渐进收紧，见注释）
dart analyze --fatal-infos  # 严格档：info 也算 fatal。渐进引入时应先用
# dart analyze --no-fatal-warnings 只挡 error，稳定后再收紧
```

后面再按节奏收紧，比如每周打开 5-10 条规则，并在 Sprint 回顾里看看大家的执行情况。

### 1.5 自定义 lint 规则

有些团队会把架构约定写成自定义 lint 规则，直接交给工具拦截。

- 禁止在 Widget 中直接调用 Dio，强制走 Repository。
- 禁止 import 另一个 feature 的实现类，保持模块解耦。
- Controller 里的方法超过 20 行就报警，提示拆分。

具体实现可以借助 [custom_lint](https://pub.dev/packages/custom_lint) 框架自己编写规则。前期投入不算小，但对大团队来说，工具能强制执行的约束远比文档里的口头约定可靠。

---

## 二、Git 工作流：Git Flow / Trunk Based

### 2.1 两种工作流对比

| 维度 | Git Flow | Trunk Based |
|---|---|---|
| 核心思想 | 功能分支开发，合并到 develop | 所有人直接提交到 main |
| 分支模型 | main / develop / feature / release / hotfix | main + 短命 feature 分支 |
| 适合团队 | 有明确发版周期的团队 | 持续部署的团队 |
| 合并频率 | 低（feature 完成后合并） | 高（每天至少一次） |
| 冲突风险 | 高（长期分支攒下的差异多） | 低（频繁集成，差异小） |
| 回滚复杂度 | 高（得找到对应的 merge commit） | 低（revert 单个 commit） |

### 2.2 Git Flow 详解

```
main ──────────────────────────────── merge ──── merge ────
  \                                       /          /
   \── develop ────── merge ── merge ────/          /
         \          /         /                     /
          \─ feature/A ─────/   \── release/1.2 ──/
          \─ feature/B ─────────/
```

如果 App 有固定的发版节奏（比如每两周发一版），测试团队需要在稳定分支上做回归验证，就适合用 Git Flow。

在 Flutter 项目里，各个分支一般这样分工。

- `feature/xxx` 用于功能开发。
- `release/x.y.z` 用于发版准备，这上面只修 bug 不加新需求。
- `hotfix/x.y.z` 处理线上紧急修复，从 main 拉出，修完同时合回 main 和 develop。
- `develop` 作为开发集成分支，CI 会跑 lint 和单元测试。
- `main` 对应线上正式版本，CI 会跑全量测试并执行构建发版。

### 2.3 Trunk Based 详解

```
main ── commit ── commit ── commit ── commit ── commit ──
         \          /           \         /
          commit─commit          commit─commit
          (feature A, <2天)     (feature B, <1天)
```

团队具备持续部署能力，而且新功能可以用 Feature Flag 控制开关时，更适合 Trunk Based。

想在 Flutter 项目里顺利跑起来，下面几件事通常得配套跟上。

1. Feature Flag，没做完的功能在入口处加个开关判断，关着的时候用户就看不到。
2. 短命分支，feature 分支尽量在 2 天内合完，周期太长的需求就拆小。
3. PR 快速审查，分支存活时间短，对应的 PR 最好当天审完。
4. CI 门禁，main 分支在任何时候都得保持可发布状态。

```dart
// Feature Flag 示例
class FeatureFlags {
  static const enableNewCart = bool.fromEnvironment('ENABLE_NEW_CART', defaultValue: false);
}

// UI 中
if (FeatureFlags.enableNewCart) {
  Navigator.pushNamed(context, AppRoutes.newCart);
} else {
  Navigator.pushNamed(context, AppRoutes.legacyCart);
}
```

### 2.4 Flutter 项目该选哪种

5 人以下的小团队，用 Trunk Based 配 Feature Flag 就挺好，分支管理负担轻，迭代也快。

10 人以上的团队更适合 Git Flow 或者 GitHub Flow（main 加 feature 分支，不设 develop），有一套正式的分支模型，互相干扰会少很多。

选定以后有一条底线不变，main 分支必须随时能发版。如果 main 发不出去，不是 CI 门禁没守住，就是分支策略本身存在漏洞。

---

## 三、代码审查机制

### 3.1 代码审查不是"找 Bug"

查 bug 主要靠测试和 lint，代码审查更看重下面这三件事。

1. 知识传播，避免一段代码只有作者一个人看得懂。
2. 架构一致性，保证新代码贴合项目已有的架构约定。
3. 隐性导师，让资深工程师借着审查过程把设计思路传递下去。

### 3.2 审查清单

靠审查者凭感觉看很难稳定，直接备一份结构化清单更省心。

**架构层面**
- [ ] 新代码放对层了吗？（UI 逻辑不放在 UseCase，业务逻辑不放在 Controller）
- [ ] 有没有越模块边界？（是不是 import 了别的 feature 的实现类）
- [ ] 新加的依赖真的需要吗？有没有更轻的替代方案？

**代码质量**
- [ ] 方法超过 20 行了吗？超过了就该拆
- [ ] 有没有硬编码的魔法值？（URL、颜色值、超时时间）
- [ ] 错误处理够不够？空 catch、没处理的 Future

**Flutter 特定**
- [ ] 这个 Widget 能不能加 `const`？
- [ ] Controller 里的业务逻辑该不该抽到 UseCase？
- [ ] 大列表有没有用 `ListView.builder`，避免直接上 `ListView`？

**测试**
- [ ] 新增或改过的逻辑，有没有对应测试？
- [ ] 错误路径测到了吗？

### 3.3 审查流程与 SLA

```
开发者提交 PR → CI 自动检查 (lint/test) → 人工审查 → 合并
```

各个类型 PR 的审查时限（SLA）和人数要求如下。

| PR 类型 | 审查时限 | 审查人数 |
|---|---|---|
| 功能开发 | 24 小时内 | 1 人（必须） |
| 架构变更 | 48 小时内 | 2 人（含架构师） |
| 紧急修复 | 4 小时内 | 1 人（可事后补审） |

万一过了 SLA 还是没人看，开发者可以直接在 IM 里 @ 审查者提醒。要是拖了超过 2 天，就交给 Team Lead 直接审完合并。

### 3.4 审查里常见的几个反模式

**反模式 1 LGTM 审查**

只扫一眼 diff 摘要就直接点 Approve。可以定个小规矩，点 Approve 之前至少留下一条具体反馈，哪怕只是说一句这里的命名挺清晰。

**反模式 2 审查者重写代码**

审查者在评论里直接贴出一份完整重写的版本，作者复制粘贴完事，这就变成代写了。审查的职责是指出问题和风险，具体方案还是留给开发者自己琢磨。

**反模式 3 审查变成风格争论**

两个人为了变量该叫 `isLoading` 还是 `loading` 争半天。风格问题一律交给 lint，审查者不再提个人风格意见。要是现有 lint 没覆盖到，应该去补一条规则，别在 PR 评论区里争执。

---

## 四、多模块团队分工与接口约定

### 4.1 按业务域分工

```
团队 A：用户域（登录/注册/个人中心）
团队 B：交易域（下单/支付/退款）
团队 C：内容域（商品列表/详情/搜索）
团队 D：基础设施（网络/存储/通用组件）
```

每个团队只对自己负责的 package 或 feature 目录拥有写权限，其他团队只能通过公开接口来调用。

### 4.2 接口约定：模块间的契约

```dart
// packages/module_user/lib/src/user_service.dart
abstract class UserService {
  Future<User> getCurrentUser();
  Future<int> getUserPoints();
  Stream<User> get onUserChanged;
}

// packages/module_user/lib/module_user.dart
export 'src/user_service.dart';  // 只导出接口，不导出实现
```

接口设计通常遵守下面三条原则。

1. 只导出接口，不导出实现类，避免调用方依赖到具体实现细节。
2. 接口放在 `lib/` 下，实现放在 `lib/src/` 下，顺着 Dart 的 `src/` 目录约定就不对外暴露了。
3. 接口变更必须带版本号和迁移期，不能今天改了签名，明天就逼着所有模块跟着改。

### 4.3 接口版本管理

需要改动接口时，建议按渐进式的方式推进迁移。

```dart
// 版本 1：旧接口
abstract class UserService {
  Future<User> getUser();
}

// 版本 2：新增接口，旧接口标记废弃
abstract class UserService {
  @Deprecated('Use getCurrentUser instead')
  Future<User> getUser();
  Future<User> getCurrentUser();
}

// 版本 3：移除旧接口（至少等一个 Sprint）
abstract class UserService {
  Future<User> getCurrentUser();
}
```

### 4.4 跨团队依赖的审批流程

```
团队 A 想在 module_order 中使用 module_user 的接口
  → PR 中 import module_user 的公开 API
  → CI 检查是否 import 了 src/ 下的类
  → 如果违反，CI 报错，PR 无法合并
```

检测手段可以用 `dependency_validator` 包，也可以自己写自定义 lint 规则，把越界的 import 直接拦截在合并前。

---

## 五、冲突治理与依赖版本锁定

### 5.1 Dart/Flutter 的依赖版本问题

```yaml
# pubspec.yaml
dependencies:
  dio: ^5.0.0   # 允许 5.x.x 的任何版本
```

A 今天 `pub get` 拉到 `dio 5.1.0`，B 明天 `pub get` 拉到 `dio 5.2.0`。两个版本的 API 差一点点，代码在 A 的机器上跑得好好的，到 B 的机器上就报错。

### 5.2 pubspec.lock：团队的版本契约

核心规矩很明确，`pubspec.lock` 必须提交进 Git 仓库。

```gitignore
# ❌ 不要忽略 pubspec.lock
# pubspec.lock   ← 注释掉或删除这行

# ✅ 只在纯 Dart 包（供他人依赖的库）中忽略 lock
# 对于应用项目，lock 文件必须提交
```

`pubspec.lock` 能让全团队拿到完全一致的依赖版本。应用项目不会被外部工程依赖，lock 文件就是团队之间的版本共识。库项目则相反，它的 lock 文件约束不到下游使用者，所以通常忽略掉。

### 5.3 依赖升级策略

| 策略 | 频率 | 执行者 | 风险 |
|---|---|---|---|
| 定期升级 | 每 Sprint 一次 | 指定负责人 | 可控，升级挂了也不耽误开发 |
| 随意升级 | 有人想起就升 | 任何人 | 不可控，可能把别人的活搞坏 |

一般推荐采用定期升级的做法。

```bash
# 升级 minor 版本（5.1→5.2；升 patch 用 --patch）
dart pub upgrade --minor-versions

# 升级主版本（需要手动改 pubspec.yaml 约束）
# 修改约束后
dart pub get
```

升完级之后按下面几步验收。

1. 跑一遍全量测试
2. 启动 App，把核心流程走一遍
3. 看构建产物有没有异常

另外，升级依赖最好单独提 PR，不要和业务功能代码混在一起，万一出了问题也能单独回滚。

### 5.4 多模块的依赖版本统一

多个 package 各自的 `pubspec.yaml` 里，常常会写出同一个依赖的不同版本约束。

```
module_user → dio: ^5.0.0
module_order → dio: ^5.1.0
component_network → dio: ^5.2.0
```

Flutter 解析依赖时会挑兼容范围内最高的版本，一旦各个包写的约束打架，解析阶段就可能直接报错。

治理办法主要有两种。

1. 统一核对依赖版本，建一个 `melos.yaml` 或写个检查脚本，扫一遍所有 pubspec.yaml 里的版本并把不一致的报出来。
2. 引入 Melos 这类多 package 管理工具，把版本号集中起来管。

```yaml
# melos.yaml
name: my_project
packages:
  - packages/**
command:
  version:
    # 统一管理依赖版本
```

```bash
# 检查所有 package 的依赖是否一致
melos exec -- "dart pub deps"
```

### 5.5 Git 冲突怎么预防、怎么解

预防冲突比事后解冲突省力得多。

1. 勤合 develop 或 main，最好每天至少 rebase 一次最新代码。
2. 明确文件所有权，每个文件都有固定的 Owner，尽量别让多人同时改同一个文件。
3. 控制 PR 体积，单次改动尽量不超过 300 行，冲突面自然小很多。
4. 拆分大文件，一个 2000 行的 Controller 改哪个需求都会撞车，不如按职责拆小。

真撞上冲突了，按这几步收尾。

1. 叫上冲突双方一起核对，涉及别人逻辑的地方别自己闷头解。
2. 解完必须跑测试，Git 合并只是把文本拼到一起，逻辑有没有坏得靠测试验证。
3. 留意高频冲突的文件，同一对文件如果反复打架，往往意味着架构边界划分得不合理。

---

## 常见坑

### 1. lint 规则太严，团队直接抵触

一上来就开 100 条规则，写个 5 分钟的功能还得花 1 小时改 lint 才能提交，大家自然会抵触。更稳妥的做法是分批开启，初期只开 error 级别，后面每周补 5 条 warning 规则，给团队留出适应时间。

### 2. PR 积压，开发节奏被打断

20 个 PR 排着队等人审，开发者干等 3 天会直接拖慢进度。可以试着推行审查值班制，每天轮换一位同学专门盯 PR，把审别人的 PR 排在自己开发任务前面。

### 3. pubspec.lock 不一致，"在我机器上能跑"

有时有人跑完 `pub get` 生成了新的 lock 文件却忘了提交。在 CI 里加一步校验就省心了，只要工作区里的 `pubspec.lock` 和仓库记录对不上，CI 就直接报错。

```yaml
- name: Check pubspec.lock
  run: |
    dart pub get
    git diff --exit-code pubspec.lock
```

### 4. 多模块团队间的"接口变更突袭"

团队 A 改了 `UserService` 接口没提前沟通，团队 B 的代码瞬间就编不过了。这类接口变更最好走 RFC 流程，在共享文档里写明改了什么、会影响哪些模块、怎么迁移，至少提前 3 天同步给受影响的团队。

### 5. 依赖升级引入 Breaking Change

`dio` 从 5.x 升到 6.x 后 API 全变了，结果所有网络请求一起报错。升主版本前最好走完下面几步。

1. 把 CHANGELOG 和 Migration Guide 完整读一遍。
2. 拉个独立分支做升级，跑通全量测试。
3. 评估工作量，如果改动超过 1 天就正式排进 Sprint 计划。

---

## 面试追问

### 为什么一直强调 pubspec.lock 要提交？

因为 Flutter 应用在所有构建环境里的依赖版本都应该保持一致。A 装了 `dio 5.1.0`，B 装了 `dio 5.2.0`，即使 API 签名兼容，内部行为（比如默认超时时间）也可能不一样，照样会出 bug。`pubspec.lock` 记录了团队约定使用的准确版本，提交它才能让每次构建的结果都可复现。

### Git Flow 和 Trunk Based 的核心取舍是什么？

这两种工作流主要是在冲突风险和发版控制之间做权衡。Git Flow 靠长期分支隔离开发，发版节奏可控，但分支活得越久，合并冲突越难缠。Trunk Based 靠高频集成把冲突摊平，代价是要求每次 commit 都具备发布条件，需要配合 Feature Flag 使用。选哪一个取决于发版节奏，有固定周期就偏向 Git Flow，能持续部署就偏向 Trunk Based。

### 代码审查中遇到架构分歧怎么办？

审查者和开发者对架构方案看法不一致时，可以按下面这套节奏处理。

1. 各自在 PR 评论里摆出理由。
2. 如果 30 分钟内谈不拢，就升级交给 Team Lead 仲裁。
3. 把最终决定和背后的考量记在 PR 里，方便日后碰到同类情况时查阅。
4. 不要在 PR 评论里来回拉锯，超过 3 轮还没结论就应该往上拍板。

### 怎么防止"面条式 import"打破模块边界？

1. 用工具拦截，比如编写自定义 lint 规则，专门盯 `import 'package:module_x/src/` 这类跨包引用。
2. 靠 CI 检查，集成 `dependency_validator`，发现非法依赖直接报错。
3. 明确组织归属，每个模块指定负责人，改动别的模块必须经过对应 Owner 审查。
4. 定期看依赖图，用 `dart pub deps --json` 生成依赖关系，检查有没有出现循环依赖。

### 大型 Flutter 项目（50+ 人）如何管理代码所有权？

1. 配置 CODEOWNERS 文件，利用 Git 平台自带能力给每个目录指定默认审查者。
2. 实行分层审批，通用组件的改动必须由架构师批准，业务模块内的改动由模块 Owner 批准即可。
3. 自动校验权限，在 CI 里检查当前 PR 的审查者是否满足 CODEOWNERS 要求。
4. 定期轮换 Owner，比如每季度调整一次，避免核心知识全集中在少数人手里。

```
# CODEOWNERS 示例
/packages/module_user/    @team-user
/packages/module_order/   @team-order
/packages/core/           @architects
/lib/app/routes/          @architects
```

---

## 参考资源

- [Very Good Analysis](https://pub.dev/packages/very_good_analysis)
- [Melos - 多包管理工具](https://pub.dev/packages/melos)
- [Trunk Based Development](https://trunkbaseddevelopment.com/)
- [Google Engineering Practices - Code Review](https://google.github.io/eng-practices/review/)
- [Dart 依赖管理最佳实践](https://dart.dev/tools/pub/dependencies)
