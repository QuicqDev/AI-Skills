---
name: python-backend-service
description: Python backend service guidance for a local AI assistant backend. Use when implementing or reviewing FastAPI/async APIs, streaming responses, local server lifecycle, request schemas, background workers, connector gateways, memory endpoints, scheduler endpoints, structured logging, retries, tests, or Rust/Tauri-to-Python contracts.
---

# Python Backend Service

## Overview

Use this skill to build the Python backend as a small, typed service with clear contracts to the desktop shell and frontend. Keep transport concerns separate from agent logic.

## Service Boundaries

- API layer: validation, auth/local caller checks, streaming transport, error mapping.
- Application layer: chat orchestration, memory retrieval, scheduler operations, connector routing.
- Infrastructure layer: file storage, encryption adapter, HTTP clients, MCP clients, model clients.
- Domain models: typed request/response objects shared by API, tests, and agent runtime.

## API Defaults

- Use typed schemas for every request and response.
- Stream chat through SSE, WebSocket, or the repo's existing protocol; include event types, ids, and terminal events.
- Add request ids and propagate them through logs, tool calls, and scheduled runs.
- Return structured errors with stable codes.
- Bind local-only services to loopback and use a local auth token or OS IPC protection when privileged.

## Async And Reliability

- Use async clients for model calls, MCP calls, and connector APIs.
- Set timeouts at every external boundary.
- Use bounded retries only for transient failures.
- Avoid blocking the event loop with file IO, crypto, CPU-heavy summarization, or subprocess waits.
- Gracefully handle app sleep, backend restart, cancelled chat streams, and client disconnect.

## Testing

- Unit-test services with fake model, fake memory, fake connector, and fake scheduler adapters.
- Contract-test API schemas and streaming event sequences.
- Integration-test local startup/shutdown and health checks.
- Test auth expired, connector timeout, corrupt memory file, cancellation, and partial stream failure.

## Final Response

State which layer changed, the API contract, failure behavior, and tests run.
