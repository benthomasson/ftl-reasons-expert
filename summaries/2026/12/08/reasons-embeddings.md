---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# File: reasons/embeddings.py

# `reasons/embeddings.py`

## Purpose

`reasons/embeddings.py` implements the project’s embedding pipeline and vector cache. It:

- Talks to an OpenAI-compatible embedding endpoint using only the standard library.
- Converts node text into embedding vectors.
- Stores vectors in SQLite in `node_embeddings`, keyed by `(node_id, model)`.
- Caches by SHA-256 of the text, so a node is embedded again only when its text changes.
- Enforces vector normalization and per-model dimension consistency.
- Provides a fidelity check for batched embedding requests.
- Ranks candidate nodes by cosine similarity to a query vector.
- Formats similarity results for CLI/API output.

It does **not** decide which beliefs are valid, merged, retracted, or justified. The module docstring explicitly frames similarity as “a hint for a reader,” not evidence.

---

## Key Components

### Configuration and endpoint handling

Constants:

- `ENV_URL = "REASONS_EMBED_URL"`
- `ENV_MODEL = "REASONS_EMBED_MODEL"`
- `ENV_QUERY_PREFIX = "REASONS_EMBED_QUERY_PREFIX"`
- `ENV_API_KEY = "REASONS_EMBED_API_KEY"`
- `DEFAULT_TIMEOUT = 60.0`
- `DEFAULT_BATCH_SIZE = 1`
- `DEFAULT_FIDELITY_THRESHOLD = 0.999`
- `FIDELITY_SAMPLE_SIZE = 4`

`SAMPLE_TEXTS` contains fallback texts for fidelity checks, but is **not referenced inside this file**. It may be used by callers or be vestigial; worth checking when maintaining fidelity behavior.

`Embedder` is a type alias:

```python
Callable[[list[str]], list[list[float]]]
```

This is the central dependency-injection seam: production code uses `http_embedder`; tests or alternate backends can supply another callable.

`EmbeddingError` is a `RuntimeError` for configuration, network, response-shape, dimension, and normalization failures.

`FidelityError` extends `EmbeddingError` specifically for multi-input fidelity failures.

Configuration helpers:

- `resolve_url(url)`: returns the explicit URL or `$REASONS_EMBED_URL`; raises `EmbeddingError` if neither is set.
- `resolve_model(model)`: returns the explicit model or `$REASONS_EMBED_MODEL`; raises if missing. The model name scopes stored vectors.
- `resolve_query_prefix(prefix)`: returns the explicit prefix if not `None`, otherwise `$REASONS_EMBED_QUERY_PREFIX`, otherwise `""`. It is not used internally in this file; callers likely use it before embedding query text.
- `endpoint_url(url)`: normalizes a base URL to `/v1/embeddings`. It preserves an already-complete endpoint, appends `/embeddings` to `/v1`, or appends `/v1/embeddings`.

`http_embedder(url, model, timeout=..., api_key=None)` returns an `Embedder` that POSTs JSON:

```json
{"model": "...", "input": ["text1", "text2"]}
```

to the endpoint. It adds `Authorization: Bearer ...` if an API key is supplied explicitly or via `REASONS_EMBED_API_KEY`.

`parse_response(payload, expected, endpoint="endpoint")` validates the OpenAI-style response:

- `payload["data"]` must be a list.
- Its length must equal `expected`.
- Every item must be a dict.
- Every `index` must be an `int`.
- Indices must be exactly `0..expected-1`, each once.
- It sorts by `index` and returns vectors in input order as `list[list[float]]`.

This is a defensive boundary around remote servers: order and count mistakes are rejected rather than silently mismatched.

---

### Vector utilities

- `text_hash(text)` returns SHA-256 hex of UTF-8 text.
- `pack(vector)` packs floats as little-endian `float32`.
- `unpack(blob, dim)` unpacks exactly `dim` little-endian floats.
- `normalize(vector)` scales to unit L2 norm and raises `EmbeddingError` for zero or non-finite norms.
- `cosine(a, b)` computes plain-Python cosine similarity. It returns `0.0` for zero-norm inputs and does not itself validate dimensions; it uses `zip`.
- `cosine_scores(query, blobs, dim)` unpacks each blob with the expected dimension and computes cosine against the query.
- `dimension_error(model, got, stored, what="a vector")` builds the standard “model behind this name has changed” error.

The module deliberately stores normalized vectors and uses plain Python cosine rather than NumPy. The docstring notes roughly 0.4 s for 5000 vectors of dimension 1024 on a laptop.

---

### Fidelity checking

`fidelity_check(embedder, texts, threshold=...)`:

1. Requires at least two texts, else raises `ValueError`.
2. Embeds each text **alone**, one request per text, strictly in sequence.
3. Embeds all `texts` together in one request.
4. Computes cosine between each alone-vector and its batch-vector.
5. Returns:

