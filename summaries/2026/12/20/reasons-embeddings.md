---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# File: reasons/embeddings.py

# `reasons/embeddings.py` — Semantic Similarity for the Belief Store

## 1. Purpose

This module gives the `reasons` belief store a "find similar nodes" capability by computing, storing, and comparing embedding vectors for node texts against any OpenAI-compatible embedding endpoint (OpenAI itself, a local llama.cpp server, etc.).

It owns three responsibilities end-to-end:

1. **Talking to the embedding endpoint** — HTTP, request formatting, response validation.
2. **Vector storage** — a SQLite cache in the `node_embeddings` table, keyed by `(node_id, model)`, with content-hash-based invalidation.
3. **Similarity math** — cosine ranking in plain Python.

Two things it deliberately does *not* do:

- It does **no automated reasoning**. The docstring closes with the project's stance: *"A similarity is a hint for a reader. It is no ground to merge, retract or justify a belief."* That's why cosine is a naive O(n·dim) scan (~0.4 s for 5000×1024 vectors) rather than an ANN index — the scale doesn't warrant one.
- It has **zero third-party dependencies** — `urllib`, `sqlite3`, `struct` only. No `openai` package, no `requests`.

The module's most distinctive design driver is a real-world bug: some llama.cpp servers run with multiple slots return *altered vectors* for multi-input requests (the same text embedded in a batch scores well below 1.0 against itself embedded alone). The entire batching/fidelity-check machinery exists because of this.

## 2. Key Components

### Configuration & constants

- `ENV_URL`, `ENV_MODEL`, `ENV_QUERY_PREFIX`, `ENV_API_KEY` — env vars (`REASONS_EMBED_*`) consulted by the `resolve_*` helpers when explicit args are absent.
- `DEFAULT_BATCH_SIZE = 1` — the safe default: one text per request, strictly sequential. Batching is opt-in.
- `DEFAULT_FIDELITY_THRESHOLD = 0.999`, `FIDELITY_SAMPLE_SIZE = 4` — the fidelity gate for batched mode.
- `SAMPLE_TEXTS` — four canned sentences used as fidelity-check material when the store itself has too few texts. **Note: this constant is never used inside this file** — it's exported for `api.py`/`cli.py` to use.

### The `Embedder` port

```python
Embedder = Callable[[list[str]], list[list[float]]]
```

This type alias is the module's central seam. Every storage function (`embed_texts`, `fidelity_check`) accepts an `Embedder` rather than a URL — which is what lets `tests/test_embeddings.py` inject deterministic fakes and lets `http_embedder` be the only place that knows about HTTP.

### HTTP layer

- `endpoint_url(url)` — normalizes a base URL to `.../v1/embeddings`, accepting bare hosts (`http://localhost:8080`), `/v1`-suffixed, or fully-specified endpoints.
- `http_embedder(url, model, timeout, api_key) -> Embedder` — a closure factory. It calls `resolve_url` **at construction time** (so misconfiguration fails early), attaches a `Bearer` token if `api_key` or `$REASONS_EMBED_API_KEY` is set, and returns an `embed(texts)` function that POSTs `{"model": ..., "input": [...]}` and delegates parsing to `parse_response`.

### Response parsing — `parse_response(payload, expected, endpoint)`

Defensive validation of the external service, in order:

1. `data` must be a list of exactly `expected` dicts.
2. The `index` fields must be ints (`type(i) is int` — deliberately strict, so a `True` boolean is rejected) forming an exact permutation of `0..expected-1`.
3. Items are sorted by index and their `embedding` lists converted to `float`, with `KeyError`/`TypeError`/`ValueError` re-raised as `EmbeddingError`.

This is the guard against servers that reorder or drop items in batch responses.

### Vector math & packing

