**EN** · [EL](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.el) · [FR](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.fr) · [ES](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.es) · [IT](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.it) · [RU](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.ru) · [ZH](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.zh) · [AR](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.ar) · [HI](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.hi) · [PT](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.pt) · [DE](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.de)

# Installation

## The binary package

The binary package for **Slackware64-current (x86_64)** is in **conraid's**
repository, with slacker and slacker-gui:

<https://slackers.it/repository/slackware64-current>

Install it from there with `installpkg`. Then enable the `conraid` line in
`/etc/slacker/repos` (it is already there, commented out), and every new version
of slacker comes with `slacker update` and `slacker upgrade-all`.

For **aarch64**, the releases on <https://forge.slackware.nl/rizitis/slacker/releases>
sometimes include binary packages.

> NOTE: aarch64 packages are built and signed by [@n4t3r](https://forge.slackware.nl/n4t3r),
> whom we thank very much.

For **Slackware stable**, slacker will have a SlackBuild on
[SlackBuilds.org](https://slackbuilds.org) from Slackware 16.0 on.
**Slackware 15.0 is not supported.**

## Or build your own package

For another architecture, or if you prefer to build it yourself, download one
source tarball of the **latest release** from
<https://forge.slackware.nl/rizitis/slacker/releases>, with its `.md5`:

| Tarball | Builds |
|---|---|
| `slacker-cli-VERSION-source.tar.gz` | slacker only |
| `slacker-VERSION-source.tar.gz` | slacker and slacker-gui |
| `slacker-flatpak-VERSION-source.tar.gz` | slacker, slacker-gui and slacker-flatpak |

**Pick one.** All three make the same `slacker` package, so they replace each
other; they cannot be installed side by side. Then, as root:

```sh
md5sum slacker-VERSION-source.tar.gz      # compare with the .md5 file
tar xf slacker-VERSION-source.tar.gz
cd slacker-VERSION-source
sh slacker.SlackBuild
installpkg /tmp/slacker-VERSION-*.txz
```

Every tarball unpacks to `slacker-VERSION-source/`. The SlackBuild asks you to
confirm before it starts, checks that your Rust is new enough, fetches the Rust
crates from the network, and builds what the tarball contains into one package
in `/tmp`.

A tarball with the crates vendored is also provided, for offline builds. **We
recommend the online build**: the crates come straight from crates.io, checked
against the `Cargo.lock` in the source.

## What the package puts in place

- the `slacker` executable (`/usr/bin/slacker`),
- the man page (`man slacker`),
- the plain-text config files under `/etc/slacker/`,
- shell completions for bash, zsh and fish,
- **slacker-gui** (`/usr/bin/slacker-gui`), its desktop entry, icons and the
  polkit policy it uses to run changes as root, when it is included,
- **slacker-flatpak** (`/usr/bin/slacker-flatpak`), when it is included.

**You do not copy anything.** After installing the package, the only setup is to
edit two files - pick a mirror in `mirrors` and set your repo priorities in
`repos` - then run `slacker status` (it checks the setup and tells you what to do
next), `slacker update gpg`, and `slacker update`. See [[Quick Start]].

> On upgrades, Slackware delivers changed config files as `*.new` so your edits
> are never clobbered; `slacker new-config` helps you reconcile them.

## What slacker needs from the system

slacker shells out to the tools Slackware already ships:

- `installpkg` / `upgradepkg` / `removepkg` for the actual package operations,
- `gpg2` (falling back to `gpg`) for signature verification,
- `bzip2` for the MANIFEST,
- `sha256sum` for SHA checksums,
- `diff` for `new-config`.

TLS is handled in-process by **rustls**, and SQLite is compiled in, so slacker
links **no system OpenSSL and no system SQLite**.

**slacker-gui** links **GTK4** and **libadwaita (>= 1.5)**, and needs **polkit**
(`pkexec`) with an authentication agent in the session for the actions that
change the system. slacker itself does not depend on it.

**slacker-flatpak** links **GTK4** and **libadwaita (>= 1.5)** and needs
**flatpak**, which is not part of the package. It runs flatpak as the user,
never as root; for changes to the system-wide installation flatpak itself asks
through polkit, so an authentication agent is needed only for those.

## For developers

Building, testing, the minimum Rust version and freezing dependencies for a
distribution package are in [[Contributing]] and [[Building and Releasing]].

## Verify it works

```sh
slacker --version
slacker status        # health-check the whole setup
```

Next: [[Quick Start]].
