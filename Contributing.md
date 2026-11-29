# Contributing

slacker is a small, synchronous Rust program with no async runtime and no error
crates - errors are plain `Result<_, String>` for simple, greppable messages.
This page is the map for forking, fixing, or extending it. The full, current
map of the code, its rules and what was already decided or rejected is
**`slacker-cli/ARCHITECTURE.md`** in the repository: read it before you change
anything.

---

## Architecture at a glance

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#161b22','primaryBorderColor':'#1f6feb','primaryTextColor':'#e6edf3','lineColor':'#6e7781','fontFamily':'monospace'}}}%%
flowchart LR
  C["config.rs<br/>reads /etc/slacker"]:::grey --> R["repo.rs<br/>fetch + parse metadata"]:::grey
  D["download.rs<br/>all network access"]:::grey --> R
  R --> DB["pkgdb.rs<br/>unified priority DB"]:::blue
  DB --> M["cli.rs + commands/<br/>CLI → command"]:::blue
  M --> K["main.rs core<br/>resolver, plan, execute"]:::blue
  K --> S["system.rs<br/>calls pkgtools"]:::green
  classDef grey fill:#0d1117,stroke:#6e7781,color:#8b949e;
  classDef blue fill:#0d1117,stroke:#1f6feb,color:#e6edf3;
  classDef green fill:#0d1117,stroke:#2ea043,color:#e6edf3;
