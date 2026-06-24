---
name: cargo-quality
description: Rust quality workflow for Cargo projects. Use when validating, fixing, reviewing, or setting up Rust formatting, compiler checks, Clippy lints, unit/integration/doc tests, dependency hygiene, feature flags, workspace structure, or CI for Rust crates and Tauri Rust backends.
---

# Cargo Quality Workflow

## Overview

Use this skill to make Rust changes merge-ready. Favor the repo's existing commands, but ensure the basic Cargo quality loop is present and understandable.

## Standard Validation Loop

Run the narrowest useful checks while iterating, then the full relevant suite before finishing:

```bash
cargo fmt --all -- --check
cargo check --workspace --all-targets
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

If the project uses features, test the meaningful combinations:

```bash
cargo check --workspace --all-targets --all-features
cargo test --workspace --all-features
cargo test --workspace --no-default-features
```

Use repo-specific scripts, `just`, `make`, `xtask`, or CI config when present.

## What To Check

- `Cargo.toml`: edition, workspace members, dependency versions, feature defaults, crate type, build script usage.
- `Cargo.lock`: expected for binaries, apps, and Tauri projects; often absent for reusable libraries unless the repo policy keeps it.
- `src/lib.rs` and `src/main.rs`: public API boundaries, module organization, panic paths.
- `tests/`, doctests, and examples: cover observable behavior rather than compiler details.
- CI files: ensure Linux/macOS/Windows jobs match the app's support matrix when the project is cross-platform.

## Lint Policy

- Treat Clippy correctness and suspicious lints as high priority.
- Do not enable the whole `clippy::restriction` group. Add restriction lints individually only when the project has a clear policy.
- Prefer fixing warnings to allowing them. When allowing a lint, scope it tightly and explain why.
- Avoid broad `#[allow(dead_code)]`, `#[allow(unused)]`, and similar suppressions in production code.

## Testing Guidance

- Put pure logic in testable library modules even when the project has a binary or Tauri shell.
- Use unit tests for parsing, state transitions, and small algorithms.
- Use integration tests for CLI/API behavior and file-system boundaries.
- Use doctests for public APIs where an example teaches usage.
- For async Rust, use the runtime already present in the repo, commonly `#[tokio::test]`.

## Dependency Hygiene

- Prefer mature crates that already appear in the repo.
- Avoid adding a dependency for trivial helpers.
- Check default features; disable them when they pull in large or platform-specific stacks unnecessarily.
- For security-sensitive apps, consider `cargo audit`, `cargo deny`, or the repo's existing supply-chain tool if available.

## Final Response

Report the exact commands run and whether they passed. If a check could not run because dependencies or toolchains are missing, state that clearly and name the missing piece.
