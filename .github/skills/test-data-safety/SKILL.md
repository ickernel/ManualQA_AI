---
name: test-data-safety
description: Safety rules for creating and deleting test data via environment APIs.
---

Status: stub, not implemented. `approve write` is required before every create or delete operation. Every created entity is written to the journal before the next step, with the fields defined in `docs/artifact-standards.md` (environment, endpoint, entity type, ID, sequence number, date, source, status). Deletion touches only journal entities, in reverse order, and prod-like environments listed in config/safety-limits are forbidden. Secrets come only from environment variables.
