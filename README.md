# Codex + NotebookLM + Obsidian Research Pipeline

A public research workflow framework for combining local Codex planning, Google Drive staging, NotebookLM analysis, and Obsidian long-term knowledge management.

This framework is designed around a practical boundary:

- NotebookLM reads and analyzes external sources well, especially YouTube, web pages, PDFs, Google Docs, and Drive files.
- Codex plans the research, prepares local files, structures prompts, reviews outputs, and writes durable Markdown knowledge.
- Obsidian stores the long-term memory layer so research does not restart from zero each time.

## Why This Exists

Local coding agents often struggle with web login walls, dynamic pages, YouTube access limits, transcript failures, and anti-automation behavior. NotebookLM has a stronger position inside the Google ecosystem for reading YouTube, web, Docs, Drive, and PDF sources.

The pipeline therefore does not ask Codex to scrape everything. It asks Codex to act as a research project manager and knowledge operator.

```text
Local files and prior notes
  -> Codex prepares and indexes them
  -> Google Drive stages the source package
  -> NotebookLM analyzes Drive, YouTube, web, PDF, and Docs sources
  -> Codex structures and checks the output
  -> Obsidian stores durable notes, claims, and topic maps
```

## Core Roles

| Layer | Role | Should Do | Should Not Do |
|---|---|---|---|
| Codex | Research planner and knowledge operator | Create briefs, source indexes, prompts, synthesis notes, claim notes | Depend on fragile YouTube or web scraping as the primary source path |
| Google Drive | Staging area | Hold local files in a NotebookLM-readable format | Become the final knowledge base |
| NotebookLM | Source analysis room | Read YouTube, web, Docs, Drive, PDF sources and produce grounded analysis | Replace local provenance, versioning, or long-term memory |
| Obsidian | Memory layer | Store research briefs, source indexes, syntheses, claims, topic maps | Serve as a temporary upload bucket only |

## Repository Contents

```text
QUICKSTART.md                Run the first research cycle
PROJECT-RESOURCES.md         Resource map and action checklist
SECURITY.md                  Privacy and sensitive-data guidance
ROADMAP.md                   Planned extensions

docs/
  framework.md              Full architecture and operating model
  pipeline.md               Step-by-step workflow
  source-governance.md      Evidence and source quality rules
  publication-guide.md      How to publish or adapt the framework

templates/
  research-brief.md
  source-index.md
  notebooklm-analysis-prompt.md
  obsidian-synthesis.md
  claim-note.md
  topic-map.md

codex-skill/
  SKILL.md                  Draft Codex skill for using this framework

drive/
  README.md                 Google Drive staging structure

obsidian/
  README.md                 Obsidian vault structure

examples/
  quick-scan/               Minimal example for a quick research run
```

## Operating Modes

### Quick Scan

Use for topic triage, article angles, early market scans, or deciding whether a subject deserves deeper research.

- 5 to 10 sources
- One NotebookLM notebook
- One synthesis note
- One follow-up list

### Deep Research

Use for essays, technical decisions, product strategy, or important public writing.

- 20 to 50 sources
- Local files staged through Drive
- YouTube and web sources added directly to NotebookLM
- Evidence table, disagreements, missing sources, and claim notes

### Living Topic

Use for themes that accumulate over months.

- Reuses prior Obsidian topic maps
- Adds new NotebookLM notebooks by research question
- Updates claim notes when evidence changes
- Maintains a topic-level index

## Minimal Workflow

1. Codex creates a research brief and source index.
2. Codex prepares local notes, PDFs, transcripts, data files, or drafts for Google Drive.
3. You add Drive files, YouTube links, web pages, PDFs, and Docs to NotebookLM.
4. NotebookLM produces analysis based on all sources.
5. Codex turns the output into Obsidian notes with source traceability.
6. Future research starts by reading the Obsidian memory layer first.

## Design Principle

Do not optimize first for full automation. Optimize first for evidence quality, repeatability, and durable knowledge.

NotebookLM automation can be added later through browser control, MCP, or unofficial libraries, but the core framework should still work when NotebookLM is operated manually.

## Start Here

Read [QUICKSTART.md](QUICKSTART.md) to run the first research cycle.

Use [PROJECT-RESOURCES.md](PROJECT-RESOURCES.md) as the operational map for templates, docs, Drive folders, Obsidian folders, and the draft Codex skill.

## Public Safety

This repository intentionally contains only public-safe framework materials. Do not commit private vault notes, Google Drive links, NotebookLM session data, cookies, tokens, client materials, or account-specific automation.

## License

MIT. See [LICENSE](LICENSE).
