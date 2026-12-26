---
name: elnora-credits-usage
description: "Use when checking prepaid credit balance, purchase orders, billing details, auto-top-up settings, organization or personal usage ledgers, activity CSV exports, saved usage views, or spend limits (\"credits\", \"credit balance\", \"usage summary\", \"usage query\", \"activity CSV\", \"saved views\", \"spend limits\")."
---

# Elnora Credits, Usage & Spend Limits

Inspect prepaid credits, organization/personal usage ledgers, CSV exports, and spend limits (`usage:read`), and manage saved usage views (`usage:write`). All 26 operations consolidate into `elnora_credits_usage(action=...)` over MCP.

## Access & Token Efficiency

- **CLI (preferred):** `elnora --compact <group> <command> ...` (add `--fields "id,name"` to project columns).
- **MCP:** Use the exact `elnora_*` tool names below (or `mcp__elnora__<tool>` in Claude Code); `compact` defaults to `true`.
- **Never fabricate tool or command names.** Use only the verified table below.

## Commands & MCP Mapping

| CLI Command | MCP Tool | Required Scopes | Key Inputs | Description |
| --- | --- | --- | --- | --- |
| `elnora credits auto-top-up` | `elnora_credits_usage` (`autoTopUp`) | `usage:read` | — | Read the active organization's automatic top-up settings |
| `elnora credits balance` | `elnora_credits_usage` (`balance`) | `usage:read` | — | Read the active organization's current credit balance |
| `elnora credits billing-details` | `elnora_credits_usage` (`billingDetails`) | `usage:read` | — | Read the active organization's billing details |
| `elnora credits notice` | `elnora_credits_usage` (`notice`) | `usage:read` | — | Read the active credit warning for the current caller |
| `elnora credits orders` | `elnora_credits_usage` (`orders`) | `usage:read` | `--limit` | List recent credit purchase orders, newest first |
| `elnora credits top-up-options` | `elnora_credits_usage` (`topUpOptions`) | `usage:read` | — | Read whether credit top-ups are enabled and their amount bounds |
| `elnora limits get` | `elnora_credits_usage` (`limits`) | `usage:read` | — | Read organization spending limits and current spend against them |
| `elnora limits me` | `elnora_credits_usage` (`myLimits`) | `usage:read` | — | Read the spending limits that apply to the current caller |
| `elnora usage activity` | `elnora_credits_usage` (`activity`) | `usage:read` | `--from`, `--to`, `--range`, `--granularity`, `--by`, +8 | List filtered organization usage activity rows, newest first |
| `elnora usage activity-csv` | `elnora_credits_usage` (`activityCsv`) | `usage:read` | `--from`, `--to`, `--range`, `--granularity`, `--by`, +7 | Export filtered organization usage activity rows as CSV |
| `elnora usage activity-row` | `elnora_credits_usage` (`activityRow`) | `usage:read` | **`<row-id>`** | Read one organization usage activity row in detail |
| `elnora usage create-view` | `elnora_credits_usage` (`createView`) | `usage:write` | **`--name`**, `--query-json`, `--shared`, `--position` | Save a usage view, personally or shared with the organization |
| `elnora usage delete-view` | `elnora_credits_usage` (`deleteView`) | `usage:write` | **`<view-id>`** | Delete a saved usage view |
| `elnora usage events` | `elnora_credits_usage` (`events`) | `usage:read` | `--from`, `--to`, `--cursor`, `--limit` | List raw organization usage events, newest first |
| `elnora usage events-csv` | `elnora_credits_usage` (`eventsCsv`) | `usage:read` | `--from`, `--to`, `--output-file` | Export raw organization usage events as CSV |
| `elnora usage me-activity` | `elnora_credits_usage` (`myActivity`) | `usage:read` | `--from`, `--to`, `--range`, `--granularity`, `--by`, +8 | List filtered usage activity rows for the current caller, newest first |
| `elnora usage me-activity-csv` | `elnora_credits_usage` (`myActivityCsv`) | `usage:read` | `--from`, `--to`, `--range`, `--granularity`, `--by`, +7 | Export the current caller's filtered usage activity rows as CSV |
| `elnora usage me-activity-row` | `elnora_credits_usage` (`myActivityRow`) | `usage:read` | **`<row-id>`** | Read one usage activity row belonging to the current caller |
| `elnora usage me-query` | `elnora_credits_usage` (`myQuery`) | `usage:read` | `--from`, `--to`, `--range`, `--granularity`, `--by`, +6 | Query grouped usage totals and breakdowns for the current caller |
| `elnora usage me-query-csv` | `elnora_credits_usage` (`myQueryCsv`) | `usage:read` | `--from`, `--to`, `--range`, `--granularity`, `--by`, +7 | Export the current caller's grouped usage breakdown as CSV |
| `elnora usage money` | `elnora_credits_usage` (`money`) | `usage:read` | — | Read the organization credit money story: loaded, used, left, expired, and pace |
| `elnora usage query` | `elnora_credits_usage` (`query`) | `usage:read` | `--from`, `--to`, `--range`, `--granularity`, `--by`, +6 | Query grouped organization usage totals, series, and breakdowns |
| `elnora usage query-csv` | `elnora_credits_usage` (`queryCsv`) | `usage:read` | `--from`, `--to`, `--range`, `--granularity`, `--by`, +7 | Export the grouped organization usage breakdown as CSV |
| `elnora usage summary` | `elnora_credits_usage` (`summary`) | `usage:read` | `--from`, `--to`, `--granularity`, `--group-by` | Summarize organization credit usage by group and time bucket |
| `elnora usage update-view` | `elnora_credits_usage` (`updateView`) | `usage:write` | **`<view-id>`**, `--name`, `--query-json`, `--shared`, `--position` | Update a saved usage view's name, query, sharing, or position |
| `elnora usage views` | `elnora_credits_usage` (`views`) | `usage:read` | — | List personal and shared saved usage views |

## Notes

- **Large CSV exports:** MCP caps inline CSV responses at 2 MB (8 MB char ceiling). For larger windows, use CLI `--output-file ./usage.csv`.
- **Browser-only guardrails:** Credit purchases, payment methods, auto-top-up edits, and spend-limit mutations stay browser-only.

## Examples

```bash
elnora --compact credits balance
elnora --compact limits get
elnora --compact usage query --range last_30_days --by model --metric credits_used
elnora --compact usage activity-csv --range last_7_days --output-file ./activity.csv
elnora --compact usage create-view --name "Model spend 30d" --query-json '{"range":"last_30_days","by":"model"}'
```
