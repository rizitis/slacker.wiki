[EN](https://forge.slackware.nl/rizitis/slacker/wiki/Installation) · [EL](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.el) · [FR](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.fr) · [ES](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.es) · [IT](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.it) · [RU](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.ru) · **ZH** · [AR](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.ar) · [HI](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.hi) · [PT](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.pt) · [DE](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.de)

# 安装

## 二进制软件包

**Slackware64-current（x86_64）**的二进制软件包在 **conraid** 的仓库中，包含 slacker 和 slacker-gui：

<https://slackers.it/repository/slackware64-current>

用 `installpkg` 从那里安装它。然后启用 `/etc/slacker/repos` 中的 `conraid` 那一行（它已经在文件里，被注释掉了），之后 slacker 的每个新版本都会随 `slacker update` 和 `slacker upgrade-all` 到来。

对于 **aarch64**，<https://forge.slackware.nl/rizitis/slacker/releases> 上的发布有时会附带二进制软件包。

> 注意：aarch64 软件包由 [@n4t3r](https://forge.slackware.nl/n4t3r) 构建并签名，我们非常感谢他。

对于 **Slackware 稳定版**，从 Slackware 16.0 起，slacker 将在 [SlackBuilds.org](https://slackbuilds.org) 上提供 SlackBuild。**不支持 Slackware 15.0。**

## 或者构建你自己的软件包

对于其他架构，或者如果你更想自己构建，请从 <https://forge.slackware.nl/rizitis/slacker/releases> 下载**最新发布**的一个源码 tarball 及其 `.md5`：

| Tarball | 构建内容 |
|---|---|
| `slacker-cli-VERSION-source.tar.gz` | 仅 slacker |
| `slacker-VERSION-source.tar.gz` | slacker 和 slacker-gui |
| `slacker-flatpak-VERSION-source.tar.gz` | slacker、slacker-gui 和 slacker-flatpak |

**选择其中一个。** 三者都会生成同一个 `slacker` 软件包，因此会互相替换，不能并存安装。然后以 root 身份执行：

```sh
md5sum slacker-VERSION-source.tar.gz      # 与 .md5 文件比对
tar xf slacker-VERSION-source.tar.gz
cd slacker-VERSION-source
sh slacker.SlackBuild
installpkg /tmp/slacker-VERSION-*.txz
```

每个 tarball 都解压到 `slacker-VERSION-source/`。SlackBuild 在开始前会请你确认，检查你的 Rust 是否足够新，从网络获取 Rust crates，并把 tarball 中包含的内容构建成 `/tmp` 下的一个软件包。

我们也提供包含 crates 的 tarball（vendored），用于离线构建。**我们推荐联网构建**：crates 直接来自 crates.io，并按源码中的 `Cargo.lock` 校验。

## 软件包安装的内容

- 可执行文件 `slacker`（`/usr/bin/slacker`），
- man 手册页（`man slacker`），
- `/etc/slacker/` 下的纯文本配置文件，
- bash、zsh 和 fish 的 shell 补全，
- **slacker-gui**（`/usr/bin/slacker-gui`），以及它的桌面条目、图标和用来以 root 身份执行更改的 polkit 策略（如果包含），
- **slacker-flatpak**（`/usr/bin/slacker-flatpak`）（如果包含）。

**你无需复制任何东西。** 安装软件包之后，唯一的配置就是编辑两个文件（在 `mirrors` 中选一个镜像，在 `repos` 中设定仓库优先级），然后运行 `slacker status`（它会检查配置并告诉你接下来该做什么）、`slacker update gpg` 和 `slacker update`。参见 [[Quick Start]]。

> 在升级时，Slackware 会以 `*.new` 的形式提供有变更的配置文件，使你的修改永不被覆盖；`slacker new-config` 可帮你调和它们。

## slacker 需要系统提供什么

slacker 调用 Slackware 本就附带的工具：

- `installpkg` / `upgradepkg` / `removepkg` —— 实际的软件包操作，
- `gpg2`（缺失时用 `gpg`）—— 签名校验，
- `bzip2` —— MANIFEST，
- `sha256sum` —— SHA 校验和，
- `diff` —— `new-config`。

TLS 由 **rustls** 在进程内处理，SQLite 则编译进二进制，因此 slacker **既不链接系统 OpenSSL，也不链接系统 SQLite**。

**slacker-gui** 链接 **GTK4** 和 **libadwaita（>= 1.5）**，并且需要 **polkit**（`pkexec`）以及会话中的认证代理，用于执行会改动系统的操作。slacker 本身不依赖它。

**slacker-flatpak** 链接 **GTK4** 和 **libadwaita（>= 1.5）**，并且需要 **flatpak**，后者不包含在软件包中。它以普通用户身份运行 flatpak，从不以 root 身份运行；对系统级（system-wide）安装的更改由 flatpak 自己通过 polkit 请求授权，因此只有这些操作才需要认证代理。

## 面向开发者

构建、测试、最低 Rust 版本以及为发行版软件包冻结依赖，见 [[Contributing]] 和 [[Building and Releasing]]。

## 验证是否正常工作

```sh
slacker --version
slacker status        # 对整套配置做健康检查
```

下一步： [[Quick Start]]。
