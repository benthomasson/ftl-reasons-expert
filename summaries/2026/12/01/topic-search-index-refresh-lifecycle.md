---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: Determine when production code rebuilds or incrementally syncs `chunks_fts` after modifying `chunks`.

## Direct Answer

Based on the observations, **production code never rebuilds or incrementally syncs `chunks_fts` after modifying `chunks`.** The pattern is entirely test-side: production only *reads* from `chunks_fts`, and nothing in the observed production code creates, mutates, or rebuilds it.

## Evidence Trail

### Production reads `chunks_fts` but does not write to it
The only production reference to `chunks_fts` is in `reasons/ask.py:240-243`:

```sql
FROM chunks_fts
JOIN chunks c ON c.id = chunks_fts.rowid
WHERE chunks_fts MATCH ?
ORDER BY chunks_fts.rank
```

That is a read path only — no `INSERT INTO chunks_fts`, no `rebuild` command, no DDL.

### No production DDL for `chunks_fts`
`find_fts_virtual_table_definitions` returns matches for `CREATE VIRTUAL TABLE` in `reasons/storage.py` (lines 71 and 226) — but those are for **`nodes_fts`**, not `chunks_fts`. Every `CREATE VIRTUAL TABLE chunks_fts ...` appears exclusively in tests:

- `tests/test_ask.py:365, 620, 732, 785`
- `tests/test_report_belief.py:172`
- `tests/test_search_sources.py:23`

### No triggers at all
`find_fts_triggers` returned **0 matches** for `CREATE TRIGGER` anywhere in the codebase. FTS5 external-content tables (the tests use `content=chunks, content_rowid=id`) do **not** auto-sync when the content table changes unless triggers or an explicit `rebuild`/`delete` command is issued. Without triggers, `chunks_fts` will silently go stale if `chunks` is mutated.

### No production mutations against `chunks`
`find_chunks_mutations` shows every `INSERT INTO chunks` is in a test file. No `UPDATE chunks` or `DELETE FROM chunks` appears anywhere — production or test. So there is currently no code path in the observed files that modifies `chunks` at all.

### What the tests do instead (i.e., the sync strategy that *would* be needed)
The tests manually drive the sync after inserting into `chunks`:

- **Full rebuild** — `conn.execute("INSERT INTO chunks_fts(chunks_fts) VALUES('rebuild')")` after seeding chunks (`tests/test_ask.py:367, 622, 734, 787`)
- **Incremental row-insert** — `INSERT INTO chunks_fts(rowid, text) VALUES (...)` (`tests/test_report_belief.py:174`, `tests/test_search_sources.py:40, 44, 48`)

That confirms: there is no automatic mechanism — callers must explicitly rebuild or write rows.

### Contrast with the `nodes_fts` pattern (which does exist in production)
`Storage.save()` in `reasons/storage.py` (roughly lines 190–210 of the shown content) implements a **drop-and-rebuild** strategy for `nodes_fts`:

```python
self.conn.execute("DROP TABLE IF EXISTS nodes_fts")
self.conn.execute('CREATE VIRTUAL TABLE nodes_fts USING fts5(...)')
...
for node in network.nodes.values():
    ...
    self.conn.execute("INSERT INTO nodes_fts (id, text) VALUES (?, ?)", ...)
```

So the codebase has a precedent for "rebuild FTS on every write" — but it's applied to `nodes`, not `chunks`. There is no analogous save/rebuild path for `chunks`.

## What the Observations Cannot Confirm

The following would need to be checked to be certain nothing is missed:

1. **Where the `chunks` table itself is created.** `reasons/storage.py`'s `SCHEMA` (lines 21–93) contains `nodes`, `justifications`, `nogoods`, `repos`, `propagation_log`, `network_meta`, `nodes_fts`, `node_tags`, `node_sources` — but no `chunks`. `chunks` must be defined elsewhere (a migration, a different module, or a script not captured by these searches).
2. **The remainder of `reasons/storage.py` (lines 401–482).** It was truncated at 400 lines; a `chunks` helper or a `rebuild_chunks_fts()` method could live there.
3. **`reasons/ask.py` in full.** Only the query block at lines 240–243 is shown; an ingestion or setup function in the same file could create/sync `chunks_fts`.
4. **Search coverage.** The regex `INSERT INTO chunks|UPDATE chunks|DELETE FROM chunks` would miss qualified forms (e.g., `INSERT INTO main.chunks`) and dynamically-built SQL strings. Similarly, a rebuild issued via a bound parameter like `INSERT INTO chunks_fts(chunks_fts) VALUES(?)` would not match the literal string search.
5. **Ingestion pipeline location.** If `chunks` is populated by an external CLI or ingestion script (e.g., a `scripts/` or `tools/` module), that's where the rebuild would live — and it's not represented in the observations at all.

## Topics to Explore

- [general] `chunks-table-definition` — Locate the `CREATE TABLE chunks` (or migration) that defines `chunks`; it is not in `reasons/storage.py`'s `SCHEMA` and its location determines where FTS sync *should* live.
- [file] `reasons/storage.py` — Read lines 401–482 to confirm no `chunks`-related `save`/`rebuild` helper exists in the truncated tail.
- [file] `reasons/ask.py` — Full file, especially anything before line 240, to check for ingestion/seed logic that populates `chunks` and `chunks_fts`.
- [general] `chunks-fts-rebuild-search` — Grep the entire repo for `VALUES('rebuild')`, `VALUES(?)`, `INSERT INTO chunks_fts`, and `main.chunks` to catch any dynamically built or qualified sync commands the pattern search missed.
- [diff] `fts-trigger-history` — Check git history for removed/pending `CREATE TRIGGER` statements on `chunks`/`chunks_fts`; their absence today may be intentional or a known gap.

## Beliefs

- `production-code-only-reads-chunks-fts` — The only production reference to `chunks_fts` is the SELECT at `reasons/ask.py:240-243`; no production module issues DDL or DML against it.
- `chunks-fts-definition-is-test-only` — Every `CREATE VIRTUAL TABLE chunks_fts` occurrence is inside `tests/`; it is not defined in `reasons/storage.py` or any other observed production module.
- `chunks-fts-requires-manual-sync` — Because `chunks_fts` uses `content=chunks, content_rowid=id` and no triggers are defined, mutations to `chunks` will not propagate to `chunks_fts` without an explicit `rebuild` or row-level insert/delete.
- `no-fts-triggers-exist` — `CREATE TRIGGER` does not appear anywhere in the observed code, so neither `nodes_fts` nor `chunks_fts` is kept in sync automatically by SQLite.
- `nodes-fts-is-fully-rebuilt-on-save` — `Storage.save()` drops and recreates `nodes_fts` and re-inserts every node, establishing the "full rebuild on write" precedent that has no `chunks` equivalent in observed code.
- `test-suite-encodes-the-missing-sync` — Tests manually run `INSERT INTO chunks_fts(chunks_fts) VALUES('rebuild')` (e.g., `tests/test_ask.py:367, 622, 734, 787`) or insert `chunks_fts(rowid, text)` rows (`tests/test_search_sources.py:40-48`), documenting the sync contract that production does not yet honor.
