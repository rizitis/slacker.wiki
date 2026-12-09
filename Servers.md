# slacker on servers

Everything slacker does works the same on a server with no display: it is one
binary that talks only to the pkgtools, keeps its settings in plain text under
`/etc/slacker/`, and never needs slacker-gui. This page collects what matters
when nobody sits in front of the machine: the first setup, the settings worth
changing, how to learn that updates are waiting, how to apply them, what
`--yes` answers for you in scripts, and how to run many servers from one local
mirror.

---

## 1. Install slacker-cli

A server needs only the command-line tool. slacker's source comes in four
archives, each making one package of the same name:

| Archive | Package |
|---|---|
| `slacker-cli-VERSION-source.tar.gz` | **slacker-cli**: the command-line tool only. **Use this one on a server.** |
| `slacker-gui-VERSION-source.tar.gz` | slacker-gui: the GTK4 front-end only (requires slacker-cli) |
| `slacker-VERSION-source.tar.gz` | slacker: the command-line tool and slacker-gui in one package |
| `slacker-flatpak-VERSION-source.tar.gz` | slacker-flatpak: the Flatpak program (requires flatpak) |

`slacker-gui` and `slacker-flatpak` are desktop programs (GTK 4) and do nothing
on a machine without a display.

Build slacker-cli with the SlackBuild inside the archive, as root:

```sh
tar xf slacker-cli-VERSION-source.tar.gz
cd slacker-cli-VERSION-source
sh slacker-cli.SlackBuild
installpkg /tmp/slacker-cli-VERSION-*.txz
```

The package it makes is named `slacker-cli` (`slacker-cli-VERSION-ARCH-BUILD_FRG.txz`).
It installs `/usr/bin/slacker`, the configuration in `/etc/slacker/`, the man
page and the shell completions; no desktop file, icon or polkit policy.

Do not install it next to the `slacker` package: both hold `/usr/bin/slacker`
and `/etc/slacker/`. To move a server from `slacker` to `slacker-cli`, see
"Moving between the packages" in [[Installation]].

## 2. First setup

As root:

```sh
slacker find-mirror            # probes the official list, prints the fastest fresh mirrors
vi /etc/slacker/mirrors        # uncomment exactly ONE line
slacker update gpg             # imports and pins the repository keys
slacker update                 # fetches the metadata of every repo
slacker status                 # checks the whole setup and says what to do next
```

`find-mirror` never edits your files; it only prints. `mirrors` must have exactly
one active line: none, or two, is an error.

### Check the Slackware key before it is pinned (optional)

`update gpg` pins the key a repository serves the first time (trust on first
use). To have it checked against the fingerprint Slackware publishes instead,
add `key=` to the official repo's line in `/etc/slacker/repos` **before** the
first `update gpg`:

```
100         slackware   mirror              official key=EC5649DA401E22ABFA6736EF6A4463C040102233
```

A served key that does not match freezes the repository instead of pinning it.
See [[Security]] for key changes, expired and revoked keys.

---

## 3. Settings worth a look

All in `/etc/slacker/slacker.conf`; see [[Configuration]] for every key.

| Key | Why it matters on a server |
|---|---|
| `VERIFY` | Leave it at `all` (the default). `status` and `check-updates` warn about any repo left with no verification. |
| `PROXY` / `NO_PROXY` | cron and `sudo` clear the environment, so a proxy set in `https_proxy` is not seen there. Set `PROXY=http://host:port` in `slacker.conf` and it is used however slacker is started. |
| `MAX_PARALLEL` | Concurrent package downloads (default 4, 1 to 16). Lower it on a slow or metered link. |
| `TERSE` | `on` gives one line per package from `installpkg`/`upgradepkg`: shorter logs of a large upgrade. |
| `NEWCONFIG_KEEP` | Paths or globs of config files you manage yourself (by hand, or with a configuration tool): their `.new` is renamed to `.new.kept` and never touches your file. |
| `NEWCONFIG_OVERWRITE` / `NEWCONFIG_REMOVE` | Decide in advance for the rest, so `new-config` has less to ask. |
| `NEWCONFIG_AFTER` | Acts only at a terminal without `--yes`; cron and scripts always get just the reminder, and their `.new` files are left alone. |
| `BANNER` | The art is printed only on a terminal, never into a pipe, a log or a cron mail; nothing to change. |

