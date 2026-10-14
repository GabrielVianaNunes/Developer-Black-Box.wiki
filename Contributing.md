# Contributing

[Português (Brasil)](PT-Contribuindo) · [Home](Home)

The code is public for study and noncommercial use under the [PolyForm Noncommercial 1.0.0](https://github.com/GabrielVianaNunes/Developer-Black-Box/blob/main/LICENSE)
license. Suggestions and bug reports are welcome as [issues](https://github.com/GabrielVianaNunes/Developer-Black-Box/issues).

## Rules that always apply

1. **Privacy first.** No free-text field in the event model, and every event goes through the Privacy Guard. A change that records
   something new needs a stated privacy review.
2. **Synthetic data only**, in tests, fixtures, screenshots, issues and pull requests. The repository is public. `npm run check:repo`
   rejects sensitive files, secrets and fixtures that look like real data (computer or user names, emails, MAC addresses, serial numbers).
3. **Git Flow**, exactly:
   - `feature/*` and `bugfix/*` branch from `develop` and go back to it by **pull request**; the **Tests** check is required.
   - `release/x.y.z` branches from `develop` and goes to `main` by pull request; then the tag `vX.Y.Z`, then a back-merge to `develop`.
   - `hotfix/*` branches from `main`.
   - Nobody pushes directly to `develop` or `main`. A branch is deleted only after its pull request is merged.
4. **Releases are decided and published only by the maintainer.** They are built by CI from a tagged commit and signed by the maintainer.

## Build

Requirements: Windows 11, [Rust](https://rustup.rs) with the Visual Studio Build Tools (C++), Node 22+ and WebView2 (included in Windows 11).

```bash
npm install
npx tauri build                       # installer in target/release/bundle/nsis/
npm run build && cargo build -p bb-app --release --features tauri/custom-protocol   # executable only
```

## Test

```bash
cargo fmt --all -- --check         # formatting (rustfmt.toml: 140 columns); `cargo fmt --all` fixes it
cargo test --workspace --locked    # all Rust tests, including tests/privacy/
npm test                           # repository safety scripts, i18n, README and guide checks
npm run check:repo                 # no sensitive files tracked + secret scanner + fixture hygiene
npm run build && npm run test:ui   # interface tests in a real browser with a simulated backend
node scripts/version.mjs check     # every file agrees on the version
```

- The privacy tests use **synthetic data only** and cover, among other things: manual pause, resume that respects the Guard, excluded
  apps, temporary authorizations, encryption on disk, export with re-filtering, crash recovery and the absence of network libraries in
  the core.
- For machine health there are synthetic fixtures in `tests/fixtures/health/`, one for every rule of the fixed event list.
- A good habit: after writing a rule, **break it on purpose** and confirm a test fails. A test that does not catch the break is a weak
  test.

## Text, languages and docs

- Every user-facing text exists in **English and Brazilian Portuguese** (`src/i18n/en.ts` and `pt-BR.ts`); a test requires the same keys.
- Update the [CHANGELOG](https://github.com/GabrielVianaNunes/Developer-Black-Box/blob/main/CHANGELOG.md) (`## [Unreleased]`) and the README
  (EN and PT) when the user can see the change. A change the user notices gets a step in the "What's new" content for its version.
- Code identifiers and test names are in English; comments explain *why*.

## Layout

```
crates/bb-core       events, state machine, Privacy Guard and test-mode authorizations
crates/bb-recorder   encrypted segment recording, hash chain, retention, recovery
crates/bb-collector  processes, metrics, Windows context, Event Log, health sources, start with Windows
crates/bb-store      SQLite (incidents, notes, settings) with sensitive fields encrypted
crates/bb-query      read-only queries and re-filtered export
crates/bb-engine     collection cycle, incidents, settings, export and space limits
crates/bb-update     optional update check (the only network code, via Windows WinHTTP)
crates/bb-tray       icon, texts and tray menu rules
src-tauri            Tauri application (tray, window and commands)
src                  React + TypeScript interface (src/i18n: English and Portuguese)
tests/privacy        privacy and security tests (synthetic data)
scripts              repository safety checks, version and space tools
```

## Disk space of the project

The Rust `target` folder is rebuildable and can grow by tens of GB. Use `npm run space` to see sizes and `npm run clean` to remove
`target`, `dist` and old graph backups. `npm run build` removes `target` by itself when it passes 8 GB (`BB_TARGET_LIMIT_GB` changes the
limit).

## Pull request checklist

- [ ] Git Flow followed; the PR references the issue (`Closes #N`).
- [ ] Tests added (and the rule broken on purpose to prove they catch it).
- [ ] Texts in both languages; README and CHANGELOG updated when visible.
- [ ] Only synthetic data; `npm run check:repo` passes.
- [ ] A short note on **privacy and security** in the description, and what could **not** be verified.
