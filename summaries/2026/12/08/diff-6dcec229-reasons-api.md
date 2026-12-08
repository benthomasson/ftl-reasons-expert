---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: reasons/api.py (6dcec229)

## Step 1: Relevance Check

The diff adds `embed_nodes` and `similar` to `reasons/api.py`. The observations confirm both functions exist at the exact line numbers shown in the diff (`embed_nodes` at 3397, `similar` at 3506), with matching docstrings and calls to `emb.resolve_model`, `emb.embed_texts`, `emb.rank`, and `emb.prune_vectors`. The CLI (`cmd_embed`, `cmd_similar`) and the test suite (`tests/test_embeddings.py`) call these functions. The diff is still relevant.

(Note: some test observations call `embed_nodes(..., status=..., fidelity=...)`, parameters absent from this diff's signature, suggesting later evolution of the API beyond this commit — but the code shown in this diff is still present in the file.)

## Step 2: Beliefs

The change solves two problems. First, it makes vector computation idempotent and model-scoped: `embed_texts` stores vectors keyed by `(model, text_hash)` so unchanged text is skipped and changed text is re-embedded, while `prune_vectors` cleans up nodes that no longer exist. Second, it decouples semantic search from any particular embedding transport by threading a single `embedder` callable through both the HTTP path (`http_embedder`) and callers (tests inject fakes). This is what makes `similar` reportable — missing/stale candidates are counted (`ranking["missing"]`, `ranking["stale"]`) rather than silently embedded, with `embed_missing=True` as the explicit opt-in that runs `embed_texts` first. Both functions hard-refuse PostgreSQL, consistent with the existing `_require_sqlite` CLI guard, and `similar` embeds the query with `resolve_query_prefix` so instruction-tuned models can be used without changing call sites.

## Beliefs

- `embed-refuses-postgresql` — Both `embed_nodes` and `similar` raise `NotImplementedError` when `pg_conninfo` is set; semantic search is a SQLite-only capability despite the general `_pg_dispatch` pattern used elsewhere.
- `embed-accepts-injected-embedder` — `embed_nodes` and `similar` accept an `embedder: Callable[[list[str]], list[list[float]]]` argument that replaces the HTTP endpoint, so both can be exercised without network access.
- `vectors-keyed-by-model-and-text-hash` — Stored vectors in `node_embeddings` are keyed by `(model, text_hash)`; changing node text marks the vector stale and vectors from different models are never compared.
- `embed-nodes-prunes-orphan-vectors` — `embed_nodes` calls `prune_vectors(db_path, model, set(texts))` after embedding, deleting vectors whose nodes are no longer in the network and reporting the count as `removed`.
- `similar-embeds-missing-only-on-opt-in` — `similar` ranks only current vectors and reports `missing`/`stale` counts; it embeds those nodes only when `embed_missing=True`, and it prepends `resolve_query_prefix(query_prefix)` to the query before embedding.

## Belief Maintenance Signals

No existing beliefs were retrieved via `reasons_search` (the tool errored: `No reasons.db found`). Belief types that may be affected by this change:

- Any belief asserting `search()` is the sole query/ranking entry point over `Network` — `similar` now provides a cosine-based ranking path alongside `search`'s FTS-based one.
- Any belief that all API functions accept `pg_conninfo` and dispatch via `_pg_dispatch` (e.g. `add_node`, `init_db`, `ensure_namespace`) — `embed_nodes`/`similar` break that pattern by raising `NotImplementedError` instead.
- Any belief describing the `node_embeddings` schema as write-only/append — `embed_nodes` now deletes rows via `prune_vectors`, so the table is pruned per-model.
- Any belief that embedding requires the HTTP endpoint — `embedder` injection is now a supported escape hatch, which test fixtures rely on.
