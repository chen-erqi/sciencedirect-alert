---
name: sciencedirect-alert
description: Use when the user asks to inspect a ScienceDirect journal's latest alert/new content or a specific volume/issue, read article titles and abstracts, and produce structured outputs such as Chinese one-line summaries, overall topic summaries, innovation points, abstract translations, experiment/validation labels, and ScienceDirect or DOI links.
---

# ScienceDirect Alert

## Overview

This skill handles repeatable ScienceDirect journal review tasks: finding a journal's latest alert or a specified volume, extracting the article list, reading abstract-level information, and turning it into a structured summary.

Use it when the user gives a journal name plus either:
- an `alert` request, such as "latest alert", "23 March alert", "new issue today"
- a `volume` request, such as "Volume 410, 1 May 2026"

The skill is especially useful when the user also specifies what to return:
- overall issue summary
- Chinese one-line summary per paper
- innovation point per paper
- abstract translation
- whether the paper includes real experiments
- ScienceDirect / DOI links
- grouped themes, counts, or a Markdown table

If the user does not specify fields, default to:
- title
- Chinese one-line summary
- innovation point
- experiment label
- DOI or ScienceDirect link when available

## Workflow

### 1. Lock the request shape

Extract these inputs before doing deeper work:
- journal name
- mode: `alert` or `volume`
- date if the user gave one
- volume number if the user gave one
- requested fields or deliverables
- whether the user wants a table, prose summary, or both

If the user asks for `latest`, always browse and use absolute dates in the answer.

### 2. Resolve the journal and article set

Preferred source order:
1. ScienceDirect journal volume/issue page when directly accessible
2. Crossref journal works endpoint for article lists, volumes, dates, and DOIs
3. Search-engine snippets and DOI landing pages when ScienceDirect blocks direct page access
4. Elsevier metadata endpoints for DOI/PII crosswalks when needed

For `volume` requests:
- Prefer the ScienceDirect volume page if available.
- If blocked or incomplete, use Crossref journal works for the journal on the stated cover date, then filter by the requested volume.
- If the user gave both volume and cover date, use both to reduce false matches.

For `alert` requests:
- Prefer the actual ScienceDirect alert/new-content page if it is accessible.
- If not, treat the alert as the journal's newly created or newly deposited records on the requested date and state that basis briefly in the answer.
- For date-specific alerts, `Crossref from-created-date ... until-created-date` is the most practical fallback.
- If the created-date route looks suspiciously broad, compare with `from-deposit-date` or `from-online-pub-date` and choose the narrowest defensible set.

Exclude front matter like `Editorial Board` unless the user explicitly asks for every entry.

### 3. Read title and abstract-level information

For each article, collect at least:
- title
- DOI
- abstract, highlights, or a search-engine abstract snippet
- ScienceDirect link if available

When full abstracts are not accessible:
- use search-engine snippets or article highlights
- paraphrase rather than over-claim
- state that a few entries were based on abstract snippets rather than full visible abstracts if that materially affects confidence

### 4. Produce the requested outputs

Supported outputs:
- overall issue or alert summary
- Chinese one-line summary per paper
- innovation point per paper
- abstract translation
- experiment or validation label
- ScienceDirect or DOI link
- grouped themes by topic
- counts by topic or method

If the user asks for "summarize" without more detail, provide:
- a short overall summary paragraph
- a per-paper table with title and Chinese one-line summary

If the user asks for "innovation point", identify what is newly introduced:
- new system architecture
- new optimization or control framework
- new experimental platform or proof-of-concept
- new dataset, model, benchmark, or evaluation angle
- new integration of previously separate components

Keep innovation points concrete and local to the paper. Avoid generic phrases like "improves performance" unless the abstract makes that the actual novelty.

### 5. Label whether the work includes real experiments

Use the rubric in [references/output-and-validation-rubric.md](references/output-and-validation-rubric.md).

Default labels:
- `Yes`: physical experiments, prototype tests, materials or device experiments, reactor or engine tests, field measurements
- `Partial`: HIL, surveys, questionnaires, real-world operational data, concept verification, public measured datasets
- `No`: modeling, simulation, optimization, theory, numerical analysis, review
- `Review`: explicit review or perspective paper

If the abstract evidence is weak, prefer `Partial` or `Unclear` instead of inventing certainty.

### 6. Give links and source attribution

Always include links when the user asks for them or would benefit from them.

Preferred link order:
1. ScienceDirect issue or article page
2. DOI link
3. Supporting metadata source if needed

When a volume page was not directly accessible, say so briefly and mention the fallback source used.

## Output patterns

### Minimal issue summary

- one short paragraph on the dominant themes
- one sentence on methods trend
- one sentence on what proportion is experimental vs modeling if known

### Standard per-paper table

Use these columns unless the user asks for a different schema:

| # | Journal / Volume context | Title | Chinese one-line summary | Innovation point | Experiment label | Link |
|---|---|---|---|---|---|---|

For single-journal single-issue requests, the `Journal / Volume context` column can be omitted.

### When abstract translation is requested

- Translate the abstract faithfully into Chinese
- Do not over-compress technical conditions, datasets, or performance claims
- If only a snippet is visible, label it as a `snippet translation` rather than a full abstract translation

## Examples

Trigger examples:
- "Check the latest Applied Energy alert and summarize it."
- "Read the Energy 23 March alert and give a Chinese one-line summary plus innovation point for each paper."
- "Review Renewable Energy Volume 256, Part B and organize it as a table."
- "Check the latest Energy and Buildings issue and tell me whether each paper includes real experiments."

Good delivery examples:
- overall summary plus per-paper Markdown table
- per-paper Chinese one-line summary plus innovation and experiment label
- issue summary plus DOI / ScienceDirect links
- abstract translation for a selected subset of papers

## Notes

- This skill is for ScienceDirect journal content discovery and structured summarization, not for general literature review across all publishers.
- For OpenAI-product questions, use the dedicated OpenAI docs skill instead.
- When the user asks for the latest content, always verify it live rather than relying on memory.
