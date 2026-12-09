# Security

slacker is **fail-closed**: a bad signature or a failed integrity check stops the
operation, it never warns-and-continues. Verification, key pinning, and a
quarantine model work together. The one case where slacker goes on with less
than a GPG check is a repo that has never signed anything (no `GPG-KEY` was ever
pinned for it), under the default `VERIFY=all`, or one you set to `verify=md5`
or `verify=none` yourself.

---

## Verification at a glance

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#161b22','primaryBorderColor':'#1f6feb','primaryTextColor':'#e6edf3','lineColor':'#6e7781','fontFamily':'monospace'}}}%%
flowchart TB
  U["slacker update"]:::blue --> G{"CHECKSUMS.md5<br/>vs its .asc signature"}
  G -->|good, by the pinned key| OK["metadata accepted"]:::green
  G -->|bad / key changed /<br/>signer not pinned| FRZ["repo FROZEN,<br/>others continue"]:::grey
  G -->|key expired / revoked /<br/>missing, or no signature<br/>with a pinned key| DROP["repo not used this time,<br/>others continue"]:::grey
  I["install a package"]:::blue --> V{"per-package check<br/>(policy = VERIFY)"}
  V -->|".txz.asc GPG"| VG["verified: gpg"]:::green
  V -->|"md5 / sha"| VM["integrity verified"]:::green
  V -->|"nothing available"| STOP["install stops"]:::grey
  classDef grey fill:#0d1117,stroke:#6e7781,color:#8b949e;
  classDef blue fill:#0d1117,stroke:#1f6feb,color:#e6edf3;
  classDef green fill:#0d1117,stroke:#2ea043,color:#e6edf3;
```

### On `update`

Once a repo's key is pinned, slacker verifies its `CHECKSUMS.md5` against the
detached signature on **every** `update`, and the signature must come from the
pinned key. One repo failing never stops the others:

| What `update` finds | What happens to that repo |
|---|---|
| good signature by the pinned key (on `CHECKSUMS.md5`, or `CHECKSUMS.sha512`) | metadata accepted |
| **bad** signature, or a signature by a key that is not this repo's pinned one | **frozen** (hard quarantine): "possible tampering" |
| the repo serves a **different key** than the pinned one | **frozen**; see [A publisher changes keys](#3-a-publisher-changes-keys) |
| a key that does not match the repo's `key=` | **frozen**; see [A key= that does not match](#2-a-key-that-does-not-match) |
| signed by the pinned key, but the key **expired** or was **revoked**, or its public key is missing | **not used** this time (its new metadata is discarded), retried on the next `update` |
| no signature at all, repo **with** a pinned key | **not used** (it signed before, or ships a key: an unsigned list could be anyone's) |
| no signature at all, repo **without** a pinned key | used with md5 only (`VERIFY=all`); refused under `verify=gpg` |

Each case is shown in [Key problems: what you see and what to do](#key-problems-what-you-see-and-what-to-do).

### On install

Each package is checked according to the repo's policy. Slackware ships a
per-package `.txz.asc`, so under the default `all` policy slacker also
**GPG-verifies the package itself** when a signature is present (falling back to
the md5 from the signature-verified `CHECKSUMS` otherwise), and prints which
checks passed (e.g. `verified: gpg (signer) + md5`). A bad package signature, or
one by a key that is not pinned, always stops the install. At least one of
gpg/md5/sha must pass; if none is available, the install stops.

---

## The `VERIFY` policy

Set globally in `slacker.conf` and overridable per repo with a `verify=` flag in
`repos`.

| Policy | Behaviour |
|---|---|
| `all` *(default)* | GPG verified when present (a bad signature always fails); at least one integrity checksum (md5 or sha) must match. If neither is available, install stops. For a repo with a **pinned key**, a list that is unsigned, or signed but not verifiable (key expired, revoked or missing), means the repo is not used, as under `gpg`. |
| `gpg,md5,sha` *(a required list)* | Requires every listed method; if one is absent slacker stops and explains how to relax it. `sha` covers SHA-256 (`CHECKSUMS.sha256`) and SHA-512 (`CHECKSUMS.sha512`); `sha256` and `sha512` mean the same. |
| `none` | Disables verification - slacker prints a **warning** after `update` and in `check-updates` naming that repo. Applies to `file://` repos too. |

