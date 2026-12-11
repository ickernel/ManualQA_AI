---
name: qa-question-protocol
description: Protocol for asking the QA prioritized, numbered questions, parsing answers, resolving contradictions (also across stages) and recording decisions in qa-answers.md.
---

# QA question protocol

Defines how agents ask the QA questions, handle answers, resolve contradictions and record decisions.

## Asking

1. Ask once per stage, in one numbered list, and only what cannot be derived from the sources. Before asking, check `qa-answers.md`, `knowledge/` and `config/`; never repeat a question that is already Answered.
2. Start with a 1-2 line summary of why the questions arose.
3. Order questions by priority. Only Blocking questions stop work.
   - **Blocking**: the stage cannot be finished, approved or written to external systems without the answer.
   - **High**: affects the correctness or scope of several items.
   - **Medium**: affects a single item.
   - **Low**: clarification with a safe default.
4. Numbering: at the start of any stage read `qa-answers.md`; the next number is the highest existing plus 1; never restart per stage. Open questions from earlier stages are shown again as reminders under their own numbers and do not count toward the limit.
5. Write every new question to `qa-answers.md` with status Open at the moment it is asked.
6. Template (multi-line):
   ```
   Q3 [Blocking] <question>
   Context: <source reference in the citation format of skill artifact-standards>
   A) <assumption>
   B) <assumption>
   X) Own variant
   Recommended: B (<short reason>)
   ```
7. Up to 3 assumptions (A-C), each one sentence; fewer if fewer are reasonable. `X) Own variant` is always present and always uses the letter X. A question without assumptions is allowed: `Options: free text`, `Recommended: n/a`.
8. Maximum 20 questions per stage. If more are needed, say the request is too vague and list only the most blocking points.

## Answers

- Accepted forms: `1A, 2C, 3X: own text`, `all recommended`, `1A, 3C, rest: recommended` (`3: own text` is also accepted). `all recommended` and `rest: recommended` apply only to questions that have a Recommended option; the others stay Open.
- "ok", "as you wish" and similar: for a non-Blocking question treat as the recommended option and record `<option> (accepted-by-default)`. For a Blocking question ask for an explicit letter (this is the follow-up). If several questions are open and the target is unclear, treat as ambiguous.
- An answer to a question is never approval of a write; approval follows skill `approved-writes`.
- Partial answer: unanswered questions stay Open. Invalid option or number: ask one short clarification (this is the follow-up).
- "don't know" or no answer: the question stays Open. Non-blocking: continue. Blocking: do not proceed; report what is blocked and wait for the QA.
- Every question gets at most one follow-up round. If still unresolved, it stays Open: continue unless it is Blocking.
- QA-initiated change of an earlier answer ("actually Q5 is B"): update the row, log the old answer as Superseded in the history, and set affected artifacts to Draft with `Needs re-check: Q<N>`. `qa-answers.md` is the source of truth even if the QA edited it by hand.

## Contradictions

Applies to any two sources and across stages: for example at the test-condition stage Q30 contradicts Q4 given during requirement analysis, or an answer contradicts a requirement.

1. Show the discrepancy immediately and ask one arbitration question in the current stage. It is the follow-up, has priority Blocking and does not count toward the limit of 20.
   ```
   Q31 [Blocking] Q4 says X, Q30 says Y.
   Conflicts with: Q4, Q30
   A) Keep <Q4 or requirement reference>
   B) Keep <Q30 or other reference>
   C) Middle: <option proposed by the agent>
   X) Own variant
   Recommended: <option> (<short reason>)
   ```
   A requirement is referenced by ticket key, field and short quote.
2. Mark both entries `Conflict`. Set every artifact that relies on them to Draft with `Needs re-check: Q31`, including artifacts approved at earlier stages and everything built on them (conditions, cases, traceability).
3. After the answer: the chosen entry becomes `Answered (confirmed by Q31)` and the rejected one `Superseded by Q31`. If the QA picks the middle option or own text, both become `Superseded by Q31` and the decision is recorded under Q31.
4. List the affected artifacts and IDs (from `Applied to` and the traceability) and propose changes as a `Was / Will be` list. Updating an artifact that was Approved requires the QA's "approve" of that list. Do not re-run earlier stages on your own; suggest it.

## Recording

- `artifacts/<TICKET-KEY>/qa-answers.md` (without a ticket: `artifacts/local/<date>-<slug>/`) holds the current state, one row per question: `Q<N> | Priority | Stage | Question | Answer | Status | Applied to`.
  - Question: one short line; the full text is in the history.
  - Stage: RA, COND, TC, BUG, DATA, DOC, REG, RPT.
  - Answer: `B`, `B (accepted-by-default)` or own text.
  - Applied to: artifact IDs, filled when the answer is applied.
- Cite answers as `qa-answers.md, Q<N>` (a text reference, not a link).
- `qa-answers-history.md` is an append-only log with timestamp: every question asked (full text and options), answer, change and supersede.
- Statuses: `Open`, `Answered`, `Conflict`, `Superseded (by Qn)`.
- Replace credentials and personal data with placeholders (e.g. `<admin_user_password>`) before recording.
- Templates: `docs/templates/qa-answers.md`, `docs/templates/qa-answers-history.md`. Worked example: `docs/examples/qa-question-flow.md`.
