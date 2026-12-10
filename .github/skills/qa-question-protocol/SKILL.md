---
name: qa-question-protocol
description: Protocol for asking QA numbered questions and recording answers in the artifacts.
---

Status: stub, not implemented. Questions are numbered, at most 20, and each offers up to three assumptions plus the agent's own variant with a recommended one marked. If more than 20 are needed, the agent reports the request as too vague and lists the most blocking points. Answers are recorded in artifacts/<TICKET-KEY>/qa-answers.md and applied to the affected artifacts. The agent never proceeds with unresolved blocking questions. It asks only what cannot be derived from the sources.
