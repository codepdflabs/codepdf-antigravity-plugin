# CodePDF Plugin for Google Antigravity

Native Antigravity plugin bundling the **CodePDF Streamable HTTP MCP server**, consolidated `rules/AGENTS.md`, and the `codepdf` skill.

## Structure

```text
plugins/antigravity/
├── plugin.json               # Plugin manifest
├── mcp_config.json           # Streamable HTTP MCP server (https://codepdf.dev/api/mcp)
├── rules/
│   └── AGENTS.md             # Consolidated 1-Call Fast Path rules
└── skills/
    └── codepdf/
        └── SKILL.md          # CodePDF template & 23-library codegen skill
```

## Install

- **Workspace-scoped (shared via Git):** Copy this folder to `.agents/plugins/codepdf/` in your project root.
- **Global (all workspaces):** Copy this folder to `~/.gemini/config/plugins/codepdf/`.
- **Or install via CLI:**
  ```bash
  agy plugin install ./integrations/plugins/antigravity
  ```
