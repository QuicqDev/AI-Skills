---
name: rust-onboarding
description: Beginner-focused Rust development guidance for users or teams that do not yet know Rust. Use when explaining, writing, reviewing, or refactoring Rust code where ownership, borrowing, lifetimes, traits, error handling, modules, Cargo basics, or idiomatic Rust choices need to be taught while implementing the task.
---

# Rust Onboarding

## Overview

Use this skill to make Rust work understandable for a beginner while still shipping correct, idiomatic code. Prefer small examples, concrete explanations, and compiler-guided iteration over abstract language lectures.

## Workflow

1. Identify the user's Rust level from the prompt and surrounding code. If they are new to Rust, explain only the concepts needed for the current change.
2. Inspect `Cargo.toml`, module layout, existing crates, edition, lints, and test style before proposing code.
3. Implement in small pieces. Let Rust's type system and compiler errors guide the next step.
4. Explain ownership and borrowing at the point where they affect the design, not as a standalone tutorial.
5. Verify with `cargo fmt`, `cargo check`, and relevant tests. Use `cargo clippy` when the change is more than trivial.

## Beginner-Friendly Rust Defaults

- Prefer explicit, readable types in examples until the pattern is clear; then simplify.
- Return `Result<T, E>` for fallible operations. Avoid `unwrap()` and `expect()` outside tests, prototypes, and deliberate crash-at-startup validation.
- Use `thiserror` for library/domain errors and `anyhow` for application-level command paths when the repo already uses them or the boundary is clearly app-only.
- Prefer borrowing (`&T`, `&str`, slices) for read-only inputs and ownership (`T`, `String`, `Vec<T>`) when storing, spawning, or transferring data.
- Prefer `Option` over sentinel values and `Result` over boolean success flags.
- Keep structs and enums close to domain concepts. Use `enum` for finite states instead of strings.
- Keep `unsafe` out of beginner-facing code unless the task explicitly requires FFI or low-level platform integration; isolate and document every `unsafe` block.

## Explanation Style

- When introducing a concept, tie it to the exact code being changed: "this borrows the value so the caller can keep using it."
- Translate compiler diagnostics into action: identify the owned value, the borrow, and the lifetime boundary.
- Give "why this shape" notes for signatures, trait bounds, `async` choices, and error types.
- Avoid unnecessary jargon. If a term is required, define it once and continue with code.

## Common Patterns

```rust
fn parse_count(input: &str) -> Result<u32, std::num::ParseIntError> {
    input.trim().parse::<u32>()
}
```

Use this form to teach fallibility: the caller must handle success and failure.

```rust
#[derive(Debug, Clone, PartialEq, Eq)]
pub enum AppMode {
    Local,
    Connected { endpoint: String },
}
```

Use enums for state that would otherwise become fragile strings or boolean combinations.

## Final Response

End with what changed, what was verified, and one or two beginner-friendly notes about Rust concepts that mattered in the implementation.
