---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: Understand how FTS5 external-content tables stay consistent via triggers, rebuild commands, or manual index maintenance.

# How FTS5 Tables Stay Consistent in This Codebase

## Two Distinct FTS5 Patterns

The codebase uses **two different FTS5 configurations**, and they maintain consistency in **different ways**:

1. **Production: a standalone FTS5 table** (`nodes_fts`) that stores its own `id` and `text` columns, maintained by **full rebuild-on-save**.
2. **Tests/fixtures: external-content FTS5 tables** (`chunks_fts`) that index a `chunks` table, populated by the **`'rebuild'` command**, then queried via a `rowid` join.

Notably, **no `CREATE TRIGGER` statements appear anywhere in the observations** (see `locate_fts_triggers` — every hit is a query against `_fts` tables, an `_rebuild_dependents` false positive, or the `nodes_fts` DDL itself). So consistency in this codebase is *not* trigger-driven; it's rebuild-driven and manual.

---

## Production: `nodes_fts` — Standalone Table, Full Rebuild on `save()`

### Schema (standalone, *not* external-content)

In `reasons/storage.py:22`:

```python
FTS_CREATE = f"CREATE VIRTUAL TABLE nodes_fts USING fts5(id, text, tokenize='{FTS_TOKENIZE}')"
```

And in the `SCHEMA` script (`reasons/storage.py:78`):

```sql
CREATE VIRTUAL TABLE IF NOT EXISTS nodes_fts USING fts5(id, text, tokenize='porter unicode61');
```

There is **no `content=` clause**. `nodes_fts` is a plain FTS5 table that holds the `id` and `text` values itself. This is why the search in `reasons/api.py:3595` can be a direct `SELECT id FROM nodes_fts WHERE nodes_fts MATCH ?` — no join back to a content table is needed.

### Consistency mechanism: drop, recreate, reinsert

`Storage.save()` (in `reasons/storage.py`, around lines 250–292) persists the whole network by **dropping and recreating** the FTS index on every save, then reinserting each node:

```python
self.conn.execute("DROP TABLE IF EXISTS nodes_fts")
self.conn.execute(FTS_CREATE)
...
self.conn.execute(
    "INSERT INTO nodes_fts (id, text) VALUES (?, ?)",
    (node.id, node.text),
)   # storage.py:292
```

Because `save()` rewrites `nodes` from the in-memory `Network` and simultaneously rewrites `nodes_fts`, the two tables are consistent *at the transactional boundary*. It's a "rebuild the whole thing" strategy rather than incremental maintenance, consistent with the file's own comment: *"Clear and rewrite (simple strategy for small networks)"*.

### Tokenizer migration path

`_init_schema()` has a targeted migration that checks whether the existing index was built with a different tokenizer (`reasons/storage.py:177–182`):

```python
fts_sql = self.conn.execute(
    "SELECT sql FROM sqlite_master WHERE name = 'nodes_fts'"
).fetchone()
if fts_sql and f"tokenize='{FTS_TOKENIZE}'" not in fts_sql[0]:
    self.conn.execute("DROP TABLE nodes_fts")
    self.conn.execute(FTS_CREATE)
    self.conn.execute("INSERT INTO nodes_fts (id, text) SELECT id, text FROM nodes")
```

This is another **manual rebuild**: schema-change detection → drop → recreate → bulk `INSERT … SELECT FROM nodes`. There's no `'rebuild'` special command here because `nodes_fts` isn't external-content; a bulk `INSERT … SELECT` is the equivalent.

### What's *not* done for `nodes_fts`

- No triggers on `nodes` to propagate inserts/updates/deletes.
- No `integrity-check` or `optimize` calls in production code (only the tokenizer-migration rebuild).
- No incremental `INSERT`/`DELETE`/`UPDATE` outside of `save()`.

The tradeoff is honest: any writer that mutates `nodes` *without* going through `Storage.save()` would leave `nodes_fts` stale, but every observed production write path goes through `save()` or `_init_schema()`.

---

## Tests / Fixtures: `chunks_fts` — External-Content Table, `'rebuild'` Command

### Schema (external-content)

Multiple test fixtures declare an FTS5 table backed by a separate `chunks` table, e.g. `tests/test_ask.py:365`:

```python
CREATE VIRTUAL TABLE chunks_fts USING fts5(text, content=chunks, content_rowid=id)
```

Same pattern at `tests/test_ask.py:620, 732, 785`, `tests/test_report_belief.py:172`, and `tests/test_search_sources.py:23`. Here `chunks` is the **content table**, and `chunks_fts` stores only the inverted index (plus `rowid` mapping via `content_rowid=id`).

### Population: the `'rebuild'` special command

Immediately after creating the table, each fixture runs (`tests/test_ask.py:367`):

```python
conn.execute("INSERT INTO chunks_fts(chunks_fts) VALUES('rebuild')")
```

