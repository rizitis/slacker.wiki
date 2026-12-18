**EN** · [EL](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.el) · [FR](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.fr) · [ES](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.es) · [IT](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.it) · [RU](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.ru) · [ZH](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.zh) · [AR](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.ar) · [HI](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.hi) · [PT](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.pt) · [DE](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.de)

# Installation

## The binary package

The binary packages for **Slackware64-current (x86_64)** are in **conraid's**
repository: the `slacker-cli` package (the command-line tool) and `slacker-gui`:

<https://slackers.it/repository/slackware64-current>

Install them from there with `installpkg`. Then enable the `conraid` line in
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

For another architecture, or if you prefer to build it yourself, download the
source tarballs you need from the **latest release** on
<https://forge.slackware.nl/rizitis/slacker/releases>, each with its `.md5`.
Each tarball makes one package of the same name:

| Tarball | Package | What it is |
|---|---|---|
| `slacker-cli-VERSION-source.tar.gz` | `slacker-cli` | the command-line tool only (servers, terminals) |
| `slacker-gui-VERSION-source.tar.gz` | `slacker-gui` | the GTK4 front-end only; **requires `slacker-cli`** |
| `slacker-VERSION-source.tar.gz` | `slacker` | the command-line tool and slacker-gui in one package |
| `slacker-flatpak-VERSION-source.tar.gz` | `slacker-flatpak` | the Flatpak program; stands alone, **requires `flatpak`** |

Each tarball carries the version of its own program, so `VERSION` is not the
same in all four (slacker-gui and slacker-flatpak have their own numbers).

**Pick `slacker-cli` (with `slacker-gui` if you want the window), or `slacker`;
never both.** `slacker` holds the same files as `slacker-cli` and
`slacker-gui` together, and the pkgtools have no conflict check, so
`installpkg` would not stop you. `slacker-flatpak` conflicts with none of them:
install it next to any of them, or alone.

Then, as root, for each tarball (here `slacker-cli`; for another one replace
the name):

```sh
md5sum slacker-cli-VERSION-source.tar.gz      # compare with the .md5 file
tar xf slacker-cli-VERSION-source.tar.gz
cd slacker-cli-VERSION-source
sh slacker-cli.SlackBuild
installpkg /tmp/slacker-cli-VERSION-*.txz
```

Every tarball unpacks to `NAME-VERSION-source/` and has `NAME.SlackBuild`
inside. The SlackBuild fetches the Rust crates from the network, builds with
`--locked` (the crates the `Cargo.lock` in the source names), runs the tests,
and leaves the package in `/tmp`. Rust 1.89 or newer is needed for slacker,
1.92 or newer for slacker-gui and slacker-flatpak; an older one stops the build
with a message naming the version it needs. With the `slacker` tarball,
`GUI=no sh slacker.SlackBuild` leaves slacker-gui out.

A tarball with the crates vendored is also provided, for offline builds. **We
recommend the online build**: the crates come straight from crates.io, checked
against the `Cargo.lock` in the source.

### Checking the signature (optional)

From 0.14.6 every file on the release page also has a minisign signature,
`FILE.minisig2`, made with the maintainer's post-quantum (SLH-DSA) key. Checking
it needs **minisign 2.0 or later** (on SlackBuilds.org); minisign 0.12 and older
cannot verify these signatures. Keep the `.minisig2` file in the same directory
as the file and run:

```sh
minisign -Vm slacker-cli-VERSION-source.tar.gz -P U0y84xSMkNdks+1lV7wi//V0p19KFUrDO++Fky4uUQP83e3aaRRVtNwP
```

A good file prints `Signature and comment signature verified` and a trusted
comment with the date it was signed. If it prints anything else, or exits with
an error, do not use the file.

The public key is also published at:

- <https://f003.backblazeb2.com/file/sbo-src/minisign2.pub>
- <https://raw.githubusercontent.com/rizitis/my-SLH-DSA/refs/heads/main/README.md>
- <https://forge.slackware.nl/rizitis/Various-patches-scripts/raw/branch/main/minisign2.pub>
- <https://codeberg.org/rizitis/my_minisign2_pub_key/raw/branch/main/minisign2.pub>

### Moving between the packages

Your settings in `/etc/slacker/` stay as they are; `upgradepkg` swaps one
package for the other.

From `slacker` to `slacker-cli` and `slacker-gui`:

```sh
upgradepkg slacker%slacker-cli-VERSION-ARCH-BUILD_FRG.txz
installpkg slacker-gui-VERSION-ARCH-BUILD_FRG.txz      # only if you want the window
```

From `slacker-cli` (and `slacker-gui`) back to `slacker`:

```sh
removepkg slacker-gui                                  # if it is installed
upgradepkg slacker-cli%slacker-VERSION-ARCH-BUILD_FRG.txz
```

## What the packages put in place

- **slacker-cli**: the `slacker` executable (`/usr/bin/slacker`), the man page
  (`man slacker`), the plain-text config files under `/etc/slacker/`, and shell
  completions for bash, zsh and fish.
- **slacker-gui**: `/usr/bin/slacker-gui`, its desktop entry, icons and the
  polkit policy it uses to run changes as root.
- **slacker**: everything of slacker-cli and slacker-gui above.
- **slacker-flatpak**: `/usr/bin/slacker-flatpak`, its desktop entry, icons and
  its man page (`man slacker-flatpak`).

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
