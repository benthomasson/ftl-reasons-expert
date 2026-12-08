---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: README.md (92c734e2)

The diff is still relevant: the "Semantic search" section, the `reasons embed` / `reasons similar` command-table rows, and the guidance that similarity is only a hint all remain in the current README (later commits extended the same section with batch/check/L2-normalisation details). The lines added by this commit are visible or built upon in the current file.

## Beliefs

- `semantic-search-uses-openai-compatible-endpoint` — `reasons embed` and `reasons similar` obtain vectors from any OpenAI-compatible `POST {url}/v1/embeddings` server (e.g. llama.cpp with `--embeddings`), configured by `REASONS_EMBED_URL` / `REASONS_EMBED_MODEL` or `--url`/`--model`, and require no extra Python dependency (implementation uses only stdlib plus the internal storage schema).
- `embedding-vectors-stored-per-node-and-model-with-text-hash` — Vectors are persisted per (node, model) together with the hash of the text they were computed from, so `reasons embed` re-embeds a node only when its text changes, and `similar` can flag missing or stale vectors.
- `similar-command-requires-sqlite` — `reasons similar` is SQLite-only; the API raises `NotImplementedError` when backed by PostgreSQL.
- `similarity-scores-are-advisory-not-justification` — A cosine similarity is documented as a hint for a reader and is explicitly no ground to merge, retract, or justify a belief.
- `similar-supports-query-prefix-for-instruction-trained-models` — `reasons similar` accepts `--query-prefix` (e.g. `"query: "`) to prepend an instruction before the query for models trained that way.

## Belief Maintenance Signals

No existing beliefs were retrieved — the `reasons_search`/lookup observations failed with "No reasons.db found", so there is no recorded belief explicitly about semantic search to invalidate. No maintenance signals detected.
