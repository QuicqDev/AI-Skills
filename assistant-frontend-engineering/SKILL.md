---
name: assistant-frontend-engineering
description: Frontend engineering guidance for a desktop AI assistant UI. Use when implementing or reviewing chat streaming, floating window state, command palettes, memory and scheduler screens, connector status, optimistic updates, error states, accessibility, frontend-backend contracts, state management, or Tauri frontend integration.
---

# Assistant Frontend Engineering

## Overview

Use this skill to build frontend features that are resilient under streaming, background work, connector failures, and small desktop windows. Prefer explicit state machines over scattered booleans.

## State Boundaries

- Keep server-owned state on the backend: memories, schedules, connector auth, run history, tool approvals.
- Keep UI-only state local: open panels, draft input, selected tab, hover/focus, temporary filters.
- Cache backend state through the repo's existing query/store layer; invalidate after mutations.
- Model long-running actions with explicit statuses: idle, pending, streaming, succeeded, failed, cancelled.

## Chat Workflow

- Support streaming tokens, stop/cancel, retry from turn, copy answer, and inspect sources.
- Preserve user draft text during backend failures.
- Render tool calls and memory retrieval as understandable progress events.
- Treat external connector content as untrusted display content; escape by default.
- Keep scroll behavior predictable: auto-scroll only when the user is already near the bottom.

## Scheduler And Connector UI

- Reflect backend truth for enabled, paused, running, failed, and auth-expired states.
- Show last run and next run with timezone.
- Use explicit mutation flows for connect, disconnect, pause, resume, delete, and approve action.
- Never hide permission scope in a tooltip only; permissions must be visible in the main flow.

## Accessibility And Input

- Ensure all commands are reachable by keyboard.
- Use semantic controls instead of click-only divs.
- Maintain visible focus and logical tab order in the floating window.
- Announce streaming completion, errors, and background task results where the framework supports it.
- Respect reduced motion and system theme where appropriate.

## Verification

- Test empty, loading, streaming, success, error, cancelled, offline, and auth-expired states.
- Use component tests for state transitions and contract parsing.
- Use end-to-end tests for summon, chat, approval, scheduler edit, and connector disconnect flows when the app harness supports it.
- Run type checks, linting, and the repo's frontend test suite.

## Final Response

Report the state model, contract changes, UI states tested, and any backend assumptions.