This is FTS5's built-in rebuild command: it reads every row from the content table `chunks` and re-indexes it. It's the canonical way to bring an external-content FTS5 index into sync with its content table when you haven't set up triggers.

### Query pattern

Because `chunks_fts` is external-content, queries can't read columns it doesn't store. `reasons/ask.py:240–243` shows the required join:

```sql
FROM chunks_fts
JOIN chunks c ON c.id = chunks_fts.rowid
WHERE chunks_fts MATCH ?
ORDER BY chunks_fts.rank
```

This confirms the external-content shape: FTS5 gives a `rowid` + rank, and the `chunks` table supplies the rest of the columns.

### What's notable

- Even for these external-content tables, **no triggers exist** in the observed code — the fixtures (and presumably the producer of `rag_fts.db`) rely on `'rebuild'` rather than trigger-based sync.
- The `rag_fts.db` that `reasons/ask.py` consumes in production is **not produced by the observed code**; the tests only demonstrate the schema+rebuild combination the producer is expected to use. This is the main gap.

---

## Distinguishing False Positives

The `locate_fts_rebuild_and_maintenance` search caught several `_rebuild_dependents()` hits (`reasons/network.py:27`, `reasons/store.py:467`, `tests/test_dependents_integrity.py`). These are **unrelated to FTS5** — `_rebuild_dependents` rebuilds the in-memory `Network` dependents index from justifications, not the `nodes_fts` table. Worth flagging so it doesn't muddy the mental model.

Also note: `find_fts_related_tests` returned `total_count: 0`, while `locate_fts_rebuild_and_maintenance` clearly shows rebuild calls in `tests/test_ask.py`. The discrepancy is a pattern miss, not absence of tests.

---

## Summary of Consistency Strategy

| Table | Type | Sync mechanism | Triggers? |
|---|---|---|---|
| `nodes_fts` (prod) | Standalone FTS5 | `save()` drops/recreates and reinserts every row; tokenizer migration does bulk `INSERT … SELECT` | No |
| `chunks_fts` (tests) | External-content FTS5 | `INSERT INTO chunks_fts(chunks_fts) VALUES('rebuild')` | No |
| `chunks_fts` (prod, `rag_fts.db`) | External-content FTS5 (consumed) | Not shown — likely rebuild command in the producer | Not shown |

The codebase **avoids triggers entirely**. It achieves consistency by (a) making `save()` a full rewrite that guarantees convergence, and (b) relying on FTS5's `'rebuild'` command for external-content indexes in fixtures and (presumably) the RAG indexer.

## Topics to Explore

- [file] `reasons/storage.py:save` — The full rewrite path that keeps `nodes_fts` in lockstep with `nodes`; trace every DROP/INSERT to confirm the ordering guarantees under the surrounding transaction.
- [function] `reasons/api.py:init_db` — Confirms whether `SCHEMA` (which includes the `nodes_fts` DDL) runs at DB creation, and whether any FTS rebuild/initialization happens there.
- [general] `rag-fts-db-producer` — The code that actually writes `rag_fts.db` (outside tests) is not in the observations; finding it will show whether production `chunks_fts` also uses `'rebuild'` or introduces triggers.
- [file] `reasons/ask.py:_search_sources` — The external-content query path (join + `MATCH` + `ORDER BY rank`) that depends on `chunks_fts` being freshly rebuilt.
- [file] `tests/test_ask.py` — Multiple fixtures that construct `chunks_fts` with `content=chunks, content_rowid=id` and immediately run `'rebuild'`; useful as the canonical example of the external-content pattern used here.

## Beliefs

- `nodes-fts-is-standalone-not-external-content` — `nodes_fts` is declared with `fts5(id, text, ...)` and no `content=` clause at `reasons/storage.py:22` and `:78`, so it stores its own row data rather than reading from `nodes`.
- `storage-save-rebuilds-nodes-fts-from-scratch` — `Storage.save()` issues `DROP TABLE IF EXISTS nodes_fts`, recreates it via `FTS_CREATE`, and reinserts every node's `(id, text)` (see `reasons/storage.py:292`), making consistency transactional on each save.
- `no-create-trigger-in-observed-fts-paths` — The trigger-search results contain no `CREATE TRIGGER` statements for `nodes_fts` or `chunks_fts`; consistency is achieved via rebuild logic, not triggers.
- `chunks-fts-is-external-content-in-tests` — Test fixtures declare `chunks_fts` as `fts5(text, content=chunks, content_rowid=id)` (e.g. `tests/test_ask.py:365`), and queries join back to `chunks` via `chunks_fts.rowid` (`reasons/ask.py:241`).
- `chunks-fts-populated-via-rebuild-command` — Fixtures populate the external-content index by executing `INSERT INTO chunks_fts(chunks_fts) VALUES('rebuild')` (`tests/test_ask.py:367`, `:622`, `:734`, `:787`), the standard FTS5 sync mechanism for external-content tables.