```python
{
    "texts": [...],
    "cosines": [...],
    "min": lowest_cosine,
    "threshold": threshold,
    "passed": lowest_cosine >= threshold,
}
```

`fidelity_error_message(check)` explains that the server alters multi-input requests, references llama.cpp multi-slot behavior, and recommends `--batch-size 1` or a single-slot server such as `--parallel 1`.

Important nuance: `embed_texts` calls this check only on up to `FIDELITY_SAMPLE_SIZE` texts from the **first batch**, not every batch and not necessarily the exact full batch size. Once it passes, later batches are not individually rechecked.

---

### SQLite persistence

`_connect(db_path)` opens SQLite and runs `EMBEDDINGS_SCHEMA` from `storage.py`. Every helper opens and closes its own connection; there is no shared connection object.

`load_vectors(db_path, model)` returns:

```python
node_id -> (text_hash, dim, packed_vector)
```

for one model.

`stored_dimension(db_path, model)` returns the dimension of the first stored vector for that model, or `None`. The module assumes all vectors for a model share one dimension.

`embed_texts(...)` is the main write path.

Signature:

```python
embed_texts(
    db_path,
    texts: dict[str, str],
    model: str,
    embedder: Embedder,
    batch_size=DEFAULT_BATCH_SIZE,
    force=False,
    fidelity=True,
    fidelity_threshold=DEFAULT_FIDELITY_THRESHOLD,
)
```

Behavior:

1. Rejects `batch_size < 1`.
2. Loads existing vectors for `model`.
3. Computes SHA-256 hashes for every supplied text.
4. Builds `todo`: sorted node IDs whose vector is missing, whose stored hash differs, or all nodes if `force=True`.
5. If `fidelity` is enabled, `batch_size > 1`, and the first batch has more than one item, it runs `fidelity_check` on up to four texts from that first batch. Failure raises `FidelityError`.
6. Reads `stored_dimension`.
7. If nothing needs embedding, `texts` is non-empty, and a stored dimension exists, it embeds one probe text (`texts[min(texts)]`) but does not store it. This confirms the endpoint still answers and still returns the stored dimension.
8. Iterates `todo` in `batch_size` slices. For each batch:
   - Calls `embedder` once per batch.
   - Verifies vector count equals batch size.
   - Establishes `dim` from the first vector if the model had no stored dimension.
   - Rejects any vector whose length differs from `dim`.
   - Normalizes each vector.
   - Inserts or replaces rows in `node_embeddings` with `node_id`, `model`, `dim`, packed vector, text hash, and UTC `embedded_at`.
9. Each batch is committed as it arrives, so interruption preserves earlier batches.
10. Returns:

```python
{
    "embedded": len(todo),
    "current": len(texts) - len(todo),
    "fidelity": check_or_none,
}
```

`prune_vectors(db_path, model, keep)` deletes the model’s vectors for node IDs not in `keep` and returns the number deleted.

---

### Ranking and formatting

`rank(db_path, candidates, query_vector, model, top)`:

- Loads stored vectors for `model`.
- Uses `dim = len(query_vector)`.
- For each candidate node ID, sorted:
  - No stored vector → `missing`.
  - Stored hash differs from current text hash, or stored dimension differs from query dimension → `stale`.
  - Otherwise → current vector, eligible for scoring.
- Computes cosine scores against current vectors.
- Sorts by descending score, then node ID ascending.
- Returns:

```python
{
    "ranked": [(node_id, score), ...][:top],
    "missing": [...],
    "stale": [...],
}
```

`format_similar(result, format="markdown")` formats the result of `api.similar`. It supports:

- `"json"`: `json.dumps(result, indent=2, ensure_ascii=False)`
- `"names-only"`: newline-separated IDs, or `"No results found."`
- Anything else: markdown with `### id`, score/status line, text, and blank line.
- Empty results produce `"No results found."`

---

## Patterns

- **Dependency injection via callable**: `Embedder` isolates the HTTP client from storage, ranking, and tests.
- **Adapter pattern**: `http_embedder` adapts an OpenAI-compatible `/v1/embeddings` endpoint to the internal `Embedder` type.
- **Content-addressed cache**: `text_hash` determines whether a stored vector is current.
- **Model-scoped storage**: `(node_id, model)` prevents comparing vectors from different models.
- **Write-through batch persistence**: each batch is committed independently.
- **Defensive remote boundary**: `parse_response` validates count, item shape, and index uniqueness before vectors are trusted.
- **Fail-fast invariants**: dimensions, normalization, and fidelity are checked before storing affected data.
- **Functional module style**: mostly module-level functions and dataless helpers; no classes beyond exceptions.

---

## Dependencies

This file imports only standard-library modules plus one project symbol:

- `hashlib`, `json`, `math`, `os`, `sqlite3`, `struct`
- `urllib.error`, `urllib.request`
- `Callable` from `collections.abc`
- `datetime`, `timezone`
- `EMBEDDINGS_SCHEMA` from `.storage`

