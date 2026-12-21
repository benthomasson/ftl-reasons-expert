---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Function: similar in reasons/api.py

# `similar` — `reasons/api.py`

## 1. Purpose

`similar` is **semantic search over the belief network**. Given a natural-language query, it embeds that query and returns the `top` belief nodes whose *stored embedding vectors* have the highest cosine similarity to it. It exists so callers (CLI, LangGraph tools, scripts) can do meaning-based lookup — "which beliefs are about X?" — as opposed to the term-matching provided by `lookup`/`search`.

It is a *consumer* of the vector store: vectors are produced by `embed_nodes`. Nodes without a current vector are counted (`missing`/`stale`) but not ranked — unless `embed_missing=True` backfills them first. The docstring pins the epistemic contract: *similarity is a reading hint, not grounds to merge or retract*.

## 2. Contract

**Preconditions**
- SQLite backend only: a truthy `pg_conninfo` raises `NotImplementedError` before anything else happens.
- `top >= 1`, else `ValueError`.
- An embedder must be resolvable: either a custom `embedder` callable, or `url` + `model` (directly or via `$REASONS_EMBED_*` env vars) so `emb.http_embedder` can be constructed. Note: the query is embedded **even if there are zero candidates**, so an embedder is *always* required.
- For meaningful ranking, candidate nodes need stored vectors (for the same `model`) whose text hash matches their current text — produced by a prior `embed_nodes` run.

**Postconditions**
- The belief network (nodes, truth values, justifications, metadata) is unchanged.
- With `embed_missing=True`, the `node_embeddings` table gains/updates rows.
- Returns a plain, JSON-serializable dict.

**Invariants**
- Results are ordered best-match-first, capped at `top`.
- Every result's `truth_value`/`text` come from the network snapshot taken at the start of the call.
- `missing` + `stale` + `len(results)` ≤ `candidates` — a node is either rankable (valid vector) or counted as missing/stale, never both.

## 3. Parameters

| Parameter | Meaning / edge cases |
|---|---|
| `query: str` | Text to search with. Embedded as `query_prefix + query`. No emptiness check — an empty string is still sent to the embedder. |
| `top: int = 10` | Max results. `< 1` → `ValueError`. May return fewer if fewer candidates have valid vectors. |
| `include_out: bool = False` | Candidate filter: default IN-only; `True` also ranks OUT nodes. |
| `visible_to: list[str] \| None = None` | Access control. `None` = no filtering. Given a list, a node qualifies only if *all* its `metadata["access_tags"]` are in the list (untagged nodes always pass — see `_is_visible`). Exclusion is **silent** (no `PermissionError`, unlike `show_node`). Edge case: `visible_to=[]` admits only untagged nodes. |
| `url: str \| None = None` | Base URL of an OpenAI-compatible endpoint (`POST {url}/v1/embeddings`); falls back to env. Ignored when `embedder` is supplied. |
| `model: str \| None = None` | Resolved via `emb.resolve_model` (arg → `$REASONS_EMBED_MODEL`). Doubles as the **storage key** — vectors are only found if `embed_nodes` used the same model string. |
| `query_prefix: str \| None = None` | Prepended to the query before embedding; resolved via `emb.resolve_query_prefix` (arg → `$REASONS_EMBED_QUERY_PREFIX` → empty). For asymmetric retrieval models trained with an instruction before queries (e.g. E5-style `"query: "` prefixes). |
| `embed_missing: bool = False` | If `True`, embeds candidates lacking current vectors first (via `emb.embed_texts`), writing to `node_embeddings`; count returned as `"embedded"`. |
| `batch_size: int = 1` | Texts per embedding request during backfill. Default 1 because some servers alter batched vectors (see `embed_nodes` / fidelity check). |
| `timeout: float = 60.0` | Per-request timeout for the default HTTP embedder. |
| `embedder: Callable \| None = None` | Dependency-injection hook replacing the HTTP client. Must map n strings → n vectors, positionally aligned. Used for the query *and* for backfill texts. |
| `db_path: str = DEFAULT_DB` | Path to the SQLite database (`"reasons.db"`). |
| `pg_conninfo, domain_id` | PostgreSQL dispatch knobs; any truthy `pg_conninfo` → `NotImplementedError`. |

