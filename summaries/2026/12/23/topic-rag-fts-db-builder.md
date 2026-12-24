---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Search the repo for `rag_fts.db`, `chunks_fts`, `CREATE VIRTUAL TABLE`, or `build_rag` to find the actual ingester that populates `chunks`; this is the missing piece for a true real-world comparison.

# The Ingester Isn't in This Repo — And the Searches Prove It

All four search strategies converged on the same negative result: **nothing in this codebase creates, populates, or owns the `chunks` / `chunks_fts` database.** The file the help text calls `rag_fts.db` is an operator-supplied artifact built by tooling that lives outside this repo. What the repo *does* contain is the consumer half of the pipeline — plus, through its test fixtures, an implicit schema contract that any external ingester must satisfy. That contract is your best substitute for the missing ingester.

## What each search actually found

| Pattern | Matches | Verdict |
|---|---|---|
| `rag_fts` | 4 | Help strings and a docstring — an *example* path, not a repo artifact |
| `chunks_fts` | 18 | 4 production lines (a single read query); 14 test-fixture lines |
| `CREATE VIRTUAL TABLE` | 9 | Production DDL creates only `nodes_fts`; `chunks_fts` creation is test-only |
| `build_rag` | 0 | The hypothesized ingester function does not exist |
| `INTO chunks` | 18 | Every insert is test fixture code |

### `rag_fts.db` is documentation, not code

All four references are prose, not executable:

- `reasons/cli.py:4012` — help text: *"Also search source document chunks from FTS5 index (e.g. rag_fts.db)"*
- `reasons/cli.py:4024` — help text: *"Path to FTS5 chunks database (e.g. rag_fts.db)"*
- `reasons/cli.py:4100` — help text: *"FTS5 chunks database for source evidence (e.g. rag_fts.db)"*
- `reasons/ask.py:404` — docstring: *"sources_db: path to FTS5 index of source document chunks (rag_fts.db)"*

The word *"e.g."* in all three CLI strings is the tell: the filename is a convention shown to users, and the actual path arrives as a runtime parameter. No code opens or creates a file by that name.

### Production reads; tests write

The **only** production reference to `chunks_fts` is the query at `reasons/ask.py:255-258`:

```sql
FROM chunks_fts
JOIN chunks c ON c.id = chunks_fts.rowid
WHERE chunks_fts MATCH ?
ORDER BY chunks_fts.rank
```

That's a pure consumer: FTS5 match, join back to `chunks` on rowid, rank-ordered. Every other `chunks_fts` match — `tests/test_ask.py:365/620/732/785`, `tests/test_search_sources.py:23-48`, `tests/test_report_belief.py:172-174` — is fixture code hand-building the database that production code expects to find already built.

The same split holds for the base table: all 18 `INSERT INTO chunks` matches are in tests, and production DDL never defines `chunks` at all. `reasons/storage.py:25-119` defines ten tables (`nodes`, `justifications`, `nogoods`, `repos`, `propagation_log`, `network_meta`, `node_tags`, `node_sources`, `node_embeddings`, `proposals`) — none is `chunks`. The Postgres mirror in `reasons/pg.py:23-70` (`rms_*` tables) doesn't have one either.

### The contrast that makes the absence glaring

Production *does* own a complete FTS5 lifecycle — for **beliefs**, not chunks. `reasons/storage.py:22` builds the DDL (`FTS_CREATE = ... CREATE VIRTUAL TABLE nodes_fts USING fts5(id, text, tokenize='{FTS_TOKENIZE}')`) and `reasons/storage.py:78` applies it (`tokenize='porter unicode61'`). So the belief half of the system creates, populates, and queries its index in-process. The source-chunk half owns only the query step. That asymmetry is the architectural boundary you were probing.

## The contract the repo *does* pin down

Although no ingester exists here, the fixtures and the query together specify exactly what an external one must produce:

1. **`chunks` schema** (`tests/test_report_belief.py:171`, `tests/test_ask.py:356`): `(id INTEGER PRIMARY KEY, text TEXT, cluster TEXT, filename TEXT, section TEXT)`
2. **`chunks_fts` as an external-content FTS5 table**: `fts5(text, content=chunks, content_rowid=id)` — the index references `chunks` for content rather than duplicating it. Two valid sync patterns appear in fixtures:
   - Direct index inserts: `INSERT INTO chunks_fts (rowid, text) ...` (`tests/test_search_sources.py:40-48`)
   - Populate `chunks`, then rebuild: `INSERT INTO chunks_fts(chunks_fts) VALUES('rebuild')` (`tests/test_ask.py:367/622/734/787`)
