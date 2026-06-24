---
name: modular-codebase-practices
description: Codebase modularity guidance for avoiding bloat and reusing modules across Rust, Python, frontend, Tauri, memory, scheduler, and MCP connector code. Use when implementing features, refactoring, reviewing architecture, extracting shared logic, deciding module boundaries, preventing duplicate abstractions, or keeping changes small and maintainable.
---

# Modular Codebase Practices

## Overview

Use this skill to keep the assistant codebase small, modular, and easy to change. Prefer reusing existing modules and extending local patterns before introducing new frameworks, layers, or abstractions.

## Before Coding

1. Locate the existing owner of the behavior.
2. Search for similar models, services, hooks, commands, tools, tests, and error types.
3. Identify the smallest boundary that can own the change.
4. Reuse existing dependency injection, config, logging, and test fixture patterns.
5. Add a new abstraction only when it removes concrete duplication or clarifies ownership.

## Boundary Rules

- Domain logic should not depend on UI frameworks, HTTP transport, Tauri commands, or raw MCP clients.
- API/command handlers should validate and delegate, not contain business logic.
- Storage adapters should hide file/database details behind narrow interfaces.
- Connectors should expose typed capabilities, not leak provider SDK objects into the app.
- Scheduler code should orchestrate runs, not duplicate agent or connector logic.
- Frontend components should separate rendering from backend data fetching when the framework supports it.

## Anti-Bloat Checks

- Do not create a generic service for one call site unless a second real use is imminent and clear.
- Do not add global state when request-scoped or component-scoped state works.
- Do not duplicate type definitions across Python, Rust, and frontend without a contract strategy.
- Do not add a new dependency for small helpers already provided by the standard library or existing packages.
- Do not mix refactors with feature work unless the refactor is needed to make the feature safe.

## Reuse Patterns

- Extract pure functions before extracting classes/services.
- Keep data contracts versioned and close to the boundary they cross.
- Centralize error mapping per boundary, not per caller.
- Put shared test fixtures near the module they exercise.
- Prefer composition over inheritance and plugin registries over condition-heavy switch blocks when connectors grow.

## Final Response

State what was reused, what new module was added if any, why the boundary is right, and what duplication remains intentionally.
