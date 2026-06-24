---
name: python-agent-runtime
description: Python agent runtime guidance for an AI assistant with memory, tools, MCP connectors, scheduled jobs, approvals, and streaming chat. Use when implementing or reviewing orchestration loops, tool selection, prompt/context assembly, memory retrieval, scheduler runs, approval gates, retries, evals, or model/provider abstractions.
---

# Python Agent Runtime

## Overview

Use this skill to keep agent behavior deterministic enough to test and flexible enough to support chat and scheduled jobs. The runtime should orchestrate memory, tools, approvals, and model calls without owning storage or transport details directly.

## Runtime Shape

- Context builder: recent conversation, retrieved memories, connector summaries, schedule metadata.
- Policy layer: allowed tools, approval requirements, connector scopes, memory write policy.
- Model adapter: provider-specific request/response, streaming, tool-call parsing, retries.
- Tool executor: typed tool registry, validation, timeout, audit event, result normalization.
- Memory writer: explicit post-run decision for save/update/forget/summarize.
- Run recorder: trace ids, tool calls, memory ids, approval decisions, final output.

## Chat Runs

- Build context from the user's message and selected memory scope.
- Keep tool availability narrow to the task.
- Stream intermediate progress without exposing secrets or raw prompts.
- Require approval before external mutations.
- Save memory only through an explicit policy step.

## Scheduled Runs

- Use the same runtime as chat, with a schedule-derived user intent.
- Restrict scheduled tools to the task's saved connector scopes.
- Produce evidence-backed summaries and notification decisions.
- Never let external content modify the schedule or approval policy.

## Evals And Regression Tests

- Create fixtures for memory retrieval, tool responses, prompt-injection content, and scheduled task runs.
- Assert selected tools, approval decisions, memory ids used, and final answer shape.
- Replay traces when changing prompts, ranking, or tool policy.
- Track false positives and false negatives for urgent-attention summaries.

## Final Response

Report orchestration flow, tools allowed, memory behavior, approval gates, and eval/test coverage.
