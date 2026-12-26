---
name: elnora-skills
description: "Use when listing, reading, editing, restoring versions of, publishing, or deleting personal and organization Elnora skills and workflows (\"list skills\", \"get skill\", \"update skill\", \"publish skill\", \"restore skill version\", \"member skills\")."
---

# Elnora Skills & Workflows

Manage versioned personal (`user`) and organization (`org`) skills and workflows. All 9 operations consolidate into `elnora_skills(action=...)` over MCP.

## Access & Token Efficiency

- **CLI (preferred):** `elnora --compact <group> <command> ...` (add `--fields "id,name"` to project columns).
- **MCP:** Use the exact `elnora_*` tool names below (or `mcp__elnora__<tool>` in Claude Code); `compact` defaults to `true`.
- **Never fabricate tool or command names.** Use only the verified table below.

## Commands & MCP Mapping

| CLI Command | MCP Tool | Required Scopes | Key Inputs | Description |
| --- | --- | --- | --- | --- |
| `elnora skills delete` | `elnora_skills` (`delete`) | `skills:write` | **`--scope`**, **`--slug`** | Delete a saved skill or workflow |
| `elnora skills get` | `elnora_skills` (`get`) | `skills:read` | **`--scope`**, **`--slug`** | Get one saved skill or workflow |
| `elnora skills list` | `elnora_skills` (`list`) | `skills:read` | `--scope` | List saved skills and workflows for the user or organization scope |
| `elnora skills member-get` | `elnora_skills` (`memberGet`) | `skills:read` | **`<user-id>`**, **`--slug`** | Get a member's own skill or workflow (Owner or Admin only) |
| `elnora skills member-publish` | `elnora_skills` (`memberPublish`) | `skills:write` | **`<user-id>`**, **`--slug`** | Publish a member's own skill or workflow to the organization (Owner or Admin only) |
| `elnora skills members` | `elnora_skills` (`members`) | `skills:read` | — | List each organization member's own skills and workflows (Owner or Admin only) |
| `elnora skills publish` | `elnora_skills` (`publish`) | `skills:write` | **`--slug`** | Publish one of your skills or workflows to the active organization |
| `elnora skills restore` | `elnora_skills` (`restore`) | `skills:write` | **`--scope`**, **`--slug`**, **`--version`**, `--note` | Restore an earlier version of a skill or workflow as the newest version |
| `elnora skills update` | `elnora_skills` (`update`) | `skills:write` | **`--scope`**, **`--slug`**, `--name`, `--description`, `--instructions`, +3 | Update a saved skill or workflow, creating a new version when its behavior changes |

## Examples

```bash
elnora --compact skills list --scope user
elnora --compact skills get --scope org --slug pcr-qc
elnora --compact skills update --scope user --slug pcr-qc --instructions "..." --note "Tighten primer checks"
elnora --compact skills publish --slug pcr-qc
```
