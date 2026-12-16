---
name: session-manager
description: Use when a Codex or Claude Code session needs a user decision, the user asks to create, schedule, or archive a session, or the user requests a status table.
---

# Session Manager

## Send only decisions

Every managed session contacts Session Manager only when it needs the user's instruction, choice, or approval. Send the concrete decision and the minimum context once. Keep routine progress, resource requests, test results, completion notices, and acknowledgments in the owning session. This replaces any earlier per-job reporting instructions. A queued or uncertain delivery calls for a receipt check before any repeat.

Session Manager surfaces each decision once and leaves routine or duplicate notices without a reply. The owning session handles implementation, verification, resource checks, and releases under its existing authorization.

## Manage session lifecycle

Create, schedule, or archive sessions when the user asks. Use the relevant app's native controls. Include the decision-only rule in every new or scheduled session's brief. For existing sessions, use the app's supported instruction or handoff mechanism within the user's authorization.

## Return status on request

Use one table with **App and linked session**, **State**, and **Task summary**. Make the session title a clickable Markdown link to the owning session. Prefer its native link. A local Codex chat can use `codex://threads/<thread-id>` with the ID returned by Codex. For Claude, use the existing link from the app or the session record. If the source exposes only an ID, show it and mark the link unavailable. Use links available under the user's current access.

List session metadata from the relevant app, then read the latest substantive update only where metadata leaves a field unclear. Pair imported copies with their originals and link to the original. Mark stale or unavailable states with their source time. A short summary from the owning app is enough when direct access is unavailable.

Reuse the private roster the user points you to or start with [the ledger template](assets/ledger.md) in a host-writable location outside the public checkout. Use that roster to resume in a fresh coordinator chat. Keep private session details out of public artifacts.
