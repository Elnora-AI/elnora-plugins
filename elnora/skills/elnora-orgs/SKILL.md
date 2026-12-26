---
name: elnora-orgs
description: "Use when inspecting or updating organizations, members, directory, billing status, invitations, SSO status, compliance data exports, shared organization library folders/files, or the organization audit log (\"organization\", \"org members\", \"org export\", \"SSO status\", \"shared library\", \"audit log\", \"auto-tidy\")."
---

# Elnora Organizations, Library & Audit

Manage active organization settings, compliance exports (`elnora_orgs_export`), organization shared library, and read-only audit log inspection. Membership and invitation mutations remain browser-only.

## Access & Token Efficiency

- **CLI (preferred):** `elnora --compact <group> <command> ...` (add `--fields "id,name"` to project columns).
- **MCP:** Use the exact `elnora_*` tool names below (or `mcp__elnora__<tool>` in Claude Code); `compact` defaults to `true`.
- **Never fabricate tool or command names.** Use only the verified table below.

## Commands & MCP Mapping

| CLI Command | MCP Tool | Required Scopes | Key Inputs | Description |
| --- | --- | --- | --- | --- |
| `elnora audit list` | `elnora_audit_list` | `audit:read` | **`<org-id>`**, `--page`, `--page-size`, `--action`, `--user-id` | List audit log entries for an organization |
| `elnora library create-folder` | `elnora_library_createFolder` | `files:write` | **`<org-id>`**, **`--name`**, `--parent` | Create a folder in the organization library |
| `elnora library delete-folder` | `elnora_library_deleteFolder` | `files:write` | **`<org-id>`**, **`<folder-id>`** | Delete a folder from the organization library |
| `elnora library files` | `elnora_library_files` | `files:read` | **`<org-id>`**, `--page`, `--page-size` | List files in the organization library |
| `elnora library folders` | `elnora_library_folders` | `files:read` | **`<org-id>`** | List folders in the organization library |
| `elnora library rename-folder` | `elnora_library_renameFolder` | `files:write` | **`<org-id>`**, **`<folder-id>`**, **`--name`** | Rename a folder in the organization library |
| `elnora orgs billing` | `elnora_orgs_billing` | `orgs:read` | **`<org-id>`** | Get billing status for an organization |
| `elnora orgs directory` | `elnora_orgs_directory` | `orgs:read` | **`<org-id>`**, **`--query`** | Search organization members by name or email (Share-modal typeahead) |
| `elnora orgs export-download` | `elnora_orgs_export` (`download`) | `orgs:export` | **`<org-id>`**, **`<job-id>`**, `--reason`, `--output-file` | Download a completed organization compliance export archive (binary-safe) |
| `elnora orgs export-request` | `elnora_orgs_export` (`request`) | `orgs:export` | **`<org-id>`**, `--reason` | Request a compliance data export for an organization |
| `elnora orgs export-status` | `elnora_orgs_export` (`status`) | `orgs:export` | **`<org-id>`**, **`<job-id>`** | Check status of an organization compliance export job |
| `elnora orgs files` | `elnora_orgs_files` | `files:read` | **`<org-id>`**, `--page`, `--page-size` | List files belonging to an organization |
| `elnora orgs get` | `elnora_orgs_get` | `orgs:read` | **`<org-id>`** | Get details of a specific organization |
| `elnora orgs invitation-info` | `elnora_orgs_invitationInfo` | _public/any_ | **`--token`** | Get information about an invitation by token |
| `elnora orgs invitations` | `elnora_orgs_invitations` | `orgs:read` | **`<org-id>`** | List pending invitations for an organization |
| `elnora orgs list` | `elnora_orgs_list` | _public/any_ | — | List all organizations the current user belongs to |
| `elnora orgs members` | `elnora_orgs_members` | `orgs:read` | **`<org-id>`** | List members of an organization |
| `elnora orgs set-autotidy` | `elnora_orgs_setAutotidy` | `orgs:write` | **`<org-id>`**, `--enabled` | Enable or disable Knowledge Base auto-tidy for an organization |
| `elnora orgs set-default` | `elnora_orgs_setDefault` | `orgs:write` | **`<org-id>`** | Set an organization as the default |
| `elnora orgs sso` | `elnora_orgs_sso` | `orgs:read` | **`<org-id>`** | Read SSO configuration status for an organization |
| `elnora orgs update` | `elnora_orgs_update` | `orgs:write` | **`<org-id>`**, `--name`, `--description` | Update an existing organization |

## Notes

- **Compliance exports:** `orgs export-request`, `orgs export-status`, and `orgs export-download` consolidate into `elnora_orgs_export(action=...)` on MCP and require `orgs:export`.
- **Security boundary:** Membership/invitation writes, SSO configuration changes, and audit CSV exports require an interactive browser session.

## Examples

```bash
elnora --compact --fields "id,name" orgs list
elnora --compact orgs directory <ORG_ID> --query "alex"
elnora --compact orgs export-request <ORG_ID> --reason "Quarterly compliance archive"
elnora --compact library files <ORG_ID>
elnora --compact audit list <ORG_ID> --page-size 25
```
