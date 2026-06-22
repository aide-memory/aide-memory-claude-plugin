# aide-memory — Claude Code plugin

[aide-memory](https://aide-memory.com) is a persistent, path-scoped memory layer for AI coding agents — your agent remembers what you taught it.

This plugin ships an onboarding **skill** that installs and enables aide-memory in your project. From Claude Code, run:

```
/aide-memory:aide-memory-setup
```

…or just ask Claude to "set up aide-memory." The skill walks through:

```bash
npm install -g aide-memory
aide-memory init
```

`aide-memory init` wires the full experience — the MCP server (7 tools), the 6 lifecycle hooks (automatic capture & recall, scoped to the files you touch), and the rules file — into the project. It works across Claude Code, Cursor, and Devin from one shared `.aide/memories/` store; git is the team-sync path.

## Why a skill, not a bundled server?

aide-memory's value is the **hooks** (automatic capture & recall) plus the MCP server and rules, all wired together by `aide-memory init`. This plugin makes that one command discoverable and guided inside Claude Code, rather than shipping a partial copy that would miss the hooks.

## Links

- **Website / docs:** https://aide-memory.com
- **Main project:** https://github.com/aide-memory/aide-memory
- **npm:** https://www.npmjs.com/package/aide-memory

## License

Proprietary freeware — see [LICENSE](./LICENSE).