Colour is used only on a terminal (stdout and stderr are checked separately),
and `NO_COLOR=1` turns it off everywhere.

---

## 4. Knowing when updates are waiting

### With cron, as with slackpkg

The Slackware root crontab already runs `/etc/cron.daily/` every day at 4:40 and
throws standard output away:

```
40 4 * * * /usr/bin/run-parts /etc/cron.daily 1> /dev/null
```

Whatever a job writes to standard error is mailed to root. `slacker check-updates`
works with that the way `slackpkg check-updates` does:

| | standard output (discarded) | standard error (mailed) | exit |
|---|---|---|---|
| nothing pending | one line per repo, `Everything up-to-date.` | nothing | `0` |
| updates pending | one line per repo | `Run slacker update then slacker upgrade-all.` | `100` |
| an error | | the error | `1` |

So one small file is enough:

```sh
cat > /etc/cron.daily/slacker-check-updates <<'EOF'
#!/bin/sh
exec /usr/bin/slacker check-updates
EOF
chmod +x /etc/cron.daily/slacker-check-updates
```

With updates waiting, root gets a mail with that one line; with nothing waiting,
no mail. `check-updates` needs no root and takes no lock, so it never collides
with a slacker you run by hand.

For the mail to reach anyone:

- **A mail transport must be running.** Slackware ships sendmail and postfix;
  one of `/etc/rc.d/rc.sendmail` or `/etc/rc.d/rc.postfix` must be executable
  and started. Without one, cron's mail goes nowhere.
- **root's mail should go to a real address.** Add a line such as
  `root: you@example.com` to the aliases file and run `newaliases`. On
  Slackware the file depends on the MTA:

  | MTA | aliases file | shown by |
  |---|---|---|
  | postfix | `/etc/aliases` (`/etc/postfix/aliases` is a link to it) | `postconf alias_maps` |
  | sendmail | `/etc/mail/aliases` | `grep AliasFile /etc/mail/sendmail.cf` |

  cron sends its mail through `/usr/sbin/sendmail`. Both packages ship that
  file, and the one installed last owns it:
  `grep -l '^usr/sbin/sendmail$' /var/log/packages/*` tells which. Edit the
  aliases file of that MTA. `newaliases` is a link to `/usr/sbin/sendmail`
  (both packages create it), so it always rebuilds the aliases of that same
  MTA.
- **slacker must have run `update` once.** A repo that was never updated has
  nothing to compare with: it is shown as `unknown (run update first)` and the
  exit is `0`, so no mail is sent.

### Limits

- A repo that cannot be reached is shown as `unreachable (check its URL)` in the
  output, but the exit stays `0`: an unreachable repo alone sends no mail.
- `check-updates` compares the repositories with the last `update`. Until you run
  `slacker update`, the same mail comes every day.

### Coming from slackpkg

| What you used | With slacker |
|---|---|
| `slackpkg check-updates` in cron, relying on the mail | Replace `slackpkg` with `slacker`; it works the same (see above). |
| A script that tests the exit code (`100` = updates) | Works as is: slacker uses the same `0` / `100`. |
| A script that greps the text (`Updated packages are available`, `ChangeLog`) | Does not work: the text is different. Test the exit code instead. |
| slackpkg+'s `~/.slackpkg/updated-repos.txt` | slacker writes no such file. The repos with updates are the lines that say `updates pending`. |
| A tool that reads `/etc/slackpkg/mirrors` | It keeps checking slackpkg's mirror, not slacker's. |

### Monitoring systems

Anything that can run a command and read its exit code can use `check-updates`
(`100` = updates pending) and `check-restart` (`100` = running programs still use
replaced files; needs root). For example, for a Nagios-style check, `100` maps to
WARNING and `0` to OK.

---

## 5. Applying updates

As root, by hand:

```sh
slacker update
slacker upgrade-all --dry-run     # the plan, with nothing changed
slacker upgrade-all
slacker new-config                # the .new files the upgrade left
slacker check-restart             # programs still using replaced files
slacker status
```

