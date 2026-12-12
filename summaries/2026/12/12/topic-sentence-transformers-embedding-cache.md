---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: Explore model batching, normalization, device usage, and memory implications of long-lived embedding caches.

# Model batching, normalization, device usage, and long-lived caches

## Two embedding paths, two very different memory profiles

The codebase embeds text two ways:

1. **`reasons/embeddings.py`** — a pure-stdlib client that talks to an OpenAI-compatible HTTP endpoint (`/v1/embeddings`) and persists vectors in SQLite. This is what `embed_texts` / `load_vectors` / `rank` operate on.
2. **`reasons/cluster.py`** — a local in-process `SentenceTransformer` model wrapped by `ClusterCache` (`reasons/cluster.py:39` `self.model = SentenceTransformer(model_name)`; `reasons/cluster.py:41` `self._cache = {}`), used only by cluster/derive flows (`--exhaust`).

Everything about "device" lives in path (2); path (1) has *no* device concept at all — the model runs wherever the endpoint runs.

---

## 1. Batching

### HTTP path (`reasons/embeddings.py`)

Constants at the top of the module:

```python
DEFAULT_BATCH_SIZE = 1
DEFAULT_FIDELITY_THRESHOLD = 0.999
FIDELITY_SAMPLE_SIZE = 4
```

The module docstring gives the reason batching is opt-in and gated:

> Some local servers have returned altered vectors for the items of a multi-input request (seen with a llama.cpp server run with more than one slot) ... So texts are sent one per request by default, strictly in sequence, and a larger batch is admitted only after a fidelity check.

`embed_texts(...)` (embedding loop, near the bottom of the file) implements this:

- Builds `todo` (`force or nid not in stored or stored[nid][0] != hashes[nid]`).
- If `fidelity and batch_size > 1 and len(first_batch) > 1`, it calls `fidelity_check(embedder, sample, fidelity_threshold)` on `first_batch[:FIDELITY_SAMPLE_SIZE]` **before any storage**.
- `fidelity_check` embeds each sampled text alone (one request per text, sequentially) then embeds the whole sample in one request, and returns cosine per text; `fidelity_error_message` explains that the server mutates multi-input batches and tells you to use `--batch-size 1` or `--parallel 1`.
- Only then does the normal loop run: `for start in range(0, len(todo), batch_size)`.
- Each batch is committed inside `with conn:` as it arrives, so an interrupted run keeps completed batches.

Test evidence:

- `test_default_one_text_per_request` — 3 nodes, batch default → `[len(c) for c in fake.calls] == [1, 1, 1]`.
- `test_batches_after_fidelity_check` — `batch_size=2` → `[1, 1, 2, 2, 1]` (two singles for the check, then the batch of 2, then the leftover batch of 1).
- `test_fidelity_check_samples_at_most_four` — with 5 extra nodes and `batch_size=8` → `[1, 1, 1, 1, 4, 8]` (four singles for the check, then one batch of 4).
- `test_altered_batches_stop_before_storing` — `FidelityError` raised, `load_vectors` returns `{}`.

Also note the **probe**: when `dim is not None and not todo and texts`, `embed_texts` still sends one text through `embedder` to verify the endpoint's current dimension matches the stored dimension. This is a per-run request cost even for a no-op embed run (`test_second_run_embeds_nothing` asserts exactly one probe call).

### Local path (`reasons/cluster.py`)

`ClusterCache.embed` (`reasons/cluster.py:43`) collects `uncached_texts` and calls `self.model.encode(uncached_texts, show_progress_bar=False)` (`reasons/cluster.py:64`). `batch_size` is not passed, so SentenceTransformer's default applies. There is no fidelity check — running in-process means there is no multi-slot server behavior to guard against.

---

## 2. Normalization

All in `reasons/embeddings.py`:

- `normalize(vector)` scales to unit L2 norm and raises `EmbeddingError` on zero/non-finite norm.
- `embed_texts` calls `unit = normalize(vector)` on every returned vector before packing and inserting. Rejecting a zero vector rolls back the whole batch (test: `test_zero_vector_is_an_error`, `load_vectors` stays `{}`).
- `pack` / `unpack` use `struct.pack(f"<{len(vector)}f", ...)` — little-endian **float32**. So the persisted representation is half the size of a float64 vector.
- `text_hash` uses **full** SHA-256 (`hashlib.sha256(text.encode()).hexdigest()`). Vectors are keyed on `(node_id, model)` with this hash, so a text edit alone invalidates the cached vector (`test_changed_text_alone_is_embedded_again`).
- `cosine` re-computes both norms, so it is correct even for a non-normalized `query_vector`, but it means every ranking pass does 2× the dot work it strictly needs on stored vectors.
- The **dimension invariant** is enforced in `embed_texts`: `stored_dimension(db_path, model)` reads any existing row's `dim`; a new model adopts `dim = len(vector)` on the first batch; any mismatch raises `dimension_error`. The "probe when nothing to do" path (above) is how this invariant is checked for stale models too (`test_dimension_change_without_new_text_is_an_error`).

