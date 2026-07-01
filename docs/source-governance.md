# Source Governance

## Purpose

The pipeline is only useful if its conclusions remain traceable. Source governance keeps NotebookLM and Codex outputs grounded.

## Source Classes

| Class | Examples | Default Trust |
|---|---|---|
| Primary | official docs, papers, regulatory filings, project repositories | high |
| Expert | conference talks, maintainer interviews, technical essays | medium to high |
| Market Signal | YouTube videos, social posts, newsletters, product pages | medium |
| Commentary | opinion posts, reaction videos, summaries | low to medium |
| Internal | local notes, drafts, prior research | depends on provenance |

## Required Metadata

Every source should include:

- title,
- type,
- URL or file path,
- author or organization when known,
- publication or access date,
- reason for inclusion,
- trust level,
- key claims,
- known limitations.

## Claim Confidence

Use three levels:

- `high`: supported by multiple reliable sources or a primary source,
- `medium`: plausible and supported, but source diversity is limited,
- `low`: useful lead, weak evidence, or needs verification.

## Weak Claim Rules

Mark a claim as weak when:

- it is supported by only one source,
- the source is commentary rather than evidence,
- sources disagree,
- the claim depends on a fast-changing market condition,
- NotebookLM summarizes it without clear source support.

## Contradiction Handling

Do not collapse disagreement too early.

Record:

- what each side claims,
- which sources support each side,
- whether disagreement is factual, interpretive, or definitional,
- what evidence would resolve it.

## Recency

For fast-moving topics, record the access date and avoid treating older sources as current unless the claim is stable.

## Privacy

Before staging local files to Drive or NotebookLM:

- remove secrets,
- remove private personal data unless it is necessary,
- redact client or internal identifiers,
- avoid uploading proprietary files to a personal NotebookLM unless permitted.
