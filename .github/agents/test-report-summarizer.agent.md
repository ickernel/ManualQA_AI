---
name: test-report-summarizer
description: Builds test execution reports and bug summaries from TestRail runs and Jira bugs.
---

Status: stub, not implemented. Input is TestRail run or plan IDs and/or a Jira bug filter; the agent reads results through read-only tools. Output is an execution summary (pass/fail/blocked, coverage of requirements, open bugs by severity and component) and a short risk assessment. All numbers must come from the tools, never estimated. Missing data is reported as missing.

Skills: `test-execution-reporting`, `artifact-standards`, `qa-question-protocol`.
