---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Run `git log -S "chunks_fts"` and grep the org for `rag_fts.db` writes; the producer is not in the observed codebase.

# `rag_fts.db`: This Repo Is a Consumer, Not the Producer

The headline claim — *the producer is not in the observed codebase* — is well-supported by the observations. Walk the evidence:

## 1. There is exactly one production reader of `chunks_fts`

`reasons/ask.py:search_source_chunks` (~line 247 onward) is the only non-test code that touches the table. It strips stop words via `api._STOP_WORDS`, quotes each remaining term, OR-joins them into an FTS5 `MATCH` expression, opens `sqlite3.connect(sources_db)`, and runs a pure SELECT (lines 255–258):

```sql
FROM chunks_fts
JOIN chunks c ON c.id = chunks_fts.rowid
WHERE chunks_fts MATCH ?
ORDER BY chunks_fts.rank
```

Its docstring promises results keyed `filename`, `section`, `text`, `cluster`. No INSERT, no CREATE, no `'rebuild'` — anywhere in `reasons/`.

## 2. Nothing in production code creates the table

Of the 18 grep hits for `chunks_fts`: 4 are the SELECT clauses in `ask.py:255–258`; the other 14 are **test fixtures** — `CREATE VIRTUAL TABLE chunks_fts USING fts5(text, content=chunks, content_rowid=id)` in `tests/test_report_belief.py:172`, `tests/test_search_sources.py:23`, and four times in `tests/test_ask.py` (365, 620, 732, 785). The repo-wide `CREATE VIRTUAL TABLE` search confirms it: the only production creation sites are `nodes_fts` in `reasons/storage.py:22` and `:78` — the index over **belief nodes**, with `porter unicode61` tokenization. Don't conflate the two: `nodes_fts` is produced in-repo; `chunks_fts` is foreign.

## 3. `rag_fts.db` is a convention, not a path

All 4 `rag_fts` hits are prose: help strings at `reasons/cli.py:4012, 4024, 4100` ("e.g. rag_fts.db") and the `ask.py:404` docstring. No code ever opens that literal path — the real path arrives via a CLI flag at runtime. So `rag_fts.db` is the *example filename the author associated with the external producer's output*. That's your best org-wide grep signature: whoever writes that literal in a `connect` call is the producer.

## 4. The tests *are* the schema contract

The fixtures define an **external-content** FTS5 table (`content=chunks, content_rowid=id`): the index lives in `chunks_fts`, text is served from a `chunks` table at matching rowid. Fixtures populate it two ways — direct `INSERT INTO chunks_fts (rowid, text)` (`test_search_sources.py:40–48`, `test_report_belief.py:174`) or the `'rebuild'` command after filling `chunks` (`test_ask.py:367` etc.). Combined with the join at `ask.py:256`, the external `chunks` table needs `id` plus columns backing `filename`/`section`/`text`/`cluster`. The `cluster` key is a tell: the producer chunks *and clusters* documents. Note also the fixtures use FTS5's **default tokenizer** (no `tokenize=`), unlike `nodes_fts` — tokenizer drift in the producer would silently change matching.

## 5. Why `git log -S "chunks_fts"` specifically

The CHANGELOG (all 140 lines, 0.1.0 → 0.18.0) never mentions `ask`, source search, or `rag_fts.db` — its only FTS5 entry (0.2.0) is the belief `lookup` upgrade, i.e. `nodes_fts`. So the feature is post-0.18.0 or simply undocumented, and git history is the only in-repo dating tool. The pickaxe will show every commit that changed the string count — expect reader + fixture commits only, never a producer, and hopefully commit messages or PR links naming the external repo. Run `git log -S "rag_fts"` and `-G "sources_db"` alongside it.

## 6. Operational consequence

Nothing here provisions, migrates, or validates the database. Python's `sqlite3.connect` will happily create an empty file for a bad path, so a missing/stale index fails only at query time with `sqlite3.OperationalError: no such table: chunks_fts` — the observed read of `ask.py` truncates right at the `try:` after connect, so whether that's caught and wrapped is unconfirmed.

## Gaps in the observations

- `search_source_chunks` beyond line 250: the SELECT column list, LIMIT, row mapping, and error handling are unseen.
- The `chunks` table DDL in fixtures (the `chunks_fts` grep pattern misses plain `CREATE TABLE chunks` lines).
- The CLI flag names behind the three help strings in `cli.py`.
- The content of `.claude/skills/reasons/SKILL.md`, which may document the end-to-end workflow including index building.
- The git history itself — the headline commands are recommended, not yet executed.

## Topics to Explore

- [function] `reasons/ask.py:search_source_chunks` — The sole consumer of the external DB; its full body (past line 250) defines the runtime contract: SELECT list, LIMIT, and how missing-table errors surface.
- [file] `tests/test_search_sources.py` — The cleanest encoding of the producer contract: `chunks` + `chunks_fts` DDL plus both population strategies (direct rowid inserts vs `'rebuild'`).
- [diff] `git log -S "chunks_fts"` — Dates a feature the CHANGELOG omits; commit messages and linked PRs may name the external producer repo.
- [general] `rag-fts-producer` — Org-wide grep for the writer: `CREATE VIRTUAL TABLE chunks_fts`, `INSERT INTO chunks`, literal `rag_fts.db` in connect calls, or a `chunks` table with `filename`/`section`/`cluster` columns.
- [file] `.claude/skills/reasons/SKILL.md` — Exists but unread; likely documents the ask-with-sources workflow and where `rag_fts.db` comes from.

## Beliefs

- `chunks-fts-producer-lives-outside-repo` — Every `chunks_fts` occurrence outside tests is a SELECT in `reasons/ask.py:255-258`; no production module creates, inserts into, or rebuilds the table.
- `rag-fts-db-is-convention-not-path` — The string `rag_fts.db` appears only in help text and docstrings (`cli.py:4012, 4024, 4100`; `ask.py:404`), never as a literal path in a connect or open call.
- `chunks-fts-is-external-content-index` — Test fixtures define `chunks_fts` as `fts5(text, content=chunks, content_rowid=id)`, so index and content are separate structures the producer must keep in sync.
- `search-source-chunks-requires-chunks-columns` — The external `chunks` table must expose `id` (rowid alias) plus columns backing the returned keys `filename`, `section`, `text`, `cluster`, per the join at `ask.py:256` and the function docstring.
- `storage-produces-nodes-fts` — The repo's only production FTS creation is `nodes_fts` over belief nodes (`reasons/storage.py:22,78`) with `porter unicode61` tokenization, disjoint from `chunks_fts`.
