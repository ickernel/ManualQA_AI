# Artifact standards: sections and Definition of Done per type

Common rules (header, status lifecycle, dates, citations, IDs): skill `artifact-standards`. Each type below lists required sections and a done checklist in addition to the common Definition of Done.

## 01-requirement-analysis.md

- Sections: Requirement summary (source ticket), Findings (`RA-001`: type, confidence, source, description, question ID), Risks, Related tickets, Non-functional aspects, Clarified requirements (local version after the QA's answers), Open questions / Assumptions.
- Done: every finding and risk has a source and confidence; related-ticket search states the JQL, result count and whether results were truncated; non-functional aspects are covered even if requirements are silent (empty items state why); the clarified requirements reflect all answers; no ticket was edited.

## 02-test-conditions.md

- Sections: Conditions table (`COND-001`: description, technique, source, functional or non-functional), Open questions / Assumptions.
- Done: every condition names an ISTQB technique and cites an acceptance criterion or requirement sentence; every acceptance criterion is covered or marked not covered with a reason; no duplicate conditions; traceability updated.

## 03-test-cases.md

- Sections: Cases (`TC-001`: title, preconditions, steps with an expected result per step, covered conditions, References = Jira key, TestRail ID after creation, type, priority, component, automation status if the field exists in the project), Open questions / Assumptions.
- Done: every case covers at least one condition; every step has an expected result; style follows skill `test-case-style-guide`; a duplicate search in TestRail is stated; the `TC-001 -> C<id>` mapping is recorded after creation.

## 04-test-case-review.md

- Sections: Scope (TestRail case IDs or section), Findings (`RV-001`: case ID, category, confidence, source, proposed change), Proposed rewritten cases (`Was / Will be`), Open questions / Assumptions.
- Done: every finding cites TestRail URL, case ID and step; categories cover style, coverage, duplicates, clarity and traceability; rewritten cases come with a change list; nothing is written to TestRail before `approve write`.

## update-candidates.md

- Sections: Trigger (changed requirement or case, with source), Search (query or section, result count, truncated or not), Candidates (`UPD-001`: case ID, step or expected result to update, reason with source, proposed change), Open questions / Assumptions.
- Done: the search is stated; every candidate cites the case ID and the exact place; every reason cites the changed requirement; TestRail stays untouched until `approve write`.

## regression-suite.md

- Sections: Scope (release or tickets), Selection criteria used, Suite (case ID, one-line rationale, priority or risk), Excluded or stale cases, Coverage gaps, Open questions / Assumptions.
- Done: every case has a rationale; stale or outdated cases are flagged, not silently included; gaps are listed; the suite is created in TestRail only after `approve write`.

## traceability.csv / traceability.md

- Columns: requirement or acceptance criterion reference, `COND` IDs, `TC` IDs, TestRail ID, coverage status (Covered, Uncovered, Obsolete).
- Done: no orphan conditions or cases; uncovered criteria are listed explicitly; the Markdown table is regenerated from the CSV.

## bugs/<slug>.md

- Sections: fields of the bug template (`knowledge/bug-templates/`), Evidence (attachments list), Duplicate search (JQL, result count, truncated or not), Jira key and URL after creation.
- Done: all template fields filled or marked not applicable; evidence listed; duplicate search stated; credentials and personal data replaced with placeholders; only a Bug was created.

## mock-documents/

- Files: the generated document plus `<name>.meta.md` (document type, parameters, generation date, "synthetic").
- Done: the document matches the bank sample for its type; all data is synthetic; no real personal data.

## test-data-journal.json

- Entries: environment, endpoint, entity type, entity ID, sequence number, date, source (test case or precondition), status (created or deleted).
- Done: every created entity is journaled before the next step; deletion follows reverse creation order and updates the status; nothing outside the journal is deleted.

## reports/<name>.md

- Sections: Scope, Environment, Results, Requirement coverage, Open bugs by severity and component, Risks, Recommendations.
- Done: every number comes from TestRail or Jira tool results; missing data is stated as missing.

## actions-log.md

- Columns: sequence number, date, action, target, ID, reason.
- Done: every approved write, every status change to Approved and every approved update of an Approved artifact (file, IDs, reason `Q<N>`) is logged.
