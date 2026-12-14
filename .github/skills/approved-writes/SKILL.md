---
name: approved-writes
description: Protocol for presenting, approving, executing and logging writes to Jira, TestRail or environments.
---

Status: stub, not implemented. Intended content:

- Show changes as a numbered list per fragment, not the whole document: `1. Create: <entity and key fields>.`, `1. Was: <text>. Will be: <text>.`, `1. Delete: <entity ID and title>.`
- Wait for the QA's explicit `approve write`; it is void if the list changes. A bare `approve`, an answer to a question or a request to act is never a write approval.
- Before creating, check that the entity does not already exist.
- On partial failure stop, report exactly what was done and what was not, and never retry blindly.
- Record every approved write in `artifacts/<TICKET-KEY>/actions-log.md` (sequence number, date, action, target, ID, reason).
