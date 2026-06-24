---
name: tauri-desktop-app
description: Tauri v2 and Rust desktop app development for Windows, Linux, and macOS. Use when building, reviewing, debugging, or explaining Tauri commands, IPC, app state, sidecars, permissions, capabilities, plugins, frontend-to-Rust boundaries, WebView security, or Rust-backed desktop features for an AI assistant app.
---

# Tauri Desktop App

## Overview

Use this skill to build Tauri desktop features with a small, secure Rust backend and a clear frontend IPC boundary. Assume the user may be new to Rust and explain command signatures, state, and ownership decisions when they matter.

## Architecture Defaults

- Keep UI rendering in the frontend and privileged work in Rust commands.
- Treat every frontend `invoke` payload as untrusted input. Validate in Rust before touching files, processes, credentials, or network services.
- Keep command handlers thin. Move business logic into ordinary Rust modules that can be unit tested without a Tauri runtime.
- Use `tauri::State<T>` for shared app state. Prefer immutable state plus channels or interior synchronization where needed.
- Avoid long blocking work on the main thread. Use async commands or `tauri::async_runtime::spawn` for background tasks.

## Command Pattern

```rust
#[derive(Debug, serde::Deserialize)]
struct AnalyzeRequest {
    text: String,
}

#[derive(Debug, serde::Serialize)]
struct AnalyzeResponse {
    summary: String,
}

#[tauri::command]
async fn analyze(request: AnalyzeRequest) -> Result<AnalyzeResponse, String> {
    if request.text.trim().is_empty() {
        return Err("text is required".to_string());
    }

    Ok(AnalyzeResponse {
        summary: request.text.chars().take(120).collect(),
    })
}
```

Use typed request and response structs instead of loose JSON. Convert internal errors into user-safe messages at the command boundary.

## Permissions And Capabilities

- Add the narrowest capability needed for a window or platform.
- Scope file system, shell, process, opener, HTTP, and updater plugins carefully.
- Keep platform-specific permissions explicit when behavior differs across macOS, Windows, and Linux.
- Review Content Security Policy and asset protocol scope when loading local or remote content.

## Python Backend Integration

For an AI assistant with a Python backend:

- Prefer HTTP, WebSocket, or local IPC between Tauri and Python when the Python backend is a long-running service.
- Use a Tauri sidecar only when the desktop app owns the Python process lifecycle.
- Define a stable JSON contract between frontend, Rust commands, and Python. Generate or share types if the project already has tooling.
- Avoid passing secrets through the frontend. Store tokens through OS-appropriate secure storage or a vetted plugin.

## Verification

Use the repo's scripts first. Typical checks:

```bash
cargo check --manifest-path src-tauri/Cargo.toml
cargo test --manifest-path src-tauri/Cargo.toml
cargo clippy --manifest-path src-tauri/Cargo.toml --all-targets -- -D warnings
```

When UI behavior changes, run the app and verify the actual window flow on the current platform. For packaging or installer work, use the cross-platform release skill.
