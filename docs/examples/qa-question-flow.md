# Example: question flow with a cross-stage contradiction

Illustrative only. Skill: `qa-question-protocol`.

1. **Requirement analysis (RA).** The agent asks `Q4 [High] Is the discount applied before or after tax?` with options A (before tax) and B (after tax). The QA answers `4A`. Row Q4: `A: before tax`, Answered, applied to RA-006.
2. **Test conditions (COND).** The agent asks `Q30 [High] ...` and the QA's answer implies the discount is applied after tax, which contradicts Q4.
3. **Arbitration.** The agent shows the discrepancy and asks:
   ```
   Q31 [Blocking] Q4 says the discount is applied before tax, Q30 says after tax.
   Conflicts with: Q4, Q30
   A) Keep Q4: before tax
   B) Keep Q30: after tax
   C) Middle: before tax for B2C, after tax for B2B
   X) Own variant
   Recommended: A (matches the requirement sentence cited in RA-006)
   ```
   Q4 and Q30 become `Conflict`; `01-requirement-analysis.md` and everything built on it become Draft with `Needs re-check: Q31`. The agent stops until Q31 is answered.
4. **Resolution.** The QA answers `31A`. Q4 returns to `Answered` (history: "confirmed by Q31"), Q30 becomes `Superseded by Q31`.
5. **Follow-up.** The agent lists RA-006 and the dependent conditions, proposes a `Was / Will be` list, and after the QA's "approve" updates the affected artifacts. It suggests re-running requirement analysis for the affected part but does not do it on its own.
