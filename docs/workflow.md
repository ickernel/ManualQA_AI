# Workflow

Main pipeline: Requirement analysis -> Test conditions -> Test cases (optionally followed by test case review). Separate flows: update-finding, bug reporting, mock documents, test data, regression selection, reporting. Per-agent details are added when each agent is implemented.

## Stage flow

1. The agent reads its inputs (only Approved artifacts without `Needs re-check`; the Jira ticket).
2. It produces the artifact as Draft and asks questions (skill `qa-question-protocol`).
3. The QA answers; the agent finalizes the artifact.
4. The QA gives `approve`: the artifact becomes Approved.
5. Optional write to Jira, TestRail or an environment: the agent shows the change list, the QA gives `approve write`, the agent writes and logs it (skill `approved-writes`).

## Approvals

- `approve`: approves an artifact or a `Was / Will be` list that changes an Approved artifact.
- `approve write`: authorizes an external write for the change list shown.
- Details: skill `artifact-standards`, section Approvals.

## Artifact status

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Approved: approve (no Blocking question open)
    Approved --> NeedsReCheck: answer changed / contradiction / ticket changed
    Draft --> NeedsReCheck: same triggers
    NeedsReCheck --> Approved: approve of Was / Will be closes all marks (was Approved before)
    NeedsReCheck --> Draft: closes all marks (never approved)
```

`NeedsReCheck` is a Draft artifact with a `Needs re-check` line in its header.
