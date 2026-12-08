---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: reasons/api.py (b51c6768)

## Relevance Check

The diff is still live in the current `reasons/api.py`:

- `lookup` still builds a single `all_blocks` list and defines the `_find(with_out)` closure exactly as introduced here (including the `_MAX_RELAXATION` relaxation loop moved inside it), and still computes `out_hidden` via `_note_out_hidden(out_hidden, [node.id for node in _find(True) if node.truth_value == "OUT"])` guarded by `query_terms`.
- The `lookup` docstring still carries the "hyphen- or colon-separated parts" and "nothing when the query has no term of two or more characters" wording added by this commit.
- `search` still has the guard `if out_ids and out_hidden is not None and (regex or re.search(r"\w", query)):`, plus the updated `out_hidden` docstring.

So the change is relevant and I'll extract beliefs.

## Beliefs

- `lookup-out-hidden-count-reuses-lookup-matching-pipeline` — The OUT-hidden count in `lookup` is produced by re-running the exact same matching pipeline (id-rank naming, all-term block match, progressive term relaxation with `_MAX_RELAXATION = 50`) through the `_find(with_out)` closure with `with_out=True`, then filtering to `truth_value == "OUT"`; this guarantees the count is the cardinality of what `--show-out` would return rather than a separate, stricter all-terms check.
- `lookup-progressive-relaxation-applies-to-out-hidden-count` — Because relaxation lives inside `_find`, an OUT node that matches only after terms are dropped from the query is now counted in `out_hidden`, which the pre-change code missed (it used unfiltered `query_terms` with no relaxation).
- `lookup-empty-query-terms-match-every-node` — `_match([])` returns every block in scope (since `all()` over an empty term list is `True`), so a `lookup` query with no term of two or more characters would match the entire network; this is why both `lookup` (`and query_terms`) and `search` (`regex or re.search(r"\w", query)`) suppress the numeric OUT-hidden count for such queries instead of printing a misleading total.
- `out-hidden-count-covers-matches-before-result-cut` — `lookup` computes `out_hidden` from the full `_find(True)` result before the `matches[:20]` display cut, and `search` computes it from `matched_ids` after namespace/visibility/tag filtering but before `offset`/`limit` pagination, so the reported OUT count is independent of output truncation.
- `id-match-rank-splits-ids-on-hyphens-and-colons` — `_id_match_rank` splits both the node id and the query on `[-:]`, so a query naming a trailing run of hyphen- or colon-separated parts (`d4` → `reg-d4`, `reg-d4` → `ns:reg-d4`) ranks as an id-name match; this is the behavior the README now documents and that determines which nodes appear as "named" ahead of plain text matches.
- `out-hidden-count-is-opt-in-work` — The `_find(True)` pass is only executed when `out_hidden is not None and not include_out and query_terms`, so callers that don't pass an `out_hidden` list pay no extra matching cost and `include_out=True` never double-counts.

## Maintenance Signals

- `lookup-out-hidden-counts-exact-all-term-matches-only` — Any belief asserting that `out_hidden` is computed with all query terms and no relaxation is now wrong: the count follows the relaxed match set.
- `out-hidden-count-independent-of-query-validity` — A belief that a count is always emitted when OUT nodes are hidden must be narrowed: zero-length/termless queries (lookup: no term ≥ 2 chars; search: no `\w` unless `regex`) intentionally emit nothing.
- `id-matching-splits-on-hyphens-only` — Beliefs describing id-part matching as hyphen-only (e.g. from `_id_match_rank` docs or README) should be updated to hyphens *and* colons.
- `search-out-hidden-computed-after-pagination` — If any belief says the hidden-OUT list reflects the paginated slice, it should be revised: it is taken after filters but before `offset`/`limit`.
