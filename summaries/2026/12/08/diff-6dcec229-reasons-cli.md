---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: reasons/cli.py (6dcec229)

Relevant — the diff adds `embed` and `similar` CLI commands and parser wiring; the presence of `tests/test_embeddings.py` supports that the embedding feature remains part of the codebase.

## Beliefs

- `embed-and-similar-are-sqlite-only` — Both commands call `_require_sqlite` and explicitly reject PostgreSQL/`--pg` execution.
- `embedding-cli-delegates-to-api` — `cmd_embed` and `cmd_similar` are thin CLI wrappers that forward their arguments and `db_path` to `api.embed_nodes` and `api.similar`, leaving embedding logic in the API layer.
- `embedding-cli-defaults-use-environment` — The CLI parser allows `--url`, `--model`, and `--query-prefix` to fall back to `REASONS_EMBED_URL`, `REASONS_EMBED_MODEL`, and `REASONS_EMBED_QUERY_PREFIX`.
- `similar-omits-missing-or-stale-vectors-from-ranking` — `similar` reports missing and stale vectors on stderr and does not rank those nodes unless `--embed-missing` is supplied.
- `embed-prunes-vectors-for-removed-nodes` — `api.embed_nodes` returns a `removed` count, and `cmd_embed` reports vectors removed for nodes no longer present in the network.

## Maintenance Signals

No maintenance signals detected.
