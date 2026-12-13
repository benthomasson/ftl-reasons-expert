---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: Determine which paths the search tools include/exclude, whether they use a stale index, and whether matching is case-sensitive.

# Search Paths, Index Freshness, and Case Sensitivity

> Note: the observation payload gives `start_line` / `total_lines` but not numbered lines, so I reference the specific files, functions, and code blocks rather than exact line numbers.

## Short answer

- **Paths included/excluded:** The observations show **no file/directory include/exclude logic** for search. The MCP server only resolves a single SQLite database path (`REASONS_DB`, upward `reasons.db`, or `api.DEFAULT_DB`). `search_source_chunks` takes an explicit database path from its caller. The tests pass a `chunks.db` path directly. There are no path-filter parameters in the observed search APIs.
- **Stale index:** For belief search, `Storage.save()` rebuilds `nodes_fts` from scratch, and `Storage._init_schema()` rebuilds it when the tokenizer schema changes. That strongly prevents stale `nodes_fts` after normal saves. For source-chunk search, `chunks_fts` maintenance is **not shown**; the tests manually insert into both `chunks` and `chunks_fts`. Whether production `chunks_fts` can go stale cannot be determined from these observations.
- **Case sensitivity:** FTS tokenizers observed are case-folding: `nodes_fts` uses `porter unicode61`, and the test `chunks_fts` uses FTS5’s default tokenizer. The test `search_source_chunks("retraction", db)` expects to match `"Retraction cascades..."`, so the intended source search behavior is case-insensitive for that case. However, the actual query-building code for `search_source_chunks` and `api.search` is missing, so this cannot be proven for every search path.

## Details

### 1. Which paths are included/excluded?

#### MCP belief search

`reasons/mcp_server.py`:

- `_find_db()` resolves the database path in this order:
  1. `os.environ["REASONS_DB"]` if set;
  2. walk up from `os.getcwd()` looking for `reasons.db`;
  3. fall back to `api.DEFAULT_DB`.
- `_get_db()` caches the resolved `_db` path lazily.
- `main()` also sets `_db = _find_db()` at startup.
- `search(query, output_format, depth, include_out, limit, offset)` delegates to `api.search(...)`.
  - It has **no path include/exclude argument**.
  - `include_out` controls whether OUT/retracted beliefs are returned; it is not a filesystem path filter.
  - `depth`, `limit`, and `offset` are result-shaping parameters, not path filters.

The belief FTS table in `reasons/storage.py` is:

```sql
CREATE VIRTUAL TABLE nodes_fts USING fts5(id, text, tokenize='porter unicode61')
```

`Storage.save()` inserts only:

```python
self.conn.execute(
    "INSERT INTO nodes_fts (id, text) VALUES (?, ?)",
    (node.id, node.text),
)
```

So source paths, filenames, URLs, tags, and sections are **not in `nodes_fts`**. `node_sources` exists in storage, but the observed search path does not query it or use it as an FTS filter. Therefore, based on these observations, belief search cannot include/exclude by source path.

#### Source-chunk search

`tests/test_search_sources.py` imports:

```python
from reasons.ask import search_source_chunks
```

The tests call it as:

```python
search_source_chunks("retraction", db)
search_source_chunks("justifications", db)
search_source_chunks("network belief retraction", db, top_k=1)
```

The observed signature usage is effectively:

```python
search_source_chunks(query, db_path, top_k=...)
```

There are **no path include/exclude parameters** in the tests. The test database is created manually with `chunks` and `chunks_fts`:

```sql
CREATE TABLE chunks (
    id INTEGER PRIMARY KEY,
    text TEXT,
    cluster TEXT,
    filename TEXT,
    section TEXT
);
CREATE VIRTUAL TABLE chunks_fts USING fts5(
    text,
    content=chunks,
    content_rowid=id
);
```

`chunks_fts` indexes only `text`, not `filename`, `section`, or `cluster`. The returned result dictionaries are expected to contain `text`, `filename`, and `section`, but the FTS index itself does not match on `filename`/`section` in the observed test schema.

The CLI test path is:

```python
from reasons.cli import cmd_search_sources
args = type("Args", (), {
    "query": "retraction",
    "db": db,
    "top_k": 10,
    "format": "text",
})()
cmd_search_sources(args)
```

Again, the only path-like input is `args.db`. No include/exclude path filtering is visible.

### 2. Does search use a stale index?

#### Belief search: `nodes_fts`

`reasons/storage.py` has explicit rebuild behavior:

- `FTS_TOKENIZE = "porter unicode61"`
- `FTS_CREATE = "CREATE VIRTUAL TABLE nodes_fts USING fts5(id, text, tokenize='porter unicode61')"`

In `Storage._init_schema()`, if the existing `nodes_fts` schema does not contain the expected tokenizer:

