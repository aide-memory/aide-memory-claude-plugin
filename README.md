# aide-memory — Claude Code plugin

[aide-memory](https://aide-memory.com) is a persistent, path-scoped memory layer for AI coding agents — your agent remembers what you taught it.

**Installing this plugin gives you aide-memory's MCP server immediately** — the 7 tools load on install via `npx`, no setup. Then run the **aide-memory-setup** skill (or just ask Claude to "set up aide-memory") to add the **automatic capture/recall hooks**:

```bash
npm install -g aide-memory
aide-memory init --no-mcp
```

`init --no-mcp` wires the six lifecycle hooks + rules + config. (This plugin already provides the MCP server, so `--no-mcp` avoids registering a duplicate.) Result: 7 tools + 6 hooks, working across Claude Code, Cursor, and Devin from one shared `.aide/memories/` store — git is the team-sync path.

## Install from this marketplace

```
/plugin marketplace add aide-memory/aide-memory-claude-plugin
/plugin install aide-memory@aide-memory
```

## What you get, and when

| | On install | After the setup skill |
|---|---|---|
| **MCP tools** (manual recall/remember) | ✅ immediately | ✅ |
| **Automatic capture/recall hooks** | — | ✅ |

## Why the hooks need a setup step

The hooks are aide-memory's headline feature — automatic recall before you read a file, a remember prompt when you correct the agent. They can't ship statically in a plugin: they need `aide-memory init` to create the project store (`.aide/`), config, and hook wiring. So the plugin bundles the MCP server (auto-loads) and the skill runs the real installer for the hooks.

## Links

- **Website / docs:** https://aide-memory.com
- **Main project:** https://github.com/aide-memory/aide-memory
- **npm:** https://www.npmjs.com/package/aide-memory

## License

Proprietary freeware — see [LICENSE](./LICENSE).
