---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Diff: tests/test_api.py (7eb03e1f)

## Step 1: Relevance Check

The diff is **relevant**. The changed tests still exist in the current `tests/test_api.py` — the observation snippets show the post-diff state at matching line numbers (e.g., `test_porter_stemming_plural` at line 374, `test_long_query_does_not_explode` importing `_fts_query` at line 425), and `_fts_search`/`_fts_query` remain live in `reasons/api.py` (definition at line 3625, called from `api.search` at line 3294 and internally at 3678). The behavioral contract encoded by these tests still governs the current search implementation.

## Explanation

This commit flips a core semantic of the belief-retrieval stack: FTS search moved from AND-matching (all query terms required, with progressive relaxation as fallback) to OR-based queries ranked by BM25, so partial term matches are now returned and ordered by relevance. The clearest evidence is the test inversion: `test_two_term_no_relaxation` (which asserted `"sandbox quantum"` does *not* retrieve `"sandbox access expires"`) was renamed to `test_two_term_partial_match` and now asserts it *does* — one matching term is enough under OR semantics.

Two invariants survived the switch deliberately:

1. **No false positives on zero overlap** — `test_no_false_positives` is unchanged: `"quantum computing blockchain"` still does not retrieve `"the quick brown fox"`. OR matching only returns nodes where at least one term matches; it doesn't degrade into returning everything.
2. **The relaxation budget** — `test_long_query_does_not_explode` still asserts `call_count <= 51`. The only change there is the mock's signature (`conn, terms, use_or=False`), revealing that `_fts_query` gained a `use_or` keyword that any wrapper or mock must forward. The budget caps the combinatorial explosion of relaxation fallbacks on long queries.

The broader commit (per the message) pairs this with agent-side fixes driven by EEM eval findings: the FTS result LIMIT was raised 20→50 so gold beliefs aren't cut off, the ask tool loop now *accumulates* beliefs across search rounds instead of discarding prior results, unknown tool names no longer exit the ask loop prematurely, and `extract_tool_call()` was hardened against real model output quirks (XML-wrapped calls, JSON with trailing text, `{"search_beliefs": "query"}` tool-name-as-key format, implicit search calls without a `"tool"` key) — the last of which alone accounted for 13% of eval failures.

## Beliefs

- `fts-search-uses-or-matching-with-bm25-ranking` — `_fts_search` in reasons/api.py executes OR-based FTS5 queries ranked by BM25 instead of requiring all terms to match, so nodes matching only a subset of query terms are returned and ranked by relevance.

- `fts-or-search-requires-at-least-one-term-overlap` — Despite OR matching, a query whose terms all fail to match the indexed text returns no results (e.g., searching "quantum computing blockchain" does not retrieve "the quick brown fox"), preserving the no-false-positives guarantee.

- `fts-query-accepts-use-or-parameter` — `_fts_query(conn, terms, use_or=False)` takes a `use_or` keyword that selects OR-based vs AND-based query construction; any wrapper or mock of it must forward the keyword (as the counting mock in `test_long_query_does_not_explode` does).

- `fts-search-relaxation-budget-caps-at-51-calls` — A single `_fts_search` invocation issues at most 51 `_fts_query` calls (initial attempt plus relaxation fallbacks), bounding combinatorial explosion for long queries.

- `ask-loop-accumulates-search-results-and-skips-unknown-tools` — The ask tool loop appends each `search_beliefs` round's results to the context rather than replacing prior results, and continues to the next iteration instead of exiting when a tool call names an unrecognized tool.

## Maintenance Signals

No existing beliefs about FTS search or the ask/retrieval loop were found in the knowledge base (both `reasons_search` queries returned no results), so there is nothing to reference directly. However, if any of the following kinds of beliefs had been recorded, this change would invalidate them:

- A belief stating FTS search requires **all** query terms to match (AND semantics), or that a multi-term query with one non-matching term excludes a node — the `test_two_term_partial_match` inversion explicitly reverses this contract.
- A belief recording the old `_fts_query(conn, terms)` signature without the `use_or` keyword — code or mocks calling it positionally-only would still work, but signature-documenting beliefs are stale.
- A belief stating the FTS result LIMIT is 20, or that the ask loop replaces (rather than accumulates) beliefs between search rounds — both were changed in this commit.
