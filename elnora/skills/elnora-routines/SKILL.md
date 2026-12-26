---
name: elnora-routines
description: "Use when listing, inspecting, creating, updating, deleting, triggering, or taking over scheduled or command-triggered Elnora routines (\"routines\", \"scheduled task\", \"cron routine\", \"run routine now\", \"routine versions\", \"org routines\")."
---

# Elnora Routines

Manage unattended scheduled (`time`) and slash-command (`command`) routines. All 10 operations consolidate into `elnora_routines(action=...)` over MCP.

## Access & Token Efficiency

- **CLI (preferred):** `elnora --compact <group> <command> ...` (add `--fields "id,name"` to project columns).
- **MCP:** Use the exact `elnora_*` tool names below (or `mcp__elnora__<tool>` in Claude Code); `compact` defaults to `true`.
- **Never fabricate tool or command names.** Use only the verified table below.

## Commands & MCP Mapping

| CLI Command | MCP Tool | Required Scopes | Key Inputs | Description |
| --- | --- | --- | --- | --- |
| `elnora routines create` | `elnora_routines` (`create`) | `routines:write` | **`--name`**, **`--instructions`**, `--trigger-kind`, `--cron-expression`, `--timezone`, +2 | Create a routine that runs unattended on a schedule or command |
| `elnora routines delete` | `elnora_routines` (`delete`) | `routines:write` | **`<routine-id>`** | Delete a routine while keeping its past runs |
| `elnora routines get` | `elnora_routines` (`get`) | `routines:read` | **`<routine-id>`** | Get one routine, including its schedule and latest run state |
| `elnora routines list` | `elnora_routines` (`list`) | `routines:read` | `--page`, `--page-size` | List your routines in the active organization |
| `elnora routines org-list` | `elnora_routines` (`orgList`) | `routines:read` | `--page`, `--page-size` | List every routine in the active organization (Owner or Admin only) |
| `elnora routines org-set-enabled` | `elnora_routines` (`orgSetEnabled`) | `routines:write` | **`--enabled`** | Enable or disable every routine in the active organization (Owner or Admin only) |
| `elnora routines run-now` | `elnora_routines` (`runNow`) | `routines:write` | **`<routine-id>`** | Start a routine run immediately |
| `elnora routines take-over` | `elnora_routines` (`takeOver`) | `routines:write` | **`<routine-id>`** | Take over a routine whose owner left the organization (Owner or Admin only) |
| `elnora routines update` | `elnora_routines` (`update`) | `routines:write` | **`<routine-id>`**, `--name`, `--instructions`, `--cron-expression`, `--timezone`, +3 | Update a routine's name, instructions, schedule, command metadata, or status |
| `elnora routines versions` | `elnora_routines` (`versions`) | `routines:read` | **`<routine-id>`**, `--version` | Read a routine version and its checks |

## Notes

- **Browser-only guardrails:** Human-in-the-loop routine approvals and webhook secrets remain strictly interactive browser-only.

## Examples

```bash
elnora --compact routines list
elnora --compact routines create --name "Weekly literature digest" --trigger-kind time --cron-expression "0 9 * * 1" --timezone "UTC" --instructions "Summarize new CRISPR papers"
elnora --compact routines run-now <ROUTINE_ID>
elnora --compact routines versions <ROUTINE_ID>
```
