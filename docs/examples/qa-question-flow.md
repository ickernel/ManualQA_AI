# Example: question flow with a cross-stage contradiction

Illustrative only. Skill: `qa-question-protocol`.

1. **Requirement analysis (RA).** The agent asks `Q4 [High] Is the discount applied before or after tax?` with options A and B. The QA answers `4A`. Row Q4: Answered, applied to RA-006.
2. **Test conditions (COND).** The agent asks `Q30 [High] ...` and the QA's answer implies the discount is applied after tax, which contradicts Q4.
3. **Arbitration.** The agent shows the discrepancy and asks `Q31 [Blocking] Q4 says before tax, Q30 says after tax` with options A) Keep Q4, B) Keep Q30, C) Middle, X) Own variant. Q4 and Q30 become `Conflict`; `01-requirement-analysis.md` and everything built on it become Draft with `Needs re-check: Q31`. The agent stops until Q31 is answered.
4. **Resolution.** The QA answers `31B`. Q30 becomes `Answered (confirmed by Q31)`, Q4 becomes `Superseded by Q31`.
5. **Follow-up.** The agent lists RA-006 and the dependent conditions, proposes a `Was / Will be` list, and after the QA's "approve" updates the approved requirement analysis. It suggests re-running requirement analysis for the affected part but does not do it on its own.