```

The mental model: **`config.rs`** reads your config → **`repo.rs`** fetches (through
**`download.rs`**) and parses each repo's metadata into `AvailPkg` records →
**`pkgdb.rs`** unifies them into one priority-ordered database and answers "what
wins / what upgrades / what matches" → **`cli.rs`** parses the command line and
the command's **`commands/*.rs`** file runs it, using the shared core in
**`main.rs`** (dependency resolver, plan, download and execution) → **`system.rs`**
runs the real pkgtools.

---

## The code

### Entry point and shared core

| File | Owns |
|---|---|
| `main.rs` | `main`, `run` (dispatch), exit codes, lock, privilege checks, and the **shared core**: dependency resolver, install order, plan tables, execution, package selection, repo update and vetting, release/arch checks. It stays here on purpose, see ARCHITECTURE.md |
| `cli.rs` | `Cli` and `Cmd`: every command and option (clap derive). A doc comment is the help text |
| `commands.rs` | declares the `commands/` modules |

### Commands (`src/commands/`)

Each file holds the `cmd_*` of one group of commands and the helpers only that group uses.

| File | Commands |
|---|---|
| `install.rs` | install, upgrade, reinstall, remove, download, upgrade-all, install-new |
| `query.rs` | search, file-search, info (`--tree`, `--rdeps`) |
| `status.rs` | status, list-repos, check-updates |
| `update.rs` | update |
| `repos.rs` | add-repo, del-repo, pri-repo, add-tag, del-tag, vet-repo, trust-repo, distrust-repo |
| `blacklist.rs` | frozen, unfrozen, pin, unpin, nodep, undep |
| `templates.rs` | generate-template, install-template, remove-template, delete-template |
| `logs.rs` | history, show-changelog |
| `clean.rs` | clean-system, clean-cache |
| `new_config.rs` | new-config |
| `revert_pkg.rs` | revert-pkg |
| `fix_upgrade.rs` | fix-upgrade |
| `check_restart.rs` | check-restart |
| `find_mirror.rs` | find-mirror |
| `upgrade_dist.rs` | upgrade-dist (do not change without the maintainer) |

### Helper modules (`src/*.rs`)

Logic and system integration; they know nothing about commands.

| Module | Owns |
|---|---|
| `config.rs` | parsing `/etc/slacker`: repos, tag priorities, mirrors, blacklist (freezes, pins, dependency exclusions), `slacker.conf` keys |
| `repo.rs` | fetch + parse `PACKAGES.TXT`/`CHECKSUMS`, MANIFEST, `.dep`, quarantine and trust state, safe-filename checks |
| `pkgdb.rs` | the unified priority DB, matching, upgrade resolution, where an installed package came from |
| `pkg.rs` | package names (`name-version-arch-build`) and build tags |
| `download.rs` | **all** network access: http/https (`ureq` + `rustls`), `file://`, proxy, HTTP credentials, size limits, md5/sha256 |
| `credentials.rs` | HTTP Basic credentials (`credentials.d/`, `credentials.cat`) |
| `gpg.rs` | private keyring, TOFU pinning of every fingerprint, signature checks (fail-closed) |
| `system.rs` | the installed-package DB (read only), pkgtools calls, leftover and incomplete records, duplicates, os-release |
| `manifest.rs` | file-search over the cached MANIFEST, package listings for `space.rs` |
| `space.rs` | the disk-space estimate before a plan |
| `stale.rs` | running programs that still use replaced files (check-restart) |
| `stockdb.rs` | `RESOLVE_STOCK`: the dependency database for stock -current |
| `history.rs` | the package-change timeline from the admin dirs |
| `changelog.rs` | ChangeLog.txt, check-updates |
| `revert.rs` | helpers for revert-pkg (earlier versions, cumulative archive) |
| `newconfig.rs` | finding `.new` config files |
| `mirrors.rs` | find-mirror: fetch, probe and rank the official mirrors |
| `dist.rs` | upgrade-dist's fail-closed route whitelist |
| `template.rs` | templates of installed packages |
| `ui.rs` | ANSI colours (TTY and `NO_COLOR` aware) |
| `banner.rs` | the SLACKWARE block-art banner after upgrade-all/upgrade-dist |
| `banner2.rs` | the Cretan-labyrinth masthead at the top of every command - see [[The Emblem]] |

---

## Build and test

```sh
cargo build --release --locked
cargo test --release --locked
contrib/check-completion-drift.sh target/release/slacker
contrib/gen-completions.py --check
contrib/check-yes-noninteractive.sh target/release/slacker
cargo audit
```

The build is **warning-clean** - keep it that way. The unit tests (284 today) need
no root and no network (one, a live TLS handshake, is ignored by default). Add a
test next to any matching, priority or parsing change; that family of tests is
the project's safety net.

Tests are not enough for anything that touches packages or the installed system:
**try it in a sandbox first**, a fake root with the real pkgtools and local
`file://` repositories, cut at the points that matter. Check the cases where
nothing should happen too, and the side effects on other commands, slacker-gui
and scripts (output format and exit codes are read by them). Live testing on a
real -current box still catches things sandboxes miss.

---

## Principles to preserve

Every change is checked against these first. Section 7 of ARCHITECTURE.md has
them in full, with the settled semantics and the list of rejected ideas.

- **slacker keeps no database or state of its own.** What is installed comes only
  from the pkgtools records; what is available only from the repos' files in the
  cache.
- **pkgtools do the work.** slacker calls `installpkg`/`upgradepkg`/`removepkg`
  as Patrick ships them, never reimplements or parses them, and never writes the
  package database. Don't reimplement `gpg` or `bzip2` either - Slackware ships them.
- **Repository metadata is information, not truth.** Everyone builds packages
  differently. slacker shows what a repo declares and says where it came from.
- **slacker does not guess; the admin decides.** Where a choice is needed, show the
  options with the facts; where nothing can be done automatically, print the
  exact commands.
- **A guard warns, the user decides.** A safety check stops and explains without
  `--yes`; with `--yes` the user takes the responsibility. **Security checks are
  fail-closed:** GPG, checksums and the package-list check stop the run.
- **Priority above all.** Never silently migrate or downgrade. Changes near
  `installed_priority`/`upgrades_for` must be checked against the upgrade tests.
- **Tags carry meaning.** `build_tag()` is load-bearing for upgrade protection,
  `@_tag`, `IGNORE_TAGS`, and `clean-system`. Treat it as a stable contract.
- **A new setting keeps the old behaviour by default.**
- **Nothing runs that the user did not ask for** - no restarts, no reboots.
- **All network access goes through `download.rs`.** No other file uses `ureq`.
  The proxy, credential and size rules hold only because of this.
- **Model data correctly, never mask it.** Prefer a correct model over a heuristic
  that papers over a structural data issue.
- **Errors are strings** - short, specific, actionable: what happened on the first
  line, the explanation on the next ones.

---

## Adding a command

1. A `Cmd` variant in `cli.rs`, with a doc comment on the command and on every
   argument and option (that is its `--help`).
2. A `pub(crate) fn cmd_x` in the right `commands/<area>.rs`; helpers used by
   several groups go in the core in `main.rs`. If it takes patterns, reuse
   `collect()` so it gets `@`-selector validation and the multi-match chooser.
3. A line in the `run()` dispatch and in `command_name`; and in
   `requires_privilege` if it changes the system or the cache.
4. The command in `contrib/completions.json`, then `contrib/gen-completions.py`.
5. The docs that do not update themselves: `man/slacker.8`, the wiki
   [[Commands]] page, and `ARCHITECTURE.md`.

---

## How a change is made

- **Open an issue first** for anything beyond a small fix, and describe the problem,
  not only the solution. Ideas are discussed and decided before code.
- **Small steps:** one change, built, tested, reviewed.
- **List every behaviour change** in the pull request, especially the ones nobody
  asked for: new settings, files, messages, limits, exit codes.
- **Not yours to change:** `upgrade-dist` (unless asked), version numbers, NEWS
  and packaging (`slacker.SlackBuild`), which are the maintainer's.
- **New dependencies** are discussed in an issue first; think hard before adding
  a sixth crate.
- Every commit carries your own `Signed-off-by:` line.

---

## Working with an AI assistant

You may use one; slacker itself is developed with Anthropic's Claude. How to do
it well is in **`slacker-cli/WORKING-WITH-AI.md`** in the repository: give the assistant the
code and ARCHITECTURE.md, make it propose before it writes, and check everything
it states.

**Pull requests come from people, not assistants.** An AI assistant never opens,
updates or comments on a pull request or issue: you do, from your own account,
after you have read every line and tested it. Pull requests from bot accounts
or apps are closed. Say in the pull request that you used an assistant and
which one, and expect questions about your code in the review: if you cannot
answer them yourself, the pull request is closed. Please respect this.

---

## Toolchain and dependencies

Edition 2021, but the **effective MSRV is 1.89** (set by `rusqlite` 0.42; see
[[Building and Releasing]]). Direct crates: `clap` (with `wrap_help`), `ureq`,
`md-5`, `regex`, `rusqlite` - think hard before adding a sixth. TLS is `rustls`
(via `ureq`'s `tls` feature), so there is **no system-OpenSSL/`libssl`
dependency** and the binary links only libc, libm and libgcc_s. Build with
`--locked` so the `Cargo.lock` in the repository is what you build. When you
cut a distributable package, freeze the dependency set first: see
[[Building and Releasing]].
