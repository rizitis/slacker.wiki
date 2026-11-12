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
development branch ships 1.96, which covers it. Find the exact number on your
box with `cargo msrv find` (requires `rustup`).

**slacker-gui** has its own floor: `gtk4` 0.11 and `glib` 0.22 need **Rust
1.92**, so its `rust-version` is `"1.92"`.

---

## Freeze procedure

Run this when you finalise a release against the target Slackware's rustc.

1. **Target toolchain** - confirm you're building with the rustc the target ships:
   ```sh
   rustc --version
   ```
2. **Build and test cleanly** with your real `Cargo.toml`:
   ```sh
   cargo build --release && cargo test
   ```
   For the freshest compatible set, `cargo update` then re-test.
3. **Declare the MSRV** in `[package]`:
   ```toml
   rust-version = "1.89"
   ```
   With it, building on an older rustc stops with a clear message instead of a
   compile error. It does **not** by itself stop `cargo update` from taking a
   crate that needs a newer rustc: for an edition 2021 crate that takes
   `incompatible-rust-versions = "fallback"` under `[resolver]` in
   `.cargo/config.toml`. The committed `Cargo.lock` is what really pins the set.
4. **Lock and verify**:
   ```sh
   cargo build --release --locked
   git add -f Cargo.lock        # slacker is a binary - commit the lock
   ```
5. **Vendor the sources**:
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
- **slacker-gui** is a second crate with its own `Cargo.toml` and `Cargo.lock`
  (gtk4-rs 0.11, libadwaita-rs 0.9, Rust 1.92 or newer). Freeze and vendor it the same way. Unlike
  slacker it links system libraries (GTK4, libadwaita), so it builds only
  against the GTK stack of the release it is built for.
- The danger is one-way: only **newer crates** threaten you, never a newer rustc.
  Lock + vendor → builds with the same or newer toolchain indefinitely.
- **Unfreezing** is deliberate: `cargo update` → `cargo vendor` again → re-test →
  bump slacker's version.
- One snapshot per release: tie `Cargo.lock` and `vendor/` to each git tag.
- The frozen `Cargo.toml` you ship is your own, on the target's rustc - never a
  `Cargo.toml` tweaked for an older rustc.

---

## In one line

Find the minimum rustc with `rustup` + `cargo msrv`, declare it in
`rust-version`, commit `Cargo.lock`, and distribute vendored dependencies - and
slacker builds reproducibly for as long as the target Slackware lives.
