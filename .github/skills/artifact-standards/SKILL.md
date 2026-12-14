---
name: artifact-standards
description: Source citation, naming, IDs, headers, traceability and Definition of Done for every artifact the agents produce.
---

Status: stub, not implemented. Intended content:

- Language: English. Location: `artifacts/<TICKET-KEY>/` (without a ticket: `artifacts/local/<date>-<slug>/`), numbered files (`01-`, `02-`, ...), Markdown.
- Header: ticket key, Jira `updated` timestamp at the time of work, status (Draft or Approved; a Draft may carry `Needs re-check: Q<N>`). Before the next stage compare with the current `updated`; if it changed, report it and ask.
- Source citation: Jira = URL, key, field, short quote; TestRail = URL, case ID, step number; QA answer = `qa-answers.md, Q<N>` (text reference); file or log = path and location. A contradiction cites the other ticket and the conflicting sentence.
- IDs: `RA-001`, `COND-001`, `TC-001`, unique within a ticket; cross-ticket form `<KEY>/COND-001`.
- Traceability: `traceability.csv` canonical, `traceability.md` generated from it (see skill `traceability-matrix`).
- Definition of Done: source cited, ID assigned, traceability link present, no duplicates, `Open questions / Assumptions` section present (Open question IDs only, texts live in `qa-answers.md`, plus assumptions). Per-type checklists: `docs/artifact-standards.md`.
- Stage inputs: an artifact used as input must be Approved and free of `Needs re-check`; otherwise stop and report.
- Long lists go into a file under `artifacts/` and the reply links to it.
