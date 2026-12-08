---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: reasons/api.py (bc11d721)

## Step 1: Relevance Check

**Relevant.** The current `lookup` source in `reasons/api.py` still contains `_id_match_rank` and the "named-first" ordering (`named = sorted(((rank, node.id, node) ...), key=lambda item: item[:2])`, `named_ids`, then `named_nodes + matches`), and the docstring still documents the behavior. The diff's effects are visible — the code was later refactored (the inline `matches = _match(...)` moved into a `_find(with_out)` closure to also compute `out_hidden`), but the ranking logic and its contract survive. `tests/test_lookup_id_and_hidden_out.py` exists and exercises exactly this behavior.

## Beliefs

- `lookup-ranks-id-named-nodes-first` — `lookup` orders results as (a) nodes whose id the query names, sorted by `(rank, node.id)`, then (b) the remaining term matches in id order; this ordering is applied before both the `names-only` output and the 20-row truncation, so a named node can never be pushed out of the visible slice.
- `id-match-rank-has-three-tiers` — `_id_match_rank` scores a node id against the query with 0 = exact equality, 1 = equality ignoring case, 2 = a consecutive run of the id's hyphen- or colon-separated parts matching the query's parts ignoring case (so `d4` names `ns:reg-d4-detail` and `reg-d4` names `ns:reg-d4`), and `None` otherwise; an empty/whitespace query scores `None`.
- `lookup-id-ranking-bypasses-term-filter` — id-named nodes are prepended to `matches` regardless of whether they satisfy the all-terms `_match` / progressive-relaxation filter, deduplicated from the term matches via a `named_ids` set, so a query that names an id returns that node even if its block lacks the other query terms.
- `lookup-id-ranking-respects-visibility-and-out-filters` — because `named` is computed over the same already-filtered `blocks` list as term matching, `visible_to` access tagging and the `include_out` OUT-node exclusion apply to id-named nodes too; they cannot reintroduce a node that otherwise would have been filtered out.
- `lookup-id-ranking-is-sqlite-only` — the ranking lives in the SQLite `lookup` path only; `_pg_dispatch` forwards just `query`/`visible_to`/`include_out` to `PgApi.lookup`, which still returns plain all-terms substring matches in block (id) order, so ID-first ranking is backend-dependent.

## Belief Maintenance Signals

- `lookup-returns-matches-in-id-order` (a plausible prior belief, e.g. derived from the old docstring "sorted the hits by id") — now false: id order applies only to non-named matches; named matches lead. Any belief asserting lookup output is purely id-sorted must be updated to "named-first, then id order."
- `lookup-search-corpus-covers-id-text-source-hash-deps` — unchanged by this commit but adjacent: the docstring claims "metadata" is part of the corpus while `block_parts` only collects id, text, source, source_hash, date, antecedents, and dependents. A belief about the corpus should be grounded in the code list, not the docstring.
- `broad-beliefs` — `reasons_search` returned no results for "lookup ordering id match" or "lookup"; there are no recorded existing beliefs to invalidate, so the signals above are speculative classes of belief to watch for.
