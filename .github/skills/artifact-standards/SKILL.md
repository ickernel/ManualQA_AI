---
name: artifact-standards
description: Location, header, approvals, status lifecycle, dates, source citation, IDs, traceability and Definition of Done for every artifact the agents produce.
---

# Artifact standards

Per-type sections and checklists: `docs/artifact-standards.md`. Question and answer files: skill `qa-question-protocol`.

## Location and language

- Language: English. Format: Markdown (traceability also CSV).
- Folder: `artifacts/<TICKET-KEY>/`; without a ticket: `artifacts/local/<YYYY-MM-DD>-<slug>/`. Slug: lowercase kebab-case, at most 5 words. In cross-references use the folder name instead of `<KEY>` for `local` folders. The same slug rule applies to `bugs/<slug>.md`.
- Files: `01-requirement-analysis.md`, `02-test-conditions.md`, `03-test-cases.md`, `04-test-case-review.md`, `update-candidates.md`, `regression-suite.md`, `traceability.csv` (canonical), `traceability.md` (generated from the CSV, never edited by hand), `qa-answers.md`, `qa-answers-history.md`, `actions-log.md`, `bugs/`, `mock-documents/`, `test-data-journal.json`, `reports/`.
- Long lists (more than 10 items or about 30 lines) go into a file under `artifacts/`; the reply links to it.

## Dates

Use the current UTC date as `YYYY-MM-DD` taken from the terminal, once per response. Linux/macOS: `date -u +%F`. PowerShell: `(Get-Date).ToUniversalTime().ToString('yyyy-MM-dd')`. If the terminal is unavailable write `unknown`; never invent a date.

## Header

Markdown stage artifacts (`01`-`04`, `update-candidates.md`, `regression-suite.md`, `bugs/*.md`, `reports/*.md`) start with:

```
Ticket: <KEY>[, <KEY>]   (or `none` for local artifacts)
Jira updated: <KEY>: <timestamp from Jira at the time of work>[, <KEY>: <timestamp>]   (omitted for `none`)
Status: Draft | Approved
Needs re-check: <reason>[, <reason>]   (only when set; reason = Q<N> or ticket-changed)
```

CSV, JSON, mock documents, `traceability.md`, `qa-answers*.md` and `actions-log.md` have no such header (`qa-answers*.md` and `actions-log.md` follow their own templates).

Before the next stage compare each `Jira updated` value with the current one.
- Chain `01`-`04`: if a value changed, re-read the requirement-relevant fields (summary, description, acceptance criteria, status, links) and compare them with the Requirement summary in `01-requirement-analysis.md`. If they differ: set Draft with `Needs re-check: ticket-changed`, show the differences and ask the QA (Blocking question, skill `qa-question-protocol`) with the options A) re-run the affected stage, B) update only the affected items (`Was / Will be`), C) ignore the change and record why, X) own variant. If they do not differ: only update `Jira updated`.
- Other artifacts (`update-candidates.md`, `regression-suite.md`, `bugs/*.md`, `reports/*.md`): only update `Jira updated` and tell the QA that the ticket changed.
- `Ticket: none`: the check does not apply.

## Approvals

- `approve`: approves an artifact (status Approved) or a `Was / Will be` list that changes an Approved artifact.
- `approve write`: authorizes a write to Jira, TestRail or an environment for the change list shown (skill `approved-writes`).
- Both may be requested in one message but are named separately. A bare `approve` never authorizes a write, and `approve write` does not approve an artifact. An answer to a question is neither.

## Status lifecycle

1. A new artifact is Draft.
2. It becomes Approved only after the QA's explicit `approve` of that artifact at the end of its stage. If a Blocking question is open, do not approve: list the blocking questions and wait. Record the approval in `actions-log.md`.
3. Set it back to Draft with `Needs re-check: <reason>` when an answer it relies on changes, a contradiction involves it (skill `qa-question-protocol`) or the ticket changed.
4. A `Was / Will be` list approved with `approve` that closes all reasons of an artifact removes its `Needs re-check` marks. If the artifact was Approved before the marks were set, it becomes Approved again (record it in `actions-log.md`); a never-approved Draft stays Draft.
5. A stage uses only inputs that are Approved and free of `Needs re-check`; otherwise stop and report.

## Source citation

- Jira: URL, key, field, short quote.
- TestRail: URL, case ID, step number.
- QA answer: `qa-answers.md, Q<N>` (text reference, not a link).
- File or log: path and location.
- A contradiction cites the other ticket and the conflicting sentence.

## IDs

- `RA-001` (requirement findings), `COND-001` (test conditions), `TC-001` (test cases), `RV-001` (review findings), `UPD-001` (update candidates), `Q<N>` (questions); unique within a ticket; cross-ticket form `<KEY>/COND-001`.
- IDs are stable: never renumber or reuse; a removed item is marked `Obsolete` with a reason (questions use the status `Withdrawn`).
- After a case is created in TestRail, record the mapping `TC-001 -> C<id>` in the traceability.

## Definition of Done (all artifacts)

- Header present (where required) and status correct.
- Source cited for every finding; confidence (High, Medium, Low) on findings and risks.
- IDs assigned; traceability link present where applicable; no duplicates.
- `Open questions / Assumptions` section present: Open question IDs only (texts live in `qa-answers.md`), plus every `Assumption (Q<N>)` and `Not assessed (Q<N>)` item.
- No credentials or personal data (placeholders instead).