It is imported by:

- `reasons/api.py` — likely for embedding/ranking/formatting in similarity APIs.
- `reasons/cli.py` — likely for CLI commands and configuration.
- `tests/test_embeddings.py` — direct unit coverage.

It does not import `llm`, `hf`, `network`, or any external HTTP library.

---

## Flow

Typical embedding flow:

1. Caller resolves URL/model via `resolve_url` and `resolve_model`, or creates `http_embedder` with explicit values.
2. Caller supplies `texts: dict[node_id, text]`.
3. `embed_texts` loads current vectors and hashes all input texts.
4. Only missing, changed, or forced nodes are placed in `todo`.
5. Optional fidelity check validates multi-input behavior for the first batch.
6. Each batch is sent sequentially to the endpoint.
7. Response vectors are validated, dimension-checked, L2-normalized, packed as float32, and stored with text hashes.
8. If there is no work but the model already has vectors, one probe text is embedded without storage to confirm endpoint compatibility.

Typical query flow:

1. Caller embeds query text, possibly after applying `resolve_query_prefix`.
2. Caller calls `rank` with candidate `node_id -> text`.
3. `rank` ignores missing/stale vectors, scores current vectors, sorts, and returns top results.
4. `format_similar` renders results for CLI/API.

---

## Invariants

- `batch_size` must be at least 1.
- Fidelity checking requires at least two texts.
- A vector is “current” only if its stored `text_hash` matches the current SHA-256 of the node text and its dimension matches the relevant dimension.
- Every stored vector is L2-normalized by `embed_texts`.
- Zero-norm or non-finite norm vectors are rejected.
- All vectors for one model must share one dimension; mismatches raise before that batch is inserted.
- A model name scopes all vectors. Vectors from different models are never compared.
- `parse_response` requires exactly one vector per input, with indices forming exactly `0..expected-1`.
- Requests are sequential; there is no concurrency.
- `rank` scores only vectors whose text hash and dimension match the query/candidate text.
- `prune_vectors` deletes only vectors for the specified model.
- Similarity is informational only; this module does not merge, retract, or justify beliefs.

---

## Error Handling

- Missing configuration raises `EmbeddingError` from `resolve_url` or `resolve_model`.
- HTTP status errors are wrapped as `EmbeddingError`, with up to 300 characters of response body.
- Connection failures, timeouts, and OS errors are wrapped as `EmbeddingError`.
- Invalid JSON raises `EmbeddingError`.
- Malformed response shape, wrong vector count, bad indices, or malformed vector entries raise `EmbeddingError`.
- Zero or non-finite vector norms raise `EmbeddingError`.
- Dimension mismatches raise `EmbeddingError` via `dimension_error`.
- Failed multi-input fidelity raises `FidelityError`.
- Programmer errors such as `batch_size < 1` or too few fidelity texts raise `ValueError`.
- Errors are not swallowed; SQLite connections are closed in `finally`.
- In `embed_texts`, a failed vector in a batch prevents that batch from being stored, but previously committed batches remain stored.

---

## Topics to Explore

- [file] `reasons/storage.py` — Defines `EMBEDDINGS_SCHEMA`, which controls the actual `node_embeddings` table, keys, and indexes used by this module.
- [function] `reasons/api.py:similar` — Shows how query embedding, `rank`, and `format_similar` are assembled into a user-facing similarity operation.
- [file] `tests/test_embeddings.py` — Covers endpoint parsing, fidelity behavior, storage, and ranking contracts; useful before changing response validation or batching.
- [file] `reasons/cli.py` — Wires environment variables, flags such as batch size, and embedding commands into this module.
- [general] `llama.cpp-multi-slot-fidelity` — Background for why multi-input embedding requests can return altered vectors and why `DEFAULT_BATCH_SIZE` is 1.

---

## Beliefs

- `node-embeddings-are-keyed-by-node-id-and-model` — `node_embeddings` stores one current vector per `(node_id, model)`, and `embed_texts` replaces that row when the text hash changes or `force=True`.
- `embedding-vectors-are-l2-normalized-on-write` — `embed_texts` calls `normalize` before packing every vector and raises `EmbeddingError` for zero or non-finite norms.
- `embedding-model-dimension-is-stored-and-enforced` — After the first vector for a model establishes `dim`, later vectors with a different length raise `dimension_error` before that batch is inserted.
- `fidelity-check-defaults-to-sequential-single-input-requests` — `DEFAULT_BATCH_SIZE` is 1, and the fidelity check only runs when `embed_texts` is called with `batch_size > 1` and the first batch has more than one item.
- `rank-separates-missing-and-stale-candidates` — `rank` reports candidates without a model vector as `missing` and candidates whose text hash or dimension differs as `stale`, scoring only current vectors.
