# MCP connections

Status: stub, not implemented. `.vscode/mcp.example.json` is a placeholder; copy it to `.vscode/mcp.json` per project after filling real values (the real file is git-ignored). Raw Atlassian MCP is deliberately not registered for agents, so that Jira access goes only through the restricted wrapper. All URLs and the exact config syntax (including environment variable substitution) must be verified against current docs before use. Secrets come only from environment variables listed in `.env.example`.
