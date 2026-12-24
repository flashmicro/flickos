# packages/ziplark — ZIPLYN 的命令行（ziplark / ziplark-mcp）

上游：<https://github.com/Astral-Yang/ziplyn>（MIT，Rust）
本包对应资产：`ziplyn-cli-v1.0.9-x86_64-unknown-linux-gnu.tar.gz`（8.6 MB，
内含 `ziplark`、`ziplark-mcp`、LICENSE、NOTICE、README、THIRD_PARTY_LICENSES）

## 为什么是 CLI，不是 GUI

同一个项目，Linux 下两套二进制，差别在 glibc：

| 形态 | 要求 | Debian 13（glibc 2.41） |
|---|---|---|
| GUI `ziplyn_1.0.9_amd64.deb` | `GLIBC_2.43` | ❌ 启动即报 `version 'GLIBC_2.43' not found` |
| GUI `ziplyn-1.0.9-linux-x86_64.tar.gz` | 同一构建，2.43 | ❌ 同 |
| **CLI `ziplyn-cli-v1.0.9-...tar.gz`** | **`GLIBC_2.34`** | ✅ |

（v1.0.5 的 GUI 也是 2.43，不是这一版才变高。）

## 装了什么

- `/usr/bin/ziplark` —— 命令行本体：免解压列内容与预览（文本、PNG/JPEG/WebP、
  十六进制）、包内 grep、跨成员 diff、哈希校验
- `/usr/bin/ziplark-mcp` —— 同一套能力的 MCP server，给 AI 客户端用，默认只读
- `/usr/share/doc/ziplark/` —— 许可证与说明

运行时依赖由 `dh_shlibdeps` 从二进制实际链接生成：liblzma5、libbz2-1.0、
libstdc++6、libgcc-s1、libc6。RAR 解压调 UnRAR，所以 `Recommends: unrar-free`
（本镜像 `--apt-recommends false`，不会自动装；要用 RAR 自己 `apt install unrar-free`）。

## 已知小问题

`ziplark --version` 自报 **1.0.5**，但资产来自 v1.0.9 的 release —— 上游版本号没跟着
release 走，不是打包错。要核实装的是哪一版，看包版本：`dpkg -l ziplark`。

## 版本升级怎么做

改 `debian/rules` 三个变量（校验和抄 release 的 `SHA256SUMS-linux.txt`）：

```make
ZIPLARK_VERSION = 1.0.10
ZIPLARK_FILE    = ziplyn-cli-v$(ZIPLARK_VERSION)-x86_64-unknown-linux-gnu.tar.gz
ZIPLARK_SHA256  = <新的 sha256>
```

> GUI 想上 FlickOS，只有两条路：等 Debian 14（glibc ≥ 2.43），或在 CI 里用 Rust
> 源码自行编译。注意 GUI 是 Cargo 工程，编译要拉 crates，构建时间另算。