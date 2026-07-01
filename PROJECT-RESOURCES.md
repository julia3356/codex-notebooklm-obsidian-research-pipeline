# Project Resources

## Repository

- Suggested local path: `codex-notebooklm-obsidian-research-pipeline`
- Package type: standalone git repository
- License: MIT
- Status: initial public framework package

## Core Documents

| Resource | Purpose |
|---|---|
| [README.md](README.md) | Project overview and role boundaries |
| [QUICKSTART.md](QUICKSTART.md) | First complete research run |
| [docs/framework.md](docs/framework.md) | Architecture and lifecycle |
| [docs/pipeline.md](docs/pipeline.md) | Phase-by-phase operating flow |
| [docs/source-governance.md](docs/source-governance.md) | Evidence, trust, confidence, and privacy rules |
| [docs/publication-guide.md](docs/publication-guide.md) | Public release guidance |

## Templates

| Template | Use |
|---|---|
| [templates/research-brief.md](templates/research-brief.md) | Define the research question and expected output |
| [templates/source-index.md](templates/source-index.md) | Track all sources and evidence quality |
| [templates/notebooklm-analysis-prompt.md](templates/notebooklm-analysis-prompt.md) | Prompt NotebookLM for structured analysis |
| [templates/obsidian-synthesis.md](templates/obsidian-synthesis.md) | Convert analysis into durable Obsidian notes |
| [templates/claim-note.md](templates/claim-note.md) | Store reusable source-backed claims |
| [templates/topic-map.md](templates/topic-map.md) | Maintain long-running topic memory |

## Operating Areas

| Area | Resource |
|---|---|
| Google Drive staging | [drive/README.md](drive/README.md) |
| Obsidian vault structure | [obsidian/README.md](obsidian/README.md) |
| Codex skill draft | [codex-skill/SKILL.md](codex-skill/SKILL.md) |
| Quick Scan example | [examples/quick-scan/](examples/quick-scan/) |

## Action Points

### Before First Use

1. Create a Google Drive root folder named `AI-Research`.
2. Create or choose an Obsidian vault folder for `Research/`.
3. Review [SECURITY.md](SECURITY.md) before staging local files to Drive.
4. Start with the Quick Scan mode.

### First Research Run

1. Copy `templates/research-brief.md`.
2. Copy `templates/source-index.md`.
3. Stage local sources to Drive.
4. Add Drive, YouTube, web, Docs, and PDF sources to NotebookLM.
5. Run the NotebookLM analysis prompt.
6. Save exports.
7. Ask Codex to synthesize into Obsidian.
8. Extract only reusable claims.

### Before Public Publishing

1. Inspect the repository for private data.
2. Decide whether to make an initial commit.
3. Add a remote repository.
4. Push only after reviewing all staged files.

## Git Notes

The repository is initialized locally. Files are not staged or committed by default. Staging, committing, pushing, and remote changes should be done only after explicit owner review.
