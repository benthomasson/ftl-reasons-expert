---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: tests/test_embeddings.py (ac425147)

The diff is still relevant: the new status/visibility tests are present in the current suite, including API calls such as `api.embed_nodes(..., status="IN", visible_to=[])` and the CLI flag test. The change makes embedding runs selective: callers can restrict which nodes are embedded by lifecycle status and access-tag visibility, rather than always processing every node. The tests also establish that filtering is non-destructive — nodes omitted from a run keep any existing vectors.

## Beliefs

- `embed-nodes-supports-status-filter` — `api.embed_nodes` recognizes `status="IN"`, `status="OUT"`, and `status="all"`; unsupported values such as `"STALE"` raise `ValueError`.
- `embed-nodes-supports-visible-to-filter` — `api.embed_nodes` filters candidate nodes by `visible_to` using access-tag subset visibility semantics; `visible_to=[]` includes untagged nodes and excludes nodes carrying access tags.
- `filtered-embed-runs-preserve-unselected-vectors` — Embedding only a subset of nodes due to status/visibility filters does not remove or modify vectors for nodes omitted from that run.
- `embed-result-total-counts-selected-nodes` — The `total` field returned by `embed_nodes` reflects the number of nodes selected for that run after status/visibility filtering, not the total number of nodes in the database.
- `embed-cli-exposes-status-and-visible-to` — The CLI `embed` command accepts `--status` and `--visible-to` and passes them through to `api.embed_nodes`; `--status all` includes both `IN` and `OUT` nodes so previously filtered nodes can be embedded on a later run.

## Maintenance Signals

No maintenance signals detected.
