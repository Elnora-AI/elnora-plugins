# CLAUDE.md — Elnora Plugins Marketplace

This repository is the Elnora AI plugin marketplace for Claude Code. It holds one thing: `.claude-plugin/marketplace.json`, which says where each plugin is.

## Where the plugin is

The `elnora` plugin is in the [`plugin/`](https://github.com/Elnora-AI/elnora-cli/tree/main/plugin) folder of `Elnora-AI/elnora-cli`: its skills, its command, and its `plugin.json` with the version and the MCP server. Change it there. Its version is set by the CLI's release, and people get an update only when that version changes.

Keep the marketplace name (`elnora-plugins`) and the plugin name (`elnora`). Existing installs are tied to `elnora@elnora-plugins`.

## Testing Locally

```bash
/plugin marketplace add ./
/plugin install elnora@elnora-plugins
```

This tests only the marketplace entry. To test a change to the plugin, run `claude --plugin-dir ./plugin` in the CLI repository.

## Adding a New Plugin

Add an entry to `.claude-plugin/marketplace.json` that points to the repository and folder of the plugin.
