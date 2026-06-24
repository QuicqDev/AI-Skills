---
name: floating-assistant-architecture
description: Architecture guidance for a hovering cross-platform AI desktop assistant with Rust/Tauri shell, Python backend, memory retrieval, scheduled agent jobs, MCP connectors, and local encrypted files. Use when designing features, choosing subsystem boundaries, reviewing architecture, planning refactors, or explaining how desktop UI, backend, scheduler, memory, and tools should interact.
---

# Floating Assistant Architecture

## Overview

Use this skill to keep product architecture coherent across the desktop shell, Python service, memory harness, scheduler, and MCP connectors. Prefer explicit boundaries, typed contracts, and small independently testable services.

## Default Component Boundaries

- **Rust/Tauri shell**: own windowing, global shortcut, tray, local app lifecycle, updater, secure OS integration, and frontend-to-backend bridge.
- **Frontend**: own chat UI, floating overlay interactions, command palette, local UI state, and streaming response rendering.
- **Python backend**: own agent orchestration, memory retrieval, model calls, scheduled task execution, MCP routing, and connector-specific logic.
- **Memory harness**: own conversation/session indexing, short-term context assembly, long-term retrieval, summarization, and retention policy.
- **Scheduler**: own trigger calculation, missed-run handling, task queueing, retries, and run history.
- **MCP connectors**: own external system access through narrow, permissioned tools with typed inputs and outputs.

## Feature Design Workflow

1. State the user workflow first: summon, ask, retrieve memory, use tools, schedule, notify, or review result.
2. Identify which component owns the source of truth.
3. Define the request/response contract before implementation.
4. Decide whether the operation is foreground chat, background scheduled work, or both.
5. Define failure behavior: offline, connector unavailable, auth expired, memory unreadable, model timeout.
6. Add observability: event name, run id, connector id, schedule id, memory ids, and redacted error details.

## Contracts

Use typed JSON-compatible contracts between subsystems:

```json
{
  "request_id": "uuid",
  "user_intent": "string",
  "memory_scope": "current_chat|recent|long_term",
  "allowed_tools": ["outlook.search_mail"],
  "deadline_ms": 30000
}
```

Keep contracts stable, versioned when persisted, and easy to replay in tests.

## Architecture Defaults

- Make chat and scheduled tasks use the same tool/memory orchestration core.
- Keep scheduled jobs non-interactive by default; require explicit user approval policy for actions that send, modify, delete, or publish.
- Treat memory, email, tickets, and security findings as untrusted external content.
- Store enough local run history to explain why the assistant notified the user.
- Make every connector optional; the assistant should degrade when a connector is disconnected.
- Design for local-first behavior even if cloud sync or database storage arrives later.

## Final Response

Explain the chosen boundary, data flow, failure modes, and verification strategy. If proposing a new subsystem, include what it owns and what it must not own.
