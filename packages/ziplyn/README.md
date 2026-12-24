# ziplyn —— ZIPLYN 的图形界面（在 Debian 13 容器里重编）

## 为什么不能直接用上游的包

上游 `Astral-Yang/ziplyn` 的 Linux 构建跑在 `ubuntu-latest`（现在的 Ubuntu 已经是 glibc 2.43），
编出来的 `ziplyn` 二进制要求：

```
$ objdump -T ziplyn | grep GLIBC_ | sort -Vu | tail -1
GLIBC_2.43
```

FlickOS 是 Debian 13 (trixie)，glibc 是 **2.41**，装上直接起不来：

```
ziplyn: /lib/x86_64-linux-gnu/libc.so.6: version `GLIBC_2.43' not found
```

上游也不发 trixie 版本的 deb，所以只能自己编。好在它**纯 Rust**：`crates/ziplyn-desktop` 只依赖
`cpui`/`cpui-desktop`/`cpui-notify`，没有 GTK、没有 WebKit、没有 Node，编译期只需要几个 `-dev` 包
（`libfontconfig1-dev libdbus-1-dev libxkbcommon-dev libx11-dev libwayland-dev`）。

在 trixie 容器里编出来的 1.0.9 实测结果（CI 日志里那一步会打印）：

```
GLIBC_2.34  GLIBC_2.35  GLIBC_2.39          ← 最高 2.39，FlickOS 的 2.41 满足
NEEDED  libbz2.so.1.0  libstdc++.so.6  libgcc_s.so.1  libm.so.6  libc.so.6
```

所以 `Depends` 里那几项是照这份 NEEDED 清单写的，不是猜的。

## 编译和 ISO 构建是分开的

要求：**重编 GUI 不能拖慢 ISO 构建**。所以拆成两条流水线：

| 流水线 | 文件 | 触发 | 产物 |
|---|---|---|---|
| GUI 编译 | `.github/workflows/ziplyn-gui.yml` | 推 tag `ziplyn-v<版本>`（或手动 run） | release 资产 `ziplyn_<版本>_amd64.deb` + `SHA256SUMS` |
| ISO 构建 | `.github/workflows/iso.yml` | 推 tag `v<FLICKOS_VERSION>` | ISO |

`packages/ziplyn/debian/rules` 只做一件事：按固定 URL + SHA-256 下载上面那个 deb，
`dpkg-deb -x` 展开后重打包。ISO 构建里**没有 cargo**，耗时只有几秒。

> 为什么用 tag 触发而不是 `workflow_dispatch`：GitHub 的手动触发只认**默认分支**上的工作流文件，
> 「增强版」分支上的文件在 Actions 页面里看不到。`push: tags` 不受分支限制，所以打 tag 最省事。

### 编一个新版本

```sh
git tag ziplyn-v1.0.10 && git push origin ziplyn-v1.0.10
```

工作流会：在 `debian:trixie` 容器里装 rustup stable → `cargo build --release --locked -p ziplyn-desktop`
→ 调上游自带的 `packaging/linux/package-deb.sh` 打 deb → 发 release。

拿到 release 后，把 `debian/rules` 里的三行改掉，再提交：

```make
ZIPLYN_VERSION = 1.0.10
ZIPLYN_DEB     = ziplyn_$(ZIPLYN_VERSION)_amd64.deb
ZIPLYN_SHA256  = <release 里 SHA256SUMS 那一行>
```

## 依赖

`debian/control` 的 `Depends` 是手写的（`dh_shlibdeps` 跳过了：这段下载来的 payload 在 ISO 构建
容器里没有对应库可查）：`curl`、`xdg-utils`、`shared-mime-info`、`hicolor-icon-theme`（上游自己的
四项，开机要用来取默认程序、注册 MIME），加 `libfontconfig1`、`libdbus-1-3`、`libxkbcommon0`、`libc6`
（二进制实际链接的库）。`Recommends: p7zip-full` 用于 7z 解压。

## 和 ziplark 的关系

同一个上游，两个包：

- `ziplyn`（本包，GUI）—— 要自己在容器里编
- `ziplark`（`packages/ziplark`，命令行 `ziplark` + `ziplark-mcp`）—— 上游 CLI 只要 glibc 2.34，直接用官方 tarball

两者互不依赖，可以只装一个。文件也不冲突（`/usr/bin/ziplyn` vs `/usr/bin/ziplark`）。