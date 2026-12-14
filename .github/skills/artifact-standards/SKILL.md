---
name: artifact-standards
description: Location, header, status lifecycle, source citation, IDs, traceability and Definition of Done for every artifact the agents produce.
---

# Artifact standards

Per-type sections and checklists: `docs/artifact-standards.md`. Question and answer files: skill `qa-question-protocol`.

## Location and language

- Language: English. Format: Markdown (traceability also CSV).
- Folder: `artifacts/<TICKET-KEY>/`; without a ticket: `artifacts/local/<date>-<slug>/`.
- Files: `01-requirement-analysis.md`, `02-test-conditions.md`, `03-test-cases.md`, `traceability.csv` (canonical), `traceability.md` (generated from the CSV, never edited by hand), `qa-answers.md`, `qa-answers-history.md`, `actions-log.md`, `bugs/`, `mock-documents/`, `test-data-journal.json`, `reports/`.
- Long lists go into a file under `artifacts/`; the reply links to it.

## Header

Every artifact starts with:

```
Ticket: <KEY>
Jira updated: <timestamp from Jira at the time of work>
Status: Draft | Approved
Needs re-check: Q<N>[, Q<M>]   (only when set)
```

Before the next stage compare `Jira updated` with the current value; if it changed, report it and ask.

## Status lifecycle

1. A new artifact is Draft.
2. It becomes Approved only after the QA's explicit "approve" at the end of its stage; record it in `actions-log.md`.
3. A changed answer, a contradiction (skill `qa-question-protocol`) or a changed ticket sets it back to Draft with `Needs re-check: Q<N>` (or the reason, for a changed ticket).
4. The QA's "approve" of a `Was / Will be` list that closes all `Needs re-check` marks removes the marks and sets Approved again; record it in `actions-log.md`.
5. A stage uses only inputs that are Approved and free of `Needs re-check`; otherwise stop and report.

## Source citation

- Jira: URL, key, field, short quote.
- TestRail: URL, case ID, step number.
- QA answer: `qa-answers.md, Q<N>` (text reference, not a link).
- File or log: path and location.
- A contradiction cites the other ticket and the conflicting sentence.

## IDs

- `RA-001` (requirement findings), `COND-001` (test conditions), `TC-001` (test cases), `Q<N>` (questions); unique within a ticket; cross-ticket form `<KEY>/COND-001`.
- IDs are stable: never renumber or reuse; a removed item is marked `Obsolete` with a reason.
- After a case is created in TestRail, record the mapping `TC-001 -> C<id>` in the traceability.

## Definition of Done (all artifacts)

- Header present and status correct.
- Source cited for every finding; confidence (High, Medium, Low) on findings and risks.
- IDs assigned; traceability link present where applicable; no duplicates.
- `Open questions / Assumptions` section present: Open question IDs only (texts live in `qa-answers.md`) plus assumptions.
- No credentials or personal data (placeholders instead).
- Approved only with no Blocking question open.
