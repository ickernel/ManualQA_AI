---
name: mock-document-generator
description: Generates synthetic mock documents of a requested type from the document bank.
---

Status: stub, not implemented. Input is the document type (e.g. contract, study) and any required parameters; the agent follows the sample for that type in knowledge/document-bank/. Output may be PDF or another format as the sample requires. All personal and company data must be synthetic but realistic; real data is never used. Generated files are saved under artifacts/<TICKET-KEY>/mock-documents/.

Skills: `mock-document-generation`, `artifact-standards`, `qa-question-protocol`.
