---
name: elnora-secrets
description: "Use when inspecting organization or personal saved secret metadata — IDs, providers, labels, and status (\"list secrets\", \"my secrets\", \"secret metadata\", \"saved keys\"). Never returns secret values."
---

# Elnora Secrets Metadata

Read-only inventory of saved organization and personal secret metadata (`secrets:read`). Creating, rotating, checking, or deleting secrets stays browser-only. Consolidates into `elnora_secrets(action=...)` over MCP.

## Access & Token Efficiency

- **CLI (preferred):** `elnora --compact <group> <command> ...` (add `--fields "id,name"` to project columns).
- **MCP:** Use the exact `elnora_*` tool names below (or `mcp__elnora__<tool>` in Claude Code); `compact` defaults to `true`.
- **Never fabricate tool or command names.** Use only the verified table below.

## Commands & MCP Mapping

| CLI Command | MCP Tool | Required Scopes | Key Inputs | Description |
| --- | --- | --- | --- | --- |
| `elnora secrets list` | `elnora_secrets` (`listOrg`) | `secrets:read` | — | List organization secret metadata only (labels, purposes, status, and last four characters at most) |
| `elnora secrets mine` | `elnora_secrets` (`listMine`) | `secrets:read` | — | List your own secret metadata only, never secret values |

## Examples

```bash
elnora --compact secrets list
elnora --compact secrets mine
```
