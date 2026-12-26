---
name: elnora-bulk
description: "Use when running bounded-concurrency batch operations across up to 50 files, tasks, or KB review items in one command or MCP call (\"bulk upload\", \"bulk download\", \"bulk move\", \"bulk archive\", \"bulk share\", \"bulk unshare\", \"bulk approve\", \"bulk reject\")."
---

# Elnora Bulk Operations

Execute up to 50 operations with bounded concurrency (1-10) and per-item partial-failure reporting. Supports `--dry-run` on CLI and consolidates into `elnora_bulk(action=...)` over MCP.

## Access & Token Efficiency

- **CLI (preferred):** `elnora --compact <group> <command> ...` (add `--fields "id,name"` to project columns).
- **MCP:** Use the exact `elnora_*` tool names below (or `mcp__elnora__<tool>` in Claude Code); `compact` defaults to `true`.
- **Never fabricate tool or command names.** Use only the verified table below.

## Commands & MCP Mapping

| CLI Command | MCP Tool | Required Scopes | Key Inputs | Description |
| --- | --- | --- | --- | --- |
| `elnora bulk files-archive` | `elnora_bulk` (`filesArchive`) | `files:write` | **`--ids`**, `--concurrency`, `--dry-run` | Archive many files with bounded concurrency and partial-failure reporting |
| `elnora bulk files-copy` | `elnora_bulk` (`filesCopy`) | `files:write` | **`--ids`**, **`<destination-folder-id>`**, `--concurrency`, `--dry-run` | Copy many files into one Knowledge Base folder with bounded concurrency and partial-failure reporting |
| `elnora bulk files-download` | _CLI-only (local fs)_ | `files:read` | **`--file-ids`**, **`--out-dir`**, `--concurrency`, `--dry-run` | Download many files with bounded concurrency, collision-safe local filenames, and SHA-256 verification |
| `elnora bulk files-move` | `elnora_bulk` (`filesMove`) | `files:write` | **`--ids`**, **`<destination-folder-id>`**, `--concurrency`, `--dry-run` | Move many files to one Knowledge Base folder with bounded concurrency and partial-failure reporting |
| `elnora bulk files-restore` | `elnora_bulk` (`filesRestore`) | `files:write` | **`--ids`**, `--concurrency`, `--dry-run` | Restore many archived files with bounded concurrency and partial-failure reporting |
| `elnora bulk files-share` | `elnora_bulk` (`filesShare`) | `files:write` | **`--ids`**, `--user-id`, `--org-wide`, `--role`, `--concurrency`, +1 | Share many files with one user or the whole organization with bounded concurrency |
| `elnora bulk files-unshare` | `elnora_bulk` (`filesUnshare`) | `files:write` | **`--pairs`**, `--concurrency`, `--dry-run` | Revoke many file shares by file and ACE UUID pairs with bounded concurrency and partial-failure reporting |
| `elnora bulk files-upload` | _CLI-only (local fs)_ | `files:write` | `--file-paths`, `--dir`, `--folder`, `--task`, `--concurrency`, +1 | Upload many local files with bounded concurrency, recursive directory support, hazard checks, MIME detection, and upload confirmation |
| `elnora bulk review-approve` | `elnora_bulk` (`reviewApprove`) | `files:write` | **`--ids`**, `--concurrency`, `--dry-run` | Approve many Knowledge Base review items with bounded concurrency and partial-failure reporting |
| `elnora bulk review-reject` | `elnora_bulk` (`reviewReject`) | `files:write` | **`--ids`**, `--concurrency`, `--dry-run` | Reject many Knowledge Base review items with bounded concurrency and partial-failure reporting |
| `elnora bulk tasks-archive` | `elnora_bulk` (`tasksArchive`) | `tasks:write` | **`--ids`**, `--concurrency`, `--dry-run` | Archive many tasks with bounded concurrency and partial-failure reporting |
| `elnora bulk tasks-unarchive` | `elnora_bulk` (`tasksUnarchive`) | `tasks:write` | **`--ids`**, `--concurrency`, `--dry-run` | Unarchive many tasks with bounded concurrency and partial-failure reporting |
| _MCP inline batch_ | `elnora_bulk` (`filesUploadContent`) | `files:write` | **`uploads`**, `destinationFolderId`, `concurrency` | Upload up to 20 inline UTF-8/base64 files end-to-end over hosted MCP |

## Notes

- **CLI vs hosted MCP uploads:** `bulk files-upload` and `bulk files-download` access the local filesystem (CLI-only). Over hosted MCP, use `elnora_bulk(action="filesUploadContent")` for inline UTF-8/base64 batches (up to 20 files).

## Examples

```bash
elnora --compact bulk files-upload --dir ./plates --folder <FOLDER_ID> --concurrency 5
elnora --compact bulk files-download --file-ids <ID1>,<ID2> --out-dir ./downloads
elnora --compact bulk files-move --ids <ID1>,<ID2> --destination-folder-id <FOLDER_ID> --dry-run
elnora --compact bulk review-approve --ids <ITEM1>,<ITEM2>
```
