---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: Explore why the final `sorted(all_results)` discards the relevance order returned by `ORDER BY rank`, and whether callers (`sort="relevance"`) are affected.

## Why `sorted(all_results)` discards `ORDER BY rank`

In `reasons/api.py`, the FTS5 search query at line 3244 is:

```sql
SELECT id FROM nodes_fts WHERE nodes_fts MATCH ? ORDER BY rank LIMIT ?
```

That SQL `ORDER BY rank` only controls the order of rows as they are returned by SQLite. The query selects only `id`, not `rank`, so once those rows are fetched into `all_results`, the relevance score is no longer present in the list/result payload.

Later, the same API path returns:

```python
return sorted(all_results)  # reasons/api.py:3328
```

Python’s `sorted()` without a `key` argument reorders the entire collection using default element comparison. It does not preserve the incoming sequence except for items that compare equal. Therefore, if `all_results` was populated in FTS rank order, `sorted(all_results)` replaces that order with numeric or lexicographic order, depending on whether the elements are IDs, strings, or comparable objects. The stable-sort property does not help here because the sort has no rank-aware key.

The `LIMIT ?` in the FTS query means the final `sorted(all_results)` may not change which rows were selected as the top N candidates, but it does change their observable ordering. Callers expecting “best match first” will not get rank order.

## Are `sort="relevance"` callers affected?

Likely yes, if their path reaches `return sorted(all_results)` after the ranked FTS query.

The evidence for that is:

- `reasons/api.py:3090` declares `sort: str = "relevance"`.
- `reasons/api.py:3115` documents `"relevance"` as the default ordering.
- `reasons/cli.py:3712` defaults CLI `--sort` to `"relevance"`.
- `reasons/cli.py:1329` reads the `sort` value via `getattr(args, "sort", "relevance")`.

So relevance is both the API and CLI default. If those callers hit the line 3328 return, they receive Python-sorted results rather than FTS-rank-ordered results.

However, the observations do not show the full control flow between lines 3090 and 3328. We cannot conclusively determine whether line 3328 is unconditional, relevance-only, or part of another branch. We also cannot see the element type of `all_results`. If `all_results` contains richer objects, `sorted(all_results)` may rely on custom comparison or raise `TypeError`; if it contains IDs, it will produce ID order. The missing pieces are the full function body around `reasons/api.py:3090-3328`, the construction of `all_results`, and the call sites that pass or default `sort="relevance"`.

## Topics to Explore

- [file] `reasons/api.py` — Inspect the full function around lines 3090–3328 to see whether `sorted(all_results)` is unconditional or only used in certain `sort` branches.
- [general] `all-results-element-type` — Determine whether `all_results` contains IDs, dicts, or custom objects, because that determines what `sorted(all_results)` actually compares.
- [general] `sort-relevance-callers` — Trace callers that pass or default `sort="relevance"` to confirm which public API/CLI paths are affected.
- [file] `reasons/cli.py` — Review CLI argument handling at lines 1329 and 3712 to confirm the default `--sort relevance` path reaches this API function.
- [general] `fts5-rank-limit-semantics` — Understand whether `LIMIT` selects the top-N candidates before the final Python sort and whether any later pagination or slicing depends on result order.

## Beliefs

- `fts-query-selects-ids-ordered-by-rank` — The FTS5 query at `reasons/api.py:3244` selects only `id` from `nodes_fts` and applies `ORDER BY rank LIMIT ?`.
- `final-return-applies-python-sort` — The API path returns `sorted(all_results)` at `reasons/api.py:3328` with no `key` or `reverse` argument.
- `sorted-all-results-replaces-fts-rank-order` — The final Python sort reorders the collected results after the ranked FTS query, so SQL rank order is not guaranteed to reach callers.
- `api-sort-defaults-to-relevance` — The API signature at `reasons/api.py:3090` defaults `sort` to `"relevance"`, and the docstring at line 3115 documents that default.
- `cli-sort-defaults-to-relevance` — The CLI parser at `reasons/cli.py:3712` defaults `--sort` to `"relevance"`, and line 1329 reads that value via `getattr`.