The **query prefix** (`resolve_query_prefix`, `ENV_QUERY_PREFIX`) is a separate, non-storage concern: it is appended to the query text only, and does *not* affect stored vectors (`test_query_prefix` asserts `fake.calls == [["query: cache"]]`). That matters because the stored text hash is over the raw node text, not the prefixed query.

---

## 3. Device usage

- **`reasons/embeddings.py` has no device concept.** It imports only `hashlib`, `json`, `math`, `os`, `sqlite3`, `struct`, `urllib.*`, `datetime`. No torch, no CUDA, no MPS. The embedding model lives on the HTTP endpoint (the docstring suggests `http://localhost:8080 for a local llama.cpp server`). If you want GPU, you put it behind the endpoint — the client never sees it.
- **`reasons/cluster.py` is the only place a device exists**, and it is *implicit*. `SentenceTransformer(model_name)` (`reasons/cluster.py:39`) picks a device automatically (CUDA if available, else CPU). `self.model.encode(...)` (`reasons/cluster.py:64`) is not passed `device=`, `batch_size=`, or `convert_to_numpy=`; the defaults apply. If you need to pin device or tune batch size, this is the call to modify.

Implication for the reader: the two paths give you different knobs. With the HTTP path you tune batching through `--batch-size` (with the fidelity guard) and device through whatever runs the server. With the cluster path you tune nothing at the call site — you would have to touch `ClusterCache.embed`.

---

## 4. Memory implications of long-lived caches

### Persisted SQLite cache (`node_embeddings`)

- The schema is defined in `reasons/storage.py` as `EMBEDDINGS_SCHEMA` (referenced by `_connect`); not shown in the observations. Rows are `(node_id, model, dim, vector BLOB, text_hash, embedded_at)`.
- Each vector costs `4 * dim` bytes on disk (float32), plus model name and hex hash. A 1024-d vector is ~4 KB per node per model. Two models doubles it (`test_models_kept_apart` asserts 6 rows for 3 nodes × 2 models).
- `load_vectors(db_path, model)` materialises a full Python dict `node_id -> (text_hash, dim, blob)`. `rank(...)` calls `load_vectors`, then `cosine_scores(query, blobs, dim)`, which is `[cosine(query, unpack(blob, dim)) for blob in blobs]` — each `unpack` produces a Python list of `dim` floats. Peak cost per call is one unpacked vector (a small list of Python floats, ~tens of KB for `dim=1024`), plus the score list. Modules are not memory-mapped or streamed.
- The module docstring explicitly pins performance: *"Cosine similarity is computed in plain Python: about 0.4 s for 5000 vectors of dimension 1024 on a laptop, which is enough for a belief store."* That's pure-Python arithmetic on float64 after unpacking.
- **Retention is tied to content, not to time.** There is no TTL; entries are removed only by `prune_vectors(db_path, model, keep)`, which deletes rows for node ids not in `keep`. `test_vectors_survive_network_save` and `test_removed_node_vector_pruned` show that lifecycle is driven by node existence. Long-lived cache growth is therefore `O(nodes × models × dim)` and only ever shrinks via pruning.

### In-memory cluster cache (`ClusterCache`)

- `self._cache` is a plain `dict` keyed by `(nid, sha256(text)[:16])` (`reasons/cluster.py:58, 67, 73`) — note it uses a **truncated** 16-hex-char hash, unlike the full SHA-256 in `reasons/embeddings.py`.
- Values are per-text numpy vectors returned by `self.model.encode(...)`. The cache is deliberately carried across derive rounds (`reasons/cluster.py:91` and pass-through of `cache=` in `derive` / `list_clusters`), and by design it holds embeddings for *every unique (node, text-hash) pair ever seen in the process*, not just the current belief set. Renamed beliefs accumulate new keys.
- Additionally, `ClusterCache.embed` returns `np.array(embeddings)` (`reasons/cluster.py:76`) — a fresh array is built on every call from the cached list, so even a "fully cached" call allocates `N × dim` floats.
- On top of the cache, `SentenceTransformer(model_name)` keeps the underlying PyTorch model resident for the process lifetime — typically hundreds of MB for common encoders. Unlike the HTTP path, this memory is *inside the CPU process* and is not freed between rounds.

