---
name: elnora-tasks
description: "Use when creating or messaging Elnora agent tasks, generating protocols, streaming/polling agent responses, inspecting served-model provenance or work records, managing task attachments, or cancelling live runs and subagents (\"create a task\", \"send a message\", \"generate a protocol\", \"task messages\", \"cancel task\", \"work record\", \"model calls\", \"elnora run\")."
---

# Elnora Tasks

Tasks are conversations with the Elnora AI Agent. Use `--stream` (SSE, recommended) or `--wait` (polling) on CLI, or poll `elnora_tasks_get` (`isRunning`) + `elnora_tasks_messages` over MCP.

## Access & Token Efficiency

- **CLI (preferred):** `elnora --compact <group> <command> ...` (add `--fields "id,name"` to project columns).
- **MCP:** Use the exact `elnora_*` tool names below (or `mcp__elnora__<tool>` in Claude Code); `compact` defaults to `true`.
- **Never fabricate tool or command names.** Use only the verified table below.

## Commands & MCP Mapping

| CLI Command | MCP Tool | Required Scopes | Key Inputs | Description |
| --- | --- | --- | --- | --- |
| `elnora run` | _CLI-only (local fs)_ | `tasks:write`, `messages:write`, `tasks:read`, `messages:read` | **`<prompt>`**, `--attach`, `--workdir`, `--download-outputs`, `--trace-out` | Headless end-to-end runner for CI, automation, and benchmarks |
| `elnora protocols generate` | `elnora_protocols_generate` | `tasks:write`, `messages:write` | **`--description`**, `--title` | Generate a bioprotocol — creates a task and sends the description in one call. Returns the task and the queued user message, NOT the AI response; the agent processes asynchronously. To get the generated protocol, poll elnora_tasks_messages with the returned task id every 5-10s until the last message has role 'assistant' with metadata.status 'completed'. Timeout after 5 min. |
| `elnora tasks agents` | `elnora_tasks_agents` | `tasks:read`, `messages:read` | **`<task-id>`** | List active or recent subagents running inside a task |
| `elnora tasks archive` | `elnora_tasks_archive` | `tasks:write` | **`<task-id>`** | Archive (delete) a task |
| `elnora tasks attachment-content` | `elnora_tasks_attachmentContent` | `tasks:read`, `files:read` | **`<task-id>`**, **`<attachment-id>`** | Get the content of a task attachment |
| `elnora tasks attachments` | `elnora_tasks_attachments` | `tasks:read`, `files:read` | **`<task-id>`** | List the files attached to a task |
| `elnora tasks cancel` | `elnora_tasks_cancel` | `tasks:write` | **`<task-id>`** | Cancel the active agent run for a task |
| `elnora tasks cancel-jobs` | `elnora_tasks_cancelJobs` | `tasks:write` | **`<task-id>`**, `--job` | Cancel running background compute/GPU job(s) for a task |
| `elnora tasks create` | `elnora_tasks_create` | `tasks:write` | `--title`, `--message`, `--client-time-zone`, `--wait`, `--stream`, +1 | Create a new task. If --message is provided, it is queued asynchronously; use --stream or --wait to await completion. |
| `elnora tasks delete-attachment` | `elnora_tasks_deleteAttachment` | `tasks:write`, `files:write` | **`<task-id>`**, **`<attachment-id>`** | Remove an attachment from a task |
| `elnora tasks get` | `elnora_tasks_get` | `tasks:read` | **`<task-id>`**, `--include-messages` | Get details of a specific task (including isRunning status) |
| `elnora tasks jobs` | `elnora_tasks_jobs` | `tasks:read` | **`<task-id>`** | List background compute/GPU jobs running for a task |
| `elnora tasks list` | `elnora_tasks_list` | `tasks:read` | `--status`, `--ids`, `--page`, `--page-size` | List tasks in your active organization, optionally filtered by lifecycle status or task IDs |
| `elnora tasks messages` | `elnora_tasks_messages` | `messages:read` | **`<task-id>`**, `--cursor`, `--limit` | List messages for a task |
| `elnora tasks model-calls` | `elnora_tasks_modelCalls` | `tasks:read` | **`<task-id>`**, `--limit`, `--cursor`, `--ids`, `--used` | Inspect served-model call ledger for a task (benchmark provenance) |
| `elnora tasks rendered-confirm` | `elnora_tasks_renderedConfirm` | `tasks:write`, `files:write` | **`<task-id>`**, **`<file-id>`**, **`<version-id>`**, `--extract` | Confirm upload of a rendered deliverable file for a task |
| `elnora tasks rendered-upload` | `elnora_tasks_renderedUpload` | `tasks:write`, `files:write` | **`<task-id>`**, **`--file-name`**, `--content-type`, `--size-bytes`, `--source-file`, +2 | Initiate upload of a rendered deliverable file linked to a task |
| `elnora tasks run-limits` | `elnora_tasks_runLimits` | `tasks:read` | **`<task-id>`** | Inspect live run limits, budget remaining, and active big-job plans for a task |
| `elnora tasks send` | `elnora_tasks_send` | `messages:write` | **`<task-id>`**, **`--message`**, `--file-refs`, `--wait`, `--stream`, +1 | Send a message to an active task. Agent processes asynchronously; pass --stream or --wait to await completion. |
| `elnora tasks stop-agents` | `elnora_tasks_stopAgents` | `tasks:write` | **`<task-id>`**, `--agent` | Stop running subagent(s) inside a task |
| `elnora tasks unarchive` | `elnora_tasks_unarchive` | `tasks:write` | **`<task-id>`** | Unarchive a task so it reappears in the default task list |
| `elnora tasks update` | `elnora_tasks_update` | `tasks:write` | **`<task-id>`**, `--title`, `--status` | Update an existing task |
| `elnora tasks usage` | `elnora_tasks_usage` | `tasks:read` | **`<task-id>`** | Get aggregated token, model, and credit usage for a task |
| `elnora tasks withdraw-queued` | `elnora_tasks_withdrawQueued` | `tasks:write`, `messages:write` | **`<task-id>`**, **`<queued-id>`** | Withdraw a queued follow-up message before the agent processes it |
| `elnora tasks work-record` | `elnora_tasks_workRecord` | `tasks:read` | **`<task-id>`** | Get structured execution work record (tool calls, steps, artifacts, subagents) for a task |

## Notes

- **Always show the full assistant response** back to the user without truncating or summarizing generated protocols or analyses.
- **Headless CI/benchmark runner:** `elnora run "<prompt>" --attach ./input.csv --download-outputs ./out --trace-out ./trace.json` runs upload -> create/send -> stream/poll -> download -> provenance trace in one command.
- **Conditional scopes:** `tasks create --message` also requires `messages:write`; `tasks get --include-messages` also requires `messages:read`; `tasks stop-agents` without `--agent` also requires `tasks:read` + `messages:read`.

## Examples

```bash
elnora --compact tasks list --status active --fields "id,title,status"
elnora --compact tasks create --title "PCR BRCA1" --message "Design a PCR protocol for BRCA1 exon 11" --stream
elnora --compact tasks send <TASK_ID> --message "Use Q5 polymerase at 62C" --file-refs "<FILE_ID>" --stream
elnora --compact tasks work-record <TASK_ID>
elnora run "Analyze assay.csv and summarize QC" --attach ./assay.csv --download-outputs ./out --trace-out ./trace.json
```
