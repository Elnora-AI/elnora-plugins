---
name: elnora-platform
description: "Use when asked about \"Elnora platform\", \"elnora CLI\", \"platform API\", \"platform overview\", \"what commands are available\", \"elnora help\", or any general Elnora Platform question that does not match a single domain. Routes to domain sub-skills for token-efficient guidance."
---

# Elnora Platform Router

Route Elnora Platform requests to the single matching domain sub-skill. The platform exposes **221 public CLI commands** and **131 scoped MCP tools** across **28 canonical scopes**.

## Tool Access

- **CLI via Shell (preferred, ~5x fewer tokens):** `elnora --compact <group> <action> ...`. Verify with `elnora --version` and `elnora whoami`.
- **Hosted or local MCP:** Call `elnora_*` tools (`mcp__elnora__elnora_*` in Claude Code) with camelCase arguments. `compact` defaults to `true`; pass `fields` to project columns.
- **Install if missing:**
  - CLI: `npm install -g @elnora-ai/cli` (or `curl -fsSL https://cli.elnora.ai/install.sh | bash`)
  - MCP: `https://mcp.elnora.ai/mcp` (OAuth 2.1 or `X-API-Key`)

## Routing Table

| Sub-skill | Trigger Keywords |
| --- | --- |
| `elnora-tasks` | task, protocol, send message, stream, provenance, work record, cancel, subagents, jobs, elnora run |
| `elnora-files` | file, upload, download, content, version, edit, office-text, extraction, share, move, copy, formats, run |
| `elnora-folders` | folder, KB folder, folder tree, roots, children, share folder, ACL, inheritance, sharing drift |
| `elnora-search` | search, find, query, full-text search, search tasks, search files |
| `elnora-orgs` | organization, org, members, directory, billing, invitations, SSO, org export, library, audit log |
| `elnora-review` | review queue, KB review, approve, reject, auto-tidy proposals |
| `elnora-routines` | routine, scheduled run, cron, run now, routine versions, take over routine |
| `elnora-skills` | skill, workflow, publish skill, restore skill, member skills |
| `elnora-credits-usage` | credits, balance, billing, usage, activity, CSV export, saved views, spend limits |
| `elnora-sources` | knowledge source, SharePoint, OneDrive, Google Drive, sync, recover source |
| `elnora-connections` | connection, provider, integration registry, MCP server connection, Slack status, probe |
| `elnora-models` | model catalogue, model policy, ZDR, own-key gaps, model changes, budget request |
| `elnora-design` | design profile, DESIGN.md, brand profile, logo, upload logo |
| `elnora-secrets` | secret, secrets metadata, saved keys, org secrets, personal secrets |
| `elnora-account` | whoami, account, profile, agreements, terms, API keys, key policy, feedback |
| `elnora-bulk` | bulk, batch upload, batch download, bulk move, bulk archive, bulk share, bulk approve |
| `elnora-agent` | agent capabilities, what can Elnora do, PubMed, scientific tools, bioinformatics tools, Python sandbox, memory |

## Global Flags (CLI)

| Flag | Effect |
| --- | --- |
| `--compact` | Minified JSON output — always use for agent workflows |
| `--fields "id,name"` | Return only specified fields |
| `--output <json/csv/table/markdown>` | Output format (non-TTY defaults to `json`) |
| `--profile <name>` | Select named auth profile from `~/.elnora/profiles.toml` |
| `--json` / `--md` / `--quiet` | Force JSON, Markdown, or suppress stderr chrome |

## Auth, Diagnostics & Utilities

| Command | MCP Tool | Purpose |
| --- | --- | --- |
| `elnora auth login` / `status` / `logout` / `profiles` / `validate` | _CLI-only_ | Manage `ELNORA_API_KEY` (`elnora_live_...`) and named profiles |
| `elnora whoami` | `elnora_whoami` | Inspect active user, bound organization, role, and granted scopes |
| `elnora health check` | `elnora_health_check` | Check platform API reachability |
| `elnora run <prompt>` | _CLI-only_ | Headless upload -> agent run -> download outputs -> provenance trace |
| `elnora doctor` / `config` / `setup` / `open` / `update` / `mcp` / `completion` | _CLI-only_ | Environment diagnostics, tool setup, and local MCP server |

## Error & Exit Code Contract

| Code | Exit | Action |
| --- | --- | --- |
| `VALIDATION_ERROR` | 2 | Check flags/UUIDs with `--help` |
| `AUTH_FAILED` | 3 | Check `ELNORA_API_KEY` or run `elnora auth login` |
| `NOT_FOUND` | 4 | Verify resource UUID |
| `RATE_LIMITED` | 5 | Respect `Retry-After` and back off |
| `SERVER_ERROR` | 6 | Retry later |
| `FORBIDDEN` | 1 | Run `elnora whoami` to inspect granted scopes |

## Positional Argument & Pagination Conventions

- Required string parameters ending in `Id` (`taskId`, `fileId`, `folderId`, `orgId`) are positional on CLI; all other inputs are `--kebab-case` flags (camelCase on MCP).
- List commands accept `--page` (default 1) and `--page-size` (default 25, max 100); message streams use cursor pagination (`--cursor`, `--limit`).
