---
name: samio-setup
description: Connect the Samio for Schools MCP server and, when the user is a teacher, link their Samio account. Use when the samio tools are missing, a tool answers "requires connecting your Samio for Schools account", or the user asks how to set Samio up.
---

# Setting up Samio for Schools

## What the server is
`https://mcp.samiolearning.com/mcp`, a remote MCP server (Streamable HTTP) with 19 tools.

- **No account needed (4):** `list_countries_grades_subjects`, `search_curriculum_standards`, `get_curriculum_unit`, `get_pricing_for_country`.
- **Teacher tools (15), need the user's Samio for Schools account:** `get_my_account`, `list_my_classes`, `create_topic_plan`, `get_topic_plan`, `get_topic_plan_week`, `list_topic_plans`, `list_material_types`, `generate_teaching_material`, `get_teaching_material`, `list_teaching_materials`, `generate_challenge`, `get_challenge`, `search_knowledge_facts`, `get_class_curriculum_progress`, `get_class_app_path`.

## Steps
1. If no `samio` tools are available, add the server:
   - Claude Code: `claude mcp add --transport http samio https://mcp.samiolearning.com/mcp`
   - claude.ai: Customize → Connectors → Add custom connector, paste the URL, keep "Sign in when needed".
   - ChatGPT (Business, Enterprise or Edu, web): Plugins → + → Add custom MCP server, the URL under Connection, authentication OAuth → Create as a plugin. In a Business workspace only admins and owners can add one.
2. Call `list_countries_grades_subjects` once to confirm the connection works.
3. When a teacher tool answers that the account must be connected, tell the user to click **Connect** (or **Sign in** / **Authenticate**) on the Samio connector: a Samio page opens, they sign in with their Samio for Schools login (the same as the dashboard at schools.samiolearning.com), review the requested permissions and approve. Then retry the tool. `get_my_account` shows who is connected and which permissions were granted.
4. Never ask the user for their Samio password in chat. The login always happens on samiolearning.com.

## Permissions the user will see
`classes:read` (class names and student counts, never student names), `plans:write`, `materials:write`, `challenges:write`, `knowledge:read`, `analytics:read` (class-level curriculum coverage and app-path counts only). If a tool answers `AGENT_SCOPE_MISSING`, the user declined that permission: they reconnect and approve it. Access can be revoked at any time in the dashboard under Settings → Connected apps.
