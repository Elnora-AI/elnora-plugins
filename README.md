# Elnora Plugins — AI-Powered Bioprotocol Generation

The [Elnora AI Platform](https://elnora.ai) for generating, optimizing, and managing bioprotocols and lab workflows. This marketplace provides a Claude Code plugin with **18 Agent Skills** + an MCP server declaration covering **221 public CLI commands** and **131 scoped MCP tools** across **28 canonical scopes**.

## Installation (Claude Code)

There are three paths, depending on your setup. Path 1 is recommended.

### Path 1: CLI + Plugin (recommended)

One command installs everything — CLI, plugin (skills + MCP), authentication. Pick the line for your OS or package manager:

**macOS / Linux**

```bash
curl -fsSL https://cli.elnora.ai/install.sh | bash
```

**Windows**

```powershell
irm https://cli.elnora.ai/install.ps1 | iex
```

**npm (any OS with Node.js 20+)**

```bash
npm install -g @elnora-ai/cli
```

**Homebrew (macOS / Linux)**

```bash
brew install elnora-ai/cli/elnora
```

The installer prompts for your API key, then `elnora setup claude` registers the plugin. First MCP use triggers OAuth (one browser click), then cached.

### Path 2: Plugin only — OAuth in browser

Prefer browser-based OAuth, or running without a CLI? Install the plugin alone. In Claude Code:

```
/plugin
# Choose: Add marketplace → Elnora-AI/elnora-plugins
/plugin
# Choose: Enable → elnora
```

Plugin provides: 18 skills + MCP declaration. Say "Use Elnora to list my tasks" — Claude invokes MCP, triggers OAuth on first use, then cached. No CLI needed.

### Path 3: Advanced — API key MCP (CI / skip OAuth)

If you prefer API key auth over OAuth (useful for CI or non-interactive environments):

```bash
claude mcp add elnora --transport http --scope user \
  https://mcp.elnora.ai/mcp \
  --header "X-API-Key: <your-key-from-platform.elnora.ai>"
```

Use this instead of the plugin's built-in MCP declaration. If the plugin is also enabled, you'll have two entries named "elnora" — pick one or the other, don't enable both.

## Installation (other platforms)

For Cursor, Codex, VS Code Copilot, Gemini CLI, and any other MCP-compatible client, configure the Elnora MCP server as follows.

### MCP Server Config

Use this config snippet wherever your platform expects MCP server definitions:

```json
{
  "mcpServers": {
    "elnora": {
      "type": "http",
      "url": "https://mcp.elnora.ai/mcp"
    }
  }
}
```

### Cursor

Add the MCP config above to `.cursor/mcp.json`, then copy skills:

```bash
cp -r elnora/skills/* .cursor/skills/
```

### OpenAI Codex

```bash
codex mcp add elnora -- https://mcp.elnora.ai/mcp
cp -r elnora/skills/* .codex/skills/
```

### VS Code Copilot

Add the MCP config above to `.vscode/mcp.json`. Skills are loaded from `.vscode/skills/`:

```bash
cp -r elnora/skills/* .vscode/skills/
```

### Gemini CLI

Add the MCP config to your Gemini settings, then copy skills:

```bash
cp -r elnora/skills/* .gemini/skills/
```

### Generic MCP Client

Point any MCP-compatible client at:

```
https://mcp.elnora.ai/mcp
```

## Authentication

The Elnora MCP server supports two authentication methods:

- **OAuth 2.1** — A browser popup opens automatically on first connection; no manual configuration. Best for interactive clients (Claude Code, Cursor, VS Code).
- **API Key** — Generate a key at [platform.elnora.ai](https://platform.elnora.ai) and send it in a request header. Best for CI, scripts, and non-interactive clients. Use **either**:
  - `X-API-Key: <your-key>` — the standard header, or
  - `Authorization: Bearer <your-key>` — if your client only exposes a single bearer/token field.

## For coding agents

Running Codex, Cursor, Aider, Continue, Amp, Jules, or Roo? Two files are written for agents rather than humans:

- **[`AGENTS.md`](AGENTS.md)** — usage conventions: the MCP endpoint, the `elnora_*` tools, and a dispatch table mapping user intent to the right skill. Auto-loaded at repo root by most agent harnesses.
- **[`INSTALL_FOR_AGENTS.md`](INSTALL_FOR_AGENTS.md)** — a gated, step-by-step setup runbook (verify → authenticate → copy skills → smoke test), with browser-assist offers for the OAuth and API-key steps.

## Available Plugins

| Plugin | Description |
|--------|-------------|
| `elnora` | Connect to the Elnora AI Platform for bioprotocol generation, task management, file workflows, routines, skills, usage analytics, and knowledge sources |

## Available Skills

All 18 skills are auto-generated from the canonical Capability Registry in [`@elnora-ai/cli`](https://github.com/Elnora-AI/elnora-cli):

| Skill | Description |
|-------|-------------|
| `elnora-platform` | Router — directs requests across the 18 Elnora skills, global CLI flags, diagnostics, and error contracts |
| `elnora-tasks` | Create and message tasks, generate protocols, stream/poll responses, inspect work records and served-model provenance, and run headless workflows |
| `elnora-files` | Upload, download, edit, version, share, search, extract, and execute workspace files across all 449 supported formats |
| `elnora-folders` | Browse, create, rename, move, copy, archive, restore, share, and audit Knowledge Base folders and ACL inheritance |
| `elnora-search` | Search across tasks, filenames, full-text file content, and all accessible resources |
| `elnora-orgs` | Inspect and manage organizations, members, directory, SSO status, compliance data exports, shared library, and audit logs |
| `elnora-review` | List, approve, or reject Knowledge Base auto-tidy review queue proposals |
| `elnora-routines` | Manage scheduled (`time`) and slash-command (`command`) unattended routines |
| `elnora-skills` | Manage versioned personal (`user`) and organization (`org`) skills and workflows |
| `elnora-credits-usage` | Inspect prepaid credit balances, usage ledgers, activity CSV exports, saved views, and spend limits |
| `elnora-sources` | Connect, inspect, sync, pause, and recover external Knowledge Sources (SharePoint, OneDrive, Google Drive) |
| `elnora-connections` | Browse the provider catalog, check Slack integration status, and manage personal MCP/REST connections |
| `elnora-models` | Inspect the model catalogue, active policy, ZDR preview, own-key coverage gaps, and submit task budget requests |
| `elnora-design` | Read, update, or reset the organization `DESIGN.md` brand profile and manage the deliverable logo |
| `elnora-secrets` | Read-only inventory of saved organization and personal secret metadata (never returns secret values) |
| `elnora-account` | Check active identity (`whoami`), account profile, legal agreements, read-only API key inventory, and product feedback |
| `elnora-bulk` | Run bounded-concurrency batch operations across up to 50 files, tasks, or Knowledge Base review items |
| `elnora-agent` | Overview of what the cloud Elnora Agent can do inside a task (PubMed, ArXiv, scientific tools, sandboxed code execution, memory) |

## Versioning & releasing

This plugin is a distribution of the [`@elnora-ai/cli`](https://github.com/Elnora-AI/elnora-cli) skills, so **its version tracks the CLI**. On each CLI release (and on a weekly schedule via `.github/workflows/skills-sync.yml`), skills are regenerated from `@elnora-ai/cli` via `pnpm run skills:generate` and validated before opening a PR. There is no independent plugin version — the `version` you see is the CLI version. (The `CHANGELOG.md` in this repo is frozen history from before this change; the changelog that matters is the [CLI's](https://github.com/Elnora-AI/elnora-cli/blob/main/CHANGELOG.md).)

**Releasing a change to this repo:** the marketplace is served from the **default branch** — Claude Code clones the repo and `git pull`s `main` on `claude plugin marketplace update`. So a plugin-only change (README, CI, docs) "releases" simply by **merging to `main`**; there's no tag or publish step. Only bump `plugin.json` `version` by hand if you make a change that affects the *installed* runtime (e.g. the MCP server URL) and it must reach already-installed users before the next CLI release; otherwise let the next CLI sync carry the version forward.

## Links

- **Website**: [elnora.ai](https://elnora.ai)
- **Developer Docs**: [docs.elnora.ai](https://docs.elnora.ai)
- **Agent Skills Standard**: [agentskills.io](https://agentskills.io)
- **MCP Endpoint**: [mcp.elnora.ai/mcp](https://mcp.elnora.ai/mcp)
- **For agents**: [AGENTS.md](AGENTS.md) · [INSTALL_FOR_AGENTS.md](INSTALL_FOR_AGENTS.md)
- **Issues**: [GitHub Issues](https://github.com/Elnora-AI/elnora-plugins/issues)

## License

[Apache-2.0](LICENSE)