3. **Query-shape requirements** (`reasons/ask.py:255-258`): the index must support `MATCH`, expose `.rank`, and its rowids must equal `chunks.id` for the join.

## What this means for your "real-world comparison"

The chunking strategy, tokenizer choice, incremental-sync logic, and dedup behavior of the RAG side simply aren't in this repo — the ingestion story has to come from elsewhere (a sibling repo, a personal script, or it was never written). Two additional wrinkles:

- **One degree of freedom is genuinely unconstrained.** `nodes_fts` uses `tokenize='porter unicode61'`, but the fixture `chunks_fts` tables use FTS5's default tokenizer (no Porter stemming). A real ingester could pick anything, and that choice changes recall on the chunk side — so even the *matching semantics* of the RAG half aren't pinned by this codebase.
- **There are at least two consumers, not one.** The `ask` path (`reasons/cli.py:4012/4024`, `reasons/ask.py:255-258`) and a report/evidence path (`reasons/cli.py:4100`, exercised by `tests/test_report_belief.py:171-174`) both read the same external DB.
- **An in-repo ingester would look like `reasons/embeddings.py`** — stdlib-only, endpoint-configured, content-hash-keyed writes into a store table (`node_embeddings`, defined at `reasons/storage.py:107`). Its absence for chunks is evidence of a deliberate scope boundary, not a misplaced file.

## Limits of these observations

- The enclosing function name and full body of the source-search query (`reasons/ask.py`, around lines 240-270 — the `SELECT` list sits just above line 255) weren't captured, so result limits, citation columns, and error behavior are unverified.
- The CLI flag wiring at `reasons/cli.py:4000-4120` (which subcommands expose which flags) is known only from help strings.
- String-based search could miss dynamically composed SQL, but since the repo also lacks any production `chunks` schema, an in-repo ingester is effectively ruled out.

## Topics to Explore

- [file] `reasons/cli.py` — Around lines 4000-4120, see which subcommands expose the sources-DB flags and how the operator-supplied path flows into `ask.py` and the report path; confirms the DB is never created by this tool
- [file] `reasons/ask.py` — The source-search function around lines 240-270 (query at 255-258) and the `sources_db` docstring at 404: read the full body for result limits, which columns become citations, and how a missing/broken DB degrades
- [file] `tests/test_search_sources.py` — The tightest executable spec of the `chunks`/`chunks_fts` contract, demonstrating both index-population patterns (direct rowid inserts vs. the `'rebuild'` command)
- [file] `reasons/storage.py` — Compare the fully-owned `nodes_fts` lifecycle (DDL at lines 22 and 78) against the external `chunks_fts`; also note `node_sources` at line 87, an internal source-linking mechanism that may be the repo's "real" sources story
- [general] `ingester-provenance` — The builder of `rag_fts.db` is out of tree: check README, docs, sibling repos, and git history (`git log --all -S chunks_fts`) for a deleted or external ingester before concluding it was never committed

## Beliefs

- `build-rag-absent-from-repo` — A repo-wide search for `build_rag` returns zero matches; no function by that name exists anywhere in the codebase.
- `rag-fts-db-is-runtime-supplied` — "rag_fts.db" appears only as an example path in CLI help strings (`reasons/cli.py:4012`, `4024`, `4100`) and a docstring (`reasons/ask.py:404`); no repo code creates or opens a file by that name.
- `chunks-has-no-production-schema` — The `chunks` table is defined only in test fixtures (`tests/test_report_belief.py:171`, `tests/test_ask.py:356`); none of the ten `CREATE TABLE` statements in `reasons/storage.py:25-119` defines it.
- `chunks-fts-is-external-content-index` — Fixtures define `chunks_fts` as `fts5(text, content=chunks, content_rowid=id)`, so index rowids must equal `chunks.id` to satisfy the join at `reasons/ask.py:256`.
- `chunks-fts-tokenizer-unconstrained` — `nodes_fts` is created with `tokenize='porter unicode61'` (`reasons/storage.py:22`, `78`), but no production DDL constrains `chunks_fts`'s tokenizer; fixtures use the FTS5 default.
