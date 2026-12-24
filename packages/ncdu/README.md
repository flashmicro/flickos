# packages/ncdu — ncdu 2.9.1（上游静态二进制重打包）

上游：<https://dev.yorhel.nl/ncdu>（MIT，2.x 用 Zig 重写）
本包对应资产：`ncdu-2.9.1-linux-x86_64.tar.gz`（369 KB，单个文件 `ncdu`，768 KB，静态链接已 strip）

## 为什么不用 apt 里的 ncdu

Debian 13 trixie 源内是 **1.22**（C 版，1.22-1 已是全 Debian 最新，`sources.debian.org`
可查）。2.x 是 Zig 重写，**trixie 没有 zig 编译器**，所以 apt 装不到 2.x。

上游为此自己发静态二进制——官网原话“download, extract and run; no compilation or
installation necessary”——正好绕开工具链问题：本包就是重打包它，`file` 验证为
`statically linked`，因此 `Depends` 只有 `${misc:Depends}`，不引入任何库依赖。

## 为什么是 2.9.1 而不是 2.9.2

官网的静态二进制**落后 Zig 源码一个版本**：`2.9.2` 只有源码 tarball，
`ncdu-2.9.2-linux-x86_64.tar.gz` 是 404；`-linux-x86_64` 这套二进制最高就是 2.9.1。
要真正跑上 2.9.2，得在构建里装 zig 0.14/0.15 自己编，代价远大于 0.1 版本的收益。

## 与 apt 里的 ncdu 的差异

- 版本 2.9.1（Zig）替代 1.22（C）；
- 没有 man 页：上游静态包里不含，`ncdu --help` 有全部选项；Debian 的 man 页属于
  Debian 打包产物，不随这个包来；
- 静态链接，在 live 环境和装机后系统里行为一致。

## 版本升级怎么做

改 `debian/rules` 三个变量，校验和抄官网下载页旁边那个 → `sha256sum`：

```make
NCDU_VERSION = 2.9.2
NCDU_FILE    = ncdu-$(NCDU_VERSION)-linux-x86_64.tar.gz
NCDU_SHA256  = <新的 sha256>
```

下载在构建时进行（GitHub Actions 里跑，占的是 runner 的带宽），取到一次就缓存在
`packages/.cache/`（已 git-ignore），换版本号才会重新下载。