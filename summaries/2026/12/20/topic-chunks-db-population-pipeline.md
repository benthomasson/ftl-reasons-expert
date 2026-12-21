---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Find the command that builds `chunks.db`; if it does not exist as a shipped command, every fresh clone starts with an empty search index

## Short Answer

**There is no shipped command that builds the chunks database — and the file isn't even called `chunks.db`.** Based on the evidence available, the FTS5 index that backs source-chunk search is built out-of-band (if at all), and because `.gitignore` excludes `*.db`, every fresh clone starts with *no* search index, not an empty one.

## What the "chunks" database actually is

The one place a filename appears is the docstring at `reasons/ask.py:389`:

> *"sources_db: path to FTS5 index of source document chunks (rag_fts.db)."*

So `chunks.db` is a slight misremembering: **`chunks` is a table** inside a database the code calls `rag_fts.db`, alongside its FTS5 shadow table `chunks_fts`. The only code touching it is **read-only** — `search_source_chunks` (`reasons/ask.py:219`) runs:

```sql
FROM chunks_fts
JOIN chunks c ON c.id = chunks_fts.rowid   -- ask.py:240-243
WHERE chunks_fts MATCH ?
ORDER BY chunks_fts.rank
```

Its consumers are all downstream formatters/callers:
- `_search_source_chunks` (`ask.py:251`) formats results for the RAG answer flows (`ask.py:324`, `443`, `469`)
- `reasons/api.py:4582–4589` imports it and fills `source_chunks[proposal_id]` with top-3 hits
- `reasons/report_belief.py:97–113` renders the chunks, falling back to "*No matching source chunks found.*" (lines 112–113)

## Evidence there's no shipped builder

1. **Entry points** — `pyproject.toml` `[project.scripts]` defines exactly two: `reasons = "reasons.cli:main"` and `reasons-mcp = "reasons.mcp_server:main"`. No index-building tool.
2. **Grep** — all displayed matches for "chunks" (31 of 111) sit in `ask.py`, `report_belief.py`, and `api.py`: pure consumers. No `CREATE VIRTUAL TABLE`, no `INSERT INTO chunks`, anywhere in the shown results.
3. **Docs** — grep for "chunks" in docs returns **zero** matches; there's no documented build procedure.
4. **`.gitignore` line 5 (`*.db`)** — even a locally built index can't be committed, so it cannot ship with the repo.

## Consequence for a fresh clone

When the RAG paths run (`ask.py:324`, `443`, `469`; `api.py:4588`), sqlite will create a zero-table file on first connect, and the query against `chunks_fts` will fail unless guarded. There are hints of graceful degradation — `api.py:4582` initializes `source_chunks = {}` *before* the import at 4584, and `report_belief.py:112–113` prints a placeholder — but the body of `search_source_chunks` (lines 219–249) wasn't read, so whether a missing index raises `sqlite3.OperationalError` or returns empty is unverified.

**Don't confuse this with the embeddings pipeline.** `reasons_lib/embeddings.py` doesn't exist — the real module is `reasons/embeddings.py` (all `reasons_lib/*.py` files are 3-line re-export shims; see `reasons_lib/cli.py` and `reasons_lib/ask.py`). The `embed`/`similar` tests operate on *node text vectors* in `reasons.db` (built via `api.init_db`/`api.add_node` in `tests/test_embeddings.py`) — a completely separate search subsystem that never populates the `chunks` FTS index.

## What the observations don't prove

To make this airtight, three gaps remain:
- We only read the `reasons_lib/cli.py` **shim**, not `reasons/cli.py` itself — a hidden subcommand can't be 100% ruled out.
- 80 of the 111 grep matches weren't displayed; a writer could theoretically hide among them.
- The error-handling inside `search_source_chunks` and the code supplying the default `sources_db` path are both unread.

Everything visible points one way: the FTS index is expected to exist before the tool runs, and nothing in the repo produces it.

## Topics to Explore

- [file] `reasons/cli.py` — The real CLI (the `reasons_lib/cli.py` we read is a 3-line shim). Enumerate its subcommands to definitively confirm no `index`/`build` command exists for the sources DB.
- [function] `reasons/ask.py:search_source_chunks` — Read lines 219–249 to determine whether a missing DB file or missing `chunks_fts` table raises `sqlite3.OperationalError` or degrades to an empty result.
- [general] `sources-db-default-path` — Trace where the `sources_db` argument originates at the call sites (`ask.py:324`, `443`, `469`; `api.py:4588`) to find the default filename and whether it's configurable.
- [file] `tests/test_ask.py` — Fixtures for the RAG flow likely construct `chunks`/`chunks_fts` tables by hand, revealing the intended schema — the closest thing to a spec for the missing builder.
- [general] `rag-ingestion-pipeline` — Identify who or what is supposed to populate the source-document FTS index (external script, unshipped module, or manual setup), since no in-repo writer exists.

## Beliefs

- `no-shipped-command-builds-chunks-db` — `pyproject.toml` `[project.scripts]` exposes only `reasons = "reasons.cli:main"` and `reasons-mcp = "reasons.mcp_server:main"`; no shipped entry point creates the FTS sources DB.
- `gitignore-excludes-all-db-files` — `.gitignore` matches `*.db` (line 5), so no SQLite database, including the FTS sources index, can be committed; fresh clones start with no search index.
- `chunks-is-a-table-not-a-filename` — The sources DB is named `rag_fts.db` per `reasons/ask.py:389`; `chunks` is a table inside it joined via `chunks_fts.rowid` (`ask.py:241`).
- `search-source-chunks-is-read-only` — `reasons/ask.py:search_source_chunks` (line 219) only SELECTs from `chunks_fts`/`chunks` (lines 240–243); no displayed code writes to or creates these tables.
- `embed-pipeline-is-separate-from-chunks-fts` — `reasons/embeddings.py` (exercised by `tests/test_embeddings.py`) stores vectors for belief-node text in `reasons.db` via `api.init_db`/`api.add_node`; it never populates the `chunks` FTS index.
