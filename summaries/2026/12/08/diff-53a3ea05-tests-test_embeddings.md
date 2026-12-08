---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: tests/test_embeddings.py (53a3ea05)

The diff is still relevant: `tests/test_embeddings.py` exists and many of the tests/contracts introduced here remain visible, though the current file has been extended with additional fidelity, normalization, and response-parsing coverage.

## Beliefs

- `embedding-tests-use-injected-fake-embedder` — Embed/similar tests avoid network access by injecting a deterministic `FakeEmbedder` through API `embedder` arguments or by replacing `http_embedder` in CLI tests.
- `http-embedder-implements-openai-compatible-endpoint` — `emb.http_embedder` posts `{"model": ..., "input": [...]}` to `{base}/v1/embeddings`, reorders response vectors by `index`, and sends `Authorization: Bearer ...` when an API key is configured.
- `node-embeddings-are-keyed-by-node-and-model` — Stored vectors live in `node_embeddings` keyed by `(node_id, model)` with `dim`, packed vector bytes, and `text_hash`, so models are isolated and unchanged text can be detected.
- `similar-excludes-out-nodes-by-default` — `api.similar` omits OUT nodes unless `include_out=True`, respects `visible_to`, and reports missing/stale vectors without embedding them unless `embed_missing=True`.
- `embed-and-similar-are-cli-commands-with-formatters` — The CLI exposes `embed` and `similar`; `similar` supports markdown, JSON, and names-only formatting plus top-k, show-out, and embed-missing options.

## Maintenance Signals

- `embed-nodes-second-run-makes-no-embedder-calls` — The diff asserted a second `embed_nodes` run makes no embedder calls; the current tests expect one probe request to establish model dimension, so exact zero-call expectations are stale.
- `embed-nodes-result-dict-exact-keys` — Current `embed_nodes` adds a `fidelity` key to its result, so beliefs enumerating only `embedded/current/removed/model/total` should be updated.
- `embed-batches-by-batch-size` — Current tests add a fidelity check before batching and default to one text per request; a belief that `batch_size=2` directly produces only batches `[2, 1]` is outdated.