- **Before anything changes**, every plan checks that each package targets this
  Slackware release and architecture (and refuses when one does not), that the
  space it needs fits on each filesystem, and that no package has two records
  in the package database; for those two it asks when something is off.
- **A kernel upgrade** ends with a reminder to check the bootloader and the
  initrd. When DKMS modules are installed, slacker reads `/var/lib/dkms/` and
  lists every module that is not built for the new kernel (with its build log),
  so you can run `dkms status` before rebooting.
- **`new-config`** never replaces the protected config files (below), whatever
  you answer.
- **After the upgrade** a quick check says how many running programs still use
  replaced files; `check-restart` lists them, with the packages they come from.
  Restarting them, or rebooting, is your call.

### Config files that are never replaced

Seven files hold what is unique to each machine (its accounts, its network, its
own start-up and shutdown commands), so `new-config` never replaces them, by
default and in every mode:

```
/etc/passwd
/etc/shadow
/etc/group
/etc/gshadow
/etc/rc.d/rc.inet1.conf
/etc/rc.d/rc.local
/etc/rc.d/rc.local_shutdown
```

- Not by "(O)verwrite all", not in the one-by-one prompt, not with `--yes`, not
  by a glob in `NEWCONFIG_OVERWRITE` (such as `/etc/*`), and not by
  `upgrade-dist`'s "(A)ll new".
- `new-config` flags them as PROTECTED, with the reason, before it offers any
  choice. Their `.new` is left in place for you to merge what you need: by hand,
  or with (M)erge in the one-by-one prompt (the tool in `SLACKER_MERGE`,
  `vimdiff` by default).
- The one way to have one replaced without editing it yourself is to write its
  **exact path** in `NEWCONFIG_OVERWRITE`; a glob never does it.

The list is fixed in slacker; it is not a setting.

### Keeping more files your own

Add any other file you manage yourself to `NEWCONFIG_KEEP` in
`/etc/slacker/slacker.conf`. The key may be repeated on several lines, and its
lines add up; paths or globs of the installed file, **without** `.new` (`*` and
`?` do not cross a `/`):

```
NEWCONFIG_KEEP=/etc/ssh/sshd_config
NEWCONFIG_KEEP=/etc/nginx/*.conf
NEWCONFIG_KEEP=/etc/postfix/main.cf
```

For such a file, `new-config` renames the incoming `.new` to `.new.kept`
without asking: your file stays as it is, and the new version is kept beside it
to compare when you want
(`diff /etc/ssh/sshd_config /etc/ssh/sshd_config.new.kept`). A `.new.kept` no
longer counts as pending.

How it differs from the seven above:

| | the seven protected files | a file in `NEWCONFIG_KEEP` |
|---|---|---|
| your file | never replaced | never replaced |
| the incoming `.new` | stays as `.new`, still pending, until you merge it | renamed to `.new.kept`, no longer pending |
| in `upgrade-dist` | never replaced | never replaced (`NEWCONFIG_KEEP` is the one `NEWCONFIG_*` key it applies) |
| with `--yes` | the `.new` is deleted, your file kept | renamed to `.new.kept` first, so nothing is lost |

When a file matches more than one `NEWCONFIG_*` key, `KEEP` wins over `REMOVE`,
and `REMOVE` over `OVERWRITE`. See [[Configuration]] for the other two keys.

If an upgrade was cut off (power loss, a killed session), `status` shows it
(`Leftovers`, `Incomplete`, `Duplicates`) and `slacker fix-upgrade` finishes it.

---

## 6. Scripts and `--yes`

`-y`/`--yes` answers every question, so nothing waits on standard input (the
build runs a check that the commands that change something stay unattended
under `--yes`). What it answers:

| Question | Without `--yes` | With `--yes` |
|---|---|---|
| `Proceed with ...?` | asks | yes |
| Disk space may not be enough | asks `Continue anyway? [y/N]` | warns and continues |
| More than one record for a package (Duplicates) | asks `Continue anyway?` | continues |
| A package conflicts with an installed one | offers continue / remove it first / abort | continues and leaves the installed package in place; never removes it |
| A package targets another Slackware release, or another architecture | refuses | warns and proceeds, at your own risk |
| `update`: the mirror's PACKAGES.TXT is older than yours | asks `Use the older list anyway?` | keeps yours, and says so |
| `new-config` | asks file by file | keeps every current file and deletes the remaining `.new` files (after the `NEWCONFIG_*` rules) |
| `clean-system` | lets you pick what to keep | removes **everything** it lists |
| `revert-pkg` | lets you pick the version | takes the most recent previous one |
| `fix-upgrade` | lets you pick the package | takes only exactly the installed build; otherwise prints the commands |
| `trust-repo` after a key change | shows old and new fingerprints, asks | pins the new key |

