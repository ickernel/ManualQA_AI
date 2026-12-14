# Hooks

Status: stub, not implemented. Hooks are JSON files in this folder (`.github/hooks/*.json`) that run scripts on events such as preToolUse. Planned hooks: (1) test-data guard that blocks create/delete calls on forbidden environments, without an `approve write` marker, or on entities missing from the journal; (2) Jira guard that blocks any issue creation whose type is not Bug. The hook JSON schema and event names must be verified against the current VS Code/GitHub Copilot documentation before implementing. No active hook JSON is shipped yet so that the template does not break sessions.
