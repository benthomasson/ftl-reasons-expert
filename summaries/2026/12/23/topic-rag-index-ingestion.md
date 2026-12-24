---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Find the missing ingestion script that populates `chunks`/`chunks_fts` in `rag_fts.db` and inspect its chunking and `cluster` semantics.

# Finding: The Ingestion Script Is Not in This Repository

## The headline

The searches converge on one conclusion: **nothing in this codebase populates `rag_fts.db`.** Every `INSERT INTO chunks` and every `CREATE VIRTUAL TABLE chunks_fts` lives under `tests/` — there are zero production-side hits. The pattern search for `def [a-z_]*chunk` returned **0 matches**, meaning no function with "chunk" in its name exists anywhere. And CLAUDE.md's "Project Structure" section lists ten modules in `reasons/` — none of them ingest source documents.

So the answer to "find the missing ingestion script" is: it's *actually missing* — the builder for `rag_fts.db` lives outside this repo (an unversioned script, a sibling project, or a manual process). What the repo *does* contain is the complete **consumer contract**, which we can reverse-engineer from the query in `reasons/ask.py` and the test fixtures that faithfully replicate the production schema.

## The implied schema (reverse-engineered from fixtures)

Six test files create the exact same FTS5 DDL — `tests/test_report_belief.py:172`, `tests/test_search_sources.py:23`, and `tests/test_ask.py:365, 620, 732, 785`:

```sql
CREATE VIRTUAL TABLE chunks_fts USING fts5(text, content=chunks, content_rowid=id)
```

This is an **external-content** FTS5 table: it stores only the tokenized index, while the text itself lives in `chunks`, with `chunks_fts.rowid ↔ chunks.id`. The `chunks` table schema is inferable from the positional inserts:

```sql
INSERT INTO chunks VALUES (1, 'Important source doc content', 'docs', 'doc.md', NULL)
-- tests/test_ask.py:362
```

So: **`chunks(id, text, cluster, filename, section)`**. Notable details:

- `section` is nullable (`NULL` at `tests/test_ask.py:362, 782`) but can hold a heading name (`'Dates'` at `tests/test_ask.py:729`) — suggesting chunking is **markdown-heading-based**, splitting source `.md` files by section.
- `cluster` holds short domain tags: `'docs'`, `'ev'` (events) — and can be an empty string (`tests/test_report_belief.py:173`).

## How ingestion *would* work

The fixtures demonstrate both valid sync idioms for an external-content FTS5 index:

1. **Direct dual-insert** — write `(rowid, text)` into `chunks_fts` alongside each `chunks` row (`tests/test_search_sources.py:40–48`, `tests/test_report_belief.py:174`).
2. **One-shot rebuild** — populate `chunks` first, then issue `INSERT INTO chunks_fts(chunks_fts) VALUES('rebuild')` (`tests/test_ask.py:367, 622, 734, 787`).

A real ingestion script almost certainly uses pattern 2: bulk-insert chunks, then rebuild the index once. Since the tests replicate the production DDL verbatim, they function as the **de facto spec** any external builder must satisfy.

## The consumer side

The query at `reasons/ask.py:255–258` is the entire read contract:

```sql
FROM chunks_fts
JOIN chunks c ON c.id = chunks_fts.rowid
WHERE chunks_fts MATCH ?
ORDER BY chunks_fts.rank
```

BM25-ranked matches, joined back to `chunks` for metadata (`cluster`, `filename`, `section`) used as source evidence. The CLI wires this in via `reasons/cli.py:4012` ("Also search source document chunks from FTS5 index"), with the DB path passed as a parameter (`cli.py:4024, 4100`) — note the *"e.g. rag_fts.db"* phrasing everywhere: **the filename is a convention, not hardcoded**. The system is belief-first; FTS source search is supplementary grounding for `ask` and (per `tests/test_report_belief.py`) report generation.

## ⚠️ The two "cluster" meanings are unrelated

Don't conflate:

- **`chunks.cluster`** — a *static categorical label* on source documents (`'docs'`, `'ev'`, `''`), assigned at ingestion time.
- **`reasons/cluster.py`** — sentence-transformers + KMeans clustering of **belief texts** for the derive pipeline's `--cluster` mode (`cluster_beliefs`, `cluster_beliefs_intra`, `_auto_k`). It operates on the belief network, never touches `rag_fts.db`, and requires the optional `ftl-reasons[cluster]` extra.

Nothing in `cluster.py` writes to `chunks`; nothing in the chunk query reads from `cluster.py`.

## What the observations can't tell us

- The actual `CREATE TABLE chunks` DDL (inferred only from INSERTs).
- Chunk size, overlap, or splitting strategy beyond the heading-based hint.
- Whether `ask.py` filters or diversifies results on the `cluster` column — only 4 lines of that query were observed.
- The default value of the sources-db CLI flag.
- Whether the builder exists in git history, a `scripts/` dir, or another repo. (Caveat: the `def *chunk*` search only catches function definitions — a top-level script or a helper named e.g. `split_markdown` would evade it. But combined with zero production INSERTs, "external" is the strong conclusion.)
- CLAUDE.md is **stale**: it omits `ask.py`, `cluster.py`, and the whole RAG feature, so it's no help here.

## Topics to Explore

- [file] `reasons/ask.py` — Read the full `search_sources` implementation (around lines 255 and 404) to see how `cluster`/`filename`/`section` feed citations and whether `cluster` filters or diversifies results.
- [file] `tests/test_search_sources.py` — The cleanest fixture defining the schema plus both FTS-population idioms; treat it as the de facto ingestion spec.
- [general] `rag-fts-db-builder` — Hunt for the external tooling: git log for `rag_fts`/`chunks_fts`, `scripts/` or `tools/` directories, and pyproject entry points.
- [file] `.claude/skills/reasons/SKILL.md` — The repo ships a skill doc that may describe the end-to-end workflow, including how `rag_fts.db` is produced.
- [function] `reasons/cluster.py:cluster_beliefs` — Understand the derive pipeline's cross-cluster belief sampling, to keep it cleanly separated from the `chunks.cluster` column.

## Beliefs

- `rag-fts-db-requires-external-ingestion-tooling` — Every INSERT into `chunks`/`chunks_fts` is in `tests/`; no production module or `def *chunk*` function exists, so `rag_fts.db` must be built by tooling outside this repo.
- `chunks-fts-rowid-maps-to-chunks-id` — `chunks_fts` is an FTS5 external-content table (`content=chunks, content_rowid=id`) storing only the token index; consumers join back via `c.id = chunks_fts.rowid` (ask.py:256).
- `chunks-table-contains-id-text-cluster-filename-section` — The `chunks` schema is `(id, text, cluster, filename, section)`, with `section` nullable (test_ask.py:362) and `cluster` sometimes an empty string (test_report_belief.py:173).
- `chunks-cluster-is-a-static-source-label` — The `chunks.cluster` column holds ingestion-time domain tags like `'docs'`/`'ev'` and is unrelated to `reasons/cluster.py`'s KMeans clustering of belief embeddings.
- `ask-sources-query-orders-by-bm25-rank` — The source-evidence query (ask.py:255–258) matches `chunks_fts MATCH ?`, orders by `chunks_fts.rank`, and joins `chunks` for metadata used as citations.
