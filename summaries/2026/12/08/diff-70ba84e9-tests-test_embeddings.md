---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: tests/test_embeddings.py (70ba84e9)

The diff remains relevant: the current `tests/test_embeddings.py` includes the added tests for strict response indices, dimension-change errors, pure-Python cosine scoring, and the new one-probe behavior on a fully current embed run.

The change tightens two important contracts: embedding responses are now mapped by validated index rather than list order, and dimension changes under an existing model name are surfaced directly as `EmbeddingError`s instead of being misreported as stale vectors. It also simplifies cosine scoring to a pure-Python implementation, removing the untested NumPy path.

## Beliefs

- `parse-response-requires-complete-index-set` — `parse_response` requires each index `0..n-1` exactly once, rejects duplicates, missing indices, out-of-range values, non-integer values, and booleans, and reorders returned vectors by index rather than trusting response order.
- `embed-nodes-probes-dimension-when-current` — When no stored vectors need embedding, `embed_nodes` still makes one probe embedding request using an existing text to compare endpoint dimension, without persisting the probe vector.
- `dimension-mismatch-raises-embedding-error` — `embed_nodes` and `similar` raise `EmbeddingError` when the endpoint/query vector dimension differs from stored vectors, rather than reporting the condition as stale vectors with re-embed advice.
- `similar-checks-query-dimension-regardless-of-embed-missing` — `similar` rejects a query embedding whose dimension differs from stored vectors even when `embed_missing=True`.
- `cosine-scores-are-pure-python` — `cosine_scores` is computed in plain Python with no NumPy-dependent branch.

## Belief Maintenance Signals

- `second-embed-run-makes-no-endpoint-calls` — This is no longer true: a fully current second `embed_nodes` run makes exactly one dimension-probe call to the embedder while leaving stored vectors unchanged.
- `dimension-change-appears-as-stale-vectors` — This is invalidated: dimension changes now raise `EmbeddingError` and the CLI no longer suggests re-running embed as the remedy for this condition.
- `parse-response-trusts-response-order` — This is invalidated: response parsing now depends on validated `index` values and raises on malformed index sets instead of using raw `data` list order.
