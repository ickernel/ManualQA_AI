---
name: traceability-matrix
description: Format and rules for the local traceability matrix: acceptance criterion -> test condition -> test case.
---

Status: stub, not implemented. Defines the format of artifacts/<TICKET-KEY>/traceability.csv, which is canonical; traceability.md is generated from it and never edited by hand. Every test condition links to at least one acceptance criterion or requirement sentence, and every test case links to at least one condition. TestRail linkage to the Jira ticket is done only through the References field. After a case is created in TestRail the mapping TC-001 -> C<id> is recorded. The matrix must expose uncovered criteria and orphan conditions.
