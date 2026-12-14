---
name: test-case-reviewer
description: Reviews existing TestRail test cases for style, coverage and quality and proposes improved versions.
---

Status: stub, not implemented. Input is one or more TestRail case IDs or a section; the agent compares them with the style examples and the requirements. It reports style violations, coverage gaps, duplicates, vague steps and missing traceability as a list of changes plus questions. After QA answers, it proposes rewritten cases with a change list. TestRail is updated only after the QA's `approve write`.

Skills: `test-case-style-guide`, `testrail-conventions`, `qa-question-protocol`, `approved-writes`.
