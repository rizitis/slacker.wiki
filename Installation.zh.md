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

如果是其他架构，或者你更愿意自己构建，请从 <https://forge.slackware.nl/rizitis/slacker/releases> 的**最新版本**下载你需要的源码 tarball，每个都附带 `.md5`。每个 tarball 构建一个同名的软件包：

| Tarball | 软件包 | 内容 |
|---|---|---|
| `slacker-cli-VERSION-source.tar.gz` | `slacker-cli` | 仅命令行工具（服务器、终端） |
| `slacker-gui-VERSION-source.tar.gz` | `slacker-gui` | 仅 GTK4 图形界面；**需要 `slacker-cli`** |
| `slacker-VERSION-source.tar.gz` | `slacker` | 命令行工具和 slacker-gui 合在一个软件包中 |
| `slacker-flatpak-VERSION-source.tar.gz` | `slacker-flatpak` | Flatpak 程序；独立使用，**需要 `flatpak`** |

每个 tarball 使用其自身程序的版本号，所以四个 tarball 的 `VERSION` 并不相同（slacker-gui 和 slacker-flatpak 有各自的版本号）。

**选择 `slacker-cli`（如需窗口再加 `slacker-gui`），或者 `slacker`；不要两者都装。** `slacker` 包含的文件与 `slacker-cli` 和 `slacker-gui` 加起来相同，而 pkgtools 不检查冲突，所以 `installpkg` 不会阻止你。`slacker-flatpak` 与它们都不冲突：可以和其中任何一个一起安装，也可以单独安装。

然后以 root 身份，对每个 tarball 执行（这里以 `slacker-cli` 为例；其他的请替换名字）：

```sh
md5sum slacker-cli-VERSION-source.tar.gz      # 与 .md5 文件比较
tar xf slacker-cli-VERSION-source.tar.gz
cd slacker-cli-VERSION-source
sh slacker-cli.SlackBuild
installpkg /tmp/slacker-cli-VERSION-*.txz
```

每个 tarball 都解压到 `名称-VERSION-source/`，其中有 `名称.SlackBuild`。SlackBuild 从网络获取 Rust crates，使用 `--locked` 构建（即源码中 `Cargo.lock` 指定的 crates），运行测试，并把软件包放在 `/tmp`。slacker 需要 Rust 1.89 或更新版本，slacker-gui 和 slacker-flatpak 需要 1.92 或更新版本；版本过旧时构建会停止，并提示所需的版本。使用 `slacker` 的 tarball 时，`GUI=no sh slacker.SlackBuild` 会跳过 slacker-gui。

另外也提供一个包含 crates（vendored）的 tarball，用于离线构建。**我们推荐联网构建**：crates 直接来自 crates.io，并按源码中的 `Cargo.lock` 校验。

### 检查签名（可选）

从 0.14.6 起，发布页面上的每个文件都附带一个 minisign 签名 `文件.minisig2`，由维护者的后量子（SLH-DSA）密钥签署。检查它需要 **minisign 2.0 或更新版本**（SlackBuilds.org 上有）；minisign 0.12 及更早版本无法验证这些签名。把 `.minisig2` 文件放在与该文件相同的目录中，然后运行：

```sh
minisign -Vm slacker-cli-VERSION-source.tar.gz -P U0y84xSMkNdks+1lV7wi//V0p19KFUrDO++Fky4uUQP83e3aaRRVtNwP
```

正确的文件会输出 `Signature and comment signature verified`，以及带有签名日期的 trusted comment。如果输出其他内容或以错误退出，请不要使用该文件。

公钥也发布在：

- <https://f003.backblazeb2.com/file/sbo-src/minisign2.pub>
- <https://raw.githubusercontent.com/rizitis/my-SLH-DSA/refs/heads/main/README.md>
- <https://forge.slackware.nl/rizitis/Various-patches-scripts/raw/branch/main/minisign2.pub>
- <https://codeberg.org/rizitis/my_minisign2_pub_key/raw/branch/main/minisign2.pub>

### 在软件包之间切换

你在 `/etc/slacker/` 中的设置保持不变；`upgradepkg` 会用一个软件包替换另一个。

从 `slacker` 换到 `slacker-cli` 和 `slacker-gui`：

```sh
upgradepkg slacker%slacker-cli-VERSION-ARCH-BUILD_FRG.txz
installpkg slacker-gui-VERSION-ARCH-BUILD_FRG.txz      # 仅当你需要窗口时
```

从 `slacker-cli`（和 `slacker-gui`）换回 `slacker`：

```sh
removepkg slacker-gui                                  # 如果已安装
upgradepkg slacker-cli%slacker-VERSION-ARCH-BUILD_FRG.txz
```

## 软件包安装的内容

- **slacker-cli**：可执行文件 `slacker`（`/usr/bin/slacker`）、man 手册（`man slacker`）、`/etc/slacker/` 下的纯文本配置文件，以及 bash、zsh 和 fish 的 shell 补全。
- **slacker-gui**：`/usr/bin/slacker-gui`、它的桌面项、图标，以及它以 root 身份执行更改时使用的 polkit 策略。
- **slacker**：上面 slacker-cli 和 slacker-gui 的全部内容。
- **slacker-flatpak**：`/usr/bin/slacker-flatpak`、它的桌面项、图标和它的 man 手册（`man slacker-flatpak`）。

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
