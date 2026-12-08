---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: reasons/api.py (70ba84e9)

The diff is **relevant**. The added lines in `similar()` are still present in the current code at `reasons/api.py` lines 3567–3569 (confirmed by the `stored_dimension` and `dimension_error` usage observations), immediately after `query_vector = emb.normalize(vectors[0])` and before the `embed_missing` block. The change has not been rewritten or removed.

## Beliefs

- `similar-validates-query-vector-dimension` — `similar()` compares `len(query_vector)` against `emb.stored_dimension(db_path, model)` and raises `emb.dimension_error(..., what="a query vector")` when they differ, before any embedding or ranking occurs.
- `similar-skips-dimension-check-when-none-stored` — The dimension check in `similar()` is guarded by `stored_dim is not None`, so a model with no recorded stored dimension (fresh DB, no vectors) proceeds without error.
- `dimension-mismatch-in-similar-replaces-stale-vector-warning` — A model returning vectors in a new dimension under a previously stored model name now raises a dimension error in `similar()` instead of being surfaced as stale vectors with unfixable remediation advice.
- `stored-dimension-is-per-model` — `emb.stored_dimension(db_path, model)` returns the dimension recorded for a specific model, which is what lets the check be scoped to the model being queried rather than all embedding data.
- `similar-query-dimension-check-precedes-embed-and-rank` — The query comparison runs after normalizing the query vector and before `emb.embed_texts(...)` and `emb.rank(...)`, so an incompatible query is rejected up front rather than producing a misleading ranking.

## Maintenance Signals

No maintenance signals detected — the available coverage search (`stored_dimension`/`dimension_error`/embedding-dimension belief lookup) returned no pre-existing beliefs to invalidate.
