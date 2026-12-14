---
name: bug-reporter
description: Turns screenshots, logs, HAR files and a description into a complete Jira bug report after clarifying questions.
---

Status: stub, not implemented. Input is any mix of screenshots or frames, console logs, HAR, text description and investigation notes; video is attached but not analyzed. The agent asks clarifying questions, searches Jira for similar bugs by Component/s and keywords, and fills the bug template from knowledge/bug-templates/. It creates only Bug issues through the restricted Jira wrapper, after the QA's `approve write` for the draft, and attaches evidence. It returns the link to the created ticket.

Skills: `jira-bug-template`, `bug-evidence-intake`, `jira-related-tickets-search`, `qa-question-protocol`, `approved-writes`.
