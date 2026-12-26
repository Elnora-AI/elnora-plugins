---
name: elnora-sources
description: "Use when connecting, listing, inspecting imported items for, syncing, pausing, stopping, recovering, or removing external Knowledge Sources such as SharePoint, OneDrive, or Google Drive (\"knowledge source\", \"SharePoint sync\", \"Google Drive sync\", \"sync source\", \"source items\")."
---

# Elnora Knowledge Sources

Manage external Knowledge Source sync pipelines (SharePoint, OneDrive, Google Drive). All 8 operations consolidate into `elnora_sources(action=...)` over MCP.

## Access & Token Efficiency

- **CLI (preferred):** `elnora --compact <group> <command> ...` (add `--fields "id,name"` to project columns).
- **MCP:** Use the exact `elnora_*` tool names below (or `mcp__elnora__<tool>` in Claude Code); `compact` defaults to `true`.
- **Never fabricate tool or command names.** Use only the verified table below.

## Commands & MCP Mapping

| CLI Command | MCP Tool | Required Scopes | Key Inputs | Description |
| --- | --- | --- | --- | --- |
| `elnora sources create` | `elnora_sources` (`create`) | `sources:write` | **`<connection-id>`**, `--link`, `--own-drive`, `--scope` | Connect a provider folder or drive as a knowledge source and start its first sync |
| `elnora sources delete` | `elnora_sources` (`delete`) | `sources:write` | **`<source-id>`** | Remove a knowledge source and archive its synced copies |
| `elnora sources items` | `elnora_sources` (`items`) | `sources:read` | **`<source-id>`**, `--status`, `--limit`, `--offset` | List imported items for a knowledge source with pagination and optional status filtering |
| `elnora sources list` | `elnora_sources` (`list`) | `sources:read` | — | List knowledge sources, provider connections, and sync status |
| `elnora sources recover` | `elnora_sources` (`recover`) | `sources:write` | **`<source-id>`** | Recover files archived by removing a knowledge source (Owner or Admin only) |
| `elnora sources stop` | `elnora_sources` (`stop`) | `sources:write` | **`<source-id>`** | Stop a running or queued knowledge-source synchronization |
| `elnora sources sync` | `elnora_sources` (`sync`) | `sources:write` | **`<source-id>`** | Start a manual synchronization run for a knowledge source |
| `elnora sources update` | `elnora_sources` (`update`) | `sources:write` | **`<source-id>`**, **`--enabled`** | Enable or disable scheduled synchronization for a knowledge source |

## Examples

```bash
elnora --compact sources list
elnora --compact sources items <SOURCE_ID> --limit 50
elnora --compact sources sync <SOURCE_ID>
elnora --compact sources update <SOURCE_ID> --enabled
```
