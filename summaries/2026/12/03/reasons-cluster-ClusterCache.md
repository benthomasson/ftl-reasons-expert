---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Function: ClusterCache in reasons/cluster.py

# `ClusterCache`

## Purpose

`ClusterCache` is a per-instance embedding cache used by the semantic clustering code. Its job is to avoid recomputing sentence-transformer embeddings for beliefs that have already been embedded when clustering is run repeatedly across derive rounds, especially in `--exhaust` mode.

It is not a global cache. The cross-round benefit only exists if the caller creates one `ClusterCache` and reuses that same object across multiple clustering calls.

## Contract

### Preconditions

- The optional cluster dependencies must be importable. `ClusterCache.__init__` calls `_require_cluster_deps()`.
- Note that `_require_cluster_deps()` checks `HAS_CLUSTER_DEPS`, which is true only when `sentence_transformers`, `numpy`, and `sklearn.cluster.KMeans` all imported successfully. So `ClusterCache` indirectly requires `scikit-learn` too, even though the embedding path itself only uses `SentenceTransformer` and `numpy`.
- `model_name` must be a valid model name accepted by `SentenceTransformer`.
- `beliefs` passed to `embed()` should be a mapping `{node_id: text}` where:
  - `node_id` values are mutually comparable so `sorted(beliefs.keys())` works.
  - `text` values are strings, because the code calls `text.encode()`.
- The same `ClusterCache` instance should be used with the model it was constructed with. The model is fixed at construction, and the cache key does not include `model_name`.

### Postconditions

- `embed(beliefs)` returns:
  - a sorted list of node IDs;
  - a `numpy.ndarray` of embeddings in the same order.
- After a successful call, every `(node_id, text_hash)` key for the current `beliefs` mapping is present in `self._cache`.
- The returned embeddings are aligned by index with the returned IDs: `ids[i]` corresponds to `embeddings[i]`.

### Invariants

- Cache values are individual embedding rows, not batches.
- The cache key is `(node_id, sha256(text.encode()).hexdigest()[:16])`.
- The cache is append-only in practice: old entries are never evicted or invalidated.
- The cache is local to the `ClusterCache` instance.

## Parameters

### `__init__(model_name=DEFAULT_MODEL)`

- `model_name`: SentenceTransformer model identifier. Defaults to `"all-MiniLM-L6-v2"`.
- Edge case: an invalid or unavailable model name can raise during `SentenceTransformer(model_name)`.
- The model is loaded eagerly during construction, even if `embed()` is never called.

### `embed(beliefs)`

- `beliefs`: expected `{node_id: text}` dict.
- The node IDs are sorted before processing and returning, so caller-visible order is deterministic but not the original dict insertion order.
- Edge case: empty `beliefs` returns `([], np.array([]))`. The returned array is 1-D empty rather than a `(0, embedding_dim)` 2-D array.
- Edge case: non-string belief text raises `AttributeError` on `text.encode()`.
- Edge case: mixed, non-comparable node ID types can raise `TypeError` in `sorted(beliefs.keys())`.

## Return Value

`embed()` returns a tuple:

```python
(ids_list, embeddings_array)
```

- `ids_list`: sorted list of belief/node IDs.
- `embeddings_array`: `np.array(embeddings)`, where each row is the cached embedding for the corresponding ID.
- For non-empty beliefs, expected shape is `(n_beliefs, embedding_dim)`.
- For empty beliefs, shape is `(0,)`.
- The caller must treat the returned ID list and embedding rows as index-aligned.

## Algorithm

1. Sort the input belief IDs:

   ```python
   ids = sorted(beliefs.keys())
   ```

2. In sorted order, inspect each belief and build the cache key:

   ```python
   key = (nid, sha256(text.encode()).hexdigest()[:16])
   ```

3. If the key is not already in `self._cache`, collect:
   - the node ID;
   - the corresponding text.

4. If there are any uncached texts, call:

   ```python
   self.model.encode(uncached_texts, show_progress_bar=False)
   ```

5. Insert each newly computed embedding into the cache using the same `(nid, text_hash)` key.

6. Build the final embedding list by iterating over the sorted `ids` again and looking up each cached embedding.

7. Return `ids` and `np.array(embeddings)`.

A minor implementation detail: the SHA-256 hash is recomputed up to three times per belief in the miss path: once for miss detection, once for insertion, and once for final retrieval.

