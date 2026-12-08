---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: reasons/api.py (c153fde0)

This diff is still relevant — `embed_nodes` and `embed_check` are present in `reasons/api.py` (lines 3397 and 3470 respectively), the CLI and tests call them, and the tests still assert the fidelity/normalization/default-batch-size behavior described here.

## Explanation

The change addresses a concrete failure mode: some OpenAI-compatible local servers (notably llama.cpp with >1 slot) return vectors for batched inputs that are meaningfully different from the same text embedded alone (cosine well below 1). This silently corrupts stored embeddings, so:

1. **Default batch_size drops from 32 to 1** in `embed_nodes` and `similar`, sending one text per request strictly in sequence — the safe path needs no check.
2. **Opt-in batching adds a fidelity gate**: with `batch_size > 1`, `embed_texts` first embeds up to four texts individually and then together, comparing cosines; it raises `FidelityError` *before storing anything* when a cosine falls below `fidelity_threshold` (default 0.999). `--no-fidelity-check` bypasses this.
3. **`embed_check`** exposes the fidelity probe as a standalone, side-effect-free operation (`embed --check`), using store texts or sample sentences when the store is empty.
4. **Normalization and validation invariants**: vectors (including the query vector in `similar`) are L2-normalized via `emb.normalize` before storage/use, and a zero vector or one whose dimension differs from the model's stored vectors is an `EmbeddingError`.
5. `FidelityError` subclasses `EmbeddingError`, so existing exception handling still catches it. The `embed_nodes` return dict gains a `fidelity: dict | None` key.

## Beliefs

- `embedding-vectors-are-l2-normalized-before-storage` — `emb.embed_texts` L2-normalizes every vector via `emb.normalize` before storing, and `similar` normalizes the query vector the same way.
- `default-embedding-batch-size-is-one` — `embed_nodes` and `similar` default `batch_size` to 1, issuing one text per request in strict sequence to avoid server-altered batched vectors.
- `batched-fidelity-check-prevents-storage-on-mismatch` — When `batch_size > 1`, the fidelity check runs before any embedding is stored and raises `FidelityError` (subclass of `EmbeddingError`) if a cosine falls below `--fidelity-threshold`, so nothing is written.
- `fidelity-check-samples-at-most-four-texts` — The fidelity check embeds up to `FIDELITY_SAMPLE_SIZE` (4) texts individually and then together in one request, comparing each text's cosine.
- `embed-check-runs-fidelity-alone-without-writing` — `api.embed_check` runs only the fidelity probe against the endpoint, drawing from store texts or `SAMPLE_TEXTS` when fewer than two nodes exist, and stores nothing.
- `invalid-vectors-raise-embedding-error` — A zero vector or a vector whose dimension differs from the model's stored vectors raises `EmbeddingError` rather than being stored.

## Maintenance signals

- A prior belief like `embed_nodes-defaults-to-batch-32` — Invalidated: the default is now 1; batching is opt-in and gated by the fidelity check.
- A prior belief like `embedding-vectors-stored-unmodified-from-endpoint` — Outdated: vectors are now L2-normalized and validated (zero/dimension) before storage.
- A prior belief about `embed_nodes` returning only `{embedded, current, removed, model, total}` — Outdated: the dict now also contains a `fidelity` key (dict or `None`).
- A belief that `FidelityError` should be handled separately from `EmbeddingError` — Should note it is a subclass, so existing `EmbeddingError` handling covers it.
