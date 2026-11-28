# agentic-commands

Shared Claude Code workflow commands: GitHub PR comments and CI fixes. This repository is a single-plugin Claude Code marketplace. Each project that wants these shared settings mounts it as a git submodule under `.claude/shared/commands` and enables the plugin in its `.claude/settings.json`, so the same content is available in every project without copying files. Project-specific commands stay in the project's own `.claude/` directory; only content that applies to all projects belongs here.

Install from GitHub with a marketplace add and install:

```
/plugin marketplace add Tesla2000/agentic-commands
/plugin install agentic-commands@agentic-commands
```

Or mount it as a submodule and point the project settings at it:

```bash
git submodule add -b main git@github.com:Tesla2000/agentic-commands.git .claude/shared/commands
```

```json
"extraKnownMarketplaces": {"agentic-commands": {"source": {"source": "directory", "path": "./.claude/shared/commands"}}},
"enabledPlugins": {"agentic-commands@agentic-commands": true}
```

After changing this repository, bump `version` in `.claude-plugin/plugin.json` and run `claude plugin marketplace update agentic-commands` so the plugin cache picks up the change.
