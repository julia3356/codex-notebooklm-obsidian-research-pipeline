# NotebookLM Analysis Prompt

Use all available sources in this notebook. Stay grounded in the sources. If a claim is not supported by the sources, mark it as unsupported or speculative.

## Task

Answer the research question from the research brief.

## Required Analysis

1. Summarize the strongest conclusions supported by the sources.
2. Identify where sources agree.
3. Identify where sources disagree.
4. Separate facts from interpretations.
5. List claims that are supported by only one source.
6. Identify missing sources or missing perspectives.
7. Highlight any outdated or time-sensitive evidence.
8. Suggest follow-up research questions.

## Output Format

```md
## Executive Summary

## Evidence Table
| Claim | Supporting Sources | Confidence | Notes |
|---|---|---|---|

## Consensus

## Disagreements

## Weak Claims

## Missing Sources

## Follow-Up Questions

## Suggested Synthesis Structure
```

## Constraints

- Do not invent sources.
- Do not hide disagreement.
- Mark low-confidence claims.
- Preserve source names where possible.
- Prefer specific evidence over broad summary.