Some checks have **no** override, with or without `--yes`:

- a cached `PACKAGES.TXT` that does not match its `CHECKSUMS.md5`: installs and
  upgrades from that repo are refused (exit `1`, nothing changed);
- a repository with a pinned key whose list is unsigned, or signed in a way that
  cannot be verified: the repository is not used;
- a bad signature, or a key that does not match the pin or `key=`: the
  repository is frozen until you act.

`--dry-run` shows what would happen and changes nothing; the repository
commands (`add-repo`, `del-repo`, `pri-repo`, `add-tag`, `del-tag`, `vet-repo`,
`trust-repo`, `distrust-repo`) also change nothing under it.

### Exit codes

| Code | Meaning |
|---|---|
| `0` | success |
| `1` | an error; also when an argument matches no package (nothing is done) |
| `2` | wrong command line; nothing is done |
| `20` | nothing to do: already installed, nothing newer, no match |
| `50` | `upgrade-all` upgraded slacker itself, together with the rest of the plan. Running the command again is optional, not mandatory. |
| `100` | updates pending (`check-updates`), or programs to restart (`check-restart`) |

### Locking

Commands that change something take an exclusive lock on `/run/slacker.lock`. A
second one exits at once:

```
slacker: error: another slacker is already running (PID 4242); wait for it to finish and try again
```

The kernel holds the lock and drops it when that slacker exits, crashes or is
killed, so it never stays stuck. Read-only commands (`search`, `info`,
`file-search`, `list-repos`, `status`, `check-updates`, `show-changelog`,
`history`, `find-mirror`) take no lock and run as any user.

---

## 7. Many servers

Download once, install everywhere: keep a local copy of the tree and point every
server at it.

