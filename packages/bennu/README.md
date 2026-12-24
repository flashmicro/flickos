# packages/bennu — Bennu 文件管理器（二进制重打包）

上游：<https://github.com/nsjsv/Bennu>（GPL-3.0，Rust + Iced，Wayland 原生）
本包对应版本：**v0.6.1**（release 资产 `bennu-0.6.1-x86_64.tar.xz`，17 MB）

## 为什么是二进制重打包，而不是源码编译

- 上游只发二进制（`*.tar.xz` / `*.deb` / `*.rpm`），源码编译要拉 crates.io 并在
  chroot 里跑 cargo，多一道网络依赖和二十分钟构建；
- 二进制 tarball 与官方 .deb 的文件集合**完全一致**（本目录已验证：两边
  `find`/`dpkg-deb -c` 的清单 diff 为空），所以重打包不损失任何东西。

## 为什么不用上游自带的 .deb

```
Depends: libacl1, libasound2t64, libdav1d7, libfontconfig1, libglib2.0-0t64,
         libjpeg-turbo8, ...
```

`libjpeg-turbo8` 是 **Ubuntu 的包名**，Debian 13 trixie 里不存在（Debian 用
`libjpeg62-turbo`）。而 `objdump -p` 显示两个可执行文件根本没有链接 libjpeg：

```
libasound.so.2  libgio-2.0.so.0  libgobject-2.0.so.0  libglib-2.0.so.0
libacl.so.1     libgcc_s.so.1    libm.so.6            libc.so.6      （最高 GLIBC_2.39）
```

也就是说：直接 `apt install` 上游 .deb 会在 Debian 13 上报缺依赖装不上，而这个依赖
是假的。所以本包用 `dh_shlibdeps` 按二进制实际链接生成 Depends，只手工补
`wl-clipboard`、`xdg-utils` 两个它当程序调用的助手。

## 与上游的差异（只有这两点）

1. `Depends` 按实际链接库生成（见上）；
2. `bennu-search.service`（索引后台守护，自限 640 MB）**装了但不给新账号开机自启**，
   遵循 FlickOS「不替用户跑后台」的惯例。想用全文索引：`systemctl --user enable
   --now bennu-search.service`。没启用时，当前目录搜索会退化为本地扫描（上游行为）。

## 版本升级怎么做

改 `debian/rules` 里三个变量即可，其余不动：

```make
BENNU_VERSION = 0.6.2
BENNU_TARBALL = bennu-$(BENNU_VERSION)-x86_64.tar.xz
BENNU_SHA256  = <新 release 的 SHA256SUMS 里那行>
```

`BENNU_SHA256` 必须与上游 `SHA256SUMS` 一致 —— `debian/rules` 下载后会校验，不匹配
直接构建失败。缓存放在 `packages/.cache/`（已由 .gitignore 排除），换版本号才会重新下载。

## 体积

安装后约 82 MB（两个主程序 + 三个私有助手，均未再 strip）。ISO 里是压缩过的，增量
约 17–20 MB。菜单项由 `usr/share/applications/bennu.desktop` 提供，装完即出现在
FlickOS 菜单的「系统」分类；Bennu 不会自动成为默认文件管理器（FlickOS 默认仍是
Thunar），需要的话在「设置 → 默认程序」里选。