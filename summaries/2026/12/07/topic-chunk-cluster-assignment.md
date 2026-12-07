---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: Search for KMeans / embedding calls over *chunks* rather than beliefs; `reasons/cluster.py` only clusters beliefs, so the chunk-level clusterer is a separate pass.

# Chunk-Level Clustering vs. Belief-Level Clustering

## Short answer

The observations confirm the premise, but also confirm the gap: **`reasons/cluster.py` contains zero KMeans or embedding calls over chunks.** Every `KMeans` call in the observed code operates on a `{node_id: text}` belief dict produced by `ClusterCache.embed`. The `chunks` table *does* carry a `cluster` column (`reasons/ask.py:239`), but no code in the observed files populates it — so the chunk-level clusterer is a **separate pass that lives outside this module** (most likely during source ingestion / FTS index building).

## What `reasons/cluster.py` actually clusters

Three belief-clustering functions exist, and each follows the identical pattern:

1. **`cluster_beliefs`** (`reasons/cluster.py:90`)
   - `ids, embeddings = cache.embed(beliefs)` — line 118
   - `km = KMeans(n_clusters=k, random_state=seed, n_init=10)` — line 122
   - `labels = km.fit_predict(embeddings)` — line 123

2. **`cluster_beliefs_intra`** (`reasons/cluster.py:155`)
   - `ids, embeddings = cache.embed(beliefs)` — line 174
   - `km = KMeans(...)` — line 178, `fit_predict` — line 179

3. **A third belief-clusterer around lines 210–256**
   - `cache.embed(beliefs)` — line 233
   - `km = KMeans(...)` — line 237, `fit_predict` — line 238

The `embed` method itself is hard-wired to beliefs: its signature is `def embed(self, beliefs)` (line 43), docstring says *"Embed belief texts"* (line 44), and the cache key is `(node_id, sha256(text)[:16])` (line 60) — a node id only makes sense for a belief (`node_id` in the reasons graph), not for a source chunk. So even if you handed it chunk texts, the caching layer assumes belief identity.

## Where chunks actually appear

Searching the codebase for `chunk` surfaces a **completely different retrieval path**, not a semantic one:

- **`reasons/ask.py:219`** — `def search_source_chunks(query, sources_db, top_k=10)` does **SQL `FTS5` keyword search** over `chunks_fts`:
  ```sql
  SELECT c.text, c.cluster, c.filename, c.section
  FROM chunks_fts
  JOIN chunks c ON c.id = chunks_fts.rowid
  WHERE chunks_fts MATCH ?
  ORDER BY chunks_fts.rank
  ```
  This is BM25/keyword, **not** embedding similarity, and there is no `KMeans` anywhere in the call stack.

- **`reasons/ask.py:251`** — `_search_source_chunks` is just a formatter over that FTS result.

- **`reasons/report_belief.py:97, 102, 156`** — chunks are consumed for rendering (`filename`, `section`, `text`) but are never embedded or clustered there.

The `c.cluster` column at `reasons/ask.py:239` is the crucial tell: chunks **do** have a precomputed cluster label, but nothing in `ask.py` computes it. It must be written when the `chunks` / `chunks_fts` tables are built — i.e., in an ingestion/indexing entrypoint that is **not part of the observations**.

## Consequences for the reader

- If you're looking for a `cluster_chunks(...)` function analogous to `cluster_beliefs(...)`, it isn't in `reasons/cluster.py`. That module is belief-only (see its docstring at `reasons/cluster.py:1–4`: *"Semantic clustering for cross-domain belief selection … to enable cross-cluster sampling in the derive pipeline"*).
- The chunk-level KMeans pass — the thing that fills `chunks.cluster` — must be grepped for separately: look for `sources_db` / `chunks_fts` / `INSERT INTO chunks` in the ingestion CLI, not in the derive pipeline.
- `reasons/derive.py:188–199` wires `ClusterCache` and `embedding_model` into derive rounds; that plumbing is belief-only.

## Missing from the observations

- The **ingestion / index-build module** that creates `chunks_fts` and fills `chunks.cluster`. Without it, we can only infer *that* chunk clustering exists (via the column) — not *what* algorithm, model, or `k` it uses.
- Whether chunk clustering reuses `ClusterCache` / `all-MiniLM-L6-v2`, or a different embedding model / keyword heuristic.

## Topics to Explore

- [file] `reasons/ask.py` — Statically the only reader of `chunks.cluster` via FTS5; a good anchor for tracing back to the writer.
- [function] `reasons/cluster.py:cluster_beliefs` — Canonical belief-level clusterer that any chunk-level analog would mirror.
- [general] `sources-db-ingestion` — Find the script that builds `rag_fts.db` / `sources_db`; this is where `chunks.cluster` must be populated.
- [function] `reasons/cluster.py:ClusterCache.embed` — Shows the belief-only contract (`node_id`, `beliefs` dict) that a chunk clusterer would need to break, since chunks have no `node_id`.
- [file] `reasons/derive.py` — Confirms the belief-cluster pipeline is wired here; useful contrast to whatever wires chunk clustering.

## Beliefs

- `cluster-py-has-no-chunk-code` — All `KMeans` and `embed` calls in `reasons/cluster.py` (lines 43, 64, 118, 122, 174, 178, 233, 237) operate on belief dicts, not chunk texts.
- `clustercache-requires-node-id` — `ClusterCache.embed` (line 43) caches by `(node_id, sha256(text)[:16])`, so chunks cannot be embedded through it without synthesizing node ids.
- `chunks-cluster-column-populated-externally` — The `chunks` table exposes a `cluster` column (`reasons/ask.py:239`) whose writer is not in `reasons/cluster.py`.
- `search-source-chunks-is-fts5-not-embedding` — `reasons/ask.py:search_source_chunks` retrieves chunks via SQLite FTS5 (`chunks_fts MATCH`), not via vector similarity or KMeans.
- `three-belief-cluster-functions-exist` — `reasons/cluster.py` defines three KMeans-based functions (`cluster_beliefs`, `cluster_beliefs_intra`, and one at lines 210–256), all with the same embed-then-fit pattern.
