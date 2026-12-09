# Building and Releasing

This page is for packaging slacker for a distribution so the build stays
**reproducible for the life of the target Slackware**, regardless of what
crates.io does later.

---

## What actually breaks (and what doesn't)

Your own code never breaks on its own - Rust guarantees backwards compatibility,
so a **newer** rustc builds old code fine. The danger is one thing only: the open
version ranges in `Cargo.toml` (`regex = "1"`, `clap = "4"`, …) mean "take
whatever is newest." One day a newer crate either raises its minimum rustc or
changes its API, and a build that pulls "the newest" fails.

The fix is three things together:

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#161b22','primaryBorderColor':'#1f6feb','primaryTextColor':'#e6edf3','lineColor':'#6e7781','fontFamily':'monospace'}}}%%
flowchart LR
  A["pin<br/>Cargo.lock committed"]:::blue --> B["vendor<br/>cargo vendor"]:::green
  B --> C["declare<br/>rust-version"]:::grey
  classDef grey fill:#0d1117,stroke:#6e7781,color:#8b949e;
  classDef blue fill:#0d1117,stroke:#1f6feb,color:#e6edf3;
  classDef green fill:#0d1117,stroke:#2ea043,color:#e6edf3;
```

---

## The MSRV is 1.89

slacker's crate is **edition 2021**, but its dependencies set the floor. The
highest is `rusqlite` 0.42, which needs **Rust 1.89** (it was taken for the
SQLite fix in RUSTSEC-2026-0459). Below it, the `icu_*` crates (via `ureq` ->
`url` -> `idna`) need 1.88 and `clap` 1.85. So `rust-version = "1.89"`. The
rustc of the development branch is newer, so it is not a concern there.

**slacker-gui** and **slacker-flatpak** have their own floor: `gtk4` 0.11 and
`glib` 0.22 need **Rust 1.92**, so their `rust-version` is `"1.92"`.

The floor moves when a dependency does. After **every** `cargo update`, run:

```sh
scripts/check-msrv.sh
```

For slacker-cli, slacker-gui and slacker-flatpak it prints the highest
`rust-version` the locked crates declare, and fails when it is above ours. It
only reads. `cargo msrv find` (needs `rustup`) finds the exact number if you
have to raise it.

---

## Updating dependencies

- **When `cargo audit` reports something:** update only that crate,
  `cargo update -p <crate>` (`-p <crate>@<old-version>` when two versions are in
  the tree). This is the safe choice close to a release: only what is needed
  changes, and you know exactly what came in.
- **Once at the start of a development cycle** (never on release day): a full
  `cargo update`, so the dependencies do not fall behind and a breakage shows up
  with time to fix it.

Either way, then:

```sh
cargo build --release --locked && cargo test --release --locked && cargo audit
scripts/check-msrv.sh
```

`cargo update` only moves within the ranges in `Cargo.toml`. Its "N unchanged
dependencies behind latest" note means newer versions exist outside them, usually
a new major version; `cargo update --verbose` names them. Moving to one is a
change to `Cargo.toml` and often to the code, decided on its own, not as part of
an update.

---

## Security fixes in a frozen release

Once slacker ships frozen in a stable Slackware, a security advisory is handled
like a Slackware patch: a patch release with that fix and nothing else, the same
behaviour, output and exit codes. Read the RUSTSEC advisory first; it names the
fixed versions. Then:

1. **A fix exists within the current range** (e.g. a 2.x release of `ureq`):
   `cargo update -p <crate>`, rebuild, test, audit. No code change.
2. **The advisory does not reach slacker** (a feature it does not enable, an API it
   does not call): record that, with the reason, as an ignore in `audit.toml`.
   Only after reading the advisory, never to silence the tool.
3. **Fixed only in a new major version:** port the code that uses the crate. For
   `ureq` that is `src/download.rs` alone, because all network access goes
   through it; the behaviours to check again are listed in `ARCHITECTURE.md`
   ("All network access goes through `download.rs`").

---

## The SlackBuilds

All of them fetch crates online (except the vendor one) and build with
`--locked`, through `cargo auditable` when that is installed (it embeds the
dependency list in the binary), and run the tests.

- **`slacker-master.SlackBuild`** (repository root) is the development build of
  everything: slacker-cli, slacker-gui and slacker-flatpak in one `slacker`
  package (`GUI=no` / `FLATPAK=no` leave a part out). It asks before it starts,
  runs `scripts/check-msrv.sh`, the tests and the three `contrib/` checks, then
  `sbopkglint`, `cargo audit bin` on the binaries, and signs the package with
  gpg and minisign as the login user. It is not put in any source tarball.
- **`slacker.SlackBuild`** (repository root) is the one in
  `slacker-VERSION-source.tar.gz`: the `slacker` package with slacker-cli and
  slacker-gui (`GUI=no` leaves the GUI out). It runs the tests and the three
  `contrib/` checks; no prompt, no audit, no signing.
- **`scripts/slacker-cli.SlackBuild`**, **`scripts/slacker-gui.SlackBuild`**
  and **`scripts/slacker-flatpak.SlackBuild`** go into their own tarballs and
  build the `slacker-cli`, `slacker-gui` and `slacker-flatpak` packages.
- **`scripts/slacker-vendor.SlackBuild`** is the offline build from vendored
  sources. `scripts/make_vendor.sh` first makes the vendor tarballs for
  slacker-cli, slacker-gui and slacker-flatpak into `vendors/` (and the whole
  `vendors/` as one tarball with its md5); the SlackBuild then builds all three
  with no network. It asks whether the network is on, only to verify the vendored crates
  (`scripts/slacker-vendor-verify.py`); off skips that check. See
  `scripts/README`.

The source tarballs come from `scripts/make-source.sh`, run as a normal user:
it makes `slacker-VERSION-source.tar.gz`, then runs `scripts/split-source.sh`
for the `slacker-cli`, `slacker-gui` and `slacker-flatpak` ones, each in `/tmp`
with its `.md5` and minisign signatures.

---

## Freeze procedure

Run this when you finalise a release against the target Slackware's rustc.

1. **Target toolchain** - confirm you're building with the rustc the target ships:
   ```sh
   rustc --version
   ```
2. **Build and test cleanly** with your real `Cargo.toml`:
   ```sh
   cargo build --release --locked && cargo test --release --locked
   scripts/check-msrv.sh
   ```
3. **Declare the MSRV** in `[package]`:
   ```toml
   rust-version = "1.89"
   ```
   With it, building on an older rustc stops with a clear message instead of a
   compile error. It does **not** by itself stop `cargo update` from taking a
   crate that needs a newer rustc: for an edition 2021 crate that takes
   `incompatible-rust-versions = "fallback"` under `[resolver]` in
   `.cargo/config.toml` (cargo 1.84 or newer). The committed `Cargo.lock` is what
   really pins the set.
4. **Lock and verify**:
   ```sh
   cargo build --release --locked
   git add -f Cargo.lock        # slacker is a binary - commit the lock
   cargo audit
   ```
5. **Vendor the sources** (`scripts/make_vendor.sh` does this for all three crates), or
   by hand:
   ```sh
   cargo vendor vendor/
   ```
   Save the printed block into `.cargo/config.toml`:
   ```toml
   [source.crates-io]
   replace-with = "vendored-sources"
   [source.vendored-sources]
   directory = "vendor"
   ```
6. **Confirm it builds offline**:
   ```sh
   cargo build --release --offline --locked
   ```
7. **Package** two tarballs tied to the git tag: the source (+ `Cargo.lock` +
   `.cargo/config.toml`) and the `vendor/` directory.
8. **SlackBuild** unpacks both side by side and builds with no network:
   ```sh
   cargo build --release --offline --locked
   ```

---

## Tips and pitfalls

- **No OpenSSL or SQLite to link.** TLS is `rustls` (via `ureq`'s `tls`
  feature), pure-Rust and vendored with everything else - there is no
  `native-tls`/system OpenSSL dependency. SQLite comes from `rusqlite`'s `bundled`
  feature: its C source is vendored with the crate and compiled in, so the build
  needs a C compiler but the shipped binary links **no system `libsqlite3`**.
  `readelf -d` on the binary shows only libc, libm and libgcc_s; check it after a
  dependency change.
- **slacker-gui** and **slacker-flatpak** are separate crates, each with its own
  `Cargo.toml` and `Cargo.lock` (gtk4-rs 0.11, libadwaita-rs 0.9, Rust 1.92 or
  newer). Freeze and vendor each the same way. Unlike slacker they link system
  libraries (GTK4, libadwaita), so they build only against the GTK stack of the
  release they are built for.
- The danger is one-way: only **newer crates** threaten you, never a newer rustc.
  Lock + vendor → builds with the same or newer toolchain indefinitely.
- **Unfreezing** is deliberate: `cargo update` → `cargo vendor` again → re-test →
  bump slacker's version.
- One snapshot per release: tie `Cargo.lock` and `vendor/` to each git tag.
- The frozen `Cargo.toml` you ship is your own, on the target's rustc - never a
  `Cargo.toml` tweaked for an older rustc.

---

## In one line

Find the minimum rustc with `scripts/check-msrv.sh` (and `cargo msrv` when it
moves), declare it in `rust-version`, commit `Cargo.lock`, and distribute
vendored dependencies - and slacker builds reproducibly for as long as the
target Slackware lives.
