# Changelog

## 0.1.7 - 2026-12-11
- Two explicit approvals: `approve` (artifact status) and `approve write` (external writes); wording updated across instructions, skills, agents, prompts and docs.
- `artifact-standards`: header for local and multi-ticket artifacts, scope of the ticket-change check, standard options for ticket-changed questions, Approvals section, `Reason` column in `actions-log.md`.
- `qa-question-protocol`: stage runs, Withdrawn answered questions trigger the lifecycle, reminders scope.
- `test-data-safety` aligned with the journal fields; `docs/workflow.md` rewritten with the status diagram.

## 0.1.6 - 2026-12-11
- `qa-question-protocol`: `Withdrawn` status, ticket-changed questions, `(assumed)` tracking, round 2 labelling, consequences delegated to the status lifecycle.
- `artifact-standards`: header scope, `Needs re-check` reasons, ticket-change procedure, Dates (platform-neutral), new artifact types (`04-test-case-review.md`, `update-candidates.md`, `regression-suite.md`), slug and `local` rules; `docs/artifact-standards.md` updated accordingly.

## 0.1.5 - 2026-12-11
- `qa-question-protocol`: no invented assumptions (`Not assessed`), later answers re-check assumptions, re-approval after arbitration, history legend, one `date` call per response, answers from other tickets not reused automatically.
- Implemented skill `artifact-standards` (header, status lifecycle, citations, IDs, common Definition of Done) and `docs/artifact-standards.md` (per-type sections and checklists).

## 0.1.4 - 2026-12-11
- `qa-question-protocol` second review: working assumptions, round 2, limits semantics, answer parsing, reminders scope, history with sequence number and terminal date, stage input gate; legend moved to templates.
- All agents now list `qa-question-protocol`.

## 0.1.3 - 2026-12-11
- `qa-question-protocol` reworked after review: single priority scale, own-variant letter X, cross-stage contradictions, resume rules, multi-line question template, local folder for work without a ticket.
- Added `docs/examples/qa-question-flow.md`; updated templates, `artifact-standards`, `approved-writes`; global file now only references the protocol.

## 0.1.2 - 2026-12-11
- Implemented skill `qa-question-protocol`; added `qa-answers.md` and `qa-answers-history.md` templates in `docs/templates/`. Unresolved Blocking questions stop the stage.

## 0.1.1 - 2026-12-11
- Trimmed `copilot-instructions.md` to core rules; detailed rules moved to skills (`artifact-standards`, `approved-writes`, `testrail-conventions`, `jira-related-tickets-search`, `nonfunctional-checklist`).
- English-only: removed language rules and per-file language remarks.
- Agents now list the skills they use.

## 0.1.0 - 2026-12-10
- Initial stub catalog: agents, prompts, skills, config examples, knowledge, evals, docs.
- Implemented `.github/copilot-instructions.md`; added `AGENTS.md`, glossary and project policies stubs.
