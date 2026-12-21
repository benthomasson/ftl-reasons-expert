---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Function: embed_nodes in reasons/api.py

# `embed_nodes` — `reasons/api.py`

## 1. Purpose

`embed_nodes` builds and maintains the embedding-vector index for the belief network. It sends each selected node's text to an OpenAI-compatible embeddings endpoint (`POST {url}/v1/embeddings`) — or to an injected `embedder` callable — L2-normalises the returned vectors, and stores them in the `node_embeddings` SQLite table alongside a hash of the text. It is the ingestion half of semantic search: `similar()` ranks nodes by cosine similarity against these stored vectors, and clustering (`list_clusters`, semantic contradiction detection) depends on them as well.

It is incremental by design: only nodes lacking a vector for the resolved model, or whose text hash changed, are re-embedded (unless `force=True`). It also prunes vectors belonging to nodes no longer in the network.

## 2. Contract

**Preconditions**
- `db_path` refers to an existing RMS SQLite database (nothing is initialised here).
- A model must be resolvable: passed explicitly or via `$REASONS_EMBED_MODEL` (`emb.resolve_model` raises `EmbeddingError` otherwise).
- If `embedder` is not supplied, a URL must be resolvable (`url` arg or `$REASONS_EMBED_URL`).
- SQLite backend only: a truthy `pg_conninfo` raises `NotImplementedError` before anything else happens.

**Postconditions**
- Every selected node has a current, L2-normalised vector stored under the resolved `model` key.
- Vectors for this model whose node IDs are absent from the network are deleted.
- `nodes`/`justifications` tables and truth values are untouched; no pubsub events fire (the network is opened read-only).

**Invariants**
- Vectors are keyed by `(model, text_hash)` — switching models creates a parallel vector set; staleness detection is per-model.
- The fidelity check (when batching) runs *before* anything is persisted.

## 3. Parameters

| Parameter | Type / Default | Meaning and edge cases |
|---|---|---|
| `url` | `str \| None` | Base URL of the endpoint; default `$REASONS_EMBED_URL`. Ignored when `embedder` is given. |
| `model` | `str \| None` | Model name; doubles as the storage key for vectors. Default `$REASONS_EMBED_MODEL`. |
| `batch_size` | `int = 1` | Texts per HTTP request. Default 1 because "some servers alter batched items" — batching is opt-in and gated by the fidelity check. |
| `force` | `bool = False` | Re-embed every selected node even if its stored vector is current. |
| `timeout` | `float = 60.0` | Per-request timeout in seconds. |
| `fidelity` | `bool = True` | With `batch_size > 1`, verify batched vectors equal single-text vectors before storing. No-op at `batch_size=1`. |
| `fidelity_threshold` | `float = 0.999` | Minimum admissible cosine in that check. |
| `status` | `str = "all"` | `"all"`, `"IN"`, or `"OUT"` — which truth values to embed. Validated at runtime by `_embedding_texts`; the `str` type doesn't enforce the enum. |
| `visible_to` | `list[str] \| None` | Access-control filter: only nodes whose `access_tags` are a subset of these are embedded. `None` = no filtering. |
| `embedder` | `Callable[[list[str]], list[list[float]]] \| None` | Replaces the HTTP path entirely (test injection point). Must return one vector per input text, in order. |
| `db_path` | `str = "reasons.db"` | SQLite database path. |
| `pg_conninfo`, `domain_id` | — | PostgreSQL backend selectors; unsupported here → `NotImplementedError`. |

## 4. Return Value

A JSON-serialisable dict:

- `embedded` — nodes actually sent and stored this run (new / text-changed / forced)
- `current` — nodes already up to date and skipped
- `fidelity` — result of the fidelity check, or `None` when not run
- `removed` — count of pruned orphaned vectors
- `model` — the *resolved* model name (useful when it came from the environment)
- `total` — number of selected nodes (`len(texts)`)

Callers must handle `EmbeddingError`/`FidelityError` rather than relying on the return value alone; errors are never folded into the dict.

## 5. Algorithm

1. **Guard**: reject the PostgreSQL backend immediately.
2. **Resolve model**: `emb.resolve_model(model)` (env fallback; raises `EmbeddingError` if unresolvable). Note this happens *before* `status` validation, so a missing model config wins over a bad `status` value.
3. **Build embedder**: injected callable wins; otherwise `emb.http_embedder(url, model, timeout)`.
4. **Load network read-only** via `_with_network(db_path)` (reuses the mtime-keyed network cache) and collect:
   - `texts`: `{node_id: text}` for nodes matching `status` + `visible_to` (`_embedding_texts`)
   - `all_ids`: the full set of node IDs, *unfiltered*
