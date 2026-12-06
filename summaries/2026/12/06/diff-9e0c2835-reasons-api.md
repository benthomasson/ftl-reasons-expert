---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Diff: reasons/api.py (9e0c2835)

## Relevance Check

The diff is **still relevant**. The current `reasons/api.py` (per the gathered observations) still contains `_merge_ranked` at line 3412 and `return _merge_ranked(ranked_lists)` at line 3409, and `tests/test_api.py` directly exercises `_merge_ranked` (lines 2038–2045). The changed behavior is live in the codebase.

## Analysis

The commit fixes a ranking regression in `_or_search`. Previously the function collected every term's matches into a `set` and returned `sorted(all_results)`, which discarded the per-term relevance order (BM25 from `_fts_search`, or positional order from `_substring_search`). Any query of the form `"a|b"` therefore came back alphabetically by node ID, not by relevance.

The fix splits the union into two responsibilities:

1. `_or_search` now builds a `ranked_lists` list — one ranked ID list per alternative — instead of a flat set. Per-term fallback logic (`_fts_search` → `_substring_search`) is unchanged.
2. A new pure helper `_merge_ranked` merges those lists with a deterministic key: `(best position across alternatives, -hit count, best alternative index, node ID)`. This encodes the intent from the commit message: prefer the best position any alternative gave a node, break ties by how many alternatives matched it, then by which alternative matched it earliest, then by ID for stability.

Because `best` and `hits` are keyed by node ID, duplicate IDs across alternatives collapse to one output entry, preserving the "union" semantics of `_or_search` while retaining order. The empty-query case is handled upstream (`if not terms: return []`), and `_merge_ranked([])` returns `[]` naturally via `sorted({})`.

## Beliefs

- `or-search-uses-ranked-merge-not-set-union` — `_or_search` now merges the per-term ranked lists via `_merge_ranked` instead of collecting IDs into a set and sorting, so it preserves the BM25/substring ranking of each pipe-separated term.
- `merge-ranked-orders-by-position-hits-alternative-id` — `_merge_ranked` sorts nodes by `(best position in any list, negative hit count, alternative index of best position, node ID)`.
- `merge-ranked-deduplicates-node-ids` — the merged output contains each node ID at most once, because `best` and `hits` are keyed by node ID across alternatives.
- `merge-ranked-tiebreak-by-id-ensures-determinism` — the final `nid` key in the sort tuple makes the merged ordering fully deterministic when position, hit count, and alternative index all tie.
- `merge-ranked-is-pure-and-unit-tested` — `_merge_ranked` performs no DB or network access; it is a pure `list[list[str]] -> list[str]` helper exercised directly by `tests/test_api.py::test_merge_ranked_lists`, including the empty-list case.

## Maintenance Signals

- `or-search-returns-sorted-by-id` — any belief asserting that OR-query results are returned alphabetically by node ID is now false; the order is `_merge_ranked`'s relevance order.
- `or-search-unions-into-set` — a belief describing `_or_search` as building a `set` and returning `sorted(all_results)` is outdated; it now builds `ranked_lists` and returns `_merge_ranked(ranked_lists)`.
- A belief about `_or_search` output determinism should be rephrased: order is deterministic, but determined by `(position, -hits, alternative, id)`, not by ID alone.
