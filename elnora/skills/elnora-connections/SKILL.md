---
name: elnora-connections
description: "Use when browsing the provider catalog, checking integration inventory or Slack status, or creating, updating, enabling, probing, and archiving personal MCP/REST connections (\"connections\", \"providers\", \"integration registry\", \"MCP connection\", \"probe connection\", \"Slack integration\")."
---

# Elnora Connections & Providers

Inspect integration providers, org catalog policy, and Slack status (`connections:read`), and manage personal (`scope=user`) MCP/REST connections (`connections:write`). All 11 operations consolidate into `elnora_connections(action=...)` over MCP.

## Access & Token Efficiency

- **CLI (preferred):** `elnora --compact <group> <command> ...` (add `--fields "id,name"` to project columns).
- **MCP:** Use the exact `elnora_*` tool names below (or `mcp__elnora__<tool>` in Claude Code); `compact` defaults to `true`.
- **Never fabricate tool or command names.** Use only the verified table below.

## Commands & MCP Mapping

| CLI Command | MCP Tool | Required Scopes | Key Inputs | Description |
| --- | --- | --- | --- | --- |
| `elnora connections create` | `elnora_connections` (`create`) | `connections:write` | **`--name`**, **`--url`**, `--transport`, `--headers-json`, `--allowed-tools`, +2 | Create a user-scoped MCP or REST API connection, optionally probing it immediately |
| `elnora connections delete` | `elnora_connections` (`delete`) | `connections:write` | **`<connection-id>`** | Archive a user-scoped connection and revoke its stored credentials |
| `elnora connections inventory` | `elnora_connections` (`inventory`) | `connections:read` | — | Read the organization-wide metadata inventory of MCP connections (Owner or Admin only) |
| `elnora connections list` | `elnora_connections` (`list`) | `connections:read` | `--scope`, `--include-archived` | List MCP connections, optionally including organization-owned or archived connections |
| `elnora connections probe` | `elnora_connections` (`probe`) | `connections:write` | **`<connection-id>`** | Probe a user-scoped connection and list the tools it exposes |
| `elnora connections providers` | `elnora_connections` (`providers`) | `connections:read` | — | List integration providers and vendor metadata |
| `elnora connections registry` | `elnora_connections` (`registry`) | `connections:read` | — | Read the provider-neutral integration catalog and organization policy state |
| `elnora connections set-default` | `elnora_connections` (`setDefault`) | `connections:write` | **`<connection-id>`** | Mark a user-scoped connection as the default account for its provider |
| `elnora connections set-enabled` | `elnora_connections` (`setEnabled`) | `connections:write` | **`<connection-id>`**, **`--enabled`** | Enable or pause a user-scoped connection |
| `elnora connections slack` | `elnora_connections` (`slack`) | `connections:read` | — | Read the Slack integration status for the active organization |
| `elnora connections update` | `elnora_connections` (`update`) | `connections:write` | **`<connection-id>`**, `--name`, `--url`, `--transport`, `--headers-json`, +2 | Update a user-scoped connection's endpoint, headers, tool allowlist, or saved key reference |

## Notes

- **Scope boundary:** Machine credentials can only mutate personal (`user`-scoped) connections for org-approved providers; org-wide connector policy and OAuth browser flows remain interactive-only.

## Examples

```bash
elnora --compact connections registry
elnora --compact connections list --scope all
elnora --compact connections slack
elnora --compact connections create --name "Lab LIMS" --url "https://lims.example.org/mcp" --connect
elnora --compact connections probe <CONNECTION_ID>
```
