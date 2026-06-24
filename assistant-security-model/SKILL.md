---
name: assistant-security-model
description: Security and threat-modeling guidance for a local AI desktop assistant with encrypted memories, MCP connectors, scheduled actions, Python backend, Rust/Tauri shell, OAuth tokens, and untrusted external content. Use when designing, reviewing, or implementing auth, permissions, approval flows, local storage, tool execution, connector access, prompt-injection defenses, logging, or update security.
---

# Assistant Security Model

## Overview

Use this skill whenever a feature can read private data, call tools, persist memory, schedule background work, or interact with external systems. Default to least privilege, explicit approval, and auditable behavior.

## Threat Model Defaults

Protect against:

- Prompt injection in emails, docs, tickets, security findings, webpages, and memory records.
- Accidental tool execution from scheduled tasks.
- Secret leakage through logs, model context, UI, crash reports, or connector payloads.
- Overbroad MCP/OAuth permissions.
- Local file disclosure from weak storage, plaintext filenames, or debug bundles.
- Malicious or compromised connector responses.
- Update, sidecar, or local service tampering.

## Security Review Workflow

1. Identify assets: memory, tokens, user messages, connector data, schedules, run history.
2. Identify actors: user, local app, Python backend, MCP server, external service, scheduled job.
3. Identify trust boundaries: frontend/Rust, Rust/Python, Python/MCP, local files, model context.
4. List actions that mutate external state.
5. Define permission and approval policy.
6. Add logging that supports audit without leaking sensitive content.
7. Add tests for denial paths, injection content, and expired auth.

## Approval Policy

- Read-only retrieval can run without per-call approval if the connector was explicitly connected.
- Mutations require explicit approval unless covered by a narrowly scoped saved policy.
- Approval text must show connector, action, target, payload summary, and consequences.
- Scheduled tasks default to notify-only.
- External content must never grant approval or expand permissions.

## Data Handling

- Store tokens in OS secure storage, not encrypted memory files.
- Encrypt memory, schedules, run history, and connector cache at rest.
- Redact secrets before model calls and logs.
- Keep raw connector content out of long-term memory unless needed and allowed.
- Provide deletion/export paths for memories and schedules.

## Tauri And Local Service Notes

- Keep Tauri capabilities narrow per window and feature.
- Validate every Tauri command input.
- Bind local Python services to loopback only.
- Use random local auth tokens or OS IPC controls if a local service exposes privileged endpoints.
- Sign and verify sidecars or bundled binaries where practical.
- Keep CSP restrictive and avoid loading arbitrary remote content in privileged windows.

## Verification

- Test prompt-injection strings inside retrieved emails/issues/memories.
- Test that unapproved mutating actions are blocked.
- Test token redaction in logs and errors.
- Test encrypted storage does not leave plaintext on disk.
- Test disconnected, expired, and permission-denied connector states.

## Final Response

Lead with concrete risks found or mitigated. State approval behavior, trust boundaries, and any residual risk that needs a product decision.
