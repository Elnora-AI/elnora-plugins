---
name: elnora-files
description: "Use when listing, reading, uploading, downloading, editing, versioning, forking, copying, moving, sharing, searching, extracting, or executing workspace files across all 449 supported formats (\"list files\", \"upload file\", \"download file\", \"file content\", \"file versions\", \"edit file\", \"office text\", \"share file\", \"file formats\", \"run script\")."
---

# Elnora Files

Manage workspace files across all 449 catalogued scientific, office, text, and binary formats (plus default-accept opaque binaries). Uploads enforce the hazard extension denylist and three-stage presigned confirmation.

## Access & Token Efficiency

- **CLI (preferred):** `elnora --compact <group> <command> ...` (add `--fields "id,name"` to project columns).
- **MCP:** Use the exact `elnora_*` tool names below (or `mcp__elnora__<tool>` in Claude Code); `compact` defaults to `true`.
- **Never fabricate tool or command names.** Use only the verified table below.

## Commands & MCP Mapping

| CLI Command | MCP Tool | Required Scopes | Key Inputs | Description |
| --- | --- | --- | --- | --- |
| `elnora files access` | `elnora_files_access` | `files:read` | **`<file-id>`** | Inspect effective ACL / permissions for a file |
| `elnora files archive` | `elnora_files_archive` | `files:write` | **`<file-id>`** | Archive (delete) a file |
| `elnora files archived` | `elnora_files_archived` | `files:read` | `--limit` | List archived files you can restore |
| `elnora files commit` | `elnora_files_commit` | `files:write` | **`<file-id>`** | Commit a file's working copy |
| `elnora files confirm-upload` | `elnora_files_confirmUpload` | `files:write` | **`<file-id>`**, **`<version-id>`** | Confirm a completed presigned file upload (passes required ?versionId=) |
| `elnora files content` | `elnora_files_content` | `files:read` | **`<file-id>`** | Get the raw content of a file |
| `elnora files copy` | `elnora_files_copy` | `files:write` | **`<file-id>`**, **`--destination-folder`** | Copy a file into a destination Knowledge Base folder |
| `elnora files create` | `elnora_files_create` | `files:write` | **`--name`**, **`--type`**, `--folder` | Create a new file |
| `elnora files create-version` | `elnora_files_createVersion` | `files:write` | **`<file-id>`**, `--content` | Create a new version of a file |
| `elnora files download` | `elnora_files_download` | `files:read` | **`<file-id>`**, `--output-file`, `--encoding` | Binary-safe download of any file format (save with --output-file or return UTF-8/base64 + SHA-256) |
| `elnora files edit` | `elnora_files_edit` | `files:write` | **`<file-id>`**, **`--base-version`**, **`--ops-json`**, `--encoding`, `--bom`, +1 | Apply structured text.replace or office.text edit operations to a file version |
| `elnora files extraction` | `elnora_files_extraction` | `files:read` | **`<file-id>`** | Get text/OCR/Docling extraction status for an uploaded file |
| `elnora files fork` | `elnora_files_fork` | `files:write` | **`<file-id>`** | Fork a file to another project |
| `elnora files formats` | `elnora_files_formats` | _public/any_ | `--live` | List supported file format catalog (449 formats, compounds, hazard denylist, default-accept opaque binary policy) |
| `elnora files get` | `elnora_files_get` | `files:read` | **`<file-id>`** | Get details of a specific file |
| `elnora files list` | `elnora_files_list` | `files:read` | `--q`, `--folder-id`, `--page`, `--page-size` | List accessible workspace files with optional name, folder, and pagination filters |
| `elnora files move` | `elnora_files_move` | `files:write` | **`<file-id>`**, **`<parent-folder-id>`** | Move a file to a different Knowledge Base folder |
| `elnora files office-text` | `elnora_files_officeText` | `files:read` | **`<file-id>`**, `--version` | Extract structured editable text runs from an Office document (DOCX/PPTX/XLSX) |
| `elnora files promote` | `elnora_files_promote` | `files:write` | **`<file-id>`**, **`--visibility`** | Promote a file to a new visibility level |
| `elnora files restore` | `elnora_files_restore` | `files:write` | **`<file-id>`**, `--version-id` | Restore an archived file (or restore a specific historical version when --version-id is passed) |
| `elnora files restore-version` | `elnora_files_restoreVersion` | `files:write` | **`<file-id>`**, **`<version-id>`** | Restore a file to a specific historical version |
| `elnora files retry-extraction` | `elnora_files_retryExtraction` | `files:write` | **`<file-id>`** | Re-queue failed text/OCR extraction for a file |
| `elnora files run` | `elnora_files_run` | `files:write`, `messages:write` | **`<file-id>`**, **`--task`**, **`--language`**, `--version` | Execute a script/code file inside a task's isolated sandbox |
| `elnora files search` | `elnora_files_search` | `files:read` | `--q`, `--limit` | Fast filename search across accessible KB and task files |
| `elnora files search-attachments` | `elnora_files_searchAttachments` | `files:read` | `--q`, `--limit` | Search legacy task attachments by filename |
| `elnora files search-content` | `elnora_files_searchContent` | `files:read` | **`--query`**, `--page`, `--page-size` | Search file content across projects |
| `elnora files share` | `elnora_files_share` | `files:write` | **`<file-id>`**, `--user-id`, `--org-wide`, `--role` | Share a file with a user or the whole organization (default role: editor) |
| `elnora files shares` | `elnora_files_shares` | `files:read` | **`<file-id>`** | List the current shares on a file |
| `elnora files unshare` | `elnora_files_unshare` | `files:write` | **`<file-id>`**, **`<ace-id>`** | Revoke a file share by its ACE id |
| `elnora files update` | `elnora_files_update` | `files:write` | **`<file-id>`**, `--name`, `--folder` | Update a file's metadata |
| `elnora files upload` | `elnora_files_upload` | `files:write` | **`--file-path`**, `--file-name`, `--content-type`, `--folder`, `--task` | Upload any supported file format (three-stage: initiate, verified presigned PUT, confirm with versionId) |
| `elnora files upload-batch` | `elnora_files_uploadBatch` | `files:write` | **`--file-paths`**, `--folder`, `--task`, `--concurrency` | Upload up to 50 files in parallel with 449-format MIME detection, hazard checks, and versionId confirmation |
| `elnora files upload-content` | `elnora_files_uploadContent` | `files:write` | **`--file-name`**, **`--content`**, `--encoding`, `--content-type`, `--folder`, +1 | Upload inline UTF-8 or base64 content end-to-end (initiate, presigned PUT, confirm with versionId) |
| `elnora files version-content` | `elnora_files_versionContent` | `files:read` | **`<file-id>`**, **`<version-id>`** | Get the raw content of a specific file version |
| `elnora files versions` | `elnora_files_versions` | `files:read` | **`<file-id>`**, `--page`, `--page-size` | List versions of a file |
| `elnora files working-copy` | `elnora_files_workingCopy` | `files:write` | **`<file-id>`**, **`<task-id>`** | Create a task-scoped working copy of a file |

## Notes

- **Binary-safe transfers:** Use `elnora files download <FILE_ID> --output-file ./out.pdf` on CLI, or `elnora_files_download` (UTF-8 for text, base64 + SHA-256 for binary up to 5 MB inline) over MCP.
- **Single-step inline upload:** Use `files upload-content` / `elnora_files_uploadContent` for UTF-8 or base64 content without local filesystem access; use `files upload` on CLI for local files up to 100 MB.
- **Sandbox execution:** `files run` / `elnora_files_run` executes Python, R, or Shell files in a task sandbox and requires both `files:write` and `messages:write`.

## Examples

```bash
elnora --compact --fields "id,name,contentType" files list --q "protocol"
elnora --compact files formats
elnora --compact files upload ./results.xlsx --folder <FOLDER_ID>
elnora --compact files download <FILE_ID> --output-file ./results.xlsx
elnora --compact files run <FILE_ID> --task <TASK_ID> --language Python
```
