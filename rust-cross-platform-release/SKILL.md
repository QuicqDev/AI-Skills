---
name: rust-cross-platform-release
description: Cross-platform Rust desktop release and packaging workflow for macOS, Windows, and Linux. Use when preparing Rust or Tauri apps for distribution, installer builds, signing/notarization planning, target-specific dependencies, GitHub Actions release matrices, app icons, updater setup, or platform-specific build/debug issues.
---

# Rust Cross-Platform Release

## Overview

Use this skill to prepare Rust desktop apps for real users across macOS, Windows, and Linux. Focus on reproducible builds, platform-specific requirements, signing, and clear release artifacts.

## Release Checklist

1. Identify the app type: plain Rust CLI, native GUI, or Tauri app.
2. Confirm supported platforms and CPU targets.
3. Verify lockfile, versions, app metadata, icons, and bundle identifiers.
4. Run platform-neutral quality checks before platform packaging.
5. Build artifacts on the target OS when possible.
6. Apply signing/notarization policy for the distribution channel.
7. Smoke-test the installed app, not only the compiled binary.

## Platform Notes

- macOS: plan for Developer ID signing and notarization for direct distribution. Check bundle identifier, entitlements, hardened runtime needs, and universal binary requirements.
- Windows: plan for code signing, installer format, VC runtime/static linking expectations, and SmartScreen reputation implications.
- Linux: choose AppImage, Debian, RPM, Snap, Flatpak, or distro package based on audience. Account for WebKit/WebView dependencies for Tauri.

## Tauri Release Defaults

- Inspect `src-tauri/tauri.conf.*` for product name, version, identifier, bundle targets, icons, updater config, and security settings.
- Use `cargo tauri build` or the repo's wrapper script for final packaging.
- Keep sidecars, Python runtimes, and extra resources declared explicitly.
- Test auto-update flows separately from normal installer builds when the app uses the updater plugin.

## CI Matrix Shape

Use the repository's CI provider if present. A reasonable GitHub Actions release matrix includes:

- `macos-latest` for `.app`/`.dmg` and notarization steps.
- `windows-latest` for `.msi`/`.exe` artifacts.
- `ubuntu-latest` for AppImage, Debian, RPM, or other Linux artifacts.

Keep secrets for signing outside the repo. Make unsigned local builds easy for contributors.

## Commands

Typical pre-release checks:

```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
cargo build --workspace --release
```

Typical Tauri packaging:

```bash
cargo tauri build
```

Use platform-specific package commands only after confirming prerequisites and signing requirements.

## Final Response

Report generated artifact paths, platform coverage, and any signing/notarization or platform dependency work still required.
