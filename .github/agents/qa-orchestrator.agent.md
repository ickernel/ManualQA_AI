---
name: qa-orchestrator
description: Coordinates the manual QA workflow from requirement analysis to test cases by delegating to specialist agents.
---

Status: stub, not implemented. Runs the pipeline Requirement analysis -> Test conditions -> Test cases (optionally followed by review) by calling the specialist agents. Stops after every stage and waits for the QA's `approve` of the stage artifact before the next one. Reads and writes only files under artifacts/<TICKET-KEY>/ and never writes to Jira or TestRail itself. Every specialist agent must stay directly callable by QA without the orchestrator.

Skills: `artifact-standards`, `qa-question-protocol`.