1. **A local mirror.** On one machine, keep a copy of `slackware64-current` up to
   date with `rsync` from a mirror, or with alienbob's `mirror-slackware-current.sh`,
   from cron. The copy must keep the layout of the original tree: the paths in
   `PACKAGES.TXT` are relative to its top (`./slackware64/a/...`,
   `./patches/packages/...`). See [What the local tree must contain](#what-the-local-tree-must-contain)
   below.
2. **Point the servers at it.** In `/etc/slacker/mirrors` of each server, the one
   active line is either the shared directory or a web server on your network:

   ```
   file:///srv/mirror/slackware64-current/
   ```
   ```
   http://mirror.lan/slackware64-current/
   ```

   The official repo and its subtrees (`patches`, `extra`, `testing`) are
   written as `mirror` and `mirror/...` in `repos`, so they follow that line.
   `file://` sources never use a proxy. Third-party repositories keep their own
   URLs, unless you mirror them too.
3. **The same configuration everywhere.** `slacker.conf`, `repos`, `blacklist`
   and `mirrors` are plain text: copy them, or manage them with your
   configuration tool. Use the same `key=` on every server, so every one of them
   checks the same fingerprint.
4. **Keys and trust stay per server**, in `/var/lib/slacker` (`STATE_DIR`): each
   server pins and checks keys itself. Do not copy that directory between
   machines; `slacker update gpg` builds it.

### What the local tree must contain

This is what `update` and the package commands read from the tree, taken from
the code. The default `repos` uses four repositories on the mirror: the official
tree at the top (`mirror`) and the subtrees `patches/`, `extra/` and `testing/`
(`mirror/patches`, ...).

At the **top** of the tree:

| File | Needed for | If it is missing |
|---|---|---|
| `PACKAGES.TXT` | the package list of the official repo | `update` fails for that repo |
| `CHECKSUMS.md5` | the md5 of every file; `PACKAGES.TXT` is checked against it | `PACKAGES.TXT` cannot be checked, and installs and downloads from the repo are refused |
| `CHECKSUMS.md5.asc` | the signature of `CHECKSUMS.md5` | with a pinned key the repo is **not used** (an unsigned list is never trusted) |
| `GPG-KEY` | `update gpg`, for the official repo and its subtrees alike | the key cannot be imported or pinned |
| `ChangeLog.txt` | `check-updates` on the official repo, `show-changelog` | `check-updates` compares `CHECKSUMS.md5` instead; `show-changelog` cannot show it |
| `slackware64/MANIFEST.bz2` (or `MANIFEST.bz2` at the top) | `file-search` and the disk space estimate | `file-search` finds nothing in that repo; the estimate falls back to the sizes in `PACKAGES.TXT` |
| every package under `slackware64/` and its `.txz.asc` | installing | a package that is not there cannot be installed; under `VERIFY=all` a missing `.txz.asc` falls back to the checksum |

In **each subtree** you keep (`patches/`, `extra/`, `testing/`): its own
`PACKAGES.TXT`, `CHECKSUMS.md5` and `CHECKSUMS.md5.asc` (and `MANIFEST.bz2`, for
`file-search`), with the same results when one is missing. The subtrees have no
`GPG-KEY` and no `ChangeLog.txt` of their own: slacker reads those from the top.
Their packages are downloaded by the paths their `PACKAGES.TXT` gives, which
start at the top of the tree (`./patches/packages/...`).

`CHECKSUMS.sha256`, `CHECKSUMS.sha512` and `CHECKSUMS.sha512.asc` are read when
they are there and are not needed. Nothing under `source/` is read, and the
official tree is never asked for `.dep` files.

A subtree you do not mirror must also go from `repos` (comment out its line, or
`slacker del-repo NAME`): otherwise every `update` reports it as failed. The
default `repos` has `testing` active.

To check a local tree before pointing the servers at it, use a copy of the
configuration with its own cache and key store, so nothing of yours is touched.
As root:

```sh
cp -a /etc/slacker /tmp/slk-local
printf 'CACHE_DIR=/tmp/slk-local/cache\nSTATE_DIR=/tmp/slk-local/state\n' >> /tmp/slk-local/slacker.conf
vi /tmp/slk-local/mirrors          # the one active line: file:///srv/mirror/slackware64-current/
slacker --config-dir /tmp/slk-local update gpg
slacker --config-dir /tmp/slk-local update
slacker --config-dir /tmp/slk-local status
```

Without the two lines, the copy uses the default `CACHE_DIR` and `STATE_DIR`
(or the ones your `slacker.conf` sets), and the test writes into your real cache
and key store. A repo that `update` reports as failed, or a file it reports as
`not present` (apart from `CHECKSUMS.sha256`, `CHECKSUMS.sha512` and
`CHECKSUMS.sha512.asc`, which most trees do not ship), points at something the
tree is missing.

Credentials for a repository that needs a login go in
`/etc/slacker/credentials.d/` or `credentials.cat`, owned by root and mode
`0600`; see [[Security]].

---

## 8. When something goes wrong

| You see | What it means | What to do |
|---|---|---|
| `another slacker is already running (PID N)` | another command holds the lock | wait for it, or check what PID N is |
| `unknown (run update first)` in `check-updates` | that repo was never updated | `slacker update` |
| `unreachable (check its URL)` | the repo did not answer | check the URL, DNS, the proxy |
| a repo `FROZEN` in `status` or `list-repos` | bad signature, changed or unmatched key, or hostile metadata | read the reason in `status`; see [[Security]] |
| `update` says the mirror's list is older than yours | the mirror is behind, or you switched to an older one | wait, or pick another mirror with `find-mirror` |
| installs from one repo refused, list does not match | the mirror served files from different moments | `slacker update` again later; a repo whose list never matches is broken at the source |
| `Leftovers`, `Incomplete` or `Duplicates` in `status` | an upgrade or install was cut off, or another tool left two records | `slacker fix-upgrade` |

`slacker status` is the first command to run in every case: it checks the whole
setup and ends with the commands to run next, in order.

See also: [[Commands]], [[Configuration]], [[Security]], [[Repositories and Priority]], [[Docker]].
