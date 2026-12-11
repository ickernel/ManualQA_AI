# Manual QA Agent Catalog (template)

Status: stub, not implemented. A GitHub template for GitHub Copilot in VS Code that provides agents, skills, prompts, hooks and MCP connections (Jira, TestRail, Swagger) for a manual QA. Every file currently contains only the intent and basic rules in up to five sentences. Start with `docs/architecture.md` and `docs/workflow.md`, then customize via `docs/customization-guide.md`. All artifacts are written in English unless explicitly requested otherwise.

## Repository structure

| Path | Purpose |
|---|---|
| `.github/agents/` | Orchestrator and specialist agents (each directly callable) |
| `.github/prompts/` | Slash-command entry points per task |
| `.github/skills/` | Reusable know-how (ISTQB checks, styles, templates, safety) |
| `.github/instructions/` | Scoped rules (`applyTo`) |
| `.github/hooks/` | Safety hooks (planned) |
| `mcp/`, `.vscode/` | MCP connection docs and example config |
| `config/` | Project-specific settings (examples; real files git-ignored) |
| `knowledge/` | Project reference: test case examples, document bank, bug templates, context, glossary, policies |
| `artifacts/<TICKET-KEY>/` | Agent outputs per ticket |
| `evals/` | Rubrics and cases for checking agents |
| `docs/` | Architecture, workflow, standards, anti-patterns |

Global agent rules: `.github/copilot-instructions.md`. Version history: `CHANGELOG.md`.
