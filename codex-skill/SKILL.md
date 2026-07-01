---
name: codex-notebooklm-obsidian-research-pipeline
description: Plan and operate a research workflow where Codex prepares briefs and local sources, Google Drive stages files, NotebookLM analyzes sources, and Obsidian stores durable research memory.
---

# Codex NotebookLM Obsidian Research Pipeline

Use this skill when the user wants to run or design a research workflow using Codex, NotebookLM, Google Drive, and Obsidian.

## Role Boundary

- Codex plans, indexes, structures, checks, and archives.
- NotebookLM reads YouTube, web, Docs, PDFs, and Drive sources.
- Google Drive stages local sources for NotebookLM.
- Obsidian stores durable research memory.

## Workflow

1. Create a research brief.
2. Create a source index.
3. Identify local files that should be staged through Drive.
4. Identify external sources that should be added directly to NotebookLM.
5. Generate a NotebookLM analysis prompt.
6. Ask the user to run NotebookLM or provide exported NotebookLM output.
7. Convert NotebookLM output into an Obsidian synthesis.
8. Extract reusable claim notes.
9. Update the topic map and follow-up questions.

## Required Templates

Use the templates from this framework:

- `templates/research-brief.md`
- `templates/source-index.md`
- `templates/notebooklm-analysis-prompt.md`
- `templates/obsidian-synthesis.md`
- `templates/claim-note.md`
- `templates/topic-map.md`

## Guardrails

- Do not treat AI output as evidence.
- Preserve source traceability.
- Label weak claims and missing evidence.
- Do not upload private or sensitive local files to Drive without explicit user approval.
- Do not rely on unofficial NotebookLM automation as a required step.

## Completion Criteria

A run is complete when the user has:

- a research brief,
- a source index,
- a NotebookLM prompt,
- an Obsidian synthesis note,
- any extracted claim notes,
- follow-up questions for the next run.
