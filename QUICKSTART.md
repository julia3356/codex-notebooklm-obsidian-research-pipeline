# Quickstart

This guide runs one complete research cycle with manual NotebookLM operation.

## 1. Pick A Mode

Start with `Quick Scan` unless the topic is already important enough for deep research.

Recommended first run:

```text
Mode: Quick Scan
Sources: 5 to 10
Output: one synthesis note and follow-up questions
```

## 2. Create The Research Brief

Copy:

```text
templates/research-brief.md
```

Fill in:

- research question,
- intended use,
- scope,
- source strategy,
- questions for NotebookLM,
- required output.

Store one copy in Obsidian and one copy in the Drive staging folder.

## 3. Create The Source Index

Copy:

```text
templates/source-index.md
```

Track:

- YouTube links,
- web pages,
- Drive files,
- PDFs,
- Docs,
- local notes staged through Drive,
- why each source is included,
- trust level.

## 4. Stage Local Sources To Google Drive

Create a Drive folder:

```text
AI-Research/YYYY-MM-DD-topic-slug/
```

Use this structure:

```text
00-brief/
  research-brief.md
  source-index.md
10-local-sources/
20-notebooklm-exports/
30-final/
```

Before uploading local files, remove secrets, private identifiers, and unrelated personal data.

## 5. Create A NotebookLM Notebook

In NotebookLM:

1. Create a notebook for the research question.
2. Add the Drive staged files.
3. Add YouTube, web, PDF, and Docs sources directly where possible.
4. Paste the analysis prompt from `templates/notebooklm-analysis-prompt.md`.

## 6. Export NotebookLM Output

Save the output to:

```text
20-notebooklm-exports/analysis.md
```

If NotebookLM creates multiple artifacts, keep them separate:

```text
analysis.md
faq.md
audio-overview-notes.md
mindmap-notes.md
```

## 7. Create The Obsidian Synthesis

Copy:

```text
templates/obsidian-synthesis.md
```

Codex should convert the NotebookLM output into:

- short answer,
- key findings,
- evidence table,
- consensus,
- disagreements,
- weak claims,
- missing evidence,
- implications,
- follow-up questions.

## 8. Extract Reusable Claims

Only create claim notes for reusable conclusions.

Copy:

```text
templates/claim-note.md
```

Each claim must include evidence, limits, counterpoints, and a review trigger.

## 9. Update The Topic Map

For long-running topics, update the relevant Obsidian topic note with:

- brief link,
- source index link,
- NotebookLM export link,
- synthesis link,
- claim notes,
- follow-up questions.

Use:

```text
templates/topic-map.md
```

## Completion Check

A run is complete when:

- the research question is answered,
- every major conclusion has source support,
- weak claims are labeled,
- missing sources are visible,
- outputs are saved in Obsidian,
- follow-up questions are ready for the next run.
