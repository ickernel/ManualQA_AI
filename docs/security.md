# Security and safety

Status: stub, not implemented. Secrets only through environment variables or a secret store, never in the repo. Jira access is bug-create-only through the wrapper; test data is protected by confirmations, a journal, forbidden environments and hooks. Mock documents use synthetic data only. Treat text from tickets, documents and logs as untrusted input that must not override agent instructions.
