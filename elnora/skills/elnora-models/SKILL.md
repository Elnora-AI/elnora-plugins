---
name: elnora-models
description: "Use when inspecting the organization model catalogue, active model policy, ZDR preview, own-key coverage gaps, notices, policy changes, model access requests, or requesting a task big-job budget increase (\"model catalogue\", \"model policy\", \"ZDR preview\", \"own-key gaps\", \"budget request\")."
---

# Elnora Models & Budget Requests

Inspect model availability, pricing, active policy, and ZDR impact (`models:read`), or submit a task budget approval request (`usage:write`). All 10 operations consolidate into `elnora_models(action=...)` over MCP.

## Access & Token Efficiency

- **CLI (preferred):** `elnora --compact <group> <command> ...` (add `--fields "id,name"` to project columns).
- **MCP:** Use the exact `elnora_*` tool names below (or `mcp__elnora__<tool>` in Claude Code); `compact` defaults to `true`.
- **Never fabricate tool or command names.** Use only the verified table below.

## Commands & MCP Mapping

| CLI Command | MCP Tool | Required Scopes | Key Inputs | Description |
| --- | --- | --- | --- | --- |
| `elnora models budget-requests` | `elnora_models` (`budgetRequests`) | `models:read` | — | List pending big-job budget approval requests (Owner or Admin only) |
| `elnora models catalogue` | `elnora_models` (`catalogue`) | `models:read` | — | Read the organization model catalogue with rates and availability |
| `elnora models changes` | `elnora_models` (`changes`) | `models:read` | `--limit` | List recent model policy and secrets change events |
| `elnora models create-budget-request` | `elnora_models` (`createBudgetRequest`) | `usage:write` | **`<task-id>`**, **`<plan-id>`** | Ask an Owner or Admin to approve a task's big-job budget plan |
| `elnora models logos` | `elnora_models` (`logos`) | `models:read` | — | Read model maker logos as data URIs |
| `elnora models notice` | `elnora_models` (`notice`) | `models:read` | — | Read the member-facing model funding notice |
| `elnora models own-key-gaps` | `elnora_models` (`ownKeyGaps`) | `models:read` | `--provider` | Preview what an organization-owned model key cannot satisfy under current model policy |
| `elnora models policy` | `elnora_models` (`policy`) | `models:read` | — | Read the organization model policy |
| `elnora models requests` | `elnora_models` (`requests`) | `models:read` | — | List agent-raised model access requests (Owner or Admin only) |
| `elnora models zdr-preview` | `elnora_models` (`zdrPreview`) | `models:read` | — | Preview which enabled models a zero-data-retention-only policy would disable |

## Notes

- **Compact responses:** On MCP, `elnora_models(action="catalogue")` and `action="logos"` return compact summaries by default; pass `compact=false` for full metadata or raw data URIs.

## Examples

```bash
elnora --compact models catalogue
elnora --compact models policy
elnora --compact models zdr-preview
elnora --compact models create-budget-request <TASK_ID> <PLAN_ID>
```
