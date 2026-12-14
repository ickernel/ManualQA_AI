---
name: regression-suite-selector
description: Proposes regression and smoke test suites from existing TestRail cases based on scope, risk and defect history.
---

Status: stub, not implemented. Input is a release scope, changed tickets or components; the agent selects cases from TestRail using References, Component, priority and known defects. Output is a proposed suite with a rationale per case, flagged stale cases and coverage gaps. The suite is created in TestRail only after the QA's `approve write`. It must not silently include outdated cases.

Skills: `regression-smoke-selection`, `testrail-conventions`, `approved-writes`, `qa-question-protocol`.
