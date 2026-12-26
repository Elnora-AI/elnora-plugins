---
name: elnora-design
description: "Use when reading, updating, or resetting the organization DESIGN.md brand profile or uploading/removing the deliverable logo (\"design profile\", \"DESIGN.md\", \"brand logo\", \"upload logo\", \"reset design\")."
---

# Elnora Organization Design Profile

Manage the organization's brand design profile (`DESIGN.md`) and deliverable PNG/JPEG/WebP logo (max 1 MB). All 5 operations consolidate into `elnora_design(action=...)` over MCP.

## Access & Token Efficiency

- **CLI (preferred):** `elnora --compact <group> <command> ...` (add `--fields "id,name"` to project columns).
- **MCP:** Use the exact `elnora_*` tool names below (or `mcp__elnora__<tool>` in Claude Code); `compact` defaults to `true`.
- **Never fabricate tool or command names.** Use only the verified table below.

## Commands & MCP Mapping

| CLI Command | MCP Tool | Required Scopes | Key Inputs | Description |
| --- | --- | --- | --- | --- |
| `elnora design delete-logo` | `elnora_design` (`deleteLogo`) | `design:write` | — | Remove the organization logo |
| `elnora design get` | `elnora_design` (`get`) | `design:read` | — | Read the organization design profile |
| `elnora design reset` | `elnora_design` (`reset`) | `design:write` | — | Reset the organization design profile to the platform default |
| `elnora design update` | `elnora_design` (`update`) | `design:write` | **`--content`** | Replace the organization DESIGN.md content |
| `elnora design upload-logo` | `elnora_design` (`uploadLogo`) | `design:write` | `--file-path`, `--mime`, `--data` | Upload the organization logo as a PNG, JPEG, or WebP image (at most 1 MB) |

## Notes

- **Hosted MCP vs CLI logo upload:** CLI accepts `--file-path ./logo.png` or `--mime` + `--data`; hosted MCP `elnora_design(action="uploadLogo")` accepts inline base64 `mime` + `data` only.

## Examples

```bash
elnora --compact design get
cat DESIGN.md | elnora --compact design update --content -
elnora --compact design upload-logo --file-path ./brand-logo.png
elnora --compact design delete-logo
```
