---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: README.md (da0358b2)

The diff is still relevant: the current README retains the added guidance that `reasons embed` uses one text per request by default, performs a fidelity check for `--batch-size > 1`, supports `reasons embed --check`, and stores L2-normalised vectors. The paragraph has since been expanded with additional caveats, but the batching-fidelity content is still present.

## Beliefs

- `reasons-embed-sends-one-text-per-request-by-default` — `embed_nodes` defaults `batch_size` to `1`, and the CLI/API send embedding texts sequentially by default because some OpenAI-compatible servers silently alter batched or concurrent vectors.
- `reasons-embed-batch-size-gt-1-requires-fidelity-check` — When `batch_size > 1`, embedding first compares batched vectors against singly embedded vectors and raises a fidelity error if they differ beyond the configured threshold.
- `reasons-embed-fidelity-failure-prevents-storage` — A failed fidelity check stops `embed` before storing any vectors; tests assert the embeddings table remains empty after the failure.
- `reasons-embed-check-runs-only-fidelity-check` — `reasons embed --check` runs the batching fidelity check alone without performing the normal embed pass.
- `reasons-embed-l2-normalizes-vectors-before-storage` — Embedding vectors are L2-normalised before being stored in `node_embeddings`, and tests assert stored vectors equal `emb.normalize(raw_vector)`.

## Maintenance Signals

- Any existing belief summarizing the `reasons embed` command flags as `--url`, `--model`, and `--force` should be updated to include `--check` and, in the current README, also `--status` and `--visible-to`.
- Any existing belief implying embeddings are safely batched by default should be revised: the documented default is one text per request, and batching requires a fidelity check first.
- No existing semantic-search beliefs were found via `reasons_search`, so no directly referenced belief IDs are available to invalidate.
