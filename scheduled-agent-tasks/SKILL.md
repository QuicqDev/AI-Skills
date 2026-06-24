---
name: scheduled-agent-tasks
description: Scheduled assistant task design for cron-like jobs, reminders, recurring MCP checks, urgent-attention summaries, background agent runs, retries, notifications, and run history. Use when implementing, reviewing, or explaining scheduled tasks that query memory, Outlook, Azure Boards, security tools, or other connectors and report back to the user.
---

# Scheduled Agent Tasks

## Overview

Use this skill to make scheduled assistant work reliable, explainable, and safe. A scheduled agent run should be reproducible enough to debug and constrained enough to avoid surprising the user.

## Task Model

Represent scheduled work explicitly:

```json
{
  "id": "task_...",
  "title": "Daily urgent work scan",
  "schedule": "RRULE or cron expression",
  "timezone": "Asia/Kolkata",
  "query": "Find urgent items needing my attention",
  "allowed_connectors": ["outlook", "azure_boards"],
  "approval_policy": "notify_only|ask_before_action|preapproved_read_only",
  "enabled": true
}
```

Persist run records separately from task definitions.

## Run Workflow

1. Resolve due tasks using the user's timezone.
2. Create a run id and snapshot task settings.
3. Retrieve relevant memory and connector data within configured scopes.
4. Produce a concise result with evidence and urgency classification.
5. Notify only when the result meets the task threshold.
6. Store run summary, errors, and next-run calculation.
7. Retry transient failures with bounded backoff.

## Scheduling Rules

- Store timezone explicitly. Do not rely only on server or OS local time.
- Handle missed runs after sleep, app shutdown, or network outage.
- Coalesce duplicate notifications.
- Add jitter for connector-heavy jobs where appropriate.
- Let users pause, resume, edit, and delete schedules.
- Keep recurring task prompts stable so behavior does not drift unexpectedly.

## Action Policy

- Default scheduled jobs to read-only summaries.
- Require explicit approval for sending, posting, assigning, deleting, closing, or changing external records.
- If preapproval exists, store the exact allowed action type, connector, scope, and expiry.
- Include enough evidence in notifications that the user can decide quickly.

## Urgency Summaries

For "what needs urgent attention":

- Rank by due date, severity, sender/source authority, SLA, direct assignment, repeated mentions, and user-defined priorities.
- Distinguish urgent, important, informational, and blocked.
- Mention source ids or links when available.
- Avoid waking the user for low-confidence or duplicate signals.

## Verification

- Test next-run calculation across time zones and daylight saving changes.
- Test app restart, missed run, disabled task, auth failure, connector timeout, and duplicate notification.
- Use mocked connector fixtures for deterministic scheduled runs.
- Ensure run history explains why a notification was or was not sent.

## Final Response

State the schedule semantics, task state model, connector scopes, notification threshold, and tests run.
