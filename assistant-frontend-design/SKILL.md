---
name: assistant-frontend-design
description: Frontend design guidance for a hovering AI desktop assistant. Use when designing or reviewing chat UI, floating overlays, command palettes, memory views, scheduler setup, connector permissions, notifications, empty states, errors, visual hierarchy, typography, motion, accessibility, or cross-platform desktop UX.
---

# Assistant Frontend Design

## Overview

Use this skill to make assistant UI feel intentional, useful, and calm instead of generic. The app is a work tool: prioritize speed, clarity, trust, and low-friction recall over decorative novelty.

## Design Direction

- Treat the floating assistant as an instrument panel, not a landing page.
- Make the first screen usable: chat input, recent context, active task state, or command palette should be immediately available.
- Use restrained visual personality. Spend distinctiveness on one memorable interaction or spatial idea, then keep the rest quiet.
- Avoid marketing-style hero sections, decorative cards, and generic gradients for app surfaces.
- Use compact density for work views, but keep touch targets, focus rings, and readable line lengths.

## Core Surfaces

- **Floating chat**: fast summon, type, dictate/paste, attach context, stream answer, stop generation, retry, copy.
- **Memory view**: show what the assistant remembers, source, confidence, last used, edit/delete controls.
- **Scheduler view**: task title, schedule, connector scope, last run, next run, notification threshold, pause/resume.
- **Connector permissions**: clear account, scopes, read/write capability, expiry, disconnect.
- **Approval sheet**: action, target, payload summary, source evidence, confirm/cancel.

## UI Copy

- Name controls by user intent, not implementation: "Check my urgent work" instead of "Run MCP query."
- Use consistent action names across buttons, toasts, and history.
- Make errors specific and actionable: what failed, whether anything changed, and what the user can do next.
- Empty states should invite a concrete action: connect Outlook, create a memory, schedule a scan.

## Motion And Feedback

- Use motion to show state changes: summon, streaming, task running, connector reconnecting.
- Respect reduced motion.
- Keep background jobs visible through subtle status, not noisy animation.
- Notifications should explain why they appeared and link to evidence.

## Design Review Checklist

- Can a user summon, ask, and dismiss without layout friction?
- Can they see which memory or connector influenced an answer?
- Is every destructive or external action clearly approved?
- Does the UI work at small window sizes and across macOS, Windows, and Linux conventions?
- Are keyboard navigation, visible focus, contrast, and screen-reader labels present?

## Final Response

Describe the UI states changed, interaction model, accessibility checks, and any unresolved design tradeoffs.
