---
name: elnora-review
description: "Use when listing, approving, or rejecting Knowledge Base auto-tidy review queue proposals (\"review queue\", \"KB review\", \"approve review item\", \"reject review item\", \"auto-tidy proposals\")."
---

# Elnora Knowledge Base Review Queue

Inspect and resolve Knowledge Base auto-tidy proposals in the review queue. For batch approvals or rejections, see `elnora-bulk`.

## Access & Token Efficiency

- **CLI (preferred):** `elnora --compact <group> <command> ...` (add `--fields "id,name"` to project columns).
- **MCP:** Use the exact `elnora_*` tool names below (or `mcp__elnora__<tool>` in Claude Code); `compact` defaults to `true`.
- **Never fabricate tool or command names.** Use only the verified table below.

## Commands & MCP Mapping

| CLI Command | MCP Tool | Required Scopes | Key Inputs | Description |
| --- | --- | --- | --- | --- |
| `elnora review approve` | `elnora_review_approve` | `files:write` | **`<item-id>`** | Approve a Knowledge Base review item, applying its proposed change |
| `elnora review list` | `elnora_review_list` | `files:read` | `--status` | List the Knowledge Base review queue (auto-tidy proposals awaiting approval) |
| `elnora review reject` | `elnora_review_reject` | `files:write` | **`<item-id>`** | Reject a Knowledge Base review item without applying its change |

## Examples

```bash
elnora --compact review list --status pending
elnora --compact review approve <ITEM_ID>
elnora --compact review reject <ITEM_ID>
```
