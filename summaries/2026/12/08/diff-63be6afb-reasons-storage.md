---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: reasons/storage.py (63be6afb)

Step 1: **Relevant** — the current `reasons/storage.py` still contains the added `EMBEDDINGS_SCHEMA` definition and the `self.conn.executescript(EMBEDDINGS_SCHEMA)` call in `_init_schema()`. The observed usages in `reasons/embeddings.py` also confirm the schema is still active.

Step 2: The change introduces a persisted embedding store keyed by node and model, with schema creation wired into normal storage initialization. It deliberately avoids a foreign key to `nodes` because `Storage.save()` rewrites that table wholesale; stale embeddings are instead tolerated by readers and cleaned up by the embed command. The per-vector `text_hash` is the mechanism for avoiding unnecessary re-embedding.

## Beliefs

- `node-embeddings-is-keyed-by-node-and-model` — `node_embeddings` uses `PRIMARY KEY (node_id, model)`, enforcing at most one stored vector per node per embedding model.
- `node-embeddings-omits-foreign-key-to-nodes` — The embeddings table intentionally has no foreign key to `nodes` because `Storage.save()` rewrites the `nodes` table; orphaned vectors are ignored by readers and removed by `reasons embed`.
- `node-embeddings-schema-is-shared-with-embeddings-module` — `EMBEDDINGS_SCHEMA` is imported and executed by `reasons/embeddings.py`, so both storage initialization and embedding utilities use the same table definition.
- `storage-initialization-adds-embeddings-table-non-destructively` — `Storage._init_schema()` executes `EMBEDDINGS_SCHEMA` on every database open using `CREATE TABLE IF NOT EXISTS`, adding the embeddings table to existing databases during migration.
- `embedding-staleness-is-tracked-by-text-hash` — Each stored embedding records `text_hash`, allowing the embedding process to skip unchanged texts and re-embed only new or modified node texts.

No maintenance signals detected.
