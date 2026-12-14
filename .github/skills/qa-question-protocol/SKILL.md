---
name: qa-question-protocol
description: Protocol for asking the QA prioritized, numbered questions, parsing answers, resolving contradictions (also across stages) and recording decisions in qa-answers.md.
---

# QA question protocol

Defines how agents ask the QA questions, handle answers, resolve contradictions and record decisions. Status consequences for artifacts: skill `artifact-standards` (status lifecycle).

## Asking

1. Ask once per stage, in one numbered list, only what cannot be derived from the sources. Each run of an agent on a stage is a new stage run: limits and `round 2` count again, numbering continues. One extra round (`round 2`) is allowed per stage, only for questions that arise from the QA's answers; label it "Round 2" in the summary line and use `<stage> round 2` as the history Reference. Before asking, check `qa-answers.md`, `knowledge/` and `config/`; never repeat an Answered question. Answers from other tickets are not reused automatically; they may be cited in `Context` and must be confirmed again.
2. Start with a 1-2 line summary of why the questions arose.
3. Order questions by priority. Only Blocking questions stop work. Priority may change when new information appears; record the change in the history.
   - **Blocking**: the stage cannot be finished, approved or written to external systems without the answer.
   - **High**: affects the correctness or scope of several items.
   - **Medium**: affects a single item.
   - **Low**: clarification with a safe default.
4. Numbering: at the start of any stage read `qa-answers.md`; the next number is the highest existing plus 1; never restart per stage. If `qa-answers.md` or `qa-answers-history.md` is missing, create it from `docs/templates/`.
5. Reminders: Open High questions from earlier stages are shown again under their own numbers (Blocking ones when the stage is resumed). Open Medium and Low questions are only listed by ID in the artifact's `Open questions / Assumptions` section.
6. Write every new question to `qa-answers.md` with status Open, and its full text with options to the history, at the moment it is asked.
7. Template (multi-line):
   ```
   Q3 [Blocking] <question>
   Context: <source reference in the citation format of skill artifact-standards>
   A) <assumption>
   B) <assumption>
   X) Own variant
   Recommended: B (<short reason>)
   ```
   Question without assumptions:
   ```
   Q5 [Medium] <question>
   Context: <source reference>
   Options: free text
   Recommended: n/a
   ```
8. Up to 3 assumptions (A-C), each one sentence; fewer if fewer are reasonable. `X) Own variant` is always present and always uses the letter X.
9. Maximum 20 new questions per stage (`round 2` included). Reminders, follow-ups, arbitration questions and questions about a changed ticket (Blocking, same template) are not counted. If more are needed, say the request is too vague and list only the most blocking points.

## Answers

- Accepted forms: `1A, 2C, 3X: own text`, `all recommended`, `1A, 3C, rest: recommended` (`3: own text` is also accepted). One answer per line is also accepted; the text of `X` runs to the end of the line. `all recommended` and `rest: recommended` apply only to questions that have a Recommended option; the others stay Open.
- "ok", "as you wish" and similar: for a non-Blocking question with a Recommended option treat as that option and record `(accepted-by-default)`. For a Blocking question ask for an explicit letter (this is the follow-up). For a free-text question the question stays Open. If several questions are open and the target is unclear, treat as ambiguous.
- An answer to a question is never an `approve` or an `approve write` (skill `artifact-standards`, Approvals; skill `approved-writes`).
- Partial answer: unanswered questions stay Open. Invalid option or number: ask one short clarification (this is the follow-up).
- "don't know" or no answer: the question stays Open.
  - Non-blocking: continue using the Recommended option as a labelled assumption `Assumption (Q<N>)`, listed in the artifact's `Open questions / Assumptions`. If the question has no Recommended option, do not assume: mark the dependent items `Not assessed (Q<N>)`, list them there too, and continue without them.
  - Blocking: do not proceed; report what is blocked and wait for the QA.
- Every question gets at most one follow-up round. If still unresolved, it stays Open: continue as above unless it is Blocking.
- An answer arrives later for a question that was Open: record it (Open -> Answered). If it differs from the assumption or fills a `Not assessed` gap, apply the status lifecycle to the artifacts that rely on it (they are marked `(assumed)` in `Applied to`) and propose a `Was / Will be` list.
- QA-initiated change of an earlier answer ("actually Q5 is B"): update the row, log the old answer as Superseded in the history, and apply the status lifecycle to the affected artifacts (`Needs re-check: Q<N>`). `qa-answers.md` is the source of truth even if the QA edited it by hand.
- A question that is no longer relevant (e.g. the requirement changed): set it to `Withdrawn` and log the reason in the history. If it was Answered and `Applied to` is filled, apply the status lifecycle to those artifacts (`Needs re-check: Q<N>`), as for a changed answer.

## Contradictions

Applies to any two sources and across stages: for example at the test-condition stage Q30 contradicts Q4 given during requirement analysis, or an answer contradicts a requirement.

1. Show the discrepancy immediately and ask an arbitration question in the current stage: the question template with `Conflicts with: Q4, Q30` and options A) Keep <Q4 or requirement reference>, B) Keep <Q30 or other reference>, C) Middle: <option proposed by the agent>, X) Own variant. It has priority Blocking and is the follow-up. Ask one arbitration question per conflicting pair, batched in one list. A requirement is referenced by ticket key, field and short quote. Example: `docs/examples/qa-question-flow.md`.
2. Mark both entries `Conflict` and apply the status lifecycle to every artifact that relies on them, including artifacts approved at earlier stages and everything built on them (conditions, cases, traceability): `Needs re-check: Q31`.
3. After the answer: the chosen entry returns to `Answered` (the history notes "confirmed by Q31") and the rejected one becomes `Superseded by Q31`. If the QA picks the middle option or own text, both become `Superseded by Q31` and the decision is recorded under Q31.
4. List the affected artifacts and IDs (from `Applied to` and the traceability) and propose changes as a `Was / Will be` list. Updating an artifact that was Approved requires the QA's `approve` of that list; re-approval follows the status lifecycle. Do not re-run earlier stages on your own; suggest it.

## Recording

- `artifacts/<TICKET-KEY>/qa-answers.md` (without a ticket: the `local` folder, see `artifact-standards`) holds the current state, one row per question. Columns, stage codes and answer format: legend in `docs/templates/qa-answers.md`.
- `qa-answers-history.md` is an append-only log. Each row has a sequence number and a date (skill `artifact-standards`, Dates); get the date once per response and reuse it for all rows of that response.
- Cite answers as `qa-answers.md, Q<N>` (a text reference, not a link).
- Statuses: `Open`, `Answered`, `Conflict`, `Superseded by Qn`, `Withdrawn`.
- Replace credentials and personal data with placeholders (e.g. `<admin_user_password>`) before recording.
- Templates: `docs/templates/qa-answers.md`, `docs/templates/qa-answers-history.md`.
