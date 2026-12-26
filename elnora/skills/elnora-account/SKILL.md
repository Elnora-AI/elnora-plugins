---
name: elnora-account
description: "Use when checking the active credential identity (`whoami`), reading or updating account profile details, viewing or accepting legal agreements, inspecting API key metadata/policy, or submitting product feedback (\"whoami\", \"my account\", \"agreements\", \"accept terms\", \"list API keys\", \"API key policy\", \"submit feedback\")."
---

# Elnora Account, Identity, API Keys & Feedback

Inspect your active identity (`elnora whoami` / `elnora_whoami`), profile, legal agreements, read-only API key inventory, and feedback submission. Account deletion and API key creation/revocation remain browser-only.

## Access & Token Efficiency

- **CLI (preferred):** `elnora --compact <group> <command> ...` (add `--fields "id,name"` to project columns).
- **MCP:** Use the exact `elnora_*` tool names below (or `mcp__elnora__<tool>` in Claude Code); `compact` defaults to `true`.
- **Never fabricate tool or command names.** Use only the verified table below.

## Commands & MCP Mapping

| CLI Command | MCP Tool | Required Scopes | Key Inputs | Description |
| --- | --- | --- | --- | --- |
| `elnora whoami` | `elnora_whoami` | _public/any_ | — | Show active user, bound org, role, auth type, and granted scopes |
| `elnora account accept-terms` | `elnora_account_acceptTerms` | `account:write` | **`<document-version-id>`** | Accept a user agreement / terms of service |
| `elnora account agreements` | `elnora_account_agreements` | `account:read` | — | List user agreements |
| `elnora account get` | `elnora_account_get` | `account:read` | **`<user-id>`** | Get account details for a user |
| `elnora account update` | `elnora_account_update` | `account:write` | **`<user-id>`**, `--first-name`, `--last-name` | Update account details for a user |
| `elnora api-keys get-policy` | `elnora_api-keys_getPolicy` | `api-keys:read` | — | Get the API key creation policy |
| `elnora api-keys list` | `elnora_api-keys_list` | `api-keys:read` | — | List all API keys |
| `elnora feedback submit` | `elnora_feedback_submit` | `feedback:write` | **`--title`**, **`--description`** | Submit feedback |

## Examples

```bash
elnora --compact whoami
elnora --compact account get <USER_ID>
elnora --compact account agreements
elnora --compact api-keys list
elnora --compact feedback submit --title "CSV export request" --description "..."
```
