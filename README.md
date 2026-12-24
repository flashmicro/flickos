# FlickOS（简体中文定制版）

> **本仓库是 FlickOS 2.3 的简体中文定制分支**：预制中文界面、Noto CJK 字体、
> fcitx5 + Rime（luna_pinyin_simp）输入法，开箱即用；基于上游 2.3（Debian 13 trixie）。
>
> - **下载 ISO**：从本仓库 [Releases](https://github.com/flashmicro/flickos/releases)
>   下载 `FlickOS-64bit-v2.3-zhcn.iso`（约 1.5 GiB），用附带的 `SHA256SUMS` 校验。
> - **中文输入**：进入桌面后按 **Ctrl+Space** 唤醒 Rime，打拼音选汉字（如 nihao → 你好）。
> - **固件**：打包时保留完整固件（含 non-free-firmware），适配更多硬件。
> - **账号密码 / 锁屏 / 关机重启 / 软件源**：见下方「使用问答」。
>
> 2.3 相比 2.2 带来新壁纸/字体、自带登录与锁屏、面板媒体控制与天气、三套桌面布局、
> 「从 Windows 迁移」工具等；底层仍是 Debian 13 trixie + labwc，中文补丁完全兼容。
>
> 下方为上游 FlickOS 原始说明。

---

## 简体中文定制版 · 使用问答

**Q1：用户名和密码是多少？**

- **图形界面**：开机自动登录，用户名 `user`，**不需要输入密码**。
- **文本终端 / 串口登录**（Ctrl+Alt+F2 或虚拟机串口）：用户名 `user`，密码 `live`。
- **管理员权限（sudo）**：live 会话里免密可用；个别弹窗若要求密码，输入 `live`。

**Q2：会自动锁屏吗？**

- **不会。** live 会话刻意关闭了自动锁屏与自动休眠——`swayidle` 只在装机后的系统里才
  启动，所以试用 ISO 时用着用着不会突然黑屏要密码。
- 装机后的系统默认 **5 分钟**锁屏、**15 分钟**休眠；在「设置 → 电源与空闲」里都调成
  “从不”即可关闭。

**Q3：为什么 `poweroff` / `reboot` 不能直接用？怎么关机重启？**

- 现象：直接敲 `poweroff`、`reboot`、`shutdown` 会报 `command not found`。
- 原因：这些命令在 `/usr/sbin/`，普通用户的 `$PATH` 不包含该目录。
- **方法一（推荐）**：图形界面点菜单里的「关机 / 重启」，不用敲命令、不用密码。
  （2.3 自带登录/锁屏界面上也有 Shut Down / Restart 按钮。）
- **方法二**：命令行用绝对路径加 sudo：

  ```sh
  sudo /usr/sbin/poweroff   # 关机
  sudo /usr/sbin/reboot     # 重启
  ```

  live 会话 sudo 免密；若提示密码，输入 `live`。
- **方法三**：先 `sudo -i` 切到 root，再直接敲 `poweroff` 或 `reboot`。

**Q4：软件源是国内源还是国外源？**

- **制作 ISO 时**：用 Debian 官方源（`deb.debian.org`），从海外 CI 下载包最快最稳。
- **ISO 启动后的 live 会话**：`/etc/apt/sources.list` 已是**清华 TUNA 国内镜像**，
  试用时临时 `apt install` 软件在国内速度更快。
- **安装到硬盘后**：同样自动写成**清华 TUNA 国内镜像**，FlickOS 自己的软件源
  （GitHub Pages）保持不变。
- **想切回官方源**：

  ```sh
  sudo sed -i \
    -e 's#https://mirrors.tuna.tsinghua.edu.cn/debian-security#http://security.debian.org/debian-security#g' \
    -e 's#https://mirrors.tuna.tsinghua.edu.cn/debian#http://deb.debian.org/debian#g' \
    /etc/apt/sources.list
  sudo apt update
  ```

## 版本一览（下载前可查看）

以下为 **v2.3 中文版 ISO 内实际安装**的版本，首次构建后据 `build.log` 填入。
每次重新构建会随 Debian trixie 更新，以当次 release 为准。

| 软件 | 版本 |
|---|---|
| 基础系统 | Debian 13 (trixie) |
| 桌面 | labwc（Wayland） |
| 输入法 | fcitx5 + librime（luna_pinyin_simp） |
| 中文字体 | Noto CJK |
| 浏览器 | Firefox ESR |
| 固件 | 完整保留（含 non-free-firmware） |
| 增强版工具（本分支） | Bennu 0.6.1、ncdu 2.9.1、ZIPLYN 1.0.9（GUI + CLI）、fd-find（见下节） |

> 完整清单（`flickos-amd64.packages`）作为 release 资产上传，可下载前逐项核对。

## 增强版新增（`增强版` 分支，版本号 2.3.3）

在 2.3 中文版基础上多装这几样东西，其余包与上游一致：

| 软件 | 版本来源 | 说明 |
|---|---|---|
| **Bennu** 文件管理器 | `packages/bennu` 重打包上游 v0.6.1 | Rust + Iced，Wayland 原生，多栏浏览 / 标签 / 双栏、免解压预览（文本、Markdown、压缩包、PDF、Office、图片、音视频）、网盘 SMB/WebDAV/SFTP、自带 FileChooser portal。安装后约 82 MB，菜单「系统 → 文件管理器」 |
| **ncdu** | `packages/ncdu` 重打包上游静态二进制 2.9.1 | 磁盘占用分析，Zig 版（比源内 1.22 快、占内存少），静态链接零依赖；官网静态包最高就是 2.9.1，2.9.2 只有源码 |
| **ZIPLYN** 图形界面 | `packages/ziplyn` 重打包**我们自己编的** 1.0.9 deb | 纯 Rust + 自绘 CPU 界面，零 WebView / 零 GTK，ZIP/7z/RAR5/TAR.*/ISO/DEB/RPM/CAB/CPIO/XAR，免解压预览、包内 grep、跨格式 diff。上游二进制要 glibc 2.43，这里是在 Debian 13 容器里从源码重编的 2.41 版本，单独工作流构建，不拖慢 ISO |
| **ziplark**（ZIPLYN CLI） | `packages/ziplark` 重打包上游 1.0.9 | 免解压预览、包内 grep、跨成员 diff、哈希校验；另带 `ziplark-mcp` |
| **libjpeg8** | `packages/libjpeg8` 用 libjpeg-turbo 3.2.2 源码编 `-DWITH_JPEG8=1` | Debian 13 只有 `libjpeg.so.62`，这个包补出 `libjpeg.so.8`（与 libjpeg62-turbo 并存，不替换）。Bennu 的 `bennu-decoder` 靠它才能加载，图片/视频缩略图因此恢复 |
| **fd-find** | Debian 13 源内 | 命令名是 `fdfind`（`fd` 与 fdutils 冲突），要 `fd` 自己加别名 |

- 这些包名都在 `config/package-lists/enhanced.list.chroot`，`0010-sanity` 钩子里也登记了，缺包会在构建早期报错。
- **Bennu 的缩略图**：解码助手 `bennu-decoder` 链接 `libjpeg.so.8` + `libdav1d.so.7`，Debian 13 缺前者。2.3.3 起由 `packages/libjpeg8` 补上（libjpeg-turbo 源码 + `-DWITH_JPEG8=1`），依赖里显式写了 `libjpeg8, libdav1d7`，图片/视频缩略图可用。详见 [`packages/bennu/README.md`](packages/bennu/README.md)。
- **ZIPLYN GUI 与 ISO 解耦**：GUI 由 `.github/workflows/ziplyn-gui.yml` 单独编译（推 `ziplyn-v<版本>` tag 触发），成品 deb 挂在 release 里；ISO 构建只按固定 URL + SHA-256 下载重打包（与 bennu/ncdu/ziplark 同一套模式）。所以升级 ZIPLYN 只需跑一次 GUI 工作流，不必等 ISO 重建。
- Bennu 与 ncdu 都不在 Debian 源，各自在 `packages/bennu`、`packages/ncdu` 里打成 deb；上游二进制/静态包**在构建时下载**（GitHub Actions 的 runner 上跑，不占本机流量），校验和固定，取到一次缓存在 `packages/.cache/`。细节见两份 README。
- 默认文件管理器仍是 Thunar（FlickOS 原有，压缩包右键菜单等集成都在它上面）；要用 Bennu 当默认，在「设置 → 默认程序」里把「文件夹」改成 Bennu。

---

# 上游 FlickOS 原始说明

FlickOS is a lightweight Linux distribution. Version **2.0** is based on
Debian 13 (trixie) with a Wayland desktop built on [labwc](https://labwc.github.io/),
and ships as a bootable live ISO with the Calamares graphical installer.
(FlickOS 1.x was based on Ubuntu 20.04 and LXLE.)

- **Downloads:** https://sourceforge.net/projects/flickos/files/
- **Package repository:** https://dvbondoy.github.io/flickos-apt/
- **Issues:** https://github.com/dvbondoy/FlickOS/issues
- **Community:** https://www.reddit.com/r/flickos/
- **Website:** https://flickos.net
- **License:** GPL-3.0-or-later ([LICENSE](LICENSE)). Some files have their own
  license (wallpapers from Unsplash, installer settings from Debian): see each
  package's `debian/copyright`.
- **Name and logo:** a changed FlickOS you share needs its own name and logo;
  see [TRADEMARKS.md](TRADEMARKS.md).

This repository contains everything needed to build it:

- the **live-build configuration** that turns Debian packages into an ISO,
- the **FlickOS Debian packages** (desktop meta-package, default settings, repo keyring),
- the **apt repository tooling** that publishes those packages so installed systems get updates,
- the **CI workflow** that builds the ISO on GitHub.

## Contributors

Package Tester and Community Manager
- **Ryan Hines** [rthines81@gmail.com](rthines81@gmail.com)

Translator
- **kurkimusic_74955**


## Documentation

Read these in order the first time. Afterwards, use them as reference.

| Doc | What it covers |
|---|---|
| [01 – Overview](docs/01-overview.md) | How the pieces fit together, repository layout, boot flow |
| [02 – Building and testing](docs/02-building-and-testing.md) | Building the ISO locally, testing in QEMU (BIOS and UEFI), installing to a VM disk |
| [03 – live-build configuration](docs/03-live-build-config.md) | `auto/config`, package lists, hooks, boot menu, adding files to the image |
| [04 – Packages](docs/04-packages.md) | The FlickOS packages, changing them, versioning, creating a new package |
| [05 – Apt repository](docs/05-apt-repository.md) | Signing key, publishing to SourceForge, moving the repository, key backup and rotation |
| [06 – CI and releases](docs/06-ci-and-releases.md) | Version number, GitHub Actions workflow, SourceForge uploads, release checklist |
| [07 – Troubleshooting](docs/07-troubleshooting.md) | Common failures and how to fix them |
| [08 – Reference](docs/08-reference.md) | Command cheat sheet, file index, glossary, external manuals |
| [09 – Customizing](docs/09-customizing.md) | How FlickOS is put together and how to change it: desktop, apps, menus, keybindings, installer, boot menu, boot splash, OS name, firewall |
| [10 – Custom builds](docs/10-custom-builds.md) | Building a variant for someone else: site defaults, a variant meta-package, rebranding, a client apt suite, unattended and OEM installs |
| [Design guidelines (HIG)](docs/hig/README.md) | How FlickOS programs look, behave, read and are built: principles, windows, writing, style, accessibility, performance, packaging, code. Every package follows them; review changes with its checklist |
