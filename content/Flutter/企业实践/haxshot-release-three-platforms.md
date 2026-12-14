---
title: CI 绿了，用户真的能装吗？HaxShot 的三端发布
date: 2026-12-14
---

# CI 绿了，用户真的能装吗？HaxShot 的三端发布

发 [HaxShot v1.9.0](https://github.com/xiehanff/hax_shot/releases/tag/v1.9.0) 时，CI 跑完自动构建和打包后，我打开 Release 页面逐个核对了产物。三个平台一共五个包：macOS 一个 DMG，Windows 安装版和便携版各一个，Linux 的 DEB 和 RPM 各一个。文件都在同一条 Release 下面，但 macOS 的包还没做公证，得把限制单独写明，不能当成常规安装包给出去。这些细节单看 CI 绿勾是看不出来的。

[HaxShot](https://github.com/xiehanff/hax_shot) 是一个 Flutter 桌面截图工具，部分原生能力用 Rust 实现。用户点进 Release 页面，只关心能不能找到对应系统的包、下载后能不能正常装上。所以发版时我把检查拆成三步：代码能不能编过、包里的文件齐不齐、公开页面上的产物能不能直接用。

## 为什么不能只发一个包

界面代码跨平台复用，但打包和运行依赖跟系统强绑定。

Windows 上有人习惯用安装向导，有人偏好解压即用，所以安装包和便携 ZIP 从同一份构建目录打包。打包前先校验原生库和运行时文件是否齐全，避免两边各自编译导致“安装版正常、便携版缺文件”。

Linux 的依赖更明确。HaxShot 的截图链路依赖 GNOME Wayland 会话以及 Mutter、PipeWire 等系统组件，不能靠把应用和 Rust 动态库打成单文件解决环境差异。项目直接提供 Fedora 用的 RPM 和 Debian 系用的 DEB，由包管理器声明系统依赖，并在说明里写明支持范围。目前只验证过 Ubuntu 24.04 GNOME Wayland 下的构建，其他发行版或桌面环境不保证直接可用。

macOS 的限制在签名和公证。Apple Silicon 的包虽然打出了 DMG，但 v1.9.0 文件名里标了 `unsigned`——里面只做了临时签名（ad-hoc），没有 Developer ID 签名，也没过 Apple 公证。这种包只够本机开发验证，不能当作正式分发包。

## 三端构建怎么汇到同一个版本

日常提交只跑代码检查，不触发发版。HaxShot 用 Git 版本 tag 做区分：普通推送走验证工作流，推版本 tag 才触发打包并发布到 Release。改打包脚本时可以手动跑一次干跑（dry-run），完成构建、检查并上传 CI 产物，但不对外发布，先把打包问题在 CI 里修完。

发布流程先校验 tag 和应用版本号是否一致，再并行构建三个平台。Windows 的两个包共用同一份构建目录，Linux 的两个包也是如此，最后由汇总任务统一上传到同一个 Release。排查问题看 Actions 里的中间产物，对外下载链接统一指向 Release。

```text
版本 tag → 核对应用版本 → macOS / Windows / Linux 分别打包
       → 汇总到同一条 Release → 从公开页面核对下载项
```

## 这一版实际验证了什么

核对分两处看：[发布工作流](https://github.com/xiehanff/hax_shot/actions/runs/49242501244)用来查每一路构建和打包有没有出错；公开 Release 页面用来确认五个发布附件都已列出，且 DMG 的未公证说明已经写明。

### 把“查漏包”写成可失败的检查

只统计五个附件还不够：两个 Windows 包都在，Linux 少了 RPM，再多出一份日志，数量也能是五。需要核对的是**五种交付物各自的文件名**。下面的脚本只读取公开 Release 的元数据，不上传、不改版本。需要 Python 3 和已通过 `gh auth login` 登录的 GitHub CLI：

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

v1.9.0 可以看到两行：`5 类 Release 附件齐全`，以及 unsigned 提示。如果用测试数据拿掉 RPM，脚本就以非零状态退出，并指出 `Linux RPM`。同理，即使 DMG 没带 unsigned 后缀，这段代码也不能证明它已签名或公证；它只是核对发布资产，没有下载或执行安装程序。

这两步只能确认公开入口和附件清单，不能替代下载与干净环境下的安装实测。截图工具至少要跑通一次完整截图，不能只看主窗口能不能打开：Windows 需要在没装开发环境的机器上试安装和首次启动；Linux 需要在支持的桌面会话里测截图和剪贴板；macOS 则要单独验证签名、公证和屏幕录制权限。

发桌面端版本时，还是得从下载页往回看：用户能不能一眼找到自己的包，装完能不能直接截图，用不了的时候限制有没有提前说明白。

[HaxShot 打包与发布说明](https://github.com/xiehanff/hax_shot/blob/v1.9.0/docs/packaging.md)
