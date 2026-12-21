---
name: search
description: Discover, evaluate, and present relevant sources in ranked, scannable search results with linked titles and summaries grounded in page content. Use when explicitly invoked as search or delegated for source discovery.
---

# Search

Use for explicit `$search` or `/search` requests, or when another skill delegates external source discovery. This is not a learning-mode restriction; it can search for any permitted topic.

1. Determine the information need, scope, language, date range, and constraints from the query. Ask only if a missing constraint materially changes the results.
2. Use available search and retrieval tools according to [Search guidelines](references/SEARCH-GUIDELINES.md).
3. Inspect candidate pages and rank, deduplicate, and qualify them using [Source evaluation](references/SOURCE-EVALUATION.md).
4. Present the ranked results using [Result format](references/RESULT-FORMAT.md). If delegated, return the evidence and source details to the calling workflow; let it choose how to present the results.

Do not invent sources, dates, URLs, or summaries. If search or page retrieval is unavailable, report the limitation; never pass a snippet-only result off as a page summary.
