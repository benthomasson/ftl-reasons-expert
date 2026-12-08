---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: tests/test_embeddings.py (57424d24)

The diff is still relevant. The current `tests/test_embeddings.py` still contains `AlteringEmbedder`, the normalized-vector storage assertion, the new fidelity/batch tests, and the `embed_check` tests added by this commit.

The change establishes several new behavioral expectations around embedding storage and batch fidelity. The most important design shift is that embeddings are normalized before persistence, so stored vectors are unit-length rather than raw endpoint output. It also introduces a safety check for batch-dependent embedding servers: when batching is enabled, sample texts are embedded alone and then together, and a mismatch blocks storage with guidance to use `--batch-size 1`. The default remains one text per request, and checks can be skipped explicitly. The tests also lock in error handling for zero vectors and dimension changes, and add a read-only `embed_check` path that reports fidelity without mutating the store.

## Beliefs

- `embedding-storage-normalizes-vectors` — Vectors persisted by `embed_nodes` are L2-normalized with `emb.normalize`; tests assert stored blobs match normalized fake vectors and have squared norm `1.0`.
- `embed-nodes-fidelity-check-detects-batch-dependent-embeddings` — When batching is enabled, `embed_nodes` embeds up to four sample texts individually then together, compares their cosine similarity against a configurable threshold, and raises `FidelityError` before storing anything if they differ.
- `embed-nodes-defaults-to-one-text-per-request` — `api.embed_nodes` sends one text per embedder call by default; batching occurs only after a fidelity check when `batch_size > 1`, unless the check is disabled.
- `embedding-pipeline-rejects-zero-vectors-and-dimension-changes` — A zero vector or a vector whose dimension differs from the stored model dimension raises `EmbeddingError` and prevents the bad vectors from being written.
- `embed-check-is-non-mutating` — `api.embed_check` runs the fidelity check without writing embeddings, using stored node texts when available and falling back to `SAMPLE_TEXTS[:4]` on an empty store.

## Belief Maintenance Signals

No stored existing beliefs were found via search for this topic. The kinds of prior beliefs that would need updating are:

- `embedding-storage-preserves-raw-vectors` — No longer valid: stored vectors are now normalized, not raw embedder output.
- `embedding-batches-all-texts-by-default` — No longer valid: default behavior is one text per request; batching is explicit and gated by fidelity checking.
- `embed-nodes-result-schema-lacks-fidelity` — Outdated: the result dict now includes a `fidelity` field (`None` when unchecked, otherwise check details).
- `fidelity-check-writes-embeddings` — Outdated: `embed_check` is explicitly read-only and leaves the database byte-for-byte unchanged.