### Practical contrast

| Concern | `node_embeddings` (SQLite) | `ClusterCache._cache` (RAM) |
|---|---|---|
| Storage | float32 blob, `4·dim` bytes | per-model numpy arrays |
| Lifetime | persists across processes, pruned on node removal | process-local, grows with renames |
| Read path | `load_vectors` loads all rows for a model | dict lookup by `(nid, hash)` |
| Query cost | ~0.4 s / 5k × 1024 (docstring) | `model.encode` only for misses |
| Device coupling | none (server-side) | local torch, model resident |

---

## What the observations do **not** cover

- The actual `EMBEDDINGS_SCHEMA` — it is referenced via `from .storage import EMBEDDINGS_SCHEMA` but `reasons/storage.py` is not in the data. Row ordering, indexes, and constraints on `(node_id, model)` are not verified.
- The wiring in `reasons/api.py` (`embed_nodes`, `similar`) and `reasons/cli.py` (where `--batch-size` defaults to `DEFAULT_BATCH_SIZE`). Tests show the shape of the return dicts (`{"embedded", "current", "fidelity", "removed", "model", "total"}`), but not the CLI plumbing.
- The full body of `reasons/cluster.py` beyond grep matches (lines 39, 41, 44, 53–76, 91, 99, 115–118, 172, 231). Notably we do not see whether `derive` passes the same `cache` across rounds or constructs a new one, which is what makes the long-lived cache long-lived.
- The remaining ~209 lines of `tests/test_embeddings.py` (`TestFidelity.test_threshold` onwards) — likely the rest of the fidelity and CLI tests.

---

## Topics to Explore

- [file] `reasons/storage.py` — `EMBEDDINGS_SCHEMA` definition, primary key, and any index on `(model, node_id)` that affects `load_vectors` / `prune_vectors` cost.
- [function] `reasons/api.py:embed_nodes` — how `--batch-size`, `--fidelity`, and `prune_vectors` are wired; confirms the runtime defaults that reach `embed_texts`.
- [function] `reasons/cluster.py:ClusterCache.embed` — the exact cache key, eviction (none), and how `derive` / `list_clusters` thread the cache across `--exhaust` rounds.
- [file] `tests/test_embeddings.py` — the unshown tail (from `TestFidelity.test_threshold`) for the exact fidelity-failure surface and CLI-facing assertions.
- [general] `device-selection-for-sentence-transformers` — where (if anywhere) `device=`, `batch_size=`, and `convert_to_numpy=` are set for the local encoder; currently nothing suggests they are.

---

## Beliefs

- `remote-embedding-is-stdlib-only` — `reasons/embeddings.py` imports no ML libraries; it talks to `/v1/embeddings` using `urllib` and `json`, so device and model memory live entirely on the remote endpoint.
- `default-batch-size-is-one` — `DEFAULT_BATCH_SIZE = 1`; `embed_texts` sends one text per request unless a caller opts into batching.
- `multi-text-batches-require-fidelity-check` — When `batch_size > 1` and more than one item is pending, `embed_texts` runs `fidelity_check` on the first batch (capped at `FIDELITY_SAMPLE_SIZE = 4`) and raises `FidelityError` before storing anything on failure.
- `vectors-are-l2-normalized-float32` — `embed_texts` calls `normalize(vector)` before `pack`, and `pack`/`unpack` use little-endian float32 (`struct.pack(f"<{len(vector)}f", ...)`).
- `stored-dimension-is-fixed-per-model` — `stored_dimension` + `dimension_error` reject any vector whose dimension differs from the model's existing rows, including during the no-work probe path.
- `node-embeddings-persist-until-pruned` — `node_embeddings` rows survive `Storage.save` and are removed only via `prune_vectors(db_path, model, keep)` for nodes not in `keep`.
- `cluster-cache-is-a-process-local-dict` — `ClusterCache._cache` is a plain dict keyed by `(nid, sha256(text)[:16])` (truncated hash), passed across derive rounds via the `cache=` parameter.
