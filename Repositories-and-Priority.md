**EN** · [EL](https://forge.slackware.nl/rizitis/slacker/wiki/Repositories-and-Priority.el) · [FR](https://forge.slackware.nl/rizitis/slacker/wiki/Repositories-and-Priority.fr) · [ES](https://forge.slackware.nl/rizitis/slacker/wiki/Repositories-and-Priority.es) · [IT](https://forge.slackware.nl/rizitis/slacker/wiki/Repositories-and-Priority.it) · [RU](https://forge.slackware.nl/rizitis/slacker/wiki/Repositories-and-Priority.ru) · [ZH](https://forge.slackware.nl/rizitis/slacker/wiki/Repositories-and-Priority.zh) · [AR](https://forge.slackware.nl/rizitis/slacker/wiki/Repositories-and-Priority.ar) · [HI](https://forge.slackware.nl/rizitis/slacker/wiki/Repositories-and-Priority.hi) · [PT](https://forge.slackware.nl/rizitis/slacker/wiki/Repositories-and-Priority.pt) · [DE](https://forge.slackware.nl/rizitis/slacker/wiki/Repositories-and-Priority.de)

# Repositories and Priority

This is slacker's defining idea, and the thing that sets it apart from a plain
mirror tool: **every repository lives in one priority-ordered model, and priority
is never silently violated.**

---

## The priority rule

When the same package name is offered by several repositories, the one from the
**highest-priority** repository wins. More importantly:

> An installed package is **never** silently migrated to a different repository,
> and **never** downgraded. A candidate is proposed only from a repository of
> **higher or equal** priority. The single exception is an explicit `repo:name`
> pin.

So giving a repository a distinct, high priority **locks** its packages: nothing
from a lower repo can replace them, even with a newer version number.

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#161b22','primaryBorderColor':'#1f6feb','primaryTextColor':'#e6edf3','lineColor':'#6e7781','fontFamily':'monospace'}}}%%
flowchart TB
  I["installed package<br/>(its build tag = its source)"] --> D{"candidate repo's priority<br/>vs the installed source"}
  D -->|higher or equal| U["may upgrade / replace"]
  D -->|lower| K["kept - never downgraded<br/>never migrated"]
  PIN["repo:name pin"] -. "forces a repo,<br/>overriding priority" .-> U
  classDef grey fill:#0d1117,stroke:#6e7781,color:#8b949e;
  classDef blue fill:#0d1117,stroke:#1f6feb,color:#e6edf3;
  classDef green fill:#0d1117,stroke:#2ea043,color:#e6edf3;
  class I,PIN grey
  class D blue
  class U green
  class K grey
```

How does slacker know an installed package's "source" without a database? From
its **build tag** - the build field minus the leading digits (`1_SBo` → `_SBo`,
`7cf` → `cf`, `1` → official). A user tag-priority line, or the highest-priority
binary repo that ships that tag (`cf` → conraid, `alien` → alienbob,
auto-detected), decides its owning priority.

---

## The `repos` file

```
# priority  name        url|mirror|mirror/<subpath>                          [flags]
100         slackware   mirror                                                official
200         patches     mirror/patches                                        subtree immutable
90          extras      mirror/extra                                          subtree immutable
85          testing     mirror/testing                                        subtree immutable
80          conraid     https://slackers.it/repository/slackware64-current    immutable
60          alienbob    https://slackware.nl/people/alien/sbrepos/current/x86_64
# tag-priority lines (may share a priority):
100         SBo         _SBo
100         local       _rtz
```

### The URL field

| Form | Meaning |
|---|---|
| a literal URL | `https://`, `http://`, or `file://` (the last for a local clone / NFS / mounted media - three slashes for an absolute path) |
| `mirror` | the active line from `mirrors`, as-is - use it for the official repo |
| `mirror/<subpath>` | the active mirror with a subpath appended (`mirror/extra`, `mirror/testing`, `mirror/patches`) - a subtree that follows whichever mirror you picked |

A URL points at the repo **root** containing `PACKAGES.TXT`; for official mirrors,
`MANIFEST.bz2` lives in a per-arch subdir slacker finds automatically.

### The flags

| Flag | What it does |
|---|---|
| `official` | Marks the tracked repo: it powers `show-changelog` and is the default for `install-new`. **Placement is still by priority only** - the official repo can sit anywhere. |
| `immutable` | Every package attributed to this repo is kept out of `clean-system`. Use it for `extra`/`testing`/`patches` you keep installed, instead of blacklisting each one. |
| `subtree` | This URL is a Slackware distribution subtree (`extra`, `patches`, `testing`, `pasture`). Their `PACKAGES.TXT` lists package locations relative to the distribution **root**, so packages and `GPG-KEY` are fetched from the parent (root) URL while metadata comes from the URL itself. **Without it, those packages 404 with a doubled path segment.** The four subtrees must always carry this flag. |
| `verify=...` | Per-repo verification override (see [[Security]]). |
| `key=...` | The primary fingerprint of the repo's GPG key (40 hex characters, no spaces; several separated by commas), as its publisher gives it. The key the repo serves is checked against it **before** it is pinned and on every `update`; a key that does not match freezes the repo, and a new key that `key=` names replaces the old pin. Without it the key is pinned on first contact. See [[Security]]. |

> **`mirror/extra` + `subtree` are a pair.** `mirror/extra` resolves the URL;
> `subtree` fixes how packages and the key are fetched from it.

---

## Pinning and selectors

A **PATTERN** on the command line may be:

| Form | Matches |
|---|---|
| `firefox` | exact package name |
| `python` | a name **substring** - all `python-*` |
| `kde` | a Slackware **series** (`a`, `ap`, `d`, `k`, `kde`, `l`, `n`, `t`, `x`, `xap`, `xfce`, `y`, …) - that series only, never substrings |
| `repo:name` | a **pin** - force one repository regardless of priority (e.g. `alienbob:vlc`) |
| `@repo` | a **set selector** - every package in that repo (`install @gnome`, `remove @gnome`) |
| `@_tag` | every package with that build tag (`remove @_SBo`) |

> The `@` is required, so a bare word is never mistaken for a repo. An unknown
> `@repo`/`@_tag` gives a "did you mean" suggestion and lists the available repos
> and tags. Conversely, a bare word that names a **repo** rather than a package
> (`download fontforge ponce` - a dropped `:`) is not answered with the closest
> package name: slacker says it is a repo and gives both forms, `ponce:<package>`
> and `@ponce`.

> **Do not mix a bare package name with `@repo` in one command.** `install vlc
> @alienbob` reads as "vlc **and** every package in alienbob", which is almost
> never what was meant - slacker refuses it and points at `alienbob:vlc`. Each
> form alone is unaffected: `@repo` still takes a whole repo, several `@repo`
> still combine, and a `repo:name` pin may sit beside `@repo` because it already
> names its own repo and cannot expand.

> **A miss cancels the whole command.** `install`, `upgrade`, `reinstall`,
> `remove` and `download` act on all of their arguments or none: if one matches
> nothing, nothing is done and the miss is named. `-y` does not bypass it.

When a pattern matches more than one package, `install`/`upgrade`/`reinstall`/
`remove` show a numbered list - Enter for all, numbers/ranges like `1 3 5` or
`2-4`, `n` to cancel.

> There is **no `*` wildcard** for command-line selection. An unquoted `*` is
> expanded by your *shell* into the current directory's filenames before slacker
> runs (slacker never sees the `*` and never reads your directory); if that
> produces a flood of non-package arguments, slacker recognises it and refuses the
> command, changing nothing. Quote a literal pattern, or use `@repo` for a whole
> repository. (The [[Blacklist]] is the one place patterns *are* globs/regexes.)

---

## Managing repos from the CLI

```sh
slacker add-repo  85 ktown https://slackware.nl/people/alien/ktown/current/x86_64
slacker add-repo  90 extras mirror/extra subtree immutable
slacker del-repo  ktown
slacker pri-repo  95 extras          # retune an existing repo's priority
slacker add-tag   100 SBo _SBo
slacker del-tag   _SBo
slacker list-repos          # priority, verify, flags, installed counts
```

> **These commands take plain repo names, without `@`.** The `@` exists only where
> a bare word would otherwise be a package name; `install-new`, `clean-cache`,
> `vet-repo`, `trust-repo`, `distrust-repo`, `del-repo` and `pri-repo` accept
> nothing but repos, so there is nothing to tell apart. Writing `install-new
> @ponce` is refused with a suggestion of the plain name.

`add-repo` validates the line and, on confirmation, fetches and **vets** the repo
(see [[Security]]).

The vet pins the repo's GPG key and prints its fingerprint, once: compare it with
the one the publisher gives, or give it beforehand with `key=`:

```sh
slacker add-repo  60 myrepo https://example.org/slackware64-current key=<fingerprint>
```

With `--dry-run`, `add-repo`, `del-repo`, `pri-repo`, `add-tag` and `del-tag`
only show what they would do and change nothing.

`pri-repo PRIORITY NAME` changes the priority of a repo you already have. It
checks that `NAME` is an active repo (suggesting the closest match on a typo) and
refuses a `PRIORITY` another repo already holds, naming the clash so you can pick
another value - priorities must stay distinct. Only that line's priority is
rewritten; the URL and flags are left exactly as they were.
