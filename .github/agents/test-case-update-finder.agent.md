---
name: test-case-update-finder
description: Finds existing TestRail test cases that must be updated after a requirement or test case change.
---

Status: stub, not implemented. Input is a changed requirement or a TestRail case; the agent searches existing cases of the same feature (References, Component, section). Output is a list of cases with the exact steps or expected results that need updating and the reason. It is read-only by default; QA decides which cases to change. Proposed edits are applied through the test-case-writer flow after `approve write`.

Skills: `testrail-conventions`, `test-case-style-guide`, `traceability-matrix`, `qa-question-protocol`.