- `text_hash` — SHA-256 hex of the UTF-8 text; ties a stored vector to the exact text it came from.
- `pack`/`unpack` — little-endian float32 `struct` blobs (~4 bytes/dim) for compact SQLite storage.
- `normalize` — L2 normalization; a zero or non-finite norm raises `EmbeddingError` (re-raised with the offending `nid` context in `embed_texts`).
- `cosine`, `cosine_scores` — plain-Python similarity; `cosine` returns `0.0` for zero vectors rather than raising (defensive — can't happen for stored vectors).

### Fidelity check — `fidelity_check(embedder, texts, threshold)`

Embeds each text **alone** (one request per text), then all **together** in one request, and compares the pairs by cosine. Requires ≥ 2 texts (`ValueError` otherwise). Returns a dict: `{"texts", "cosines", "min", "threshold", "passed"}`. `fidelity_error_message` turns a failure into actionable advice: use `--batch-size 1` or run llama.cpp with `--parallel 1`.

### Storage layer

- `_connect(db_path)` — opens a connection and runs `EMBEDDINGS_SCHEMA` (imported from `.storage`) on **every** connection, so reads self-heal a missing table.
- `load_vectors(db_path, model)` → `{node_id: (text_hash, dim, packed_vector)}` for one model.
- `stored_dimension(db_path, model)` → the model's stored dimension or `None`.
- `prune_vectors(db_path, model, keep)` — deletes vectors for nodes no longer in `keep`; returns the count.

### `embed_texts(...)` — the orchestrator

The main entry point; contract is in the docstring. Returns `{"embedded": n, "current": n, "fidelity": check | None}`.

### `rank(db_path, candidates, query_vector, model, top)`

Partitions candidates into `ranked` / `missing` / `stale` (see Invariants) and sorts by `(-score, node_id)` — descending score with deterministic tie-breaking. Note it uses `len(query_vector)` as the reference dimension.

### `format_similar(result, format)`

Renders `api.similar`'s result as `markdown`, `json`, or `names-only`. The result items carry `id`, `score`, `truth_value`, and `text` — which tells you `api.py` enriches this module's raw ranking with node metadata. (Minor wart: the parameter `format` shadows the builtin.)

## 3. Patterns

- **Closure-based dependency injection**: `http_embedder` returns an `Embedder`; everything downstream is transport-agnostic and trivially testable.
- **Env-var fallback resolution**: each `resolve_*` takes an explicit arg, falls back to `$REASONS_EMBED_*`, and raises a *helpful* error naming both remedies (the `resolve_url` message even gives a llama.cpp example URL).
- **Content-hash caching**: the `text_hash` column means a node is re-embedded only when its text changes — `embed_texts` is incremental by default.
- **Namespacing by model name**: the model string keys all storage and all queries, so vectors from different models are never compared (called out explicitly in `resolve_model`'s docstring).
- **Commit-as-you-go resumability**: each batch is wrapped in its own `with conn:` block, so an interrupted run keeps everything computed so far.
- **Determinism everywhere**: `sorted(texts)` for todo ordering, `sorted(candidates)` in `rank`, id tie-breaking — same inputs always produce same outputs.
- **Exception hierarchy as API**: `FidelityError` subclasses `EmbeddingError`, so callers choose between precise and coarse handling.

## 4. Dependencies

**Imports** (all stdlib except one internal): `hashlib`, `json`, `math`, `os`, `sqlite3`, `struct`, `urllib.error`, `urllib.request`, `Callable`, `datetime`/`timezone`, plus `EMBEDDINGS_SCHEMA` from `.storage` — the only coupling to the rest of the store's schema layer.

**Imported by**: `reasons/api.py` (the `similar` feature), `reasons/cli.py` (flag wiring: `--url`, `--model`, `--batch-size`, etc.), and `tests/test_embeddings.py`.

Note: `reasons_lib/` — the parallel package in the repo — has **no** `embeddings.py`, so this is a `reasons`-package-only capability.

## 5. Flow

### `embed_texts` control flow

```
validate batch_size ≥ 1
  → load stored vectors + hash incoming texts
  → todo = nodes that are forced, absent, or hash-changed (sorted by id)
  → [if batching] fidelity check on first ≤4 texts of first batch → FidelityError on failure
  → [if todo is empty AND stored dim exists] probe endpoint with one text
      (not stored) to confirm it still answers in the stored dimension
  → per batch: embed → validate count → validate/lock dimension →
      normalize → pack → INSERT OR REPLACE with text_hash and UTC timestamp
  → commit each batch
  → return {"embedded", "current", "fidelity"}
```

Key ordering details: the fidelity check runs **before anything is stored**, and the dimension probe runs **only** when there's nothing to embed (i.e., "everything is cached — but is the endpoint still the same model?"). The first vector stored for a model *establishes* its dimension (`if dim is None: dim = len(vector)`); every subsequent vector must match.

### `rank` data flow

Load stored vectors for the model → classify each candidate as `missing` (no vector), `stale` (hash or dimension mismatch), or current → cosine the current ones against the query → sort → truncate to `top`.

### Request wire format

`POST {endpoint}` with `{"model": ..., "input": [texts]}`, response parsed via `parse_response`'s index-permutation validation, vectors normalized, packed as `<n>f` float32 blobs.

## 6. Invariants

- **One model, one dimension.** All vectors stored under a model name share the dimension of the first one stored. A later mismatch means "the model behind this name has changed" and raises — the error explicitly tells you to embed under a new `--model`.
- **Stored vectors are unit-norm.** Normalization happens at the boundary, on receipt; zero/non-finite vectors never reach storage.
- **Batching requires fidelity.** With `batch_size > 1`, nothing is stored until the alone-vs-batched check passes (≥ 0.999 cosine). `fidelity=False` is the explicit escape hatch.
- **Requests are strictly sequential.** No concurrency anywhere — partly by design, partly because the bug being defended against is slot-interference.
- **`rank` only ranks current vectors.** A hash mismatch (text changed since embedding) or dimension mismatch classifies a node as `stale`, never silently ranked.
- **Response indices must be a permutation of `0..n-1`**, checked with `type(i) is int`.
- **The model name is a namespace.** Every query filters on it; cross-model comparison is structurally impossible.
- **Batch commits are atomic and incremental.** Partial progress survives interruption.

## 7. Error Handling

- **`EmbeddingError(RuntimeError)`** is the umbrella for everything environmental and contractual: no configured URL/model, HTTP error codes (message includes the first 300 chars of the response body), connection failures, timeouts, invalid JSON, wrong vector counts, malformed payloads, bad indices, zero-norm vectors, and dimension mismatches. All HTTP exceptions in `http_embedder` are wrapped with `from e` to preserve the cause.
- **`FidelityError(EmbeddingError)`** is raised only in `embed_texts` when the check fails, with a message that names the observed cosine, the threshold, and two concrete remedies.
- **`ValueError`** is reserved for caller/programmer errors: `batch_size < 1` and calling `fidelity_check` with fewer than 2 texts.
- **Context enrichment**: `normalize` failures inside `embed_texts` are re-raised with `for {nid}` appended and `from None` — the node identity matters more than the traceback chain.
- **Nothing is silently swallowed** except `cosine`'s zero-vector → `0.0` fallback, which is unreachable for stored vectors.
- **Cleanup**: every connection is closed in `finally`; a failing batch raises *before* its `with conn:` commit, so partial batches are never half-written.

---

## Topics to Explore

- [file] `reasons/storage.py` — Where `EMBEDDINGS_SCHEMA` is defined; check the `node_embeddings` table's primary key and columns to confirm the `(node_id, model)` keying this module relies on.
- [file] `reasons/api.py` — The `similar` feature that consumes `rank` and `format_similar`; also where `SAMPLE_TEXTS` and `resolve_query_prefix` are actually used (this file defines them but never calls them).
- [file] `reasons/cli.py` — How `--url`, `--model`, `--batch-size`, and `--force` flags map onto `embed_texts` and `http_embedder`.
- [file] `tests/test_embeddings.py` — The fake `Embedder` doubles used there reveal the exact behavioral contract (dimension locking, fidelity failure, hash-based re-embedding).
- [general] `llama-server-multi-slot-batching` — The upstream llama.cpp behavior that motivates the entire fidelity-check design; worth understanding if you ever change batching defaults.

## Beliefs

- `node-embeddings-keyed-by-node-and-model` — Vectors are stored in `node_embeddings` keyed by `(node_id, model)` with a SHA-256 `text_hash`, so a node is re-embedded only when its text changes or `force=True`.
- `batched-embedding-requires-fidelity-check` — With `batch_size > 1`, no vector is stored until `fidelity_check` shows batched embeddings match single-request embeddings at cosine ≥ 0.999; failure raises `FidelityError`.
- `model-vectors-share-one-dimension` — Every vector stored under a model name must match the dimension of that model's first stored vector; a mismatch raises `EmbeddingError` advising a new `--model` name.
- `stored-vectors-are-l2-normalized` — All vectors written by `embed_texts` are unit L2 norm; zero-norm or non-finite vectors raise `EmbeddingError` and their batch is not stored.
- `embeddings-module-stdlib-only` — The module performs HTTP, SQLite storage, and vector math using only the Python standard library plus `.storage`'s schema, with no third-party client dependency.
