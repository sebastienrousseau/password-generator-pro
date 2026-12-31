# Changelog

Notable changes to `password-generator-pro`. Earlier releases are described on
the [GitHub releases page](https://github.com/sebastienrousseau/password-generator-pro/releases).

## [0.0.10] - Unreleased

### Security

- **ws 8.23.4, minimatch 11.0.22, postcss-selector-parser 7.2.1,
  semver 7.8.6** (GHSA-rx28-c24h-x234, GHSA-w7p6-25gg-jppr,
  GHSA-8862-65x6-997w, GHSA-25qv-j4h4-x525, GHSA-3924-r96c-gp9w,
  GHSA-49wm-jrhm-7jr8, GHSA-2mvf-44v5-7m6v, GHSA-x3pc-7mcg-p4r2,
  GHSA-67xj-gfww-g738, GHSA-rfgr-cjwv-66j6). All four are development
  tools.
- **rustix 1.1.6, tokio 1.53.4** (RUSTSEC-2026-0486, RUSTSEC-2026-0386),
  and new releases of serde, chacha20, clipboard-win and
  pin-project-lite in the place of yanked ones.
- **Still open**: minimatch GHSA-p9q2-3w37-w9wr and GHSA-69rp-mmxg-f33g.
  Their fix, 11.0.25, is younger than seven days. tao 0.35.3
  (RUSTSEC-2026-0717, fixed in 0.37.2) moves when Tauri does.

### Fixed

- **A push no longer changes a release**: the build workflow uploaded
  its files to the release on every push, and so replaced those of the
  public 0.0.7 release. It now publishes for a version tag only.

### Changed

- The workflows ask GitHub for read access only, except the job that
  uploads to a release.
- tauri-action 1 and the shared Node workflow of pipelines 0.0.8.

## [0.0.9] - Unreleased

### Security

- **Dev tooling advisories cleared**: vitest 4.1.11 and patched pins
  for brace-expansion, devalue, source-map-js and
  postcss-selector-parser close the 14 open npm Dependabot alerts.
  `pnpm audit` goes from 22 findings to 1 (braces, which has no
  patched release yet).
- **cookie 0.18.3, url 2.5.9** (GHSA-8wcq-xq25-7fhm, RUSTSEC-2026-0592),
  moved in Cargo.lock; both come in through tauri.
- **cross-spawn 7.1.2, minimatch 11.0.9, ws 8.23.1**
  (GHSA-m6qr-m48x-3xhh, GHSA-ghv9-86vm-4v8m, GHSA-w3gc-668g-rf8f,
  GHSA-cf2h-pxjq-68xw, GHSA-c859-jr93-m5j4, GHSA-37g9-w4hg-h9qr). The pnpm overrides now floor each above its
  advisory. minimatch GHSA-3924-r96c-gp9w (low, fixed in 11.0.10) waits
  for 11.0.10 to clear the seven-day release-age cooldown.
- **serde_json 1.0.157** (RUSTSEC-2026-0649, RUSTSEC-2026-0650,
  RUSTSEC-2026-0659), moved in Cargo.lock; it comes in through tauri,
  and the three advisories failed `cargo audit`.
- **Still open**: glib 0.18.5 (GHSA-wrw7-89jp-8q8g, fixed in 0.20). It
  comes from gtk 0.18, which every current Tauri 2 release requires on
  Linux, so it moves when Tauri does.

### Changed

- **Shared CI pinned by commit SHA**: the `sebastienrousseau/pipelines`
  workflows are called at the v0.0.6 commit instead of `@main`, so a
  push to pipelines no longer changes this repository's CI without
  review; Dependabot moves the pin.
- **Breaking: the MSRV is now Rust 1.89** (was 1.77), one floor shared
  with the maintainer's other Rust crates. The code itself needs 1.77.