## 4. Return Value

```python
{
    "query": str,            # echo of input
    "model": str,            # resolved model name
    "results": [             # at most `top`, descending similarity
        {"id": str,
         "score": float,     # cosine similarity, rounded to 6 decimals
         "truth_value": "IN" | "OUT",
         "text": str},
    ],
    "missing": int,          # candidates with no stored vector for this model
    "stale": int,            # candidates whose vector predates a text change
    "embedded": int,         # vectors written this call (0 unless embed_missing)
    "candidates": int,       # nodes considered after truth-value/access filtering
}
```

The caller must handle: **empty results are not an error** (no candidates, or none with valid vectors); high `missing`/`stale` is the signal to run `embed_nodes` or use `embed_missing=True`; and any of the exceptions below.

## 5. Algorithm

1. **Backend gate** — truthy `pg_conninfo` → `NotImplementedError`. Lazy-import `reasons.embeddings` as `emb`.
2. **Validate** `top >= 1` → else `ValueError`.
3. **Resolve configuration** — `model` (arg → env), `query_prefix` (arg → env → `""`), and build `embedder` = the injected callable or `emb.http_embedder(url, model, timeout)`.
4. **Collect candidates** — open the network read-only via `_with_network(db_path)` (mtime-keyed cache; no write), build `nodes: {nid: (text, truth_value)}` for every node passing the truth-value filter (`include_out`) *and* the access-tag filter (`_is_visible`). Exit the context; derive `candidates: {nid: text}`.
5. **Embed the query** — `embedder([prefix + query])` as a single-item batch. Require exactly one non-empty vector, else `emb.EmbeddingError("embedder returned no vector for the query")`. L2-normalize it (`emb.normalize`).
6. **Dimension gate** — `emb.stored_dimension(db_path, model)` returns the dimensionality of already-stored vectors for this model (`None` if none stored). Mismatch with `len(query_vector)` → `emb.dimension_error(...)` (an `EmbeddingError`).
7. **Optional backfill** — if `embed_missing`, `emb.embed_texts(db_path, candidates, model, embedder, batch_size)` embeds and stores vectors for candidates whose current text hash has no vector; the `"embedded"` count is captured. **This is the only mutating step.**
8. **Rank** — `emb.rank(db_path, candidates, query_vector, model, top)` fetches each candidate's stored vector, sets aside missing/stale ones, computes cosine similarity against the query vector, and returns top-N `(nid, score)` pairs plus `missing`/`stale` id lists.
9. **Assemble** the result dict, rounding scores to 6 dp and pulling `truth_value`/`text` from the step-4 snapshot.

## 6. Side Effects

- **Network read** — may load `reasons.db` from disk or reuse the process-wide `_network_cache`; the cache entry is refreshed on context exit.
- **External I/O** — at least one embedder call (the query) — an HTTP POST with the default embedder. `embed_missing=True` adds batched requests for candidate texts.
- **Database write** — only via `embed_missing=True`: rows in `node_embeddings` (vector + text hash, keyed by node and model).
- No changes to truth values, justifications, metadata, tags, or proposals.

## 7. Error Handling

**Raised:**
- `NotImplementedError` — truthy `pg_conninfo`.
- `ValueError` — `top < 1`.
- `emb.EmbeddingError` — no model/endpoint resolvable, endpoint failure, or malformed embedder response.
- `emb.dimension_error(...)` (EmbeddingError subtype) — query vector dimensionality ≠ stored dimensionality for the model.
- Anything a custom `embedder` raises propagates uncaught; `http_embedder` presumably wraps transport errors into `EmbeddingError`.

