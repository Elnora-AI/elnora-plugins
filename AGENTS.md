# AGENTS.md

Universal guide for any coding agent working with `elnora-plugins`. Read natively by Codex, Cursor, Aider, Continue, Amp, Jules, and Roo. Claude Code reads `CLAUDE.md` instead — note that this repo's `CLAUDE.md` is the marketplace-maintainer guide, not a copy of this file (see [Claude Code](#claude-code) below).

## What this is

`elnora-plugins` is the Elnora AI plugins marketplace: one Claude Code plugin (`elnora`) bundling **18 Agent Skills** plus an **MCP server declaration** for the Elnora AI Platform at `https://mcp.elnora.ai/mcp`. Skills are deterministically generated from the canonical Elnora Capability Registry in [`@elnora-ai/cli`](https://github.com/Elnora-AI/elnora-cli), covering **221 public CLI commands** and **131 scoped MCP tools** across **28 canonical scopes**. It ships client-side configuration and skills only — no server code and no credentials.

Every skill documents both CLI commands (`elnora --compact <group> <action>`) and MCP tools named `elnora_*` (e.g. `elnora_health_check`, `elnora_whoami`, `elnora_tasks_list`, `elnora_tasks_create`). Under a namespaced MCP client the same tools surface as `elnora__elnora_*` (or `mcp__elnora__elnora_*` in Claude Code).

## Setup

Every platform needs two things: (1) the MCP server connection and (2) the skill files copied into your tool's skills directory.

MCP config — use wherever your platform expects MCP server definitions:

```json
{ "mcpServers": { "elnora": { "type": "http", "url": "https://mcp.elnora.ai/mcp" } } }
```

Skills:

```sh
cp -r elnora/skills/* <your-tool-skills-dir>/   # e.g. .cursor/skills, .codex/skills, .vscode/skills, .gemini/skills
```

Authentication happens on the first MCP call — OAuth 2.1 (browser popup, recommended) or an API key generated at `platform.elnora.ai`. For a guided, gated walkthrough (verify → auth → smoke test), point your agent at [`INSTALL_FOR_AGENTS.md`](INSTALL_FOR_AGENTS.md).

## Dispatch — which skill for what

| User intent | Skill | Representative MCP tools |
|---|---|---|
| General "how do I use Elnora" / routing / global flags / diagnostics | `elnora-platform` | `elnora_health_check`, `elnora_whoami` (routes to domain skills below) |
| Tasks, messages, protocol generation, work records, model calls, live runs | `elnora-tasks` | `elnora_tasks_create`, `elnora_tasks_send`, `elnora_protocols_generate`, `elnora_tasks_workRecord` |
| Files — upload, download, edit, version, share, formats (449), sandbox run | `elnora-files` | `elnora_files_list`, `elnora_files_download`, `elnora_files_uploadContent`, `elnora_files_formats`, `elnora_files_run` |
| Knowledge Base folders, trees, ACL sharing, inheritance, sharing drift | `elnora-folders` | `elnora_folders_roots`, `elnora_folders_tree`, `elnora_folders_create`, `elnora_folders_share` |
| Search tasks, files, full-text file content, or everything | `elnora-search` | `elnora_search_all`, `elnora_search_tasks`, `elnora_search_files`, `elnora_search_fileContent` |
| Organizations, members, directory, SSO status, exports, shared library, audit log | `elnora-orgs` | `elnora_orgs_list`, `elnora_orgs_export`, `elnora_library_files`, `elnora_audit_list` |
| Knowledge Base auto-tidy review queue proposals (approve / reject) | `elnora-review` | `elnora_review_list`, `elnora_review_approve`, `elnora_review_reject` |
| Scheduled (`time`) and slash-command (`command`) routines | `elnora-routines` | `elnora_routines` (`list`, `create`, `runNow`, `versions`) |
| Personal (`user`) and organization (`org`) skills & workflows | `elnora-skills` | `elnora_skills` (`list`, `get`, `update`, `publish`, `restore`) |
| Prepaid credits, billing status, usage ledgers, activity CSV, spend limits | `elnora-credits-usage` | `elnora_credits_usage` (`balance`, `query`, `activityCsv`, `limits`) |
| External Knowledge Sources (SharePoint, OneDrive, Google Drive sync) | `elnora-sources` | `elnora_sources` (`list`, `items`, `sync`, `update`) |
| Provider catalog, Slack status, personal MCP/REST connections | `elnora-connections` | `elnora_connections` (`registry`, `list`, `slack`, `create`, `probe`) |
| Model catalogue, active policy, ZDR preview, own-key gaps, budget requests | `elnora-models` | `elnora_models` (`catalogue`, `policy`, `zdrPreview`, `createBudgetRequest`) |
| Organization `DESIGN.md` brand profile and deliverable logo | `elnora-design` | `elnora_design` (`get`, `update`, `uploadLogo`, `deleteLogo`) |
| Read-only organization and personal saved secret metadata | `elnora-secrets` | `elnora_secrets` (`list`, `mine`) |
| Identity (`whoami`), account profile, legal agreements, API keys (read-only), feedback | `elnora-account` | `elnora_whoami`, `elnora_account_get`, `elnora_api-keys_list`, `elnora_feedback_submit` |
| Bounded-concurrency bulk operations (up to 50 files, tasks, or review items) | `elnora-bulk` | `elnora_bulk` (`filesUploadContent`, `filesMove`, `reviewApprove`) |
| What the cloud agent can do inside a task (PubMed, ArXiv, scientific tools, sandbox, memory) | `elnora-agent` | Interacted with via `elnora-tasks` (`elnora_tasks_create`, `elnora_tasks_send`) |

A read-only `elnora_health_check` proves the MCP connection; `elnora_whoami` or `elnora_tasks_list` proves auth works.

## Pitfalls

- **Auto-generated from `@elnora-ai/cli`.** Files under `elnora/skills/*/SKILL.md` are generated by `pnpm run skills:generate` in `Elnora-AI/elnora-cli` and kept current by `.github/workflows/skills-sync.yml`. Do not hand-edit generated skill tables without updating the upstream registry.
- **Skill dir must match `name`.** A skill's directory name must equal the `name:` in its `SKILL.md` frontmatter — CI (`Validate Skills`) fails otherwise.
- **Two "elnora" servers.** If you register the API-key MCP manually (`claude mcp add elnora …`) AND enable the plugin, you get two servers both named `elnora`. Use one, not both.
- **OAuth is per-client.** Tokens are stored and refreshed by your MCP client, never by files in this repo. There is nothing to persist here.

## Safety

Client-side config + skills only; no secrets in-repo. `.env` and `*.local` files are gitignored, and secret scanning (`gitleaks`) plus CodeQL run on every PR. Agent Skills execute in your tool's context — only install marketplaces you trust and review skill files before running them in a privileged environment. Report vulnerabilities privately per [`.github/SECURITY.md`](.github/SECURITY.md) (security@elnora.ai) — do not open a public issue.

## Claude Code

The plugin provides a native slash command, the 18 skills, and the MCP declaration. Install as **two separate slash commands** (paste the first, wait for it to finish, then paste the second):

```
/plugin marketplace add https://github.com/Elnora-AI/elnora-plugins.git
```

```
/plugin install elnora@elnora-plugins
```

Surface: `/elnora:protocol <description>` generates a bioprotocol; the 18 skills auto-load and route by intent. Definitions live in [`elnora/commands/`](elnora/commands/) and [`elnora/skills/`](elnora/skills/).

This repo already ships a `CLAUDE.md`, but it is the **marketplace-maintainer** guide (structure, skill spec, how to add a plugin) — a different audience from this file. Do **not** `ln -s AGENTS.md CLAUDE.md` here; the two are intentionally distinct.

## Per-harness install

- **Codex CLI** — `AGENTS.md` is auto-loaded at repo root. `codex mcp add elnora -- https://mcp.elnora.ai/mcp`, then `cp -r elnora/skills/* .codex/skills/`.
- **Cursor** — reads `AGENTS.md` natively. MCP in `.cursor/mcp.json`; `cp -r elnora/skills/* .cursor/skills/`.
- **VS Code Copilot** — MCP in `.vscode/mcp.json`; `cp -r elnora/skills/* .vscode/skills/`.
- **Gemini CLI** — MCP in your Gemini settings; `cp -r elnora/skills/* .gemini/skills/`.
- **Continue / Amp / Jules / Roo** — read `AGENTS.md` at repo root automatically; add the MCP config per that tool's convention.

## Contributing to this repo

Skill spec (agentskills.io): `name` is lowercase letters/digits/hyphens, ≤64 chars; `description` ≤1024 chars; body under 500 lines; the directory name matches the frontmatter `name`. Register new plugins in `.claude-plugin/marketplace.json`.

CI on every PR: `Validate Skills` (manifest + frontmatter checks), CodeQL (`actions`), and `gitleaks` secret scan. PR titles must be Conventional Commits — `feat`, `fix`, `chore`, `docs`, `ci`, `refactor`, `perf`, `test`, `revert`, `build`.
