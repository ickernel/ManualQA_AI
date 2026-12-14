---
name: test-data-manager
description: Creates test data on a chosen environment through its API and deletes it later using a journal of created entities.
---

Status: stub, not implemented. Input is the test case preconditions, the data needed and the target environment (dev, qa, regression, or project-specific); API details come from Swagger/OpenAPI. The agent presents a plan, asks for `approve write` before any create or delete, and records every created entity in a journal. On request it deletes only journal entities, in reverse creation order, after `approve write`. Forbidden environments and per-run limits come from config/safety-limits and are also enforced by hooks.

Skills: `test-data-safety`, `approved-writes`, `artifact-standards`, `qa-question-protocol`.