## Side Effects

- `__init__` loads a SentenceTransformer model. This can:
  - download model files on first use;
  - use CPU/GPU memory;
  - be relatively expensive.
- `embed()` mutates `self._cache`.
- `embed()` calls the external embedding model, which may perform CPU/GPU computation and may log or download if the model was not already available.
- The cache grows without bound. There is no eviction, size limit, or clearing API.
- The class is not synchronized. Concurrent calls to `embed()` on the same instance can race: duplicate embeddings may be computed, and cache writes are not protected by a lock.

## Error Handling

- Missing cluster dependencies: `_require_cluster_deps()` raises `ImportError` with installation guidance.
- Invalid model name or model load failure: exception from `SentenceTransformer(model_name)` propagates.
- Non-string belief text: `AttributeError` from `text.encode()` propagates.
- Non-sortable node IDs: `TypeError` from `sorted()` propagates.
- Embedding model failures: exceptions from `self.model.encode(...)` propagate.
- Internal cache inconsistency would surface as `KeyError` during final lookup, but under normal sequential use this should not occur.
- The method does not catch or convert errors; it mostly fails fast.

## Usage Patterns

Typical use is to create one cache for a derive/exhaust run and pass it into the clustering helpers:

```python
cache = ClusterCache()

for round_num in range(num_rounds):
    selected, stats = cluster_beliefs(
        beliefs,
        budget,
        cache=cache,
    )
```

Important caller obligations:

- Reuse the same `ClusterCache` instance if you want cross-round caching.
- Do not expect caching if you omit `cache=` and the clustering helper creates a fresh `ClusterCache` internally.
- Do not assume the returned ID order matches input dict order; it is sorted.
- Be aware that identical text under different node IDs does not share a cache entry, because the key includes `node_id`.
- Be aware that if a node’s text changes, the old entry remains in memory and a new entry is added for the new text.

## Dependencies

- Internal:
  - `_require_cluster_deps()` from `reasons/cluster.py`
  - `DEFAULT_MODEL` from `reasons/cluster.py`
- External:
  - `hashlib.sha256`
  - `sentence_transformers.SentenceTransformer`
  - `numpy`
  - indirectly `sklearn.cluster.KMeans` via `_require_cluster_deps()`’s global dependency check
- The class itself does not use `KMeans`, but cannot be constructed if the optional cluster dependency import failed as a whole.

## Assumptions Not Enforced by the Type System

- Belief IDs are sortable and usually strings.
- Belief texts are strings.
- `SentenceTransformer.encode()` preserves input order and returns one embedding per input text.
- The `ClusterCache` instance is not reused across different models.
- The cache does not need eviction or memory bounding.
- SHA-256 truncated to 16 hex characters is sufficient for collision resistance in practice.
- The cache is used sequentially, not concurrently.
- Callers understand that identical text at different node IDs is intentionally cached separately.

## Topics to Explore

- [file] `reasons/cluster.py` — See how `ClusterCache` is threaded through `cluster_beliefs`, `cluster_beliefs_intra`, and `list_clusters`.
- [function] `reasons/cluster.py:_require_cluster_deps` — Understand the optional-dependency gate and why `ClusterCache` indirectly requires `scikit-learn`.
- [function] `reasons/cluster.py:cluster_beliefs` — Shows how sorted IDs and embedding rows feed into KMeans and cross-cluster sampling.
- [file] `tests/test_cluster.py` — Check expected cache reuse, ordering, and edge-case behavior.
- [general] `sentence-transformers-embedding-cache` — Explore model batching, normalization, device usage, and memory implications of long-lived embedding caches.

## Beliefs

- `cluster-cache-requires-cluster-deps` — `ClusterCache.__init__` calls `_require_cluster_deps`, so construction fails with `ImportError` when the optional cluster imports are unavailable.
- `cluster-cache-keys-on-node-id-and-text-hash` — Each cached embedding is keyed by `(node_id, sha256(text)[:16])`.
- `cluster-cache-returns-sorted-aligned-results` — `embed` returns node IDs sorted and embeddings in the same index order.
- `cluster-cache-must-be-reused-for-cross-round-benefit` — Embedding reuse across derive rounds only happens when the caller passes the same `ClusterCache` instance to later clustering calls.
- `cluster-cache-does-not-deduplicate-text-across-nodes` — Identical belief text under different node IDs produces separate cache entries and is encoded independently.
