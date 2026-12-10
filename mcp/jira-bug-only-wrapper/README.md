# Jira bug-only wrapper (planned)

Status: stub, not implemented. A thin Python MCP server that proxies the Atlassian MCP (or Jira REST API, depending on Cloud vs Data Center) and exposes only: get issue, search issues (JQL), and create issue restricted to type Bug. It rejects any other issue type, any edit or delete, and any transition. Authentication uses `JIRA_PERSONAL_TOKEN` from the environment. Prefer also a Jira service account with permission to create only Bugs as defense in depth.
