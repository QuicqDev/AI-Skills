---
name: assistant-memory-system
description: Memory-system design for AI assistants with short-term conversation memory, long-term encrypted local memories, retrieval harnesses, summarization, pruning, consent, and grounding. Use when implementing, reviewing, or explaining memory capture, file layout, ranking, context assembly, retention, deletion, or chat-over-memory behavior.
---

# Assistant Memory System

## Overview

Use this skill to build memory that is useful, explainable, private, and easy to migrate. Treat memory as product-critical state, not just prompt text.

## Memory Types

- **Working context**: current user message, recent turns, active task state.
- **Short-term memory**: recent conversations and temporary facts that help the current session.
- **Long-term memory**: durable user preferences, project facts, recurring tasks, and explicit notes.
- **Connector memory**: references to external items such as mail, issues, docs, or security findings; store identifiers and summaries, not unnecessary raw copies.
- **Scheduler memory**: task definitions, last run summaries, next run, failures, and notification decisions.

## Retrieval Workflow

1. Parse user intent and identify memory scope.
2. Retrieve recent turns and candidate long-term memories.
3. Rank by relevance, recency, source reliability, and explicit user pinning.
4. Assemble context with citations or memory ids.
5. Keep irrelevant memories out of the prompt.
6. After the response, decide whether anything should be remembered, updated, forgotten, or summarized.

## Memory Record Shape

Prefer versioned records that can move from encrypted files to SQLite later:

```json
{
  "schema_version": 1,
  "id": "mem_...",
  "kind": "preference|project|conversation_summary|task|external_reference",
  "created_at": "ISO-8601",
  "updated_at": "ISO-8601",
  "source": "chat|scheduler|connector|user_note",
  "confidence": "explicit|inferred",
  "summary": "string",
  "tags": ["project", "person", "tool"],
  "expires_at": null
}
```

Encrypt records at rest when persisted locally.

## Capture Policy

- Prefer explicit memory creation for durable personal facts.
- Mark inferred memories as lower confidence and easy to revise.
- Do not store secrets, credentials, private keys, raw auth tokens, or sensitive connector content unless the product has a clear encrypted policy and user consent.
- Store minimal useful summaries instead of full transcripts when possible.
- Provide deletion and export paths early, even if the storage backend is still file-based.

## Quality Checks

- Retrieval should be testable with fixed memory fixtures.
- Responses should cite or expose which memories influenced the answer when useful.
- Memory updates should be idempotent where possible.
- Summaries must not silently overwrite user-provided facts without preserving provenance.
- Scheduled tasks should write run summaries separately from long-term user preferences.

## Final Response

State how memory is read, ranked, written, encrypted, tested, and deleted. Call out any privacy or consent tradeoffs explicitly.
