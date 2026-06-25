# Commands

The full reference for all **31 actions**. Run `slacker <command> --help` for the
exact options of any command, or `man slacker` for the complete manual.

**Global flags** (any command): `-y` / `--yes` (assume yes), `--dry-run` (show
what would happen, change nothing), `--no-deps` (skip `.dep` resolution this run),
`--config-dir DIR` (use a different config directory).

---

## Metadata

| Command | What it does |
|---|---|
| `update [gpg]` | Check every repo for changes, then refresh the ones you pick. `update gpg` imports + pins each repo's GPG key (run once first). |
| `check-updates` | Per-repo pending-update check; **exit 100** if any repo has updates. |
| `show-changelog [REPO]` | Page a ChangeLog — the official repo by default, or a named one (fetched on demand). |
| `history [NAME]` | Newest-first log of package changes. See [[Package History]]. |

## Querying (read-only, no root)

| Command | What it does |
|---|---|
| `search NAME` | Find a package by its **exact** name (case-insensitive), showing the highest-priority candidate. |
| `file-search FILE` | Which package ships a file, via the repo MANIFEST (downloaded on first use; large). |
| `info PACKAGE` | Installed version + per-repo candidates (highest priority first), with sizes and description. |

## Installing and removing

| Command | What it does |
|---|---|
| `install PATTERN...` | Install new packages (already-installed ones are refused). |
| `upgrade PATTERN...` | Upgrade installed packages to the newest available revision. |
| `reinstall PATTERN...` | Reinstall the currently installed version. |
| `remove PATTERN...` | Remove installed packages. |
| `download [-o DIR] PATTERN...` | Download package files without installing. Default target `CACHE_DIR/packages/<repo>/`; `-o DIR` to save elsewhere. Confirms before bulk (>10) downloads; refuses to write through a pre-existing symlink. |

## Bulk operations

| Command | What it does |
|---|---|
| `upgrade-all` | Upgrade every installed package that has a newer revision — honouring priority (no migration, no downgrade). |
| `install-new [REPO...]` | Install packages whose **name** is newly added to the distribution since the last `update`. Official repo(s) only by default; name repos to opt in. |
| `clean-system` | List installed packages no longer in the official baseline and let you choose which to remove. See [[Common Workflows]]. |
| `clean-cache [REPO...]` | Delete downloaded `*.txz` only — never metadata or GPG keys. |
| `new-config` | Reconcile leftover `*.new` config files under `/etc` (and `/usr/share/vim`) with a coloured diff and keep/overwrite/remove/merge choices. |

## Blacklist

| Command | What it does |
|---|---|
| `frozen RULE...` | Add one or more blacklist rules (validated, with confirmation). See [[Blacklist]]. |

## Repositories and tags

| Command | What it does |
|---|---|
| `list-repos` | Repos with priority, effective verify policy, flags, and installed counts. |
| `status` | Health-check the whole setup and say what to fix next. |
| `add-repo PRIORITY NAME URL [flags]` | Append a binary repo (flags: `official`, `immutable`, `subtree`, `verify=...`). |
| `del-repo NAME` | Remove a binary repo line. |
| `add-tag PRIORITY NAME TAG` | Append a build-tag priority line (e.g. `add-tag 100 SBo _SBo`). |
| `del-tag TAG` | Remove a build-tag priority line. |

## Repository safety (quarantine model)

| Command | What it does |
|---|---|
| `vet-repo NAME` | Re-run safety vetting on demand (quarantine on fail, clear on pass). |
| `trust-repo NAME` | Lift a quarantine (override the verdict, at your responsibility). |
| `distrust-repo NAME` | Manually quarantine (freeze) a repo. |

See [[Security]] for the trust model.

## Templates

| Command | What it does |
|---|---|
| `generate-template NAME` | Snapshot the installed package set into a template. |
| `install-template NAME` | Install every package listed in a template (follows includes). |
| `remove-template NAME` | Uninstall every package a template lists. |
| `delete-template NAME` | Delete the template file only (packages untouched). |

See [[Templates]].

---

## Exit codes

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#161b22','primaryBorderColor':'#1f6feb','primaryTextColor':'#e6edf3','lineColor':'#6e7781','fontFamily':'monospace'}}}%%
flowchart LR
  A["0 success"]:::green
  B["1 error"]:::grey
  C["20 nothing found"]:::grey
  D["50 slacker upgraded itself — re-run"]:::blue
  E["100 pending updates (check-updates)"]:::blue
  classDef grey fill:#0d1117,stroke:#6e7781,color:#8b949e;
  classDef blue fill:#0d1117,stroke:#1f6feb,color:#e6edf3;
  classDef green fill:#0d1117,stroke:#2ea043,color:#e6edf3;
```

| Code | Meaning |
|---|---|
| `0` | success |
| `1` | an error occurred |
| `20` | no package found to act on |
| `50` | slacker upgraded itself and must be re-run |
| `100` | there are pending updates (from `check-updates`) |

---

## Privileges and locking

Read-only commands (`search`, `info`, `file-search`, `check-updates`,
`show-changelog`, `history`) run as **any user**. Everything that changes the
system, cache, or config must be run as **root**. Mutating commands take an
exclusive lock (`/run/slacker.lock`) so only one runs at a time; queries take no
lock and run freely in parallel.