```python
if fts_sql and f"tokenize='{FTS_TOKENIZE}'" not in fts_sql[0]:
    self.conn.execute("DROP TABLE nodes_fts")
    self.conn.execute(FTS_CREATE)
    self.conn.execute("INSERT INTO nodes_fts (id, text) SELECT id, text FROM nodes")
```

In `Storage.save()`:

```python
self.conn.execute("DROP TABLE IF EXISTS nodes_fts")
self.conn.execute(FTS_CREATE)
# ...
for node in network.nodes.values():
    self.conn.execute(
        "INSERT INTO nodes_fts (id, text) VALUES (?, ?)",
        (node.id, node.text),
    )
```

So `nodes_fts` is rebuilt from live `nodes` data during normal saves and during tokenizer migration. Based on the observed code, stale `nodes_fts` is not expected after `Storage.save()`.

#### Source search: `chunks_fts`

`chunks_fts` is **not** maintained in the observed `reasons/storage.py` schema. It appears only in the test helper `_create_fts_db` in `tests/test_search_sources.py`, where the test manually inserts into both `chunks` and `chunks_fts`.

No triggers, rebuild routine, or ingestion code for `chunks_fts` is provided. Therefore:

- If production code updates `chunks` without updating `chunks_fts`, source search will be stale.
- If production code uses triggers or rebuilds `chunks_fts`, it is not shown in these observations.
- The freshness of `chunks_fts` is therefore **not determinable** from the supplied material.

#### MCP database-path cache

`reasons/mcp_server.py` caches the database path:

```python
_db: str | None = None

def _get_db() -> str:
    global _db
    if _db is None:
        _db = _find_db()
    return _db
```

This is not an index cache, but it does mean the MCP server does not re-run `_find_db()` after the first resolution. If the environment variable or working directory changes during the process, the MCP server will keep using the previously resolved database path.

### 3. Is matching case-sensitive?

The observed tokenizers are case-folding:

- `reasons/storage.py`: `nodes_fts` uses `porter unicode61`.
- `tests/test_search_sources.py`: `chunks_fts` is created as `fts5(text, content=chunks, content_rowid=id)`, which uses FTS5’s default tokenizer.

The test:

```python
results = search_source_chunks("retraction", db)
assert len(results) >= 1
assert "Retraction" in results[0]["text"]
```

expects the lowercase query `"retraction"` to match the capitalized text `"Retraction cascades..."`. That indicates the intended source-chunk FTS behavior is case-insensitive for this case. The belief FTS tokenizer `porter unicode61` also implies case-insensitive FTS matching for indexed node text.

However, the observations do **not** include:

- `reasons/ask.py:search_source_chunks`
- `reasons/api.py:search` or `_fts_search`
- the exact FTS `MATCH` query construction
- any escaping/lowercasing behavior
- any use of `LIKE`, regex, or case-sensitive comparisons

The pattern searches for `case_sensitive`, `casefold`, `lower(`, `upper(`, `LIKE`, `ILIKE`, `regex`, and similar returned **zero matches**. That does not prove absence; it only means the supplied observation extraction did not surface them.

So the safest conclusion is:

- The observed FTS configuration and tests point to **case-insensitive matching**.
- The actual query-building code is missing, so the full case-sensitivity behavior of every search tool is not provable from these observations.

## Topics to Explore

- [file] `reasons/ask.py` — Contains `search_source_chunks`; need to inspect query construction, `top_k`, empty-query handling, stop-word fallback, and whether it filters `filename`/`section`.
- [function] `reasons/api.py:search` — Implements the MCP `search` tool’s underlying belief search; needed to confirm how `include_out`, `depth`, `limit`, `offset`, and `nodes_fts` are used.
- [file] `reasons/cli.py` — Contains `cmd_search_sources`; confirms CLI argument handling and output formatting, though the observed tests already show only `db` is path-like.
- [general] `chunks-fts-maintenance` — Find production code that writes `chunks` and `chunks_fts`; determine whether triggers or rebuilds prevent stale source-chunk search.
- [general] `sqlite-fts-tokenizer-config` — Verify how `porter unicode61` and default FTS5 tokenization affect case folding and stemming across both `nodes_fts` and `chunks_fts`.

## Beliefs

- `mcp-db-discovery-requires-reasons-db-or-fallback` — MCP `_find_db` resolves `REASONS_DB`, then walks parent directories for `reasons.db`, then falls back to `api.DEFAULT_DB`.
- `mcp-search-has-no-path-filter-argument` — MCP `search` exposes no include/exclude path parameters and delegates only query, format, depth, include_out, limit, and offset to `api.search`.
- `storage-nodes-fts-indexes-only-id-and-text` — `nodes_fts` is created with columns `id, text`, so source paths and URLs are not in the belief FTS index.
- `storage-save-rebuilds-nodes-fts` — `Storage.save` drops and recreates `nodes_fts` and inserts every node id/text, preventing stale node FTS after a save.
- `chunks-fts-freshness-is-not-observable` — The observations show test-only manual inserts into `chunks` and `chunks_fts`; no production maintenance code for `chunks_fts` is provided.
