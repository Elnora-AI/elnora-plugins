# Elnora Plugin

Connect AI agents to the [Elnora AI Platform](https://elnora.ai) for bioprotocol generation, task management, file workflows, routines, skills, usage analytics, and Knowledge Base operations.

## What is Elnora?

Elnora is an AI-powered platform that helps researchers generate, optimize, and manage bioprotocols and lab workflows. This plugin bundles an MCP server connection with **18 auto-generated Agent Skills** that teach your AI agent how to use Elnora effectively.

## MCP Server

**Endpoint**: `https://mcp.elnora.ai/mcp`

### Authentication

- **OAuth 2.1** (recommended): Browser popup on first connection, automatic token refresh
- **API Key**: Create at [platform.elnora.ai](https://platform.elnora.ai) > Settings > API Keys, pass in `X-API-Key` or `Authorization: Bearer`

## Capabilities

**221 public CLI commands** and **131 scoped MCP tools** across **28 canonical scopes**. All tools are discoverable through your MCP client's tool listing or via the `elnora` CLI.

| Domain | Skill | What you can do |
|--------|-------|-----------------|
| Tasks & Protocols | `elnora-tasks` | Create tasks, stream/poll responses, generate protocols, inspect work records and model provenance, run `elnora run` |
| Files (449 formats) | `elnora-files` | Upload, download, edit, version, share, extract text/OCR, and run scripts in isolated sandboxes |
| Folders & ACLs | `elnora-folders` | Walk folder trees, create/move/copy/archive/restore folders, manage ACL shares and sharing drift |
| Search | `elnora-search` | Full-text search across tasks, filenames, file contents, and all accessible resources |
| Organizations, Library & Audit | `elnora-orgs` | Inspect orgs, directory, SSO status, compliance exports, shared library, and audit logs |
| KB Review Queue | `elnora-review` | List, approve, or reject Knowledge Base auto-tidy proposals |
| Routines | `elnora-routines` | Create, update, trigger, version, and take over scheduled and slash-command routines |
| Skills & Workflows | `elnora-skills` | List, read, edit, restore, and publish personal and organization skills |
| Credits, Usage & Limits | `elnora-credits-usage` | Query prepaid balances, usage ledgers, activity CSV exports, saved views, and spend limits |
| Knowledge Sources | `elnora-sources` | Connect, inspect, sync, pause, and recover SharePoint, OneDrive, and Google Drive sync pipelines |
| Connections & Providers | `elnora-connections` | Browse provider catalog, inspect Slack status, and manage personal MCP/REST connections |
| Models & Budget Requests | `elnora-models` | Inspect model catalogue, active policy, ZDR preview, own-key gaps, and submit task budget requests |
| Design Profile | `elnora-design` | Manage organization `DESIGN.md` brand profile and deliverable logo |
| Secrets Metadata | `elnora-secrets` | Read-only inventory of saved org and personal secret metadata (never returns secret values) |
| Account, Identity & Keys | `elnora-account` | Check `whoami`, profile, legal agreements, read-only API key metadata/policy, and feedback |
| Bulk Operations | `elnora-bulk` | Bounded-concurrency batch upload, download, move, archive, share, and review approval (up to 50 items) |
| Cloud Agent | `elnora-agent` | PubMed, ArXiv, 2,100+ scientific tools, workspace files, cross-task memory, and Python/R/Shell execution |

See the individual [skill files](skills/) for full command and MCP tool reference with scopes, parameters, and examples.

## Skills

| Skill | Description |
|-------|-------------|
| `elnora-platform` | Router — directs queries across all 18 skills, global flags, diagnostics, and exit codes |
| `elnora-tasks` | Task conversations, protocol generation, work records, provenance, and `elnora run` |
| `elnora-files` | File upload, binary-safe download, editing, versioning, sharing, formats, and execution |
| `elnora-folders` | Knowledge Base folder trees, ACL sharing, inheritance narrowing, and drift checks |
| `elnora-search` | Full-text search across tasks, filenames, and file content |
| `elnora-orgs` | Organization settings, directory, SSO status, compliance exports, shared library, and audit log |
| `elnora-review` | Knowledge Base auto-tidy review queue approvals and rejections |
| `elnora-routines` | Scheduled (`time`) and slash-command (`command`) routines |
| `elnora-skills` | Personal (`user`) and organization (`org`) versioned skills and workflows |
| `elnora-credits-usage` | Prepaid credits, usage ledgers, activity CSV exports, saved views, and spend limits |
| `elnora-sources` | External Knowledge Source sync pipelines (SharePoint, OneDrive, Google Drive) |
| `elnora-connections` | Provider catalog, Slack integration status, and personal MCP/REST connections |
| `elnora-models` | Model catalogue, active policy, ZDR preview, own-key gaps, and budget requests |
| `elnora-design` | Organization `DESIGN.md` brand profile and deliverable logo |
| `elnora-secrets` | Read-only organization and personal saved secret metadata |
| `elnora-account` | Active identity (`whoami`), account profile, agreements, read-only API keys, and feedback |
| `elnora-bulk` | Bounded-concurrency bulk operations across files, tasks, and review items |
| `elnora-agent` | Cloud Elnora Agent scientific tools, literature search, memory, and sandbox capabilities |

## Commands

| Command | Description |
|---------|-------------|
| `/elnora:protocol` | Quick protocol generation — describe what you need |

## Example Workflows

### Generate a protocol
> "Use Elnora to generate a HEK 293 cell maintenance protocol"

### Search and read files
> "Search my Elnora files for PCR protocols, then show me the latest one"

### Manage tasks
> "Show my active Elnora tasks and get the messages from the latest one"

## Support

- [GitHub Issues](https://github.com/Elnora-AI/elnora-plugins/issues)
- [support@elnora.ai](mailto:support@elnora.ai)
- [security@elnora.ai](mailto:security@elnora.ai)
