---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: Locate the external tool/repo/script that chunks source documents and produces `rag_fts.db`

# Locating the Chunker that Produces `rag_fts.db`

## Short answer

**The observations do not identify the external tool, repo, or script that chunks source documents and produces `rag_fts.db`.** Every reference to `rag_fts.db` in the provided code is on the **consumer** side — the code that *reads* the DB. Nothing in the observations shows the **producer** side (the chunker).

## What the observations reliably tell us

### The consumer side is fully mapped

- **`reasons/ask.py:219`** — `search_source_chunks(query, sources_db, top_k=10)` opens the DB and runs an FTS5 query.
- **`reasons/ask.py:240–245`** — the query is:
  ```sql
  SELECT ... FROM chunks_fts
  JOIN chunks c ON c.id = chunks_fts.rowid
  WHERE chunks_fts MATCH ?
  ORDER BY chunks_fts.rank
  ```
  This fixes the requirement that the external chunker must produce a `chunks` base table and a `chunks_fts` FTS5 virtual table jointly addressable by `rowid`.
- **`reasons/ask.py:389`** — the docstring calls `sources_db` a "path to FTS5 index of source document chunks (rag_fts.db)", confirming that the caller is expected to point `reasons` at an already-built DB.
- **`reasons/cli.py:4012, 4024, 4100`** — the CLI exposes this as a path argument (`--sources-db`, etc.), i.e. **a user-supplied input**, not something `reasons` builds.

### The expected schema is inferrable

`tests/test_search_sources.py:9–47` builds a minimal stand-in DB. That test code is the clearest specification of what the external chunker must emit:

```sql
CREATE TABLE chunks (
    id INTEGER PRIMARY KEY,
    text TEXT,
    cluster TEXT,
    filename TEXT,
    section TEXT
);
CREATE VIRTUAL TABLE chunks_fts USING fts5(text, content=chunks, content_rowid=id);
```

So the external producer must:

1. Split source documents into row-sized chunks.
2. Persist each chunk with `filename` and `section` (heading/anchor) so the consumer can render "where this came from."
3. Optionally tag each chunk with a `cluster` label (this column exists but isn't queried in `ask.py`, implying the chunker performs some grouping/classification).
4. Build an external-content FTS5 index (`content=chunks`, `content_rowid=id`) and keep it in sync.

### What is conspicuously absent

- The **README.md** (all 244 lines) and **CLAUDE.md** (all 99 lines) contain **no mention** of `rag_fts.db`, chunking, or any external RAG pipeline. They describe only the TMS core.
- The **project structure** in `CLAUDE.md` lists `ask.py`'s neighbors but no `chunker.py` / `ingest.py` / `build_fts.py` / `rag_index.py`.
- The **tests** construct the DB inline with `sqlite3` — they *don't* call any in-repo chunker, which strongly implies there isn't one (or it's deliberately out of scope for this suite).
- The `find_fts_references` output hits `nodes_fts` (a different index, for the TMS node graph) in `reasons/api.py:3592–3647` — **do not confuse `chunks_fts` with `nodes_fts`**. They are unrelated indexes.

## What is likely going on

The design intent, as evidenced by `reasons/ask.py`, is that `reasons` is a **RAG consumer**, not a RAG builder. It assumes someone else (a separate repo/script, likely a doc-ingestion pipeline using something like `docling`, `markdown-it`, `unstructured`, or a custom chunker) has:

- chunked the markdown/PDF/doc corpus,
- computed filename/section metadata,
- written `chunks` + `chunks_fts` to a SQLite file named `rag_fts.db`,
- and handed that path to `reasons` via `--sources-db`.

The `cluster` column hints at a clustering step (e.g. topic grouping) that would live in that external pipeline rather than in `reasons`.

## To actually find the chunker, look outside the observed code

You would need to search:

1. **Sibling repos** in the same GitHub org (the git remotes in `.git/FETCH_HEAD` point at `benthomas/...`).
2. **Developer-machine paths** — the fact that the DB is passed in via CLI means it often lives somewhere like `~/git/<rag-pipeline>/rag_fts.db`.
3. **Any `docs/` or `scripts/` folder** not shown in the observations (this repo's `CLAUDE.md` structure listing may be stale).
4. **Git history**: search `git log -S "rag_fts"` and `git log -S "chunks_fts"` — the chunker might have lived here once and been extracted.
5. **`reasons/report_belief.py`** — it consumes a pre-built `source_chunks` dict (`source_chunks.get(pid, [])`, line 97), so it too is a consumer, not a producer.

**Verdict: the observations are insufficient to name the external chunker.** They are sufficient only to (a) prove `rag_fts.db` is an external input, and (b) fully specify the schema that the external tool must emit.

## Topics to Explore

- [file] `reasons/ask.py` — Read `search_source_chunks` (line 219) and `_fts_rag_answer` (line 322) end-to-end to see every column the consumer actually requires, which constrains the external chunker's output schema.
- [file] `tests/test_search_sources.py` — The inline `_create_fts_db` helper (lines 9–47) is the closest thing to a specification of what the external chunker must produce.
- [general] `rag_fts-db-producer-search` — Run `git log -S "chunks_fts"` and grep the org for `rag_fts.db` writes; the producer is not in the observed codebase.
- [general] `cluster-column-origin` — The `cluster` column is written but never queried by `ask.py`; understanding who populates it will likely point at the chunker.
- [file] `reasons/cli.py` — Inspect lines 4012–4100 to confirm the DB path is always a user-supplied argument (`--sources-db`), never produced by a `reasons` command.

## Beliefs

- `rag-fts-db-is-an-external-input` — `rag_fts.db` is accepted by `reasons` as a user-supplied path (`--sources-db`) and is never created by any code in the observed repo.
- `search-source-chunks-requires-chunks-fts-table` — `reasons/ask.py:search_source_chunks` requires a `chunks_fts` FTS5 table joined to a `chunks` table on `chunks_fts.rowid = chunks.id`.
- `chunks-table-schema-has-six-columns` — The externally-produced `chunks` table must contain `id`, `text`, and (optionally) `cluster`, `filename`, `section`, per `tests/test_search_sources.py:9–47`.
- `nodes-fts-is-distinct-from-chunks-fts` — `nodes_fts` (queried in `reasons/api.py:3595`) indexes TMS nodes, whereas `chunks_fts` indexes source-document chunks; they are separate indexes with separate producers.
- `readme-and-claude-md-omit-rag-fts` — Neither `README.md` nor `CLAUDE.md` mentions `rag_fts.db`, chunking, or the ingestion pipeline, so documentation of the producer lives outside this repo.
