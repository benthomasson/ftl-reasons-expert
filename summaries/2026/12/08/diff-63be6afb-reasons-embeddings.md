---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: reasons/embeddings.py (63be6afb)

Relevant: `reasons/embeddings.py` still exists and the core feature from this commit — an OpenAI-compatible embedding client plus persisted `node_embeddings` vectors — remains in production use. The current file has evolved beyond this diff (for example, batching defaults changed, numpy was removed from cosine scoring, fidelity checks and L2 normalization were added), so I avoid asserting superseded details from the original diff.

## Beliefs

- `node-embeddings-keyed-by-node-and-model` — `node_embeddings` stores vectors keyed by `(node_id, model)`, so vectors from different embedding models are kept separate and never accidentally compared.
- `embedding-vectors-carry-text-sha256` — Each stored vector records the SHA-256 of the text it was computed from; `embed_texts` compares that hash against the current text and re-embeds only missing or changed nodes unless `force=True`.
- `embedding-client-targets-openai-compatible-endpoint` — `http_embedder` normalizes base URLs to `/v1/embeddings` and POSTs `{"model": ..., "input": [...]}` using `urllib`, with an optional bearer API key.
- `embedding-vectors-packed-as-little-endian-float32` — Vector blobs are packed and unpacked with `struct` format `<{dim}f`, and the dimension is stored alongside the blob.
- `similar-ranking-separates-stale-and-missing-vectors` — `rank` only computes cosine scores for nodes whose stored text hash matches the current text and whose stored dimension matches the query vector; missing and stale nodes are returned separately and are not ranked.

## Belief Maintenance Signals

No maintenance signals detected.