The **official repo gets no exemption** - `official` only affects `install-new`
scope and ChangeLog tracking, never verification.

### SHA-512 lists

No repo ships one yet, but slacker is ready for a repo (the official tree
included) that ships `CHECKSUMS.sha512` with its signature
`CHECKSUMS.sha512.asc`, next to `CHECKSUMS.md5` or instead of it:

- `update` fetches it (today every repo shows one more line,
  `CHECKSUMS.sha512 ... not present`), and its signature when it is there.
- The list is verified against the repo's pinned key like `CHECKSUMS.md5`; a bad
  signature freezes the repo. With both lists, one that verifies is enough: the
  other is dropped with a note (`CHECKSUMS.sha512: not signed — not used`).
- It also checks `PACKAGES.TXT` (a mismatch reads *PACKAGES.TXT does not match
  the sha512 in CHECKSUMS.sha512*), `MANIFEST.bz2` when the md5 list does not
  name it, and every package it lists (`sha512 mismatch for ...` stops the
  install).
- A repo with a pinned key that ships only `CHECKSUMS.sha512` and no signature
  is not used, as in [case 7](#7-a-repo-with-a-pinned-key-stops-signing-its-list);
  the relaxing flag there is `verify=sha`.
- `upgrade-dist` does not use it (it is left as it was).

---

## Key pinning (trust on first use)

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#161b22','primaryBorderColor':'#1f6feb','primaryTextColor':'#e6edf3','lineColor':'#6e7781','fontFamily':'monospace'}}}%%
flowchart LR
  K{"key= on the<br/>repos line?"} -->|no| F["first GPG-KEY import:<br/>pinned as served (TOFU)"]:::blue
  K -->|yes| C{"served key<br/>is one key= names?"}
  C -->|yes| F2["pinned"]:::green
  C -->|no| X["refused, repo frozen,<br/>nothing pinned"]:::grey
  F --> L{"later update:<br/>same key?"}
  F2 --> L
  L -->|yes| OK["accepted"]:::green
  L -->|"no, and key= names it"| RP["pin replaced,<br/>old/new shown"]:::green
  L -->|"no, no key="| REJ["repo frozen -<br/>trust-repo shows both keys"]:::grey
  classDef grey fill:#0d1117,stroke:#6e7781,color:#8b949e;
  classDef blue fill:#0d1117,stroke:#1f6feb,color:#e6edf3;
  classDef green fill:#0d1117,stroke:#2ea043,color:#e6edf3;
```

The first time a repo's `GPG-KEY` is imported, slacker **pins** its fingerprint
(every fingerprint in it, subkeys included) in `STATE_DIR/gpg/NAME.fpr`. On every
later `update` the fetched key must match the pinned one; a changed or
substituted key is **refused as a possible attack** rather than trusted silently,
and the repo is frozen. Each repo has its own pin: a key pinned for one repo
never validates another.

For a `subtree` repo the key is fetched from the **parent/root** URL, where
Slackware keeps the one key that signs the whole tree - so `extra`/`testing`/
`patches` each pin the same fingerprint as the official repo.

`slacker update gpg` does only the key step, for every repo that is not frozen:
it pins on first contact and reports a changed key, without fetching metadata.

### The weak spot of trust on first use, and `key=`

Trust on first use trusts whatever key the repo serves **the first time**. If the
mirror or the network is hostile at that moment, the wrong key is pinned and
everything after it "verifies". `update` prints the fingerprint it pinned, with
*"verify this matches the repo's published key"*: comparing it with the
publisher's own page is what closes the gap.

To check **before** anything is pinned, give the publisher's fingerprint on the
repo's line with `key=` (the same idea as apt's `signed-by` and
`pacman-key --lsign-key`):

```text
100  slackware  mirror          official  key=EC5649DA401E22ABFA6736EF6A4463C040102233
60   alienbob   https://...     key=<fingerprint from the publisher's page>
```

- The value is the **primary** key's full fingerprint, 40 hex characters, no
  spaces (`EC56 49DA ...` as printed on a web page must be written without the
  spaces). A short key ID (`40102233`, `0x...`) is refused: it is not unique.
- Several fingerprints are separated by commas (`key=OLD,NEW`), for a key change.
- Every primary key in the served `GPG-KEY` must be one of those given, before
  anything is pinned or imported, and again on every `update`. Subkeys are not
  compared; they are pinned with their primary key as usual.
- Take the fingerprint from the publisher (web page, announcement, mailing
  list), **never** from the repo's own `GPG-KEY` - that would check nothing.
- `key=` has no effect on a repo verified without GPG (`verify=md5`/`none`).
- Without `key=` everything works as described above. An older slacker refuses
  a `repos` file that uses `key=` (*unknown flag*); remove it if you go back.

Read a key file's fingerprint with:

```text
$ gpg --show-keys GPG-KEY
pub   dsa1024 2003-02-26 [SCA] [expires: 2038-01-19]
      EC56 49DA 401E 22AB FA67  36EF 6A44 63C0 4010 2233
uid                      Slackware Linux Project <security@slackware.com>
sub   elg1024 2003-02-26 [ER] [expires: 2038-01-19]
```

The line under `pub` is the primary fingerprint; `sub` is a subkey and is not
written in `key=`. The official Slackware key is the one shown:
`EC5649DA401E22ABFA6736EF6A4463C040102233`.

---

## Key problems: what you see and what to do

Every case below was run on a test setup; the output is what slacker prints
(fingerprints shortened). `NAME` is the repo's name in `repos`.

### 1. Adding a repo

**Without `key=`** - the key is pinned on first contact, by `add-repo` (in its
vet) or, for a repo written into `repos` by hand, by the next `update`. Both
print the fingerprint:

```text
# slacker add-repo 60 myrepo https://example.org/slackware64-current
...
  GPG: pinned key (first contact)
    fingerprint: C6B9BB43...9A1C1EE8, EE73C7A3...57327495
    verify this matches the repo's published key
```

This is shown **once**: later updates find the key pinned and say nothing. To see
it again, as root:

```text
# cat /var/lib/slacker/gpg/myrepo.fpr
# gpg --show-keys /var/lib/slacker/gpg/myrepo-GPG-KEY
```

What to do: compare the primary fingerprint (the first one; the line under
`pub`) with the one the publisher gives. If they differ, do not use the repo:
`slacker distrust-repo myrepo` or `slacker del-repo myrepo`.

**With `key=`** - checked before pinning:

```text
# slacker add-repo 60 myrepo https://example.org/slackware64-current key=C6B9BB438273353E04560FDEF4A21C059A1C1EE8
```

If it matches, the key is pinned and the repo is vetted as usual. If it does not,
see the next case. The command is one line; to split it in a shell end the first
line with ` \`.

### 2. A `key=` that does not match

```text
  GPG: the GPG key served by repo 'myrepo' does not match its key=.
  key=:    624B00FD3BDA888A0C80BBCC21F2815DB77C2CD7
  offered: C6B9BB438273353E04560FDEF4A21C059A1C1EE8
Refusing — nothing was pinned or imported. Check the fingerprint the repo's
publisher gives and fix key= in the repos file if it is wrong.
  'myrepo' has been FROZEN.
  after fixing key=, lift it with `slacker trust-repo myrepo`; the next update checks the key against key= again.
```

Nothing was pinned or imported. Two possibilities:

- **You made a mistake in `key=`** (a typo, the wrong key): fix the line in
  `/etc/slacker/repos`, then
  ```text
  # slacker trust-repo myrepo
  # slacker update
  ```
  While `key=` still does not match, `trust-repo` refuses (exit 1) and the repo
  stays frozen.
- **`key=` is right and the repo serves another key**: someone is serving a key
  that is not the publisher's. Leave it frozen and tell the publisher.

### 3. A publisher changes keys

Publishers sometimes move to a new key (a stronger one, a lost one). They
announce it, usually with the new fingerprint.

**Repo without `key=`** - `update` freezes it:

```text
  GPG: the GPG key for repo 'myrepo' CHANGED.
  pinned:  C6B9BB43...9A1C1EE8, EE73C7A3...57327495
  offered: 624B00FD...B77C2CD7, 1A625473...B04E96FF
Refusing — this can mean the repo was compromised or is being spoofed.
If the publisher announced a new key, check its fingerprint, then run
  slacker trust-repo myrepo
which shows both keys and asks before pinning the new one.
  'myrepo' has been FROZEN (possible tampering).
```

1. Find the publisher's announcement and check that the new fingerprint (the
   first one after `offered:`) is the announced one. **No announcement, no
   change**: leave the repo frozen.
2. Run `trust-repo`; it fetches the key the repo serves **now** and shows it:
   ```text
   # slacker trust-repo myrepo
   Repo 'myrepo' was frozen because its GPG key changed.
     pinned:  C6B9BB43...9A1C1EE8, EE73C7A3...57327495
     offered: 624B00FD...B77C2CD7, 1A625473...B04E96FF  (fetched now)
   Only accept it if this is the fingerprint the repo's publisher gives.
   Pin the new key and trust the repo? [y/N] y
   Pinned the new key for 'myrepo'. Run `slacker update` to fetch it.
   ```
   Enter (or `n`) changes nothing. On `y` exactly the key shown is pinned. With
   `--yes` the question is answered yes, so look at the fingerprints first;
   `--dry-run` only says what it would do.
3. `slacker update` - the repo is used again with the new key.

**Repo with `key=`** - the change goes through `key=`, with no freeze and no
question:

1. Add the new fingerprint next to the old one, as soon as the publisher
   announces it:
   ```text
   60  myrepo  https://example.org/slackware64-current  key=OLDFINGERPRINT,NEWFINGERPRINT
   ```
2. While the repo still serves the old key nothing changes. On the first
   `update` after it moves to the new key:
   ```text
     GPG: key replaced as key= says
       old: C6B9BB43...9A1C1EE8, EE73C7A3...57327495
       new: 624B00FD...B77C2CD7, 1A625473...B04E96FF
     GPG: good signature (...)
   ```
3. Remove the old fingerprint from `key=` whenever you like.

If the repo had already been frozen before you changed `key=` (an `update` from
cron, say): fix `key=`, run `slacker trust-repo myrepo` (it asks, showing both
keys), then `slacker update`.

### 4. The key expired

Keys can have an expiry date. A list signed by a key that has expired is not
accepted:

```text
  GPG: CHECKSUMS.md5 of repo 'myrepo' is signed by a key that has EXPIRED; once the publisher extends it, the next update takes the renewed GPG-KEY — this repo will NOT be used.
```

The repo is not frozen: it is simply not used for now, and the other repos go on.
Installing from it fails with *missing metadata* until it is fixed.

- Usually the publisher extends the key (same fingerprint, new date). slacker
  fetches `GPG-KEY` again on every `update`, so the next `update` after that
  works by itself - nothing to do.
- If the publisher moves to a new key instead, it is case 3.
- To keep using the repo without GPG in the meantime, at your own risk, add
  `verify=md5` to its line; remove it once the key is extended.

### 5. The key was revoked

```text
  GPG: CHECKSUMS.md5 of repo 'myrepo' is signed by a key that has been REVOKED; the publisher has to move to a new key (then `slacker trust-repo myrepo`) — this repo will NOT be used.
```

A revoked key is never accepted again. Wait for the publisher's new key; the
first `update` after the move reports the changed key, and you go on as in
case 3.

### 6. A bad signature, or a signature by another key

```text
  GPG: BAD GPG signature for CHECKSUMS.md5 (repo 'myrepo')
  'myrepo' has been FROZEN (possible tampering).
```

or *"signature for CHECKSUMS.md5 (repo 'myrepo') is from an UNPINNED key ...
possible key-substitution attack"*.

The list does not match its signature, or was signed by someone else. Causes: a
mirror caught mid-sync or broken, or tampering.

1. Do **not** `trust-repo` it on reflex.
2. Try again later, or another mirror: change the URL (for the official tree,
   pick another mirror with `slacker find-mirror` and set it in `mirrors`).
3. When the repo verifies again, lift the freeze: `slacker trust-repo myrepo`,
   then `slacker update`.
4. If it keeps happening on every mirror, tell the publisher.

### 7. A repo with a pinned key stops signing its list

```text
  GPG: this repo has a pinned key but its list is not signed (no CHECKSUMS.md5.asc) — this repo will NOT be used.
  if its publisher stopped signing on purpose, add verify=md5 to its line in the repos file (at your own risk)
```

The repo is not used: its new list is discarded and nothing is installed from
it. Without its signature the list could come from anyone, with altered
packages and md5s that match them.

1. Usually a mirror in the middle of a sync, or a broken one: try again later,
   or change the mirror.
2. Ask the publisher whether they stopped signing.
3. Only if they did on purpose and you accept it: add `verify=md5` to the
   repo's line. slacker then checks packages by md5 only, at your own risk.
   Remove it if they sign again.

The same message appears on the **first** `update` of a repo that ships a
`GPG-KEY` but never signs its list; the same choice applies.

### 8. The key cannot be fetched

`GPG-KEY` does not download (404, network): `update` prints *"GPG: key
unavailable (...) — using md5"* and verifies with the key it already has in its
keyring, if any. Nothing to do unless it persists.

### 9. The repo cannot be reached

```text
It was only unreachable — the next `slacker update` will retry it automatically.
```

A soft quarantine: no packages from it until it answers again. `update` retries
it each time; nothing to do. To stop retrying, `slacker del-repo NAME`.

### 10. Removing a repo and adding it again

`del-repo` removes the line **and** the repo's pinned key and trust state
(`STATE_DIR/gpg/NAME.fpr`, the copy of its `GPG-KEY`, its trusted/quarantine
markers). A repo added again under the same name starts afresh: its key is
pinned on first contact and its fingerprint shown, as in case 1 - so compare it
again, or add it with `key=`. Its cached metadata and packages stay in the cache
(`slacker clean-cache` removes the packages).

---

## Release matching

A GPG or checksum signature authenticates **who** built a package, not **which
Slackware release** it targets. So a repo left pointing at the wrong release - a
classic example is an alienbob `-current` repo still active on a 15.0 system - can
verify perfectly yet install packages that break the system. Before any install
or upgrade, slacker **refuses** a package whose source repo targets a different
release than the running system (read from `/etc/os-release`), naming the
offenders; `status` reports the same mismatch on its **Repo release** row. Pass
`--yes` to override when you are sure. A distribution upgrade (`upgrade-dist`)
changes the release on purpose and is exempt - it is the supported way to cross
that boundary. See [[Distribution Upgrade]].

---

## Quarantine and trust

A repository that fails vetting - unreachable, or serving metadata that looks
malformed or hostile - is put into **quarantine** and provides **no packages**
until you act.

| Command | What it does |
|---|---|
| `vet-repo NAME` | Re-run the safety vetting on demand (quarantine on fail, clear on pass). |
| `trust-repo NAME` | Lift a quarantine you judge a false positive (overriding the verdict, at your responsibility). For a repo frozen over its GPG key it shows the key served now next to the pinned one and asks before pinning it (case 3 above). |
| `distrust-repo NAME` | Manually quarantine (freeze) a repo yourself. |

A freshly added or as-yet-untrusted repo is **light-vetted** on the next
`update`; `add-repo` and `vet-repo` run a thorough vet. Quarantine state is shown
by `list-repos` and `status`.

With `--dry-run`, the repository commands (`add-repo`, `del-repo`, `pri-repo`,
`add-tag`, `del-tag`, `vet-repo`, `trust-repo`, `distrust-repo`) print
`(dry-run: nothing changed)` and change neither the `repos` file nor the trust
state. `vet-repo --dry-run` stops before fetching anything, since the vet itself
writes the cache, the key and its verdict.

---

## Package list and its checksum

`PACKAGES.TXT` is the list slacker plans from, and every repo's `CHECKSUMS.md5`
(the file the GPG signature covers) lists its md5. When the two do not match,
they are not from the same moment - a mirror in the middle of a sync, or a stale
copy kept by a cache on the way - and the versions in that list cannot be
trusted.

- `update` keeps the repo's previous metadata and reports it as **NOT updated**;
  the next `update` tries again.
- While a repo's cached list does not match, installs and upgrades from it are
  **refused** (exit 1, nothing changed), with no `--yes` override; `status` shows
  it under **Metadata** and `check-updates` reports the repo as pending.

This is a guard against a mirror's bad moment. A repo whose list never matches
its own `CHECKSUMS.md5` is broken at the source: remove it from `repos`.

---

## Repository credentials

Public Slackware mirrors need no login, and slacker fetches them anonymously.
For a repository that **does** require one - a private Forgejo/Gitea repo, an
authenticated mirror - slacker sends **HTTP Basic** credentials, modelled on
zypper: the secret lives in a file you control, **never** in the `repos` file.

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#161b22','primaryBorderColor':'#1f6feb','primaryTextColor':'#e6edf3','lineColor':'#6e7781','fontFamily':'monospace'}}}%%
flowchart LR
  R["repo needs a login"]:::blue --> F{"credentials= NAME<br/>flag on the repo?"}
  F -->|yes| N["credentials.d/NAME"]:::green
  F -->|no| C{"longest matching prefix<br/>in credentials.cat?"}
  C -->|match| CAT["that section's login"]:::green
  C -->|none| A["anonymous"]:::grey
  classDef grey fill:#0d1117,stroke:#6e7781,color:#8b949e;
  classDef blue fill:#0d1117,stroke:#1f6feb,color:#e6edf3;
  classDef green fill:#0d1117,stroke:#2ea043,color:#e6edf3;
```

Two ways to supply a login, both under `/etc/slacker`:

- **Named set** - a file `credentials.d/NAME` holding one `username`/`password`
  pair, referenced from a repo line with the `credentials=NAME` flag (zypper's
  `?credentials=`). The flag carries only the *name*, never the secret:

  ```text
  80  myforge  https://forge.slackware.nl/rizitis/myrepo  credentials=forge
  ```

- **Global catalogue** - `credentials.cat` with one `[url-prefix]` section per
  login; any repo whose URL begins with a prefix uses that section, no flag
  needed.

Lookup per repo: the `credentials=NAME` flag first, else the longest matching
catalogue prefix, else anonymous.

A prefix covers a URL only up to a whole path segment: the URL must equal the
prefix, or continue after it with a `/`, or the prefix must end in `/`. So
`[https://lab]` does not cover `https://lab.evil/...`, and
`[https://host/repo]` does not cover `https://host/repo-other/...`. Write the
prefix as whole segments (`[https://forge.slackware.nl/rizitis]`, not
`[.../riz]`); another port on the same host needs its own section.

### Handling of the secret

| Guarantee | How |
|---|---|
| Never in the repo list | the `repos` line holds only the *name* (or nothing - the catalogue matches by URL) |
| Never in a URL | the `user:pass@host` form is **unsupported on purpose** - it leaks into logs and the process list |
| Never logged or printed | on a failed fetch the URL is shown **without** credentials |
| In transit only | sent solely as an `Authorization: Basic` header, to the matching repo |

### Permissions - enforced, not hoped

A credential file is honoured **only** when it is a regular file **owned by
root** with **no group or other permission bits** (`chmod 600`, `chown
root:root`). Anything looser is **refused with a warning** and the repo is
fetched anonymously - a mis-permissioned secret never silently leaks, exactly as
`ssh` refuses a world-readable private key. Keep the directory itself `0700` so
the file *names* stay invisible to non-root users.

This is the same model apt (`/etc/apt/auth.conf.d`) and zypper
(`/etc/zypp/credentials.d`) use: plain files under `/etc`, protected by
permissions, **not** encrypted in place. Encryption at rest would only re-lock
what root can already read; offline protection is the job of full-disk
encryption (LUKS), not the package manager.

### Transport - https only

Credentials are sent over **https** only, so the login is never exposed on the
wire. A repository whose URL is plaintext **http** does **not** receive them, and
`add-repo` **refuses** to add a `credentials=` repo over http. This matches apt,
which by default matches credentials to https only.

The escape hatch is the per-repo **`insecure`** flag - an explicit,
at-your-own-risk override (like `trust-repo` for a quarantine, or `verify=none`
for verification):

```text
55  local  http://10.0.0.9/repo  credentials=lab  insecure
```

With `insecure`, credentials are sent over http for **that** repo (with a
warning), and vetting no longer freezes it for its plaintext transport - the user
opted into that risk. GPG/checksum verification still applies. Without `insecure`,
a hand-written http `credentials=` line simply has its credentials withheld.
Either state is surfaced by `status` (the **Credentials** row) and by
`list-repos` (which shows the `(credentials=NAME)` and `(insecure)` flags).

---

## Downloading through a proxy

A proxy is off by default (`PROXY` in `slacker.conf`, see
[[Configuration]] (Proxy)). When one is set, these hold:

| Guarantee | How |
|---|---|
| The proxy cannot pose as the mirror | https goes through it as a CONNECT tunnel; TLS and the certificate check (rustls, bundled Mozilla roots) run end to end with the mirror. A proxy that re-signs TLS with its own CA is refused, not trusted. |
| No proxy from the environment unless root says so | the environment's `https_proxy` and friends are read only with `PROXY=env`. Otherwise a variable kept through `sudo` (`env_keep`, `sudo -E`) could route root's downloads through a proxy of the user's choosing. |
| The proxy password reaches only the proxy | it is sent in the CONNECT for an https mirror, and never as a header on the request itself: such a header would survive a redirect, so a mirror, or anyone on a plaintext-http path, could redirect to a host of its choosing and receive the password inside the tunnel. |
| Never printed | `status` and every error show it as `***` |
| No silent fallback | a proxy slacker cannot use (`socks5://`, `https://`) stops the download with an error; it never goes direct instead |

What a proxy **can** do is what any network in the middle can: see the host
names slacker connects to, and block or delay them. Over plaintext **http** it
can also alter what it forwards, exactly as a MITM on an http mirror could;
`VERIFY=all` with the pinned GPG key is what protects you there, and `status`
already flags http repos on its **Transport** row.

The proxy password is weaker than [repository credentials](#repository-credentials):
it lives in the `PROXY=` URL of `slacker.conf`, which every user can read. Prefer
a proxy that needs no password, or one that authenticates by address.

---

## slacker's own release files

From 0.14.6 every file on the release page (source tarballs and their `.md5`)
has a minisign signature, `FILE.minisig2`, made with the maintainer's
post-quantum (SLH-DSA) key. You check it yourself with **minisign 2.0 or
later**; the command, the expected output and where the public key is published
are in [[Installation]] ("Checking the signature").

slacker itself does not check minisign signatures for repositories: no
Slackware repository signs its packages with minisign today. Its checks are the
GPG ones above.

---

## Confirm it all works: `status`

Verification, key pinning, and quarantine are only worth their *current state on
the box*. `slacker status` is how you check that the machinery on this page is
actually intact and **active**, not merely configured. The security-relevant rows
it prints (see [[Commands]] for the full report):

| Row | What it proves |
|---|---|
| **Verify** | every repo verifies packages, or it names the ones where `verify=none` has switched it off |
| **Transport** | every repo uses `https`/`file`, or it names a plaintext-`http` repo a MITM could tamper with |
| **Proxy** | shown only when a proxy is in use: which one (password as `***`), from `slacker.conf` or the environment, and the hosts in `NO_PROXY`; red when it is a kind slacker cannot use |
| **Credentials** | flags any repo carrying `credentials=` over plaintext `http` - red when they are withheld (no `insecure`), yellow when `insecure` forces them onto the wire at your own risk |
| **Repo release** | every repo targets the running system's Slackware release, or it names a repo built for a different one - a mismatch normal installs **refuse** (a signature proves *who* built a package, not *which release* it targets) |
| **Repo trust** | which repos are **frozen** - *hard* (failed vetting, needs `trust-repo`) or *soft* (unreachable, auto-retried) - each with its reason |
| **GPG keys** | the keyring is actually **exercised**: every repo's cached `CHECKSUMS.md5` signature is re-verified, reporting a **BAD signature** (tampering), `no imported key verifies`, or how many repos verify (`+N via md5`). Root only. |

> Each repo verifies against its own pin. `extra`/`testing`/`patches` pin the
> same official key, so they show as verified off the single key they share -
> exactly as pinning intends.

### The integrity audit - guarding the trust state itself

The pinned fingerprints and the `trusted`/`quarantine` markers are **files under
`STATE_DIR`** (default `/var/lib/slacker`), kept separate from the disposable
`CACHE_DIR` so that clearing the cache can never destroy the trust anchors.
Anyone who could rewrite them would defeat key pinning and the quarantine model
*before a single signature was checked*. So `status` audits slacker's **own**
config + cache + state, not just the repos:

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#161b22','primaryBorderColor':'#1f6feb','primaryTextColor':'#e6edf3','lineColor':'#6e7781','fontFamily':'monospace'}}}%%
flowchart TB
  C["STATE_DIR holds the trust state:<br/>pinned fingerprints + trusted/quarantine markers"]:::blue --> T{"tampered?<br/>world-writable / stray symlink"}
  T -->|"yes, undetected"| BAD["pinning &amp; quarantine defeated<br/>before any check runs"]:::grey
  T -->|"status audit"| DET["lstat walk, never follows a link -<br/>flagged with the exact chown/chmod fix"]:::green
  classDef grey fill:#0d1117,stroke:#6e7781,color:#8b949e;
  classDef blue fill:#0d1117,stroke:#1f6feb,color:#e6edf3;
  classDef green fill:#0d1117,stroke:#2ea043,color:#e6edf3;
```

```text
✗ Symlinks    1 unexpected symlink(s) - slacker plants none here; investigate
              before trusting the state: /var/lib/slacker/gpg/slackware.fpr -> /tmp/x.fpr
✗ Writable    1 world-writable path(s) - anyone can tamper (e.g. /var/lib/slacker/gpg);
              fix: sudo chmod -R go-w /etc/slacker /var/cache/slacker /var/lib/slacker
```

It flags **world-writable**, **group-writable**, and **not-root-owned** paths, and
any **unexpected symlink** (slacker creates none under these paths). The commands
that write a config file (`frozen`, `unfrozen`, `pin`, `unpin`, `nodep`, `undep`,
`add-repo`, `del-repo`, `pri-repo`, `add-tag`, `del-tag`, `generate-template`,
`upgrade-dist`) refuse to write through a symlink - *"refusing to write through
symlink X; remove it first"* - and change nothing. The walk uses
`lstat` and **never follows a symlink**, so a planted link cannot lure the audit
outside the tree - only the roots themselves are followed. Every finding carries
the exact `chown`/`chmod` to fix it.

### Why it matters

`status` turns *"configured to be secure"* into *"verified secure, right now."* It
is the one command that proves the fail-closed checks are **live**, surfaces a bad
signature as an explicit advisory (*"do NOT install from it until resolved"*), and
protects the integrity of the very state - pinned keys, trust markers - that
everything above depends on.

Run `slacker status` after every `update`, and **`sudo slacker status`** for the
full GPG verification and integrity audit (the keyring and markers are root-only
to read).
