# Framework

## Purpose

This framework defines a repeatable research pipeline that combines:

- local research planning by Codex,
- Google Drive as a staging layer for local files,
- NotebookLM as the unified analysis environment,
- Obsidian as the long-term memory layer.

The goal is to make research complete, source-aware, and reusable.

## Architecture

```text
                  External sources
          YouTube / Web / PDFs / Google Docs
                         |
                         v
                    NotebookLM
                         ^
                         |
Local notes / files -> Codex -> Google Drive staging
                         |
                         v
                    Obsidian vault
```

## Boundary Decisions

### NotebookLM Owns Source Intake Where It Is Strong

NotebookLM should be the preferred path for YouTube, web pages, PDFs, Google Docs, and Google Drive files. This avoids forcing local agents to maintain fragile scraping and login workarounds.

### Codex Owns Research Planning

Codex should define the research question, scope, source strategy, expected outputs, and analysis prompts. It should also prepare local files so they can be understood by NotebookLM.

### Google Drive Is a Staging Layer

Drive is not the final memory layer. It is a bridge that makes local materials readable by NotebookLM.

### Obsidian Owns Memory

Obsidian stores the durable record:

- research briefs,
- source indexes,
- NotebookLM exports,
- Codex syntheses,
- claim notes,
- topic maps,
- follow-up questions.

## Main Artifacts

| Artifact | Created By | Stored In | Purpose |
|---|---|---|---|
| Research brief | Codex | Obsidian and Drive | Defines the question, scope, and desired output |
| Source index | Codex | Obsidian and Drive | Tracks sources, provenance, and trust level |
| Drive source package | Codex | Google Drive | Makes local sources available to NotebookLM |
| NotebookLM analysis | NotebookLM | Drive export and Obsidian | Produces grounded analysis from all sources |
| Synthesis note | Codex | Obsidian | Turns raw analysis into reusable knowledge |
| Claim note | Codex | Obsidian | Captures one reusable, source-backed claim |

## Research Lifecycle

1. Frame the question.
2. Assemble sources.
3. Stage local sources to Drive.
4. Analyze all sources in NotebookLM.
5. Export or copy NotebookLM outputs.
6. Synthesize in Codex.
7. Store in Obsidian.
8. Reuse prior notes in the next research cycle.

## Success Criteria

A research run is successful when:

- the research question is explicit,
- every important conclusion can be traced to sources,
- weak claims and missing evidence are labeled,
- NotebookLM output is transformed into durable Obsidian notes,
- follow-up research starts from prior memory instead of from scratch.

## Non-Goals

- Building a full NotebookLM replacement.
- Depending on unofficial NotebookLM automation as a core requirement.
- Treating AI output as evidence without source traceability.
- Turning Google Drive into the long-term knowledge system.
