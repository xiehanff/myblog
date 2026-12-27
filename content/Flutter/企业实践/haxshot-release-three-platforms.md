---
title: CI 绿了，用户真的能装吗？HaxShot 的三端发布
date: 2026-12-14
---

# CI 绿了，用户真的能装吗？HaxShot 的三端发布

发 [HaxShot v1.9.0](https://github.com/xiehanff/hax_shot/releases/tag/v1.9.0) 时，CI 跑完自动构建和打包，我打开 Release 页面逐个核对产物。三个平台一共五个包，macOS 一个 DMG，Windows 安装版和便携版各一个，Linux 的 DEB 和 RPM 各一个。文件都在同一条 Release 下面，不过 macOS 的包还没做公证，得把限制单独写出来，免得别人当成常规安装包去装。只看 CI 绿勾，这些细节发现不了。

[HaxShot](https://github.com/xiehanff/hax_shot) 是个 Flutter 桌面截图工具，部分原生能力用 Rust 实现。用户打开 Release 页面，关心的无非是能不能找到自己系统的包，下载完能不能顺利装上。我发版时会依次看三件事，代码能否编过、包里文件是否齐全、公开页面挂出来的产物能否直接用。

## 为什么不能只发一个包

界面代码跨平台复用，但打包和运行依赖跟系统强绑定。

Windows 上有人习惯安装向导，也有人喜欢解压即用，安装包和便携 ZIP 就从同一份构建目录打出来。打包前会校验原生库和运行时文件齐不齐，省得两边各自编译，最后安装版正常、便携版却缺文件。

Linux 的依赖更明确。HaxShot 的截图链路依赖 GNOME Wayland 会话以及 Mutter、PipeWire 等系统组件，不能靠把应用和 Rust 动态库打成单文件解决环境差异。项目直接提供 Fedora 用的 RPM 和 Debian 系用的 DEB，由包管理器声明系统依赖，并在说明里写明支持范围。目前只验证过 Ubuntu 24.04 GNOME Wayland 下的构建，其他发行版或桌面环境不保证直接可用。

macOS 卡在签名和公证上。Apple Silicon 的包虽然打出了 DMG，但 v1.9.0 文件名里带了 `unsigned`，里面只做了临时签名（ad-hoc），没有 Developer ID 签名，也没过 Apple 公证。这种包在本机开发验证还行，没法当正式分发包。

## 三端构建怎么汇到同一个版本

日常提交只跑代码检查，不触发发版。HaxShot 靠 Git 版本 tag 区分流程，普通推送走验证工作流，推了版本 tag 才会打包并发布到 Release。改打包脚本时，可以手动跑一次干跑（dry-run），做完构建和检查把产物传到 CI 上，不对外发布，方便提前把打包问题修完。

发布流程先校验 tag 和应用版本号是否一致，再并行构建三个平台。Windows 的两个包共用同一份构建目录，Linux 的两个包也是如此，最后由汇总任务统一上传到同一个 Release。排查问题看 Actions 里的中间产物，对外下载链接统一指向 Release。

```text
版本 tag → 核对应用版本 → macOS / Windows / Linux 分别打包
       → 汇总到同一条 Release → 从公开页面核对下载项
```

## 这一版实际验证了什么

实际核对时，我一边看[发布工作流](https://github.com/xiehanff/hax_shot/actions/runs/49242501244)确认每一路构建和打包没出错，一边打开公开 Release 页面，确认五个发布附件都在，DMG 的未公证说明也写清楚了。

### 把“查漏包”写成可失败的检查

光数附件总数容易漏判。如果两个 Windows 包都在，Linux 少了 RPM，又多出一份日志，总数照样是五，所以得按五种交付物各自的文件名逐个核对。下面这段脚本只读公开 Release 的元数据，不上传也不改版本，运行前要准备好 Python 3 和已通过 `gh auth login` 登录的 GitHub CLI。

```bash
gh release view v1.9.0 -R xiehanff/hax_shot --json tagName,isDraft,assets \
  > release.json && python3 verify_release.py 1.9.0 1 < release.json
```

把下一段保存为 `verify_release.py`。命令末尾的 `1` 对应这版应用版本里的构建号（`1.9.0+1`），用于拼出 DEB 和 RPM 的文件名。

```python
import json
import sys

version, build = sys.argv[1:]
release = json.load(sys.stdin)

if release["tagName"] != f"v{version}" or release["isDraft"]:
    sys.exit("版本不匹配，或 Release 仍是草稿")

# 只接受文件名匹配、且上传完成并非空的资产。
uploaded = {
    asset["name"] for asset in release["assets"]
    if asset.get("state") == "uploaded" and asset["size"] > 0
}
mac = f"HaxShot-{version}-arm64"
unsigned = f"{mac}-unsigned.dmg"
required = {
    "macOS DMG": {f"{mac}.dmg", unsigned},
    "Windows 安装包": {f"HaxShot-{version}-windows-x64-setup.exe"},
    "Windows 便携包": {f"HaxShot-{version}-windows-x64.zip"},
    "Linux DEB": {f"hax-shot_{version}+{build}_amd64.deb"},
    "Linux RPM": {f"hax-shot-{version}-{build}.x86_64.rpm"},
}
missing = [label for label, names in required.items()
           if uploaded.isdisjoint(names)]
if missing:
    sys.exit("缺失或未上传完成：" + "、".join(missing))

print("5 类 Release 附件齐全")
if unsigned in uploaded:
    print("注意：macOS 有 unsigned 产物，不能当作已公证的正式包")
```

跑完 v1.9.0 会打印两行，分别是 `5 类 Release 附件齐全` 和 unsigned 提示。如果拿测试数据把 RPM 去掉，脚本就会以非零状态退出，并点出 `Linux RPM`。就算 DMG 没带 unsigned 后缀，这段代码也没法证明它已签名或公证。它做的事仅限核对发布资产，不会下载或执行安装程序。

上面这些检查确认了公开入口和附件清单，但不能省掉下载和干净环境下的安装实测。截图工具光能打开主窗口不算完，至少得跑通一次完整截图。Windows 得找台没装开发环境的机器试安装和首次启动，Linux 要在支持的桌面会话里测截图和剪贴板，macOS 则要单独验证签名、公证和屏幕录制权限。

桌面端发版还是得站在下载页往回检查，看看用户能不能一眼找到自己的包，装完能不能直接截图，遇上用不了的情况时，限制条件有没有提前讲清楚。

[HaxShot 打包与发布说明](https://github.com/xiehanff/hax_shot/blob/v1.9.0/docs/packaging.md)
