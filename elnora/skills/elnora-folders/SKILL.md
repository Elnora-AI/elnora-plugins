---
name: elnora-folders
description: "Use when browsing, creating, renaming, moving, copying, archiving, restoring, sharing, auditing ACL inheritance/drift, or uploading into Knowledge Base folders (\"list folders\", \"folder tree\", \"create folder\", \"share folder\", \"break inheritance\", \"sharing drift\", \"ensure KB folder\")."
---

# Elnora Folders

Browse and manage Knowledge Base folders, folder trees, ACL sharing, inheritance narrowing, sharing-drift checks, and folder-targeted presigned uploads.

## Access & Token Efficiency

- **CLI (preferred):** `elnora --compact <group> <command> ...` (add `--fields "id,name"` to project columns).
- **MCP:** Use the exact `elnora_*` tool names below (or `mcp__elnora__<tool>` in Claude Code); `compact` defaults to `true`.
- **Never fabricate tool or command names.** Use only the verified table below.

## Commands & MCP Mapping

| CLI Command | MCP Tool | Required Scopes | Key Inputs | Description |
| --- | --- | --- | --- | --- |
| `elnora folders access` | `elnora_folders_access` | `files:read` | **`<folder-id>`** | Inspect effective ACL / permissions on a folder |
| `elnora folders archive` | `elnora_folders_archive` | `files:write` | **`<folder-id>`** | Archive a Knowledge Base folder |
| `elnora folders archived` | `elnora_folders_archived` | `files:read` | `--limit` | List archived Knowledge Base folders |
| `elnora folders break-inheritance` | `elnora_folders_breakInheritance` | `files:write` | **`<folder-id>`** | Break ACL inheritance on a folder so only explicit grants apply |
| `elnora folders children` | `elnora_folders_children` | `files:read` | **`<folder-id>`** | List the child folders of a Knowledge Base folder |
| `elnora folders contained-overrides` | `elnora_folders_containedOverrides` | `files:read` | **`<folder-id>`**, `--narrow-to` | List files inside a folder with direct share overrides wider than the folder |
| `elnora folders copy` | `elnora_folders_copy` | `files:write` | **`<folder-id>`**, **`--destination-folder`** | Copy a folder and its contents into a destination folder |
| `elnora folders create` | `elnora_folders_create` | `files:write` | **`--name`**, `--parent-id` | Create a Knowledge Base folder inside a parent folder (--parent-id required for KB folders). |
| `elnora folders delete` | `elnora_folders_delete` | `files:write` | **`<folder-id>`**, `--legacy` | Delete a folder (Knowledge Base folders are archived) |
| `elnora folders ensure-drafts` | `elnora_folders_ensureDrafts` | `files:write` | — | Ensure the caller's personal drafts folder exists |
| `elnora folders ensure-kb` | `elnora_folders_ensureKb` | `files:write` | `--display-name` | Ensure the caller's personal Knowledge Base landing folder exists |
| `elnora folders ensure-task-uploads` | `elnora_folders_ensureTaskUploads` | `files:write` | **`<task-id>`** | Ensure the uploads folder for a specific task exists |
| `elnora folders file-count` | `elnora_folders_fileCount` | `files:read` | **`<folder-id>`** | Count files inside a folder subtree |
| `elnora folders files` | `elnora_folders_files` | `files:read` | **`<folder-id>`**, `--page`, `--page-size` | List files placed directly in a Knowledge Base folder |
| `elnora folders get` | `elnora_folders_get` | `files:read` | **`<folder-id>`** | Get a Knowledge Base folder's details and breadcrumb path |
| `elnora folders move` | `elnora_folders_move` | `files:write` | **`<folder-id>`**, **`<parent-id>`**, `--legacy` | Move a folder to a new parent (or to root) |
| `elnora folders narrow-cascade` | `elnora_folders_narrowCascade` | `files:write` | **`<folder-id>`**, **`--file-ids`**, `--narrow-to` | Cascade folder sharing narrowing to listed contained files |
| `elnora folders rename` | `elnora_folders_rename` | `files:write` | **`<folder-id>`**, **`--name`**, `--legacy` | Rename a folder |
| `elnora folders restore` | `elnora_folders_restore` | `files:write` | **`<folder-id>`** | Restore an archived Knowledge Base folder |
| `elnora folders roots` | `elnora_folders_roots` | `files:read` | — | List the top-level Knowledge Base folders you can access |
| `elnora folders share` | `elnora_folders_share` | `files:write` | **`<folder-id>`**, `--user-id`, `--org-wide`, `--role` | Share a folder with a user or the whole organization (default role: editor) |
| `elnora folders shares` | `elnora_folders_shares` | `files:read` | **`<folder-id>`** | List the current shares on a folder |
| `elnora folders sharing-drift` | `elnora_folders_sharingDrift` | `files:read` | — | Check Knowledge Base sharing drift across your organization |
| `elnora folders tree` | `elnora_folders_tree` | `files:read` | `--root-folder`, `--max-depth` | Walk the Knowledge Base folder hierarchy up to --max-depth |
| `elnora folders unshare` | `elnora_folders_unshare` | `files:write` | **`<folder-id>`**, **`<ace-id>`** | Revoke a folder share by its ACE id |
| `elnora folders upload` | `elnora_folders_upload` | `files:write` | **`<folder-id>`**, **`--file-name`**, **`--file-size-bytes`**, `--content-type`, `--task` | Initiate a presigned upload directly into a Knowledge Base folder |
| `elnora folders upload-batch` | `elnora_folders_uploadBatch` | `files:write` | **`<folder-id>`**, **`--items-json`** | Batch-initiate presigned uploads directly into a Knowledge Base folder |

## Notes

- **Tree walk:** `folders tree` / `elnora_folders_tree` walks the folder hierarchy up to `--max-depth` (1-6, default 3) in one bounded call.
- **ACL hygiene:** Inspect overrides with `folders contained-overrides`, cascade narrowing with `folders narrow-cascade`, and audit org-wide drift with `folders sharing-drift`.

## Examples

```bash
elnora --compact folders roots
elnora --compact folders tree --max-depth 3
elnora --compact folders create --name "Assay Data" --parent-id <PARENT_UUID>
elnora --compact folders share <FOLDER_ID> --org-wide --role viewer
elnora --compact folders sharing-drift
```
