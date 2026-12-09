# Status and Roadmap

slacker is in **beta / work-in-progress**. It is usable and tested, but evolving.
It is **not released yet**: until Slackware 16.0 it targets the development
branch only, and it will be released with 16.0.

---

## Where it runs

| Target | Status |
|---|---|
| **Development branch (64-bit, x86_64)** | builds and runs - **for testers** |
| **Development branch (32-bit, i586/i686)** | builds and runs - **for testers** (new in 0.9.0, live-validated) |
| **Development branch (aarch64, Slackware ARM)** | builds and runs - binaries built and signed by @n4t3r; `upgrade-dist` is not supported there |
| Slackware 16.0 | the first official release of slacker will be built for it |
| Slackware 15.0 (any arch) | **not** built for it, and never will be |

> Test builds at
> <https://forge.slackware.nl/rizitis/slacker/releases>.

---

## What works today

- Full `slackpkg` action parity plus `slackpkg+`-style multi-repo priority.
- The strict priority model - no silent migration, no downgrade. See
  [[Repositories and Priority]].
- `mirror/<subpath>` URLs and the `subtree` flag for `extra`/`testing`/`patches`.
- Honours **repo-declared** dependencies when a repo provides them - a package's
  `.dep`, or the `PACKAGE REQUIRED:` field - same-repo, recursive, never guessed,
  and off-switchable. See [[Dependencies]].
- **Repo-declared conflicts and suggests** - a third-party package's declared
  `CONFLICTS` prompts before install (continue / remove the conflict first /
  abort); a `SUGGESTS` line is shown verbatim and never acted on. See
  [[Dependencies]].
- GPG verification, **trust-on-first-use key pinning**, and the **quarantine**
  model. See [[Security]].
- The **`history`** command - a package-change timeline from the pkgtools admin
  dirs, covering changes by any tool. See [[Package History]].
- Blacklist with **glob or regex** / `series/` / `@repo` scoping, add **and**
  remove (`frozen` / `unfrozen`, exact-literal removal). See [[Blacklist]].
- **Dependency exclusions** - `nodep package:dependency` stops one dependency
  from being pulled in for one package (or `'*:dependency'` for any package),
  without freezing it for everything else; `undep` removes the rule. `info` shows
  a package's `requires:` line with what is left out and why. See [[Blacklist]].
- **Parallel downloads** (`MAX_PARALLEL`, best-effort: a failed download is
  skipped, never aborting the batch; a failed GPG/checksum is never installed).
  On a terminal a live line shows every running download (`↓ llvm 214/612 M ·
  ...`) and says `no data for Ns` when one stops receiving, so slow and stuck
  are not the same thing.
- **Upgrade order as UPGRADE.TXT gives it** - `aaa_glibc-solibs`, `pkgtools`,
  `tar`, `xz`, `findutils` and `mkinitrd` first, `kernel-generic` last, so the
  initrd (mkinitrd or dracut) and any DKMS modules are built with everything else
  already upgraded. Each package is preceded by its place in the run
  (`[ 37/245 ] upgrading ...`), and `TERSE=on` makes pkgtools print one line per
  package.
- **Fast plan building** - the dependency lists of a large upgrade are read in
  parallel, and the official tree is not asked for `.dep` files it does not
  ship; `Preparing the plan for N package(s)...` shows while it works.
- **`revert-pkg`** - roll an official package back to a previous -current version
  from the cumulative archive, GPG-verified, -current-only. See [[Commands]].
- **Mirror freshness + `find-mirror`** - `status` flags a mirror that has fallen
  behind the upstream master, and `find-mirror` probes the official mirror list to
  rank the fastest up-to-date mirrors for your location (it runs even before a
  mirror is configured). x86 only: on aarch64 the freshness check reads "not
  checked" and `find-mirror` asks you to pick a Slackware ARM mirror yourself.
  See [[Commands]].
