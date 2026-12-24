# libjpeg8 —— 给 Debian 13 补一个 `libjpeg.so.8`

## 为什么需要

Bennu 的私有助手 `/usr/lib/bennu/bennu-decoder`（图片/视频缩略图解码）是 Ubuntu 上编的，
`objdump -p` 显示它要 `libjpeg.so.8` 和 `libdav1d.so.7`：

```
$ dpkg-shlibdeps: error: cannot find library libjpeg.so.8 needed by
  debian/bennu/usr/lib/bennu/bennu-decoder
```

Debian 13 (trixie) 里没有这个 soname：

| 发行版 | 包名 | soname |
|---|---|---|
| Debian 13 | `libjpeg62-turbo` | `libjpeg.so.62` |
| Ubuntu | `libjpeg-turbo8` | `libjpeg.so.8` |

`libjpeg-turbo8` 是 Ubuntu 自己的包名，Debian 从来没有过它（sources.debian.org 搜零结果），
所以「换个包名装一下」这条路在 Debian 上不存在。

## 怎么解决

libjpeg-turbo 上游**一直保留着旧 ABI 的开关**：`CMakeLists.txt` 里 `WITH_JPEG8` 打开后
`JPEG_LIB_VERSION` 变 80、SONAME 变回 `libjpeg.so.8`。所以直接用它的源码编一个 8 ABI 的库：

```sh
cmake -S . -B obj \
  -DWITH_JPEG8=1 -DWITH_SIMD=0 \
  -DENABLE_SHARED=1 -DENABLE_STATIC=0 \
  -DWITH_TURBOJPEG=0 -DWITH_JPEG7=0 -DWITH_12BIT=0 \
  -DCMAKE_INSTALL_LIBDIR=lib/x86_64-linux-gnu
```

产出 `libjpeg.so.8.3.2` + 符号链接 `libjpeg.so.8`，装进 `/usr/lib/x86_64-linux-gnu/`，
**和 `libjpeg.so.62` 并存**，不替换任何现有文件——系统里已经编好的程序继续用 .62，只有
要 .8 的程序（bennu-decoder）会拿到新库。

## 打包时的几个选择

- **`-DWITH_SIMD=0`**：SIMD 分支要 nasm/yasm，ISO 构建容器里没有。标量实现慢一些，但这个库
  只服务一个缩略图助手，不是批量转码；也省掉在 runner 里多装一个汇编器，编译时间压到一分钟内。
- **只装共享库**：libjpeg-turbo 的 install 规则会顺带把 `cjpeg`/`djpeg`/`jpegtran`/`wrjpgcom`
  丢进 `/usr/bin`，和 Debian 的 `libjpeg62-turbo-bin` 抢文件。这里只从构建目录里取
  `libjpeg.so.8.*.*` 那一个文件，其余全部不装。
- **版本号 `3.2.2+abi8+flickos1`**：源码版本在前，`abi8` 标明这是 8 ABI 构建，便于和
  Debian 的 `libjpeg62-turbo`（同为 3.2.x 源码）区分。
- **下载在 CI 做**：`debian/rules` 按固定 URL + SHA-256 取源码包，缓存在 `packages/.cache/`，
  本机不用流量。

## 更新版本

改 `debian/rules` 里这三个变量，并把 debian/changelog 加一条：

```make
LJT_VERSION    = 3.2.2
LJT_SHA256     = 6d47c2b56790451c118a7a5d6a905c7a0f0ca51ba7adeaf5321f576d95ed385a
```

校验和取自 GitHub API 的 release asset digest（`releases/latest` 里的 `digest` 字段）。

## 依赖它的东西

- `packages/bennu/debian/control` 的 `Depends:` 里显式写了 `libjpeg8, libdav1d7`
  （`bennu-decoder` 被 `dh_shlibdeps -X` 跳过，这两个依赖是手写的）。
- `config/package-lists/enhanced.list.chroot` 列了 `libjpeg8`，
  `0010-sanity.hook.chroot` 的 `REQUIRED` 也登记了，缺包会在构建早期失败。