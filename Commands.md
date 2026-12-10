# Commands

The full reference for all **42 actions**, with the exact descriptions printed by
`slacker --help`. Run `slacker <command> --help` for a command's options, or
`man slacker` for the complete manual.

**Global flags** (any command). They go anywhere on the line, before or after the command: `slacker --dry-run install x`, `slacker install --dry-run x` and `slacker install x --dry-run` are the same. A command's own options, such as `search --exact` or `history --last`, go after the command (before or after its arguments).

| Flag | Effect |
|---|---|
| `--config-dir <DIR>` | Directory holding the plain-text config files (default `/etc/slacker`). |
| `-y`, `--yes` | Assume "yes" to confirmation prompts. |
| `--dry-run` | Show what would happen without changing the system. |
| `--no-deps` | Do not read `.dep` files / pull in dependencies for this run. |
| `-h`, `--help` | Print help. |
| `-V`, `--version` | Print version. |

---

## Metadata

| Command | What it does |
|---|---|
| `update [--force] [REPO...\|gpg]` | Refresh metadata from every repo, including each repo's MANIFEST (checked against its CHECKSUMS.md5, fetched again only when it changes; used by `file-search` and the disk-space check). `update gpg` imports repo GPG keys. A repo whose metadata cannot be fetched (bad URL, 404, DNS) is listed as **unreachable**, never as having new content - it is still retried, but nothing is promised that will not happen. A repo whose new PACKAGES.TXT is **dated before** the cached one (the mirror is behind, or you switched to an older one; an old snapshot's signatures and checksums are all still valid) is not taken by default: `update` asks "Use the older list anyway?" (Enter keeps yours), and with `--yes` keeps yours and says so. A list with no date is taken as before; `upgrade-dist` takes the target's lists without this check. `--force` fetches every repo again, the up-to-date ones too (shown as *up-to-date (forced)*), with the same choice; frozen repos stay skipped; not with `gpg`. `update REPO...` (`update lngn`, `update @lngn conraid`; the `@` is optional) checks and refreshes **only** the repos named, without asking which (naming them is the choice); `--force` applies to them only. A name that is no active repo cancels the command before anything is fetched (the closest name is suggested); a frozen one is skipped and said so. `gpg` takes no repo names. With `--dry-run`, `update` shows the status table and what it would fetch, and `update gpg` the keys it would import; nothing is fetched or changed. |
| `check-updates` | Check every configured repo for pending updates (**exit 100** if any). A repo that cannot be reached is reported as **unreachable (check its URL)**, distinct from one that was never updated. The status lines go to stdout; when updates are pending, the closing line (`Run slacker update then slacker upgrade-all.`) goes to **stderr**, as with slackpkg, so a cron job that discards stdout (the Slackware root crontab runs `run-parts ... 1> /dev/null`) still mails it to root. |
| `show-changelog [REPO]` | Print a repo's ChangeLog, read from the repo's URL each time (a `file://` repo is read from disk); a cached copy is shown only when the repo cannot be reached. With no argument, the official (tracked) repo; name a repo to show that one instead. |
| `history [NAME]` | Show a chronological log of package changes - installed, upgraded and removed, and when - newest first. Derived from the pkgtools admin directories, so it also reflects changes made outside slacker. `NAME` limits it to one package (exact name). `--installed` lists every package installed **now** and nothing else, read straight from `packages/` (the list the GUI's Installed page shows): one line per installed build, dated when that build went in (install, upgrade or reinstall), with its source; removed packages and older builds are not in it. `--removed` shows only packages that left the system (removed or upgraded away), `--upgraded` only upgrade and reinstall events, `--last N` the N most recent, `--since YYYY-MM-DD` those on or after that date; they combine (`history --installed --since 2026-06-01`). Note: slackpkg's `KEEP_N_LAST_PKG_METADATA` (off by default in `slackpkg.conf`) deletes old records from `removed_packages`; if you set it, `history` and `revert-pkg` see only what it kept, and `status` says so (**Slackpkg**). See [[Package History]]. |

## Querying (read-only, no root)

| Command | What it does |
|---|---|
| `search [--partial\|--exact] NAME` | Find a package by name (case-insensitive). Exact by default; with `--partial`, or `SEARCH=partial` in `slacker.conf`, every package whose name contains the word is listed, the exact name first - `search --partial theme` finds `adwaita-icon-theme` and `xcursor-themes`. Only package names are searched, never descriptions or files. `--exact` asks for the exact match whatever `SEARCH` says. An installed package is shown with its **installed** version, and the `[repo]` label names where that build came from - including a local/SBo source no repo offers. `(also: ...)` lists every other repo shipping the name **with its own version**, and also a newer build of the label's own repo (an update not applied yet), so a repo carrying something else entirely (`(also: testing kernel-generic-7.1.7)`) is visible without running `info`. |
| `file-search FILE` | Find which package ships a file (uses the MANIFEST `update` keeps in the cache; downloads nothing, works as any user). |
| `info [--tree\|--rdeps] PACKAGE` | Show details and per-repo candidates for a package, with a blank line between them. A repo that lists the same build more than once (the same file in two directories) is shown once, its other series named as "also listed in". For a candidate that declares dependencies, a `requires:` line lists them - read exactly as installing reads them (its `.dep` file, else `PACKAGE REQUIRED`) - and marks each one that is not pulled in, by a `nodep` rule or because it is frozen. `info --tree PACKAGE` shows the whole dependency tree instead, one table per repo that offers the package (repos do not all build it with the same dependencies): every dependency once, under the package that first needs it, taken from that package's repo, with its status (`installed` with build, source and priority, `other build`, `new`, `not found`, `nodep`, `frozen`). Read only. `info --rdeps PACKAGE` goes the other way: per repo, the packages whose `PACKAGE REQUIRED` line names the package (one level), with **that repo's** build and whether that build is installed (`yes`) or another one is: `other build (2-x86_64-1lngn, lngn (50))` names the build you have and where it came from. **It reads only each repo's PACKAGES.TXT**, not the `.dep` files install reads: a repo that does not list its dependencies in `PACKAGE REQUIRED` correctly gives a wrong answer. Packages with a `.dep` (in CHECKSUMS.md5) but no `PACKAGE REQUIRED` line are counted and said not read. Exit 20 when nothing names it. A package that **is installed but offered by no repo** (a local or SBo build) is reported as such - with the path of its pkgtools record to `cat` - instead of "no package named ...". |
| `list-repos` | List configured repositories with priority, verify policy and how many installed packages came from each. An installed package counts for the repo that ships **that build** (else the same name with the same build tag), so a build tag two repos share - Slackware's `extra/` ships alienbob's `slackpkg+` with the `alien` tag - does not move one repo's packages to the other. A third table, **Repository contents**, read from the cache of the last `update` with no network, shows for each repo how many packages it offers, how many installed packages `upgrade-all` would take from it (its own choice, before dependencies; frozen ones not counted), the total download and installed size, and the date on the first line of its `PACKAGES.TXT` (UTC). `?` marks what slacker does not know (no metadata, a frozen or unreachable repo, a missing size, a list with no date). |
| `status` | The setup **doctor** - checks the whole setup and says what to do next, and runs even when the config is broken (diagnosing that is its job). Verifies the environment (pkgtools and helper tools on `PATH`, config-file syntax), then mirror (and whether it is up to date with the upstream master, pointing you at `find-mirror` when it is stale), repos, priorities, verification, GPG keys (verified empirically against the keyring), metadata freshness, whether every repo targets the running system's release, blacklist (and pins, flagging any pinned to an inactive repo), an **integrity audit** of slacker's own config + cache + state (root ownership, world-writable paths, stray symlinks), installed-package sources, **build-tag priority coverage** (an installed package whose build tag has no priority line and that no repo ships cannot be ranked, so it is kept and never upgraded - `status` names those packages and the line to add), pending `.new` configs, upgrades `upgradepkg` left unfinished (**Leftovers**) and what a cut-off install leaves (**Incomplete**: a record with no file list, an install script that did not run, `installpkg`'s own directory), package names with more than one record (**Duplicates**; kernel packages apart, as information only, in **Kernels**), all three fixed with `fix-upgrade`, an active `KEEP_N_LAST_PKG_METADATA` in `/etc/slackpkg/slackpkg.conf` (**Slackpkg**: slackpkg then deletes the old records `history` and `revert-pkg` read), running programs that still use replaced files (**CheckRestart**, as root; listed by `check-restart`), and - if online - reachability and pending updates. Ends with the exact commands to run next, in order. |
| `find-mirror` | Find the fastest up-to-date mirror for your location: probes the official mirror list, times each one, drops stale mirrors (>48h behind the upstream master), ranks the rest by speed, lists the **7 fastest** and proposes the **3 fastest** - **never** changing your config. Runs **before a mirror is configured**, so it is the natural first command on a fresh install. Works on **-current and stable** (and on 32-bit). |

## Installing and removing

| Command | What it does |
|---|---|
| `install PATTERN...` | Install new packages (refuses already-installed ones). |
| `upgrade PATTERN...` | Upgrade installed packages to the newest available revision. |
| `reinstall PATTERN...` | Reinstall installed packages with the version and build the repo offers now (`upgradepkg --reinstall`). This may differ from the installed one, newer or older; the plan then shows it as old -> new, and nothing changes before you confirm. |
| `remove PATTERN...` | Remove installed packages. `remove @repo` removes exactly the packages `list-repos` counts for that repo (a tagless package belongs to the official repo), never every package carrying a tag the repo also ships. `remove SERIES/` (with the trailing `/`, e.g. `remove kde/`) removes the installed official packages of that series of the official tree; a series that does not exist there is an error, and a package carrying another repo's build tag is never part of a series. Without the `/` the word is matched like any other pattern. Frozen packages are skipped. |
| `download [-o DIR] PATTERN...` | Download package files without installing. Saved to the cache by default, or to a directory given with `-o`/`--output`. |
| `revert-pkg NAME` | Roll an official package back to a previous **-current** version (rollback). Lists its earlier versions from `removed_packages`, fetches the chosen build from the cumulative archive (GPG-verified against the pinned Slackware key), and downgrades with `upgradepkg --reinstall`. Official packages only and **hard-blocked outside Slackware -current** - the code reads `VERSION_CODENAME` from `/etc/os-release` and refuses (fail-closed) on a stable release, because the cumulative archive holds -current packages that would break it. Requires `REVERT=on`. See [[Common Workflows]]. |
| `fix-upgrade` | Finish package upgrades that `upgradepkg` did not finish (a power loss, a crash, a first install pass that failed). `upgradepkg` renames the old record to `NAME-VERSION-ARCH-BUILD-upgraded-DATE,TIME`, installs the new package, removes the renamed record with `removepkg` and installs the new package a second time; a renamed record still in the package DB means it stopped in between (`status` shows it as **Leftovers**). When the installed record of that package is complete and lists every file and symlink of the leftover one (for example a reinstall cut off after its install pass), nothing would be deleted: only the record goes, with `removepkg --skip-douninst`, and no package file is needed. Otherwise slacker runs the steps `upgradepkg` did not finish, in this order: `upgradepkg --install-new --reinstall`, `removepkg` of the leftover record, `upgradepkg --reinstall` (the reinstall first, because the record of an install cut off halfway may have no file list yet). slacker does **not** pick the package: it lists every candidate the repos have, with its priority, whether it is exactly the installed build, and whether it would move the package to a lower-priority source (frozen candidates are not offered), and you choose one or skip (the default). With `--yes` only a candidate that is exactly the installed build is taken. For a package no repo has, or one you skip, it prints the three commands with the package file they need, to run by hand. It also fixes an install cut off before `installpkg` wrote the file list: such a record has no file list (`status` shows it as **Incomplete**), and `removepkg` cannot remove what it does not list. The fix is one `upgradepkg --reinstall`, with the package chosen in the same way; a candidate that is not the same build is marked, because files only the cut-off install put on disk stay. Two records of the same package name (`status` shows them as **Duplicates**) come from slackpkg's `upgrade` and `upgrade-all`, which rename a leftover `-upgraded-` record back to the plain name before they start (its `sanity_check`), or from `installpkg` on a package already installed; until one is gone slacker cannot tell which one is installed. `fix-upgrade` fixes them first: it lists the records, you type the one to keep (Enter skips, the default), and every other record is removed with `removepkg --skip-douninst`, which removes only the files no other record lists. With `--yes` nothing is picked and the command is printed. Kernel packages are left out (keeping an older kernel next to the new one with `installpkg` is a normal choice); for two records of a kernel package nothing is done and the step is printed. Every command that installs, upgrades or removes packages, except `upgrade-dist`, shows the same records first and asks *Continue anyway? [y/N]*; `--yes` continues, `--dry-run` only shows them. Please use one package manager on a system. An install cut off after the unpack leaves `installpkg`'s directory `/installpkg-<cookie>`; when its `doinst.sh` is in no record's `scripts/` entry, the install script did not run, and the package is fixed the same way. The directory itself is not removed: slacker prints the two commands `installpkg` would have run (`rm -f DIR/do*inst.sh DIR/slack-*`, `rmdir DIR`) for you to run. Asks before changing anything; refuses while `installpkg`, `upgradepkg` or `removepkg` is running. |
| `check-restart` | List running programs that still use files an upgrade replaced. `installpkg` unpacks over the old files, so a program that was already running keeps the program and shared libraries it had loaded, and `/proc` shows them as deleted. A process is listed when an executable mapping (its program or a shared library) is deleted, its path is in the file list of an installed package (or of a removed one, shown as **removed package**), and what is loaded differs from the file there now, so a reinstall of the same build is not listed. Processes in another mount namespace (containers) are counted, not checked. Each process is shown with its user, the packages of those files (the program's own first, then the removed ones, marked **removed**, then the others, each with how many of its files the process uses, most first; the full names of the removed packages are listed once under the table), and its command line, both cut to the terminal width with the number of packages left out (whole in a pipe); restarting them, or a reboot, is up to you. Scripts (python, perl, shell) are not seen. Changes nothing, but needs **root** to read every process. Exit **100** when something is found, `0` otherwise. After `install`, `upgrade`, `reinstall`, `upgrade-all`, `install-new`, `install-template` and `revert-pkg` have applied packages, the same check runs quietly and, only when it finds programs, prints one line with how many and points at `check-restart` (it adds the time of the check, about 1.5 s on a desktop; not with `--dry-run`; the count includes programs left by earlier upgrades). |

> **A dependency left out is always shown.** When a dependency is not pulled in -
> because it is frozen, or excluded with `nodep` - and is not installed, not asked
> for and not coming in for another package, the plan prints a line such as
> `note: not pulling in 'xvfb-run' for 'blueprint-compiler' (!blueprint-compiler:xvfb-run)`,
> so a package is never installed without one of its dependencies unnoticed.

> **Dependencies already installed are listed too.** For `install`, `upgrade`
> and `reinstall`, the plan starts with "These dependencies are already
> installed (nothing to do)": each dependency of the named packages that is
> already installed and needs nothing, with its installed build, its source and
> the package that needs it. `upgrade-all`, `install-new` and `install-template`
> do not list them.

> **An argument that matches nothing cancels the whole command.** `install`,
> `upgrade`, `reinstall`, `remove` and `download` act on all of their arguments or
> none: if one matches no package, nothing is done and the miss is named, as apt,
> dnf and pacman do. `-y` does not bypass it. This is what stops
> `download fontforge ponce` - a dropped `:` - from quietly fetching fontforge
> from whichever repo outranks the others while you read "no match for 'ponce'".

**Disk space.** Before `install`, `upgrade`, `reinstall`, `upgrade-all`, `install-new` and `install-template`, slacker estimates what the plan needs on each filesystem: the whole new packages from the cached MANIFEST (as if running programs keep the old files open), plus 10%, and the packages still to download on the cache's filesystem. When it fits it prints nothing. When it may not fit it shows the filesystems that may be short and asks `Continue anyway? [y/N]` (Enter stops and changes nothing); with `--yes` it warns and continues, with `--dry-run` it only warns. A package in no cached MANIFEST is counted as twice its PACKAGES.TXT uncompressed size, and the warning says so. Measured on ext4; on other filesystems the figure can differ. `upgrade-dist` has its own checks.

**Kernel upgrades.** When `install`, `upgrade`, `reinstall`, `upgrade-all`, `install-new` or `install-template` installs a kernel, slacker ends with the reminder to check the bootloader and the initrd. The kernel package runs `geninitrd`, which runs the DKMS hooks in `/etc/geninitrd.d/` and does not stop when one fails, so a module can be missing from the new initrd while the upgrade reports success. slacker then reads `/var/lib/dkms/` and lists, in the same reminder, every module that is installed for some kernel but not for the new one (with its build log when one is found), and asks to run `dkms status` before rebooting. It only reads; it runs and builds nothing. Without DKMS, or when every module is built, nothing more is printed. `upgrade-dist` has its own reminder; `revert-pkg` prints none.

## Bulk operations

| Command | What it does |
|---|---|
| `upgrade-all` | Upgrade every installed package that has a newer revision - honouring priority (no migration, no downgrade). |
| `upgrade-dist {current\|VERSION}` | **Distribution upgrade** to a different Slackware release (from 16.0 onwards). The target is an explicit argument; allowed routes are a fail-closed whitelist. UNLIKE every other command it deliberately ignores source priority and the blacklist and takes the target's version of every package. Re-points the mirror/repos, upgrades everything (core first, GnuPG chain last), runs install-new + clean-system + a second pass, and ends with a kernel reminder. **Settings during it:** `VERIFY`, `PROXY`/`NO_PROXY`, `MAX_PARALLEL`, `TERSE`, `BANNER`, `IGNORE_TAGS` and `NEWCONFIG_KEEP` apply, and the protected configs are never replaced; the blacklist (frozen rules, pins, nodep; it is emptied), repo priorities (third-party repos are disabled), `NEWCONFIG_OVERWRITE`/`NEWCONFIG_REMOVE` (shown like any other file), `RESOLVE_DEPS`, `RESOLVE_STOCK` and `NEWCONFIG_AFTER` do not. So clean-system lists a package the blacklist or a pin used to keep like any other non-official package; only `IGNORE_TAGS` packages, the `make-kernel-backup` kernel and slacker are never listed, and with `--yes` everything listed is removed. Afterwards the blacklist stays empty; your rules are in `blacklist.bak`, to put back by hand. `--dry-run` first. See [[Distribution Upgrade]]. |
| `install-new [REPO...]` | Install every package the selected repos provide that you don't already have - the "fill what's missing" counterpart to `install @repo`. Catches both packages newly added to the distribution and ones you removed, and stays correct across any number of updates. Honours source/tag priority and the blacklist (frozen packages are skipped); a new build/version of an installed package is an upgrade (use `upgrade-all`), not new. Default: official repo(s) only; name repos to use those instead. |
| `clean-system` | Remove installed packages no longer in the official baseline - the official repo plus any `immutable` repo. slackpkg-style: a package the distribution dropped is removed even if a third-party repo still ships the name. Kept by the blacklist, an `IGNORE_TAGS` build tag, or an immutable repo. slacker itself (the `slacker`, `slacker-cli` and `slacker-gui` packages) and a fallback kernel saved by `/boot/make-kernel-backup` (whatever `BACKUP_NAME` it was given) are never listed; `slacker-flatpak` is a package of its own: blacklist it to keep it. See [[Common Workflows]]. |
| `clean-cache [REPO...]` | Delete downloaded package files from the cache. Repo metadata and GPG keys are never touched. Optionally limit to named repos. |
| `new-config` | Reconcile leftover `*.new` configuration files. A bulk choice applies to all at once - **(K)**eep current (leave the `.new` for later), **(O)**verwrite all (old saved as `.orig`), **(R)**emove all `.new`, or **(P)**rompt one by one (default) - and the per-file prompt adds (M)erge and (D)iff. Seven files are **never** replaced, whatever you answer - `/etc/passwd`, `/etc/shadow`, `/etc/group`, `/etc/gshadow`, `/etc/rc.d/rc.inet1.conf`, `/etc/rc.d/rc.local` and `/etc/rc.d/rc.local_shutdown` - because they hold settings unique to this machine: your accounts, your network setup, and your own start-up and shutdown commands. Each is flagged in the list with the reason it is kept, and its `.new` is left for you to merge by hand. During `upgrade-dist` only, a further **(A)**ll new choice installs every incoming config and keeps the previous one as `.bak` (the shape of the script in Patrick's upgrade HOWTO), skipping those seven. |

## Blacklist

| Command | What it does |
|---|---|
| `frozen RULE...` | Add one or more blacklist rules ("freeze"). Each argument is one rule: a glob (`*`, `?`) or regex, a `series/`, or `@repo PATTERN` (quote rules with spaces). Run with no argument to list the current frozen rules. See [[Blacklist]]. |
| `unfrozen RULE...` | Remove one or more blacklist rules ("unfreeze") - the counterpart to `frozen`. Each argument must match an existing rule **exactly**, as a literal string (special characters like `.*`, `*`, `/` are never interpreted as a pattern). Run with no argument to list the current rules. See [[Blacklist]]. |
| `pin REPO:PACKAGE` | Pin a package to ONE repo, ignoring priority (e.g. `pin alienbob:vlc`) - the positive counterpart to `frozen`. Every command (incl. `upgrade-all`) then sources that package only from that repo. Stored in the `blacklist` file as `@repo 100% package`; uses an **exact** name (not a pattern); a freeze on the same package always wins. Run with no argument to list the current pins. See [[Blacklist]]. |
| `unpin PACKAGE...` | Remove a pin - the counterpart to `pin`. The package returns to normal priority-based resolution. Run with no argument to list the current pins. See [[Blacklist]]. |
| `nodep PACKAGE:DEPENDENCY...` | Never pull `DEPENDENCY` in as a dependency of `PACKAGE` (e.g. `nodep python-sqlalchemy:python-psycopg2`); any other package that requires it still gets it, and it can still be installed by name. `nodep '*:DEPENDENCY'` does it for every package (quote the `*`). One dependency per argument, exact names, no spaces; give several arguments for several. Warns when `PACKAGE` does not require `DEPENDENCY` itself and names the package one level down that does. Stored in the `blacklist` file as `!package:dependency`. Run with no argument to list the current exclusions. See [[Blacklist]]. |
| `undep PACKAGE:DEPENDENCY...` | Remove dependency exclusions - the counterpart to `nodep`, written as it lists them. Rules not found are reported and left alone. Run with no argument to list the current exclusions. See [[Blacklist]]. |

## Repositories and tags

| Command | What it does |
|---|---|
| `list-repos` | List configured repositories with priority, verify policy and installed counts, and what each offers (packages, upgrades, sizes, list date). |
| `status` | The setup doctor: health-checks the whole setup - environment and config sanity, repos, whether your mirror is up to date with upstream, GPG keys, metadata, an integrity audit of config + cache, and online reachability - and says what to do next. |
| `add-repo PRIORITY NAME URL [flags]` | Add a binary repository to the `repos` file. URL must be `http://` or `https://` and unique. Flags (separate words, no quotes): `official`, `immutable` (keeps its packages out of clean-system), `subtree` (a Slackware distribution subtree - `extra/`, `patches/`, … - whose packages download from the parent/root URL), `verify=...`, `credentials=NAME`, `insecure`, `key=FINGERPRINT`. `key=` is the full fingerprint (40 hex characters, no spaces; several separated by commas) of the repo's signing key as its publisher gives it: the key the repo serves is checked against it before it is pinned and on every `update`, and a key that does not match freezes the repo (fix `key=`, then `trust-repo NAME`). Without `key=` the key is pinned on first contact, as before. See [[Repositories and Priority]] and [[Security]]. |
| `del-repo NAME` | Remove a binary repository (by name) from the `repos` file, with its pinned GPG key and trust state, so a repo added again under that name starts afresh (its key is pinned and shown on first contact). Its cached metadata and packages stay. |
| `pri-repo PRIORITY NAME` | Change a repo's priority in the `repos` file. `NAME` must be an active repo (the closest match is suggested on a typo); `PRIORITY` must not already be used by another repo (priorities are kept distinct, and the clashing repo is named). Only that repo's priority is rewritten - its URL and flags stay untouched. See [[Repositories and Priority]]. |
| `add-tag PRIORITY NAME TAG` | Add a build-tag priority line to the `repos` file (e.g. `add-tag 100 SBo _SBo`; no quotes). |
| `del-tag TAG` | Remove a build-tag priority line (by its TAG) from the `repos` file. |

## Repository safety (quarantine model)

| Command | What it does |
|---|---|
| `vet-repo NAME` | Re-run the safety vetting on a repo on demand (fetches metadata only). Quarantines it if it fails, or clears a prior quarantine if it now passes. |
| `trust-repo NAME` | Trust a quarantined repo, lifting its freeze so it can be used again. This overrides slacker's safety verdict - at your own responsibility. For a repo frozen because its GPG key changed (the publisher moved to a new key), it fetches the key the repo serves now, shows its fingerprint next to the pinned one and asks before pinning it: check the new fingerprint against the publisher's announcement first. A repo with `key=` changes keys through `key=` instead: list the new fingerprint (`key=OLD,NEW` during the change) and `update` replaces the pin, showing old and new. |
| `distrust-repo NAME` | Manually quarantine (freeze) a repo so it provides no packages until you `trust-repo` it again. |

See [[Security]] for the trust model.

## Templates

| Command | What it does |
|---|---|
| `generate-template NAME` | Snapshot installed packages into a template. |
| `install-template NAME` | Install all packages listed in a template. |
| `remove-template NAME` | Remove all packages listed in a template. |
| `delete-template NAME` | Delete a template file (does not touch installed packages). |

See [[Templates]].

---

## Full `slacker --help`

The authoritative output, verbatim:

```text
A real Slackware package manager written in Rust

Usage: slacker [OPTIONS] <COMMAND>

Commands:
  update             Refresh metadata from every repo. `update gpg` imports repo GPG keys
  search             Find a package by exact name; `--partial` lists every name containing it
  file-search        Find which package ships a file (uses MANIFEST)
  info               Show details and per-repo candidates for a package
  list-repos         List configured repositories and their priorities
  status             Health-check the whole setup and report what to do next — the setup doctor
  install            Install new packages (refuses already-installed ones)
  upgrade            Upgrade installed packages to the newest available revision
  reinstall          Reinstall installed packages with the version the repo offers now
  remove             Remove installed packages
  revert-pkg         Revert an official package to a previous -current version (rollback)
  fix-upgrade        Finish upgrades and installs the pkgtools did not finish (power loss, crash)
  check-restart      List running programs that still use files an upgrade replaced
  download           Download package files without installing them
  upgrade-all        Upgrade every installed package that has a newer revision
  upgrade-dist       Distribution upgrade: 15.0 to -current or next stable
  install-new        Install the repos' packages that aren't installed yet
  clean-system       Remove installed packages no longer in the official baseline
  clean-cache        Delete downloaded package files from the cache
  new-config         Handle leftover *.new configuration files
  check-updates      Check every configured repo for pending updates (exit 100 if any)
  show-changelog     Print a repo's ChangeLog, fetched from the repo
  history            Show a chronological log of package changes, newest first
  find-mirror        Find the fastest up-to-date Slackware mirror
  generate-template  Snapshot installed packages into a template
  install-template   Install all packages listed in a template
  remove-template    Remove all packages listed in a template
  delete-template    Delete a template file (does not touch installed packages)
  frozen             Add blacklist rules ("freeze"); no arg lists them
  unfrozen           Remove blacklist rules ("unfreeze"); no arg lists them
  pin                Pin a package to ONE repo, ignoring priority
  unpin              Remove a pin; no arg lists current pins
  nodep              Never pull a dependency in for one package (or for any)
  undep              Remove dependency exclusions; no arg lists them
  add-repo           Add a binary repository to the `repos` file
  del-repo           Remove a binary repository (by name) from the `repos` file
  pri-repo           Change a repo's priority in the `repos` file
  add-tag            Add a build-tag priority line to the `repos` file
  del-tag            Remove a build-tag priority line (by its TAG) from the `repos` file
  vet-repo           Re-run the safety vetting on a repo on demand
  trust-repo         Trust a quarantined repo, lifting its freeze
  distrust-repo      Manually quarantine a repo so it provides no packages
  help               Print this message or the help of the given subcommand(s)

Options:
  -h, --help     Print help
  -V, --version  Print version

Global options:
      --config-dir <CONFIG_DIR>  Directory holding the plain-text config files [default: /etc/slacker]
  -y, --yes                      Assume "yes" to confirmation prompts
      --dry-run                  Show what would happen without changing the system
      --no-deps                  Do not read .dep files / pull in dependencies for this run

Global options go anywhere on the line, before or after the command;
a command's own options go after the command.
Run `slacker <command> --help` for the full description and examples.
```

---

## Exit codes

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#161b22','primaryBorderColor':'#1f6feb','primaryTextColor':'#e6edf3','lineColor':'#6e7781','fontFamily':'monospace'}}}%%
flowchart LR
  A["0 success"]:::green
  B["1 error"]:::grey
  C["20 nothing found"]:::grey
  D["50 slacker upgraded itself - re-run optional"]:::blue
  E["100 pending updates (check-updates), or programs to restart (check-restart)"]:::blue
  classDef grey fill:#0d1117,stroke:#6e7781,color:#8b949e;
  classDef blue fill:#0d1117,stroke:#1f6feb,color:#e6edf3;
  classDef green fill:#0d1117,stroke:#2ea043,color:#e6edf3;
```

| Code | Meaning |
|---|---|
| `0` | success |
| `1` | an error occurred; also when an argument matches no package (see above), nothing is done |
| `2` | wrong command line (an unknown command or option); nothing is done |
| `20` | the command was valid but there was nothing to do: already installed, nothing newer, no match in a search |
| `50` | slacker upgraded itself together with the rest of the plan; running the command again is optional, not mandatory |
| `100` | there are pending updates (from `check-updates`), or running programs that still use replaced files (from `check-restart`) |

`check-updates` exits `0` when it found no pending updates; a repo that could
not be checked is shown as **unreachable** in its output, not in the exit code.
It also exits `100` when a repo's cached `PACKAGES.TXT` does not match its
`CHECKSUMS.md5` (see [[Security]]): `update` fetches that repo again.

---

## Privileges and locking

Read-only commands (`search`, `info`, `file-search`, `list-repos`, `status`,
`check-updates`, `show-changelog`, `history`, `find-mirror`) run as **any
user**. Everything that changes the
system, cache, or config must be run as **root**. Mutating commands take an
exclusive lock (`/run/slacker.lock`) so only one runs at a time; queries take no
lock and run freely in parallel. `check-restart` changes nothing but needs root, to read every running process, and takes the lock.
