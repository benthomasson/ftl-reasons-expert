---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: README.md (ac425147)

## Step 1: Relevance Check

The diff is still relevant. The current `README.md` still contains the exact added text:
- The `reasons embed` command row lists `--status`, `--visible-to`
- The paragraph "`embed` sends the text of every node it embeds... `--status IN` and `--visible-to TAG,TAG` limit what is sent."

The observations further confirm the functionality persists: `api.embed_nodes` accepts `status`/`visible_to` (tests at `tests/test_embeddings.py` lines 362–385 exercise `status="IN"`, `status="OUT"`, `status="STALE"`, and `visible_to=[]`), and `cli.py:1464` calls `api.embed_nodes`.

## Step 2: Beliefs

This change adds opt-in filters to `reasons embed` so a user can restrict which node texts are transmitted to an embedding endpoint. The design intent is stated in the README: by default all nodes (IN and OUT, including access-tagged ones) are embedded, which is fine for a local endpoint but risky for a remote one — hence `--status` and `--visible-to`. The `visible_to` parameter reuses the existing access-tag subset visibility rule (`_is_visible`), keeping embed consistent with `list`, `status`, `show`, `explain`, `trace`, and `export`. Tests confirm the API surface also accepts a `STALE` status value, suggesting the filter can be used to embed only nodes whose vectors are missing/outdated.

## Beliefs

- `embed-nodes-supports-status-and-visible-to-filters` — `api.embed_nodes` accepts `status` and `visible_to` parameters, surfaced on the CLI as `--status` and `--visible-to`, to restrict which nodes are embedded.
- `embed-sends-all-nodes-by-default` — `reasons embed` transmits the text of every node to the endpoint by default, including OUT and access-tagged nodes; limiting is opt-in.
- `embed-visible-to-follows-access-tag-subset-rule` — `--visible-to` on embed uses the same visibility rule as other commands: a node is included only when its access_tags are all contained in the supplied list (reuses `_is_visible`).
- `embed-filters-limit-remote-endpoint-exposure` — `--status` and `--visible-to` exist specifically to limit node text sent when the embedding endpoint is not on the local machine.
- `embed-status-filter-includes-stale` — The `status` filter on `embed_nodes` accepts `STALE` in addition to `IN`/`OUT`, allowing embedding of only nodes whose vectors are missing or outdated.

## Belief Maintenance Signals

No maintenance signals detected. The `reasons_search` query for `embed status visible-to access-tagged OUT` returned no prior beliefs, and the diff only adds new (opt-in) functionality rather than changing existing embed behavior.