**Silently handled (counted, not raised):**
- Invisible nodes (access-tag filter) — excluded.
- OUT nodes when `include_out=False` — excluded.
- Missing/stale vectors — excluded from ranking, surfaced only as counts.

Notably, visibility violations here never raise `PermissionError` — filtering silently narrows the candidate set, unlike `show_node`/`explain_node`.

## 8. Usage Patterns

- **Standard flow:** run `embed_nodes(url=..., model=...)` once (and after text changes), then call `similar(...)` repeatedly — each query costs one embedding request.
- **One-shot:** `similar(query, embed_missing=True, url=..., model=...)` indexes-and-searches in one call, at the cost of writing vectors.
- **Testing/CLI:** inject `embedder=lambda texts: [fake_vec(t) for t in texts]` to avoid network I/O entirely — this is why `embedder` is a parameter (see `tests/test_embeddings.py`).
- **Caller obligations:** keep `model` consistent with the `embed_nodes` run, or ranking silently finds nothing (everything counted `missing`); treat results as retrieval hints — the structured dedup path is `deduplicate(semantic=True)` or the proposal APIs, not this function.

## 9. Dependencies

- **`reasons.embeddings` (`emb`)**: `resolve_model`, `resolve_query_prefix`, `http_embedder`, `normalize`, `stored_dimension`, `dimension_error`, `embed_texts`, `rank`, `EmbeddingError`.
- **Same module**: `_with_network` (cached load/save context), `_is_visible` (access-tag subset check), `DEFAULT_DB`.
- **Indirect**: `Storage`/`Network` via `_with_network`; the SQLite `node_embeddings` table (schema owned by the embeddings module).
- **Typing**: `collections.abc.Callable`.

**Assumptions not enforced by the type system:** the `embedder` returns one vector per input string, positionally aligned; stored vectors are L2-normalized (so `emb.rank` can treat dot product as cosine); the endpoint is OpenAI-compatible; `model` strings match between embedding and ranking phases; truthiness of `pg_conninfo` selects the backend; the query is embedded even when candidates is empty.

---

## Topics to Explore

- [file] `reasons/embeddings.py` — Implements `rank`, `embed_texts`, `http_embedder`, `resolve_model`, `resolve_query_prefix`, `normalize`, `stored_dimension`, and `dimension_error` — everything `similar` delegates to, including the missing/stale vector semantics.
- [function] `reasons/api.py:embed_nodes` — The producer side of the vector store; explains batching fidelity checks, normalization, and pruning that make `similar`'s ranking sound.
- [function] `reasons/api.py:_with_network` — The mtime-keyed cache context manager; explains when the network is reloaded vs reused for this read-only call.
- [general] `asymmetric-retrieval-models` — Why `query_prefix` exists: instruction-prefixed queries for retrieval-trained embedding models (e.g., E5/GTE-style `"query: "` prefixes) where query and document embeddings are not symmetric.
- [file] `tests/test_embeddings.py` — Demonstrates the injectable-embedder pattern and pins down the `rank`/`embed_texts` contracts this function relies on.

## Beliefs

- `similar-requires-prior-embeddings` — Nodes lacking a stored vector matching their current text hash are excluded from ranking and reported via `missing`/`stale` counts unless `embed_missing=True` backfills them first.
- `similar-rejects-postgresql` — A truthy `pg_conninfo` causes `similar` to raise `NotImplementedError`; it is implemented only for the SQLite backend.
- `similar-leaves-network-readonly` — `similar` never mutates nodes, truth values, or justifications; its only write path is `embed_missing=True`, which stores vectors in the `node_embeddings` table.
- `similar-validates-query-vector` — The query embedding must be a single non-empty vector that is L2-normalized and dimensionally consistent with stored vectors for the model, or an `EmbeddingError` is raised.
- `similar-filters-visibility-silently` — Nodes failing the `visible_to` access-tag subset check are silently excluded from the candidate set rather than triggering a `PermissionError`.
