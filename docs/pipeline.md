# Pipeline

## Phase 1: Research Brief

Codex creates a research brief from the user request.

The brief must include:

- research question,
- intended use,
- scope,
- exclusions,
- source strategy,
- questions for NotebookLM,
- required output structure.

Use: [templates/research-brief.md](../templates/research-brief.md)

## Phase 2: Source Assembly

Codex creates a source index and separates sources into two groups.

### NotebookLM-Native Sources

These should usually be added directly to NotebookLM:

- YouTube URLs,
- public web pages,
- Google Docs,
- Google Slides,
- PDFs that are already in Drive,
- websites that NotebookLM can read.

### Local Sources

These should be cleaned and staged through Google Drive:

- Obsidian notes,
- local Markdown files,
- DOCX files,
- PDFs,
- CSV or spreadsheet summaries,
- meeting notes,
- interview notes,
- exported chat logs,
- local drafts.

Use: [templates/source-index.md](../templates/source-index.md)

## Phase 3: Google Drive Staging

Create one Drive folder per research run.

Recommended folder name:

```text
YYYY-MM-DD-topic-slug
```

Minimum contents:

```text
00-brief/
  research-brief.md
  source-index.md
10-local-sources/
20-notebooklm-exports/
```

Drive gives NotebookLM access to local materials without making Obsidian itself the upload surface.

## Phase 4: NotebookLM Analysis

Create or reuse a NotebookLM notebook for the research question.

Add:

- Drive staged files,
- YouTube URLs,
- web pages,
- PDFs,
- Docs.

Then run the standard analysis prompt.

Use: [templates/notebooklm-analysis-prompt.md](../templates/notebooklm-analysis-prompt.md)

## Phase 5: Codex Synthesis

Codex transforms NotebookLM output into an Obsidian synthesis note.

The synthesis must separate:

- facts,
- interpretations,
- assumptions,
- weak claims,
- contradictions,
- missing sources,
- follow-up questions.

Use: [templates/obsidian-synthesis.md](../templates/obsidian-synthesis.md)

## Phase 6: Claim Extraction

Codex extracts durable claims from the synthesis.

A claim note should be created only when the claim is likely to be reused.

Use: [templates/claim-note.md](../templates/claim-note.md)

## Phase 7: Memory Update

Update Obsidian topic maps with:

- new synthesis note,
- new or changed claim notes,
- source index link,
- follow-up questions,
- confidence changes.

The next research run should start by reading the relevant topic map and claim notes.

## Manual First, Automation Later

The core pipeline assumes manual operation of NotebookLM. Automation may be added as an optional convenience layer if it does not weaken traceability or reliability.
