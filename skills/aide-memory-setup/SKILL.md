---
description: Install and enable aide-memory (persistent cross-session memory) in this project. Use when the user wants their agent to remember preferences, decisions, and area knowledge across sessions, or asks to set up aide-memory.
---

# Set up aide-memory

aide-memory is a persistent, path-scoped memory layer for AI coding agents. To enable it in this project:

1. Install it globally (Node.js 18+ required):
   ```bash
   npm install -g aide-memory
   ```
2. Initialize it in the project root:
   ```bash
   aide-memory init
   ```
   This wires the aide-memory MCP server into `.mcp.json`, installs the six lifecycle hooks into `.claude/settings.json`, and writes the rules file at `.claude/rules/aide-memory.md`.
3. Start a fresh Claude Code session so the MCP server and hooks register.

After setup the agent has 7 MCP tools (`aide_recall`, `aide_remember`, `aide_update`, `aide_forget`, `aide_search`, `aide_memories`, `aide_import`) and 6 hooks that automatically nudge recall before you touch a file and prompt remember when you correct the agent — scoped to the files being worked on. Memories are JSON files under `.aide/memories/`, so `git push` / `git pull` is the team-sync path. Personal preferences stay gitignored; shared memories travel with the repo.

Full docs: https://aide-memory.com/docs
