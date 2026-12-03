# Samio for Schools — plugin (skills + connector)

Public plugin package for the **Samio remote MCP server** (`https://mcp.samiolearning.com/mcp`). It bundles the connector reference and four skills:

| Skill | Use it when |
|---|---|
| `samio-setup` | the Samio tools are missing or a teacher tool asks to connect the account |
| `samio-curriculum-lookup` | "what does grade 3 maths cover in Spain?" — primary-school curricula, 50 countries (56 curricula) |
| `samio-lesson-planning` | a connected teacher wants a term plan, week lessons, materials, a quiz, or to see how a class is doing on its plan |
| `samio-worksheet-from-standard` | drafting a worksheet in chat, grounded in one curriculum unit |

The server and its tools are documented at https://samiolearning.com/developers#mcp. The server has 19 tools. Four work without an account (curriculum coverage, standards search, unit detail, pricing); the 15 teacher tools require connecting a Samio for Schools account through OAuth on samiolearning.com. Challenges are created as drafts. No student names or individual results cross the connector.

## Layout

- `.claude-plugin/plugin.json`, `.mcp.json`, `skills/` — Claude plugin format (Claude Code, Cowork). Install locally with `claude plugin add /path/to/samio-plugin` or validate with `claude plugin validate .`.
- `plugin.json`, `mcp.json`, `skills/` — OpenAI portable plugin format (ChatGPT / Codex plugin submission, "With MCP" path). The same `skills/` directory serves both.

## Directory submissions

- Anthropic plugin directory (Cowork + Claude Code): submit this repository's GitHub URL at https://claude.ai/admin-settings/directory/submissions/plugins/new or https://platform.claude.com/plugins/submit (repo must stay public).
- OpenAI Plugins Directory: submit through the plugin portal, path *With MCP*, server URL above, and upload `skills/` (or import them from the tool scan).

## License

MIT — see `LICENSE`. The server itself and Samio for Schools are proprietary; this package contains only configuration and instructions.