- **Distribution upgrade (`upgrade-dist`)** - migrate a whole system to a new
  Slackware release, re-pointing the mirror and repos and replacing every
  package, with a release-guard for normal installs. x86 only: on Slackware ARM
  (aarch64) it refuses before changing anything. It is meant for the release
  jumps from 16.0 onwards; the allowed routes are added with 16.0. The network
  path has been run end-to-end on a test VM; the **local-source path
  (`DISTRO_UPGRADE_MIRROR`) is implemented but not yet tested**. See
  [[Distribution Upgrade]].
- **Release-match guard** - normal install/upgrade refuse a package from a repo
  built for a different release than the running system (a foot-gun a signature
  cannot catch); `--yes` overrides, `upgrade-dist` is exempt. See [[Security]].
- **Package-list check** - `update` keeps a repo's previous metadata when its
  `PACKAGES.TXT` does not match the md5 in its `CHECKSUMS.md5` (a mirror in the
  middle of a sync), and installs from a mismatching cached list are refused.
  See [[Security]].
- **`new-config` with pre-set actions** - `NEWCONFIG_OVERWRITE`,
  `NEWCONFIG_REMOVE` and `NEWCONFIG_KEEP` in `slacker.conf` decide in advance
  what happens to some `.new` files (e.g. take every new `rc.*` script); only the
  rest are asked about. With `NEWCONFIG_AFTER=ask` or `run`, a command that left
  new `.new` files at a terminal asks to run `new-config` right away, or runs it.
  See [[Configuration]].
- **Proxy** - `PROXY=http://...` or `PROXY=env` (and `NO_PROXY`) in
  `slacker.conf`; off by default, so slacker connects directly unless you set it.
  See [[Configuration]].
- **`search --partial`** - lists every package whose name contains a word
  (names only, never descriptions); `SEARCH=partial` in `slacker.conf` makes it
  the default, `--exact` forces the exact match. See [[Commands]].
- **The fallback kernel is safe** - `clean-system` never lists the kernel that
  `/boot/make-kernel-backup` saved, whatever `BACKUP_NAME` it was given.
- Templates, `clean-system`, `clean-cache`, and the rest of the 40 actions. See
  [[Commands]].
- **slacker-gui** - a GTK4/libadwaita front-end, in the `slacker` package or
  on its own as `slacker-gui` (which requires `slacker-cli`). It
  runs the slacker binary and shows its output; read-only views run as the user,
  changes run as root through polkit (`pkexec`), and slacker's own questions are
  answered in the window. Frozen rules, pins and dependency exclusions are
  managed from it too, including a per-package **Dependencies...** window with
  one switch per dependency. The Installed page filters by source (repo or
  build tag) and shows the whole list with **Show More** / **Show All**, and its
  windows follow the size of the main window.
- **slacker-flatpak** - a separate GTK4/libadwaita program for Flatpak, in its
  own `slacker-flatpak` package that needs only `flatpak`. It uses only stock `flatpak`
  commands, runs as the user and shows the exact command it runs. Its
  **Gaming** view installs launchers, tools and Vulkan layers for the right
  runtime branch, and checks the system (controller rules, `/dev/ntsync`)
  without changing it. See [[Slacker Flatpak]].

---

## Version numbers

On the development branch a release is named like `0.14.1_beta.6`: `0.14.1` is
the version of slacker-cli, and `_beta.6` refers to slacker-gui (6.x). Once
slacker is released for a stable Slackware, its version follows that release,
e.g. `slacker-16.0.0`.

---

## Ideas on the horizon

These are explored or planned, not promised:

- Richer "why was this kept?" output in upgrade/clean plans (showing the
  protecting source + priority inline).
- Tabular output for the few commands that still use single-line output.

---

## Contributing and feedback

- **Issues / feature requests:**
  <https://forge.slackware.nl/rizitis/slacker/issues>
- **Hacking on it:** see [[Contributing]].
- **Packaging it:** see [[Building and Releasing]].

Because slacker runs as root and touches your installed system, please test new
features in `--dry-run` first, and report anything surprising - encoding quirks,
arch edge cases, and paging behaviour are exactly the things that need real-box
testing.
