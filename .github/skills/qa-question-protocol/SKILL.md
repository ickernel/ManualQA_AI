---
name: qa-question-protocol
description: Protocol for asking the QA prioritized, numbered questions, parsing answers, resolving contradictions and recording decisions in qa-answers.md.
---

# QA question protocol

Global limits (once per stage, max 20, no loops) are in `.github/copilot-instructions.md`; this skill defines the format and the answer handling.

## Asking

1. Start with a 1-2 line summary of why the questions arose.
2. List questions ordered by priority: **Blocking**, **High**, **Medium**, **Low**.
3. Number questions continuously through the whole ticket (`Q1`...`Qn`); never restart per stage.
4. Use this template for each question:
   `Q3 [Blocking]. <question> | Context: <source reference> | Options: A) <assumption> B) <assumption> C) <assumption> D) Own variant | Recommended: B (<short reason>)`
5. Offer up to 3 assumptions; fewer if fewer are reasonable. The own-variant option is always last. An open question without assumptions is allowed (`Options: none`, `Recommended: n/a`).
6. If more than 20 questions are needed, say the request is too vague and list only the most blocking points.

## Answers

- Accepted forms: `1A, 2C, 3: own text`, `all recommended`, `1A, 3C, rest: recommended`.
- "ok", "as you wish" and similar: if one question was asked, or the QA refers to a number, treat as the recommended option and record `accepted-by-default`. If several questions are open and the target is unclear, treat as ambiguous: Open question, plus one follow-up for Blocking ones.
- "don't know" or no answer: record as an Open question marked Blocking or Non-blocking and continue. Work that depends on a Blocking open question stays Draft and is not approved or written to external systems.
- Every question gets at most one follow-up round. If still unresolved, record it as an Open question (Blocking or Non-blocking) and move on.

## Contradictions

When a new answer contradicts an earlier answer or a requirement (e.g. Q20 contradicts Q4):
1. Show the discrepancy immediately and ask one arbitration question, e.g. `Q21 [Blocking]. Q4 says X, Q20 says Y. | Conflicts with: Q4, Q20 | Options: A) Keep Q4 B) Keep Q20 C) <middle option proposed by the agent> D) Own variant | Recommended: <...>`.
2. Mark Q4 and Q20 as `Conflict` and flag artifacts that rely on them as `Needs re-check` until answered.
3. After the answer: the chosen entry becomes `Answered (confirmed by Q21)`; the rejected one becomes `Superseded by Q21`. If the QA picks a middle option or own text, both become `Superseded by Q21` and the decision is recorded under Q21.
4. List the artifacts and IDs affected by the superseded answer and re-check them.

## Recording

- `artifacts/<TICKET-KEY>/qa-answers.md` holds the current state, one row per question: `Q<N> | Priority | Stage | Question | Answer | Status | Applied to`. Artifacts cite it as `qa-answers.md#Q<N>`.
- `artifacts/<TICKET-KEY>/qa-answers-history.md` is an append-only log of every change, including superseded answers.
- Statuses: `Open`, `Answered`, `Conflict`, `Superseded (by Qn)`.
- Templates: `docs/templates/qa-answers.md`, `docs/templates/qa-answers-history.md`.
