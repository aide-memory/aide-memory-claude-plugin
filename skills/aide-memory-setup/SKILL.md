---
description: Finish enabling aide-memory by installing its automatic capture/recall hooks. Use when the user wants their agent to remember preferences, decisions, and area knowledge across sessions, or asks to set up aide-memory. The MCP tools are already provided by this plugin; this adds the hooks.
---

# Enable aide-memory's hooks

This plugin already provides aide-memory's MCP server — the 7 tools (`aide_recall`, `aide_remember`, `aide_update`, `aide_forget`, `aide_search`, `aide_memories`, `aide_import`) work as soon as the plugin is installed. To add the **automatic** capture/recall hooks, run:

1. Install the CLI globally (Node.js 18+):
   ```bash
   npm install -g aide-memory
   ```
2. Initialize hooks + rules + config. The plugin already wires the MCP server, so skip it with `--no-mcp`:
   ```bash
   aide-memory init --no-mcp
   ```
   This installs the six lifecycle hooks into `.claude/settings.json` and writes the rules at `.claude/rules/aide-memory.md`.
3. Start a fresh Claude Code session so the hooks register.

After this you have the 7 MCP tools (from the plugin) plus the 6 hooks (from init), scoped to the files you touch. Memories are JSON files under `.aide/memories/`, so `git push` / `git pull` is the team-sync path. The same store is shared across Claude Code, Cursor, and Devin.

Full docs: https://aide-memory.com/docs
