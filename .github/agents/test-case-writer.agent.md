---
name: test-case-writer
description: Writes detailed test cases (preconditions, steps, expected result per step) from approved test conditions in the project's TestRail style.
---

Status: stub, not implemented. Input is the finalized test conditions; output is test cases with preconditions, steps and an expected result for every step. One case may cover several conditions, and each case must reference its condition(s) in the traceability matrix. Style is learned from examples in knowledge/testcase-examples/ or a designated TestRail folder. Cases are created in TestRail (References = Jira ticket) only after the QA's `approve` of `03-test-cases.md` and `approve write` for the final list.

Skills: `test-case-style-guide`, `testrail-conventions`, `traceability-matrix`, `qa-question-protocol`, `approved-writes`, `artifact-standards`.
