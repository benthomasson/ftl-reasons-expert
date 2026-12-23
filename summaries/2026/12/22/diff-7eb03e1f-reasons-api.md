---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Diff: reasons/api.py (7eb03e1f)

## Step 1: Relevance Check

The diff is still live in the current code. The observations confirm that `reasons/api.py` line 3592 currently defines `_fts_query(conn, terms, use_or=False, limit=200)`, and the production call sites at lines 3639 and 3649 both pass `use_or=True`. The test suite has also been updated to the new signature (`counting_fts_query(conn, terms, use_or=False)` in tests/test_api.py). The OR+BM25 behavior introduced by this commit is the current behavior.

## Step 2: Analysis

This diff is the `api.py` half of a recall-oriented retrieval fix driven by EEM eval findings. Two mechanical changes:

1. **AND → OR+BM25**: `_fts_query` gained a `use_or` flag. The default still builds implicit-AND queries (space-joined quoted terms), but `_fts_search` now always passes `use_or=True`, producing `"t1" OR "t2" OR ..."` with `ORDER BY rank` (BM25). A node containing *any* query term is now a candidate ranked by relevance, rather than being dropped for missing one term. Under the old AND semantics, a natural-language query that didn't contain every word of the target belief text simply returned nothing — the eval found gold beliefs being cut off this way.

2. **Relaxation loop re-tuned**: the floor `min_terms = max(1, len(terms) // 2)` was removed, so combinations are enumerated down to single terms; each combo query is now OR-joined too; the `_MAX_RELAXATION_QUERIES = 50` budget is preserved to cap combinatorial cost.

A subtle architectural consequence worth recording: under OR semantics, the relaxation loop is now vestigial as a recall mechanism. It only fires when the full OR query returns *nothing*, and any subset-OR query matches a strict subset of the full OR result set — so it cannot surface anything the full query missed. Under AND semantics it was essential (dropping terms until something matched); under OR it survives only as a defensive fallback whose observable effect is burning up to 50 queries on hopeless empty-result searches.

Production callers at api.py:3294 and api.py:3678 inherit the new semantics. The FTS index itself (porter unicode61 tokenizer in `reasons/storage.py`) is unchanged — quoted terms still make hyphenated/underscored words match as whole phrases, now OR-joined. The rest of the commit (extract_tool_call robustness, ask-loop belief accumulation, FTS LIMIT 20→50, `_invoke_api` text-block joining) lands in files not shown in this diff.

## Beliefs

- `fts-search-implements-or-bm25-ranking` — `_fts_search` joins query terms with OR and orders by FTS5 BM25 rank, so nodes matching any single term are returned in relevance order instead of being dropped for missing a term.

- `fts-relaxation-capped-at-50-queries` — The term-subset fallback in `_fts_search` is bounded by a 50-query budget (`_MAX_RELAXATION_QUERIES`) to prevent combinatorial explosion, and now enumerates combinations down to a single term (previously floored at half the terms).

- `or-matching-prevents-relaxation-from-finding-new-results` — Because a subset-OR query matches a subset of the full OR query's results, the relaxation loop (which only runs on empty results) cannot surface anything the full query missed; it is retained only as a defensive fallback that adds latency on hopeless searches.

- `and-matching-caused-gold-belief-recall-failures` — The OR+BM25 switch was motivated by EEM eval findings where AND-matching cut off gold beliefs because natural-language queries rarely contain every term of the target belief's text.

- `api-node-retrieval-depends-on-fts-search` — Text-based node retrieval in reasons/api.py flows through `_fts_search` (production call sites near lines 3294 and 3678), so its OR+BM25 semantics define the recall/precision profile of the public search path.

## Belief Maintenance Signals

Searches of the belief store found no existing beliefs on FTS matching, relaxation, ask retrieval, or eval findings. However, beliefs of the following kinds, if present, would now be stale:

- `fts-search-requires-all-terms` (hypothetical) — Any belief asserting that node search requires every query term to match is invalidated; the search path now returns partial matches ranked by BM25, trading precision for recall.

- `relaxation-essential-for-partial-matches` (hypothetical) — Under AND semantics the relaxation loop was the mechanism for finding partial matches; after the OR switch it is a defensive no-op, and its floor changed from half the terms down to a single term.

- `fts-query-signature` (hypothetical) — Any belief about `_fts_query`'s signature is outdated: it now accepts `use_or`, and both production call sites pass `use_or=True`; tests/test_api.py's counting wrapper was already updated to thread the parameter.

- Beliefs about the ask tool *replacing* (rather than accumulating) beliefs across search rounds would be affected by the sibling half of this commit (ask-loop accumulation, FTS LIMIT 20→50, `extract_tool_call` robustness), which lands in files not shown in this diff.
