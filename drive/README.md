# Google Drive Staging Structure

Google Drive is the staging layer that makes local materials readable by NotebookLM.

Recommended root:

```text
AI-Research/
```

Recommended research run folder:

```text
AI-Research/YYYY-MM-DD-topic-slug/
```

Recommended structure:

```text
00-brief/
  research-brief.md
  source-index.md

10-local-sources/
  notes/
  pdfs/
  docs/
  data/

20-notebooklm-exports/
  analysis.md
  faq.md
  audio-overview-notes.md
  mindmap-notes.md

30-final/
  synthesis.md
```

## Rules

- Do not use Drive as the final memory layer.
- Do not upload secrets, credentials, or private identifiers.
- Give every local file a clear name before staging it.
- Keep `source-index.md` in the Drive folder so NotebookLM can read the research intent.
- Mirror final outputs back to Obsidian.
