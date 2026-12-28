---
title: CI 绿了，用户真的能装吗？HaxShot 的三端发布
date: 2026-12-14
---

# CI 绿了，用户真的能装吗？HaxShot 的三端发布

## HaxShot 是什么，发版要交哪些包

[HaxShot](https://github.com/xiehanff/hax_shot) 是一个基于 Flutter 的跨平台桌面截图工具。它启动后没有主窗口，只在 macOS 菜单栏或 Windows/Linux 系统托盘里常驻；按下全局快捷键后冻结屏幕，支持框选、标注、复制/保存 PNG 以及调用 AI 提取文字或翻译。底层抓屏和部分图像处理能力用 Rust 编写，放在仓库的 `rust/` 目录里，构建 Flutter 桌面端时由 CMake 或 Xcode 自动调 Cargo 编出原生动态库（`libhax_shot_native.so`、`libhax_shot_native.dylib`、`hax_shot_native.dll`），运行时通过 Dart FFI 加载。

桌面端发版跟移动端不一样，没有统一的应用商店替你托管打包格式和运行时依赖。以 [HaxShot v1.9.0](https://github.com/xiehanff/hax_shot/releases/tag/v1.9.0)（`pubspec.yaml` 版本号 `1.9.0+1`，Git tag `v1.9.0`）为例，一次正式发版要在同一条 Release 页面下交出三个平台一共五个安装包：

| 平台 | 架构 / 环境 | Release 文件名 | 说明 |
| --- | --- | --- | --- |
| macOS | Apple Silicon（arm64） | `HaxShot-1.9.0-arm64-unsigned.dmg` | 未签名/未公证的测试包；正式签过公证后去掉 `-unsigned` |
| Windows | x64 | `HaxShot-1.9.0-windows-x64-setup.exe` | Inno Setup 每用户安装包（不弹 UAC） |
| Windows | x64 | `HaxShot-1.9.0-windows-x64.zip` | 解压即用的便携包 |
| Linux | amd64（GNOME Wayland） | `hax-shot_1.9.0+1_amd64.deb` | Debian / Ubuntu 包，版本号带 `+1` 构建号 |
| Linux | x86_64（GNOME Wayland） | `hax-shot-1.9.0-1.x86_64.rpm` | Fedora 包，构建号 `1` 映射为 RPM Release |

GitHub Actions 跑完绿勾只能说明构建脚本退出了，放到用户机器上还是可能打不开。Windows runner 预装了 Visual Studio，`flutter build windows --release` 能编过，但没装 VC++ 运行库的干净机器双击会直接报缺 DLL；托盘程序也没有可见主窗口，升级时如果安装器没强制结束旧进程，静默覆盖就会中止。Linux 上只要残留了构建机 RUNPATH 或漏掉了 `libhax_shot_native.so`，Dart FFI 启动就会崩，而且截图链路依赖宿主 GNOME Wayland、Mutter 和 PipeWire，打包成单文件 AppImage 也不靠谱。macOS 没配证书照样能编出 DMG，但 ad-hoc 临时签名会被 Gatekeeper 拦住，每次重建哈希变化还会让系统里的屏幕录制授权失效。

所以我发版时会核对三件事：代码能否编过、包里的文件和系统依赖是否齐全、公开 Release 页面挂出来的产物拿到干净环境能不能装上并截出一次图。

## 日常检查、干跑和 tag 发版怎么拆

日常代码验证和对外发布分开写在两个工作流里。`.github/workflows/verify.yml` 负责普通提交和 PR 的分析、测试与构建，它的 `push` 触发器配了 `paths-ignore: ['pubspec.yaml', '**.md']`，这样发版前只改版本号的 `release: v1.9.0` 提交和纯文档改动不会重复触发 Verify，省得同一个 commit 被 Verify 和 Release 各构建一遍。

`.github/workflows/release.yml` 只认版本 tag 才真正对外发布，同时也留了 `workflow_dispatch` 手动干跑入口。改了打包脚本后可以先干跑一遍，把三个平台的包打出来传成 Actions artifact，确认没问题再推 tag。

```text
push tag v1.9.0 (或手动 workflow_dispatch 干跑)
  └── preflight（校验 tag 与 pubspec.yaml 版本一致）
        ├── linux   （ubuntu-24.04：build bundle → DEB + RPM → 包内校验）
        ├── macos   （macos-15 arm64：签名/公证门禁 → DMG → 架构校验）
        └── windows （windows-latest：build bundle → ZIP → 安装包 → 产物核对）
              │
              ▼（全部成功且事件为 tag push）
        release（汇总 5 个附件 → 创建/更新 GitHub Release → 必要时写未公证警告）
```

### tag 版本核对与汇总发布

`.github/workflows/release.yml` 里，`preflight` 在几秒内拦截拼错的版本 tag，免得跑了十几分钟的 macOS 构建才发现对不上；`release` 必须同时依赖三个平台并判断触发事件，防止缺一个平台就把半成品发出去。

```yaml
jobs:
  preflight:
    name: Verify tag matches pubspec
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - name: Verify tag matches pubspec version
        shell: bash
        run: |
          set -euo pipefail
          if [[ "${GITHUB_REF_TYPE:-}" != "tag" ]]; then
            echo "Dry run on '${GITHUB_REF_NAME}': skipping tag/version check."
            exit 0
          fi
          tag_version="${GITHUB_REF_NAME#v}"
          pubspec_version="$(sed -n 's/^version:[[:space:]]*//p' pubspec.yaml | head -n 1)"
          app_version="${pubspec_version%%+*}"
          if [[ -z "${pubspec_version}" || "${tag_version}" != "${app_version}" ]]; then
            echo "Tag ${GITHUB_REF_NAME} must match pubspec version ${app_version}." >&2
            echo "The build metadata (+N) becomes the Fedora RPM release number." >&2
            exit 1
          fi

  # linux / macos / windows 三个并行 job 各自上传 artifact（此处略）

  release:
    name: Publish GitHub Release
    # 干跑只产 Actions artifact；真正推版本 tag 才对外发布。
    if: github.event_name == 'push' && github.ref_type == 'tag'
    # 三个平台一个都不能漏，缺任何一个都不会发出半成品 Release。
    needs: [preflight, linux, macos, windows]
    runs-on: ubuntu-24.04
    permissions:
      contents: write
    steps:
      - uses: actions/download-artifact@v4
        with:
          path: dist
          merge-multiple: true
      - name: Create or update GitHub Release
        env:
          GH_TOKEN: ${{ github.token }}
          GH_REPO: ${{ github.repository }}
          TAG: ${{ github.ref_name }}
        shell: bash
        run: |
          set -euo pipefail
          assets=(dist/*)
          if gh release view "$TAG" >/dev/null 2>&1; then
            gh release upload "$TAG" "${assets[@]}" --clobber
          else
            gh release create "$TAG" "${assets[@]}" \
              --title "HaxShot ${TAG}" --generate-notes --verify-tag
          fi
```

如果某个平台补传产物后重跑同一个 tag，分支里的 `--clobber` 会直接覆盖同名附件，不会多出一条重复的 Release。

## Windows：一份构建目录打两个包

Windows 上有人习惯安装向导，也有人喜欢解压即用。CI 里先执行一次 `flutter build windows --release`，再让 `scripts/package_windows_zip.ps1` 补齐三个 x64 VC 运行库（`msvcp140.dll`、`vcruntime140.dll`、`vcruntime140_1.dll`）并打成 ZIP，最后把同一个目录通过 `-Bundle` 参数交给 `scripts/build_windows_installer.ps1` 编译 Inno Setup 安装包。两边复用同一份产物和同一份校验清单，省得出现安装版正常、便携版却缺文件的情况。

`pwsh` 默认只看整个 step 最后一条命令的退出码，中间命令失败会被吞掉，所以 `release.yml` 里每一步都显式判断 `$LASTEXITCODE -ne 0` 并 `throw`。

### 共用的 bundle 校验脚本

`scripts/windows_bundle.ps1` 里的 `Assert-HaxShotBundle` 同时被 ZIP 和安装包脚本调用。缺任何必需文件或插件 DLL 数量不对时直接 `throw`，让 CI 失败退出。

```powershell
function Assert-HaxShotBundle {
    param(
        [Parameter(Mandatory)]
        [string] $BundlePath,
        [switch] $SkipCrt
    )

    $crtFileNames = @('msvcp140.dll', 'vcruntime140.dll', 'vcruntime140_1.dll')
    $required = @(
        'hax_shot.exe',
        'hax_shot_native.dll',
        'flutter_windows.dll',
        'data\app.so',
        'data\icudtl.dat',
        'data\flutter_assets'
    )
    if (-not $SkipCrt) { $required += $crtFileNames }
    foreach ($item in $required) {
        if (-not (Test-Path (Join-Path $BundlePath $item))) { throw "Missing: $item" }
    }

    # 盘点实际产物里的插件 DLL，避免只查手写名单漏掉新增依赖。
    $skipInPluginCount = @('hax_shot_native.dll', 'flutter_windows.dll') + $crtFileNames
    $pluginDlls = Get-ChildItem $BundlePath -Filter *.dll |
        Where-Object { $_.Name -notin $skipInPluginCount }
    if ($pluginDlls.Count -lt 5) {
        throw "Plugin DLLs look incomplete: found $($pluginDlls.Count)"
    }

    if (-not (Get-ChildItem (Join-Path $BundlePath 'data\flutter_assets') -ErrorAction SilentlyContinue)) {
        throw 'data\flutter_assets is empty'
    }
    return $pluginDlls | Select-Object -ExpandProperty Name | Sort-Object
}
```

### 托盘程序的安装包配置

托盘常驻程序和普通窗口程序的行为差不少。`packaging/hax_shot.iss` 里针对升级和自启动做了几处专门处理：

```ini
[Setup]
; 固定 GUID 供升级识别，换了会让控制面板里并存两份旧条目。
AppId={{A77FFE11-1999-4C5D-A1B5-E4B83FC25650}
AppVersion={#AppVersion}
; 每用户安装，默认落到 %LOCALAPPDATA%\Programs\HaxShot，不弹 UAC。
PrivilegesRequired=lowest
ArchitecturesAllowed=x64compatible
ArchitecturesInstallIn64BitMode=x64compatible
; 托盘宿主没有可见主窗口，不响应 WM_CLOSE，必须用 force。
CloseApplications=force
RestartApplications=no

[Code]
const
  HaxShotRunKey = 'Software\Microsoft\Windows\CurrentVersion\Run';
  HaxShotRunValue = 'HaxShot';

// 只在卸载时删自启动值。如果写在 [Registry] 里配 uninsdeletevalue，
// 覆盖安装新版本时会先清掉用户已经打开的开机自启动。
procedure CurUninstallStepChanged(CurUninstallStep: TUninstallStep);
begin
  if CurUninstallStep = usUninstall then
    RegDeleteValue(HKEY_CURRENT_USER, HaxShotRunKey, HaxShotRunValue);
end;
```

默认值 `CloseApplications=yes` 交给 Windows Restart Manager 时只会发 `WM_CLOSE`，托盘宿主没有可见主窗口去响应，静默升级实测会报 `Some applications could not be shut down` 并以退出码 5 中止。加上 `force` 再配 `RestartApplications=no`，可以顺利替换旧文件，也不会在静默升级后意外弹出一个新进程。

## Linux：为什么选 DEB 和 RPM，不打 AppImage

Linux 的截图链路依赖宿主的 GNOME Wayland 会话，底层要连 Mutter ScreenCast D-Bus、PipeWire 用户服务、GStreamer 插件（`pipewiresrc`、`pngenc`）和 `wl-copy`。这些组件跟桌面会话强绑定，就算把 Flutter bundle 和 Rust `.so` 塞进 AppImage，也没法可靠地隔离宿主环境。所以项目干脆直接提供 Fedora 用的 RPM 和 Debian/Ubuntu 用的 DEB，由系统包管理器声明运行依赖，并在文档里写清支持范围：DEB 目前只在 Ubuntu 24.04 GNOME Wayland 验证过构建，其他发行版或 KDE、X11、wlroots 桌面环境不保证直接可用。

`scripts/build_linux_deb.sh` 和 `scripts/build_linux_rpm.sh` 都支持 `--skip-build`，CI 里只编译一次 `flutter build linux --release`，再打两个包。两个包的安装布局完全一致：整个 bundle 放在 `/opt/hax-shot`，`/usr/bin/hax_shot` 只是 `exec /opt/hax-shot/hax_shot "$@"` 的转发脚本，好让真实可执行文件依然能通过 `/proc/self/exe` 找到同级的 `lib/libhax_shot_native.so`。另外 RPM 构建时加了 `--nodeps`，让 Ubuntu runner 上也能打完包并保留 Fedora 的 `Requires:` 元数据。

### 相对 RPATH、依赖声明与包内校验

下面是 `scripts/build_linux_deb.sh` 里改写相对路径和声明依赖的片段。

```bash
# Flutter bundle 可能残留构建机的 RUNPATH，安装前统一改成相对路径。
patchelf --set-rpath '$ORIGIN/lib' "$pkg_root/opt/hax-shot/hax_shot"
find "$pkg_root/opt/hax-shot/lib" -type f -name '*.so*' \
  -exec patchelf --set-rpath '$ORIGIN' {} +

# t64 后缀是 Ubuntu 24.04 的时间戳 ABI 重命名，写 | 兼容两边。
cat > "$pkg_root/DEBIAN/control" <<EOF
Package: hax-shot
Version: $full_version
Architecture: amd64
Depends: libc6, libgtk-3-0 | libgtk-3-0t64, libglib2.0-0 | libglib2.0-0t64, libstdc++6,
 libkeybinder-3.0-0,
 libgstreamer1.0-0, gstreamer1.0-plugins-base, gstreamer1.0-plugins-good,
 libpipewire-0.3-0, wl-clipboard, libayatana-appindicator3-1
Recommends: gnome-shell-extension-appindicator
EOF
```

打包完以后，CI 还要把包里的文件列表拉出来核对一遍，确认两个包都带上了 Rust 原生库。

```bash
# 先落到文件再 grep：直接 dpkg-deb -c | grep -q 会在命中后提前关管道，
# pipefail 下 dpkg-deb 收到 EPIPE 会把整个 step 判成失败。
dpkg-deb -c "${deb[0]}" > deb-list.txt
rpm -qlp "${rpm[0]}" > rpm-list.txt
grep -q 'opt/hax-shot/lib/libhax_shot_native.so' deb-list.txt
grep -q '/opt/hax-shot/lib/libhax_shot_native.so' rpm-list.txt
```

## macOS：签名顺序、权限绑定和未公证处理

HaxShot 的 macOS 版本只支持 Apple Silicon（`macos/Runner/Configs/AppInfo.xcconfig` 里固定了 `ARCHS = arm64`），所以 CI 固定跑在 `macos-15` arm64 runner 上，打包后会用 `lipo -archs` 检查主程序和 `libhax_shot_native.dylib` 都确实是 `arm64`。

签名和公证是这一端最麻烦的部分。正式分发需要付费 Developer ID Application 证书、硬化运行时（Hardened Runtime）、公证（notarytool）和 staple，而且签名顺序不能反：必须先签 `Contents/Frameworks/` 里的所有 `.framework` 和 Rust `.dylib`，最后再签 `HaxShot.app`。顺序反了会破坏外层封条，或者触发 library validation 拒绝加载 Rust dylib。

```bash
# 摘自 scripts/build_macos_dmg.sh：先签内部动态库和 framework，再签 app。
while IFS= read -r -d '' item; do
  codesign --force --options runtime --timestamp \
    --sign "$sign_identity" "$item"
done < <(find "$app_path/Contents/Frameworks" -maxdepth 1 \
           \( -name "*.framework" -o -name "*.dylib" \) -print0)
codesign --force --options runtime --timestamp \
  --entitlements "$entitlements" \
  --sign "$sign_identity" "$app_path"
```

macOS 的屏幕录制授权绑定在代码签名身份上。使用 Developer ID 签名时，证书和 bundle id 稳定，用户授权一次后升级版本依然有效；使用 ad-hoc 临时签名时，授权绑定的是构建产物哈希，每次发版都会变，升级后系统设置里那条旧开关看着是开的，新版本却没有权限。

### 缺证书时的显式降级

为了防止配了一半密钥结果静默发出未公证 DMG，`release.yml` 把签名配置划分成三种明确状态。没配证书时走 ad-hoc 签名并打上 `-unsigned` 后缀和正文警告。配了证书但公证凭据不全时直接失败退出。证书和凭据都齐全时，才允许执行公证并产出正式文件名。

```bash
# 摘自 .github/workflows/release.yml 的 Configure macOS signing 步骤
if [[ -z "${MACOS_CERTIFICATE_P12:-}" ]]; then
  echo "::warning::未配置 Developer ID 证书：本次只能产出 ad-hoc 签名的内部测试 DMG"
  echo "notarize=false" >> "$GITHUB_OUTPUT"
  exit 0
fi

if [[ -z "${APPLE_ID:-}" || -z "${APPLE_APP_PASSWORD:-}" || -z "${APPLE_TEAM_ID:-}" ]]; then
  echo "::error::已配置证书但公证凭据不全：半配置状态不允许发布未公证的 DMG。"
  exit 1
fi
# 证书 + 凭据齐全时导入临时 keychain、存储 notarytool 凭据并输出 notarize=true（略）
```

只要 `notarize` 输出不是 `true`，后续打包步骤会把 DMG 改名成 `HaxShot-<版本>-arm64-unsigned.dmg`，校验步骤还会反查后缀有没有漏。等到 `release` job 建完 Release，`Mark unsigned macOS build in release notes` 步骤会检查正文里是否已有提示，没有就在顶部插一段警告说明它是内部测试包，不能当常规安装包分发。macOS runner 偶发解析不了 `static.rust-lang.org`，所以 `Setup Rust` 也加了最多 3 次、间隔 30 秒的重试。

## 发完之后从 Release 页面倒查

回到 [HaxShot v1.9.0 的发布工作流](https://github.com/xiehanff/hax_shot/actions/runs/49242501244)，每一路 job 跑绿后，我又打开公开 Release 页面逐项核对了附件和正文。光数附件总数有 5 个容易漏判：假如两个 Windows 包都在，Linux 少了 RPM，又多传了一份日志，总数照样是 5。

### 把查漏包写成可失败的脚本

下面这段脚本只读公开 Release 的元数据，不上传也不改版本，运行前准备好 Python 3 和已通过 `gh auth login` 登录的 GitHub CLI。

```bash
gh release view v1.9.0 -R xiehanff/hax_shot --json tagName,isDraft,assets \
  > release.json && python3 verify_release.py 1.9.0 1 < release.json
```

把下一段保存为 `verify_release.py`。命令末尾的 `1` 对应 `pubspec.yaml` 里的构建号（`1.9.0+1`），用于拼出 DEB 和 RPM 的文件名。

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

跑完 v1.9.0 会打印两行：`5 类 Release 附件齐全` 和 unsigned 提示。如果拿测试数据把 RPM 去掉，脚本会以非零状态退出并点出 `Linux RPM`。就算 DMG 没带 unsigned 后缀，这段代码也没法证明它已签名或公证；它只负责核对发布资产，不会下载或执行安装程序。

自动化检查到这里为止，剩下还是得靠干净环境实测。截图工具光能把托盘图标拉起来不算完，至少要完整截一次图：

- Windows：除了跑 `scripts/verify_windows_installer.ps1` 验证静默安装、启动写入托盘日志和卸载清理的完整流程，还得找台没装过 Visual Studio 和 VC++ 运行库的机器，分别试安装包和 ZIP 首次启动。
- Linux：在支持的 GNOME Wayland 会话里装完包，用 `ldd`、`gst-inspect-1.0` 和 `wl-copy` 核对运行依赖，实测快捷键、选区保存和剪贴板。
- macOS：等正式接入 Developer ID 证书和公证凭据后，单独验证 `spctl`、`xcrun stapler validate` 和升级后的屏幕录制权限保留情况。

桌面端发版还是得站在下载页往回检查，看看用户能不能一眼找到自己系统的包，装完能不能顺利截出一张图，遇到暂未公证或环境限制时，提示有没有提前写清楚。

[HaxShot 打包与发布说明](https://github.com/xiehanff/hax_shot/blob/v1.9.0/docs/packaging.md)