5. **Embed and store**: `emb.embed_texts(...)` sends texts sequentially in batches of `batch_size`, L2-normalises vectors, and writes them with their text hashes to `node_embeddings`. When batching, the fidelity check runs first. Returns `{"embedded", "current", "fidelity"}`.
6. **Prune**: `emb.prune_vectors(db_path, model, all_ids)` deletes this model's vectors for IDs not in the network.
7. **Merge and return**: `{**counts, "removed": removed, "model": model, "total": len(texts)}`.

Subtlety: pruning uses network *membership* (`all_ids`), not the selection — OUT or invisible nodes keep their existing vectors; they simply weren't refreshed this run.

## 6. Side Effects

- **DB writes** to the `node_embeddings` table via direct SQL — bypassing the `Network`/`Storage` object graph, so the in-memory network cache is neither needed nor invalidated (embeddings don't affect nodes).
- **Network I/O**: outbound HTTP POSTs to the embeddings endpoint, sequential (one request at a time, `batch_size` texts each).
- **Read-only network load**; may populate `_network_cache`.
- No truth-value changes, no pubsub publishing.

## 7. Error Handling

- `NotImplementedError` — PostgreSQL backend requested.
- `EmbeddingError` — no endpoint/model configured, or the endpoint fails. Whether already-processed batches survive a mid-run failure depends on `embed_texts`' commit granularity in `reasons/embeddings.py` (worth verifying).
- `FidelityError` (a subclass of `EmbeddingError`) — fidelity check failed; raised **before anything is stored**, leaving the DB untouched.
- `ValueError` — invalid `status` string, from `_embedding_texts`.
- Nothing is silently swallowed: the function either returns counts or raises.

## 8. Usage Patterns

- Called from the CLI / scripts / LangGraph tools — this module is a standalone functional API where every entry point returns JSON-friendly dicts.
- **Test injection**: pass `embedder=lambda ts: [[0.1, 0.2] for _ in ts]` to run with zero network I/O (see `tests/test_embeddings.py`).
- **Typical pipeline**: run `embed_nodes(...)` after adding/changing beliefs, then `similar(query, ...)` for semantic lookup. `similar(embed_missing=True)` embeds on demand by calling `emb.embed_texts` directly.
- **Caller obligation**: keep the model consistent — vectors are keyed by model name, so searching with a model other than the one used for embedding yields "missing" vectors rather than an error.

## 9. Dependencies

- `reasons.embeddings` (imported lazily as `emb`): `resolve_model`, `http_embedder`, `embed_texts`, `prune_vectors`, plus `EmbeddingError`/`FidelityError`.
- Module-local helpers: `_with_network`, `_embedding_texts`, `_is_visible`.
- External: SQLite (`node_embeddings` table) and the OpenAI `/v1/embeddings` HTTP contract.

### Assumptions not enforced by the type system

- `embedder` returns exactly one vector per input text, in input order, with dimensions consistent with stored vectors (mismatches surface later in `similar` via `stored_dimension`, not here).
- `batch_size >= 1` and `fidelity_threshold ∈ [-1, 1]` are not validated.
- `status` is a three-value enum masquerading as `str`; only caught at runtime.
- `None` for `url`/`model` means "resolve from environment", not "disable".
- The remote endpoint actually implements the OpenAI embeddings request/response shape; this layer does not validate it.

## Topics to Explore

- [file] `reasons/embeddings.py` — Where `resolve_model`, `http_embedder`, `embed_texts`, `prune_vectors`, and `fidelity_check` live; defines the `node_embeddings` schema and commit granularity
- [function] `reasons/api.py:similar` — The primary consumer of these vectors; shows missing/stale vector handling, query prefixing, and dimension checks
- [function] `reasons/api.py:embed_check` — Runs the batching fidelity check standalone against up to four sample texts without storing anything
- [file] `tests/test_embeddings.py` — Canonical examples of embedder injection and fidelity-check behaviour
- [general] `openai-embeddings-protocol` — The `/v1/embeddings` request/response contract the endpoint must satisfy for `http_embedder` to work

## Beliefs

- `embed-nodes-rejects-postgresql` — `embed_nodes` raises `NotImplementedError` immediately when `pg_conninfo` is truthy; embeddings are SQLite-only.
- `fidelity-check-precedes-storage` — When `batch_size > 1` and fidelity is enabled, `FidelityError` is raised before any vectors are written to the database.
- `vectors-are-keyed-by-model-and-text-hash` — `node_embeddings` stores vectors per model with a text hash, so only new or text-changed nodes are re-embedded unless `force=True`.
- `embed-nodes-prunes-orphaned-vectors` — Vectors whose node IDs no longer exist in the network are deleted for the resolved model after embedding, based on network membership rather than the status/visibility selection.
- `embedder-injection-bypasses-http` — Supplying the `embedder` callable skips endpoint resolution and HTTP entirely, which the test suite relies on to exercise embedding without a server.
