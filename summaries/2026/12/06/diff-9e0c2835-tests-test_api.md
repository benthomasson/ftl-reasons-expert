---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Diff: tests/test_api.py (9e0c2835)

This diff is relevant: the observations confirm `_or_search` (reasons/api.py:3396–3409) now calls `_merge_ranked` (3412–3426), and the tests added by this commit still exist at `tests/test_api.py` lines 2038–2045. The implementation matches the described behavior exactly.

## Beliefs

- `or-search-merges-ranked-lists` — `_or_search` combines per-alternative results by delegating to `_merge_ranked` instead of taking a set-union and sorting by node ID.
- `merge-ranked-orders-by-best-position` — `_merge_ranked` orders nodes by tuple `(best position across any alternative, -hits, earliest alternative index, node id)`.
- `merge-ranked-tracks-hits-per-node` — a node matched by multiple alternatives outranks a node matched by fewer alternatives when their best positions are equal.
- `or-search-preserves-per-term-relevance` — piped queries (`a|b`) retain each term's bm25/relevance ordering in every output format (names-only, json, markdown, etc.), not just alphabetical ID order.
- `or-search-falls-back-to-substring` — each alternative in an OR query uses `_fts_search` first and falls back to `_substring_search` per-term when FTS returns nothing.

## Belief Maintenance Signals

- `search-results-sorted-by-id` — any belief stating that OR/piped search results are returned in ID order is now invalid; ordering is relevance-driven via `_merge_ranked`.
- `or-search-returns-unordered-set` — any belief describing `_or_search` as returning a de-duplicated set (unordered) is outdated; it now returns a deterministically ranked list.
- `search-relevance-only-for-single-term` — any belief implying relevance ranking applies only to single-term queries is outdated; the merge extends ranking to composite OR queries across all formats.
