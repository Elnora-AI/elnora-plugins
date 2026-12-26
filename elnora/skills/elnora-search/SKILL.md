---
name: elnora-search
description: "Use when searching across Elnora tasks, files, or full-text file content by keyword (\"search tasks\", \"search files\", \"search everything\", \"full-text search\", \"find protocol\")."
---

# Elnora Search

Search across tasks (including task messages), filenames, and full-text file contents. For fast filename-only lookup across KB and task files, see also `files search`.

## Access & Token Efficiency

- **CLI (preferred):** `elnora --compact <group> <command> ...` (add `--fields "id,name"` to project columns).
- **MCP:** Use the exact `elnora_*` tool names below (or `mcp__elnora__<tool>` in Claude Code); `compact` defaults to `true`.
- **Never fabricate tool or command names.** Use only the verified table below.

## Commands & MCP Mapping

| CLI Command | MCP Tool | Required Scopes | Key Inputs | Description |
| --- | --- | --- | --- | --- |
| `elnora search all` | `elnora_search_all` | `tasks:read`, `files:read`, `messages:read` | **`--query`**, `--page`, `--page-size` | Search across all entities |
| `elnora search file-content` | `elnora_search_fileContent` | `files:read` | **`--query`**, `--page`, `--page-size` | Search within file contents |
| `elnora search files` | `elnora_search_files` | `files:read` | **`--query`**, `--page`, `--page-size` | Search files by query |
| `elnora search tasks` | `elnora_search_tasks` | `tasks:read`, `messages:read` | **`--query`**, `--page`, `--page-size` | Search tasks by query |

## Notes

- **Scope requirements:** `search tasks` requires `tasks:read` + `messages:read`; `search all` requires `tasks:read` + `files:read` + `messages:read`; `search files` and `search file-content` require `files:read`.

## Examples

```bash
elnora --compact search all --query "CRISPR" --page-size 10
elnora --compact search tasks --query "BRCA1"
elnora --compact search file-content --query "annealing temperature"
```
