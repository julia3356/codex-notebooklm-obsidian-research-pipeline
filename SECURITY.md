# Security And Privacy

This framework intentionally keeps NotebookLM automation optional and treats Google Drive as a staging layer, not a private data dump.

## Do Not Commit

- Google account cookies or session data.
- NotebookLM session exports containing private material.
- Google Drive private share links.
- API keys, tokens, passwords, or `.env` files.
- Client materials.
- Private Obsidian vault notes.
- Unredacted personal data.

## Before Uploading To Drive Or NotebookLM

Review local files for:

- secrets,
- private identifiers,
- internal names,
- personal data,
- confidential contracts,
- proprietary research,
- unrelated notes accidentally included in the source package.

## Automation Guidance

Browser automation, MCP connectors, or unofficial NotebookLM libraries can be useful, but they should remain optional.

Do not design the core workflow to require:

- storing account cookies in the repository,
- bypassing login protections,
- scraping content against service terms,
- depending on unstable private APIs.

## Public Examples

Examples should use:

- fictional sources,
- public-safe URLs,
- generic Drive paths,
- synthetic notes.

## Reporting Issues

If a published version accidentally includes private data, rotate affected credentials first, then remove the data from git history before republishing.
