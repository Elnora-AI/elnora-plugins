---
name: elnora-agent
description: "Use when asked about \"Elnora agent capabilities\", \"what can the agent do\", \"what tools does Elnora have\", \"PubMed\", \"ArXiv\", \"bioinformatics tools\", \"scientific tools\", \"Python sandbox\", \"agent memory\", or how to prompt the Elnora AI Agent inside a task."
---

# Elnora Agent Capabilities

The Elnora Agent runs in a sandboxed Python environment with core research tools, file operations, cross-task memory, and 2,100+ scientific tools. Interact with it through `elnora-tasks` (`elnora tasks create` / `elnora tasks send` / `elnora run` or MCP `elnora_tasks_create` / `elnora_tasks_send` / `elnora_protocols_generate`).

## Access

- **CLI (preferred):** `elnora --compact tasks create --message "..." --stream` or `elnora run "..." --attach ./data.csv --download-outputs ./out`.
- **MCP:** Call `elnora_tasks_create` / `elnora_tasks_send` (`tasks:write` + `messages:write`), then poll `elnora_tasks_get` (`isRunning`) and `elnora_tasks_messages` (`messages:read`).
- **Never fabricate tool names** such as `elnora_run_agent`. Use the task tools documented in `elnora-tasks`.

## Capabilities Inside a Task

| Capability | Highlights |
| --- | --- |
| **Web & Deep Research** | Real-time web search, semantic retrieval, URL extraction, and synthesis |
| **Academic Literature** | PubMed, ArXiv, Semantic Scholar, bioRxiv, Europe PMC, OpenAlex, UniProt, ClinicalTrials.gov, ChEMBL |
| **Scientific Tools (2,100+)** | Protein structure (AlphaFold, PDB), genomics (Ensembl, ClinVar), chemistry (PubChem, DrugBank), pathways (KEGG, Reactome), drug safety (OpenFDA) |
| **Workspace Files** | Create, read, search, edit, and version files across all 449 supported formats |
| **Cross-Task Memory** | Persist lab preferences, protocols, and findings across tasks |
| **Sandboxed Code Execution** | Python, R, and Shell analysis (pandas, numpy, biopython, plotting, and deliverable generation) |

## Prompt Recipes

```bash
# Create a task and stream a protocol
elnora --compact tasks create --title "BRCA1 PCR" --message "Design a high-fidelity PCR protocol for BRCA1 exon 11" --stream

# Follow up with attached workspace files
elnora --compact tasks send <TASK_ID> --message "Adapt the protocol to match this template" --file-refs "<FILE_ID>" --stream

# Headless end-to-end analysis with local inputs and downloaded outputs
elnora run "Run QC and differential expression on counts.csv" --attach ./counts.csv --download-outputs ./results --trace-out ./trace.json
```
