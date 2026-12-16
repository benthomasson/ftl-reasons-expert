---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: Explore how `_init_schema()` backfills normalized tables from `metadata_json` and rebuilds FTS indexes across releases.

# How `_init_schema()` Backfills Normalized Tables and Rebuilds FTS

All code lives in `reasons/storage.py`. The entry point is `Storage.__init__` (line 156) which calls `self._init_schema()` (defined at line 158, runs through ~line 236).

The method has two intertwined jobs: **make the schema shape correct for the current release**, and **retrofit existing databases** whose rows still carry that information embedded in `metadata_json` or use an old FTS tokenizer. It does *not* use `user_version` or read `network_meta.schema_version` to decide — instead it probes structure directly, which makes every step idempotent.

## Step-by-step walkthrough

### 1. Snapshot which tables already exist (lines 159–162)

```python
pre_tables = set(r[0] for r in self.conn.execute(
    "SELECT name FROM sqlite_master WHERE type='table'"
).fetchall())
```

This runs *before* `SCHEMA` (which uses `CREATE TABLE IF NOT EXISTS`), so on a fresh DB `pre_tables` is empty; on an old DB it contains whatever the previous release left behind. This snapshot is what later distinguishes "table was just created by this call" from "table predates this call" — and is the trigger for the backfills in steps 5 and 6.

### 2. Bootstrap / extend the schema (lines 163–164)

```python
self.conn.executescript(SCHEMA)
self.conn.executescript(EMBEDDINGS_SCHEMA)
```

`SCHEMA` (line 25) includes `nodes`, `justifications`, `nogoods`, `repos`, `propagation_log`, `network_meta`, `nodes_fts` (FTS5), `node_tags`, and `node_sources`. Because every statement uses `IF NOT EXISTS`, this is safe on both fresh and existing databases.

### 3. Column-level migration for `nodes` and `justifications` (lines 166–177)

```python
cols = [c[1] for c in self.conn.execute("PRAGMA table_info(nodes)").fetchall()]
if "source_url" not in cols:
    self.conn.execute("ALTER TABLE nodes ADD COLUMN source_url TEXT DEFAULT ''")
for col in ("created_at", "updated_at", "reviewed_at", "verified_at", "retracted_at"):
    if col not in cols:
        self.conn.execute(f"ALTER TABLE nodes ADD COLUMN {col} TEXT DEFAULT ''")
if "supporting_justification" not in cols:
    self.conn.execute("ALTER TABLE nodes ADD COLUMN supporting_justification INTEGER DEFAULT NULL")
...
if "text_hash" not in cols: ...
j_cols = [c[1] for c in self.conn.execute("PRAGMA table_info(justifications)").fetchall()]
if "content_hash" not in j_cols: ...
```

Same idea as step 2, but for columns: each `ALTER TABLE ADD COLUMN` is guarded by `PRAGMA table_info`, so re-running is a no-op once the column exists. Note that this migration is *purely structural* — old rows simply get `''` (or NULL for `supporting_justification`) defaults.

### 4. FTS rebuild when the tokenizer changed (lines 178–186)

```python
fts_sql = self.conn.execute(
    "SELECT sql FROM sqlite_master WHERE name = 'nodes_fts'"
).fetchone()
if fts_sql and f"tokenize='{FTS_TOKENIZE}'" not in fts_sql[0]:
    self.conn.execute("DROP TABLE nodes_fts")
    self.conn.execute(FTS_CREATE)
    self.conn.execute("INSERT INTO nodes_fts (id, text) SELECT id, text FROM nodes")
    self.conn.commit()
```

The key detail (called out in the source comment): releases up to 0.59.0 used a tokenizer that kept hyphenated/underscored words as a single token, while the current default `FTS_TOKENIZE = "porter unicode61"` (line 23) splits them. Rather than looking at a version number, the code inspects the actual DDL stored in `sqlite_master` for `nodes_fts` and, if the `tokenize='porter unicode61'` substring is absent, rebuilds the virtual table by copying `id, text` from `nodes`.

Two notable properties:
- It's self-healing: an FTS table created by any older release (or accidentally re-created with the wrong tokenizer) will be fixed on the next `Storage(...)` construction.
- The FTS5 shadow tables (`nodes_fts_data` etc.) are cleaned up by `DROP TABLE nodes_fts` — FTS5 treats those as implementation details of the virtual table.

### 5. Backfill `node_tags` from `metadata_json` (lines 188–198)

```python
if "node_tags" not in pre_tables:
    for nid, meta_json in self.conn.execute(
        "SELECT id, metadata_json FROM nodes"
    ).fetchall():
        meta = json.loads(meta_json) if meta_json else {}
        for t in meta.get("access_tags", []):
            self.conn.execute(
                "INSERT OR IGNORE INTO node_tags (node_id, tag) VALUES (?, ?)",
                (nid, f"access:{t}"),
            )
    self.conn.commit()
```

Before this normalised table existed, access-control tags lived at `nodes.metadata_json -> {"access_tags": [...]}`. On the **first upgrade only** (i.e., `node_tags` was not in `pre_tables`), the code iterates every row, parses `metadata_json`, and inserts one `access:{tag}` row per tag. `INSERT OR IGNORE` means an interrupted/partial backfill can be resumed safely — it won't create duplicates because the PK is `(node_id, tag)`.

Note the prefix: `access:` distinguishes access-control tags from regular `tags` (see line ~312 in `save()`, which writes metadata `tags` without any prefix and `access_tags` with the prefix).

### 6. Backfill `node_sources` from `nodes` columns + `metadata_json` (lines 199–221)

```python
if "node_sources" not in pre_tables:
    for nid, source, source_url, source_hash, meta_json in self.conn.execute(
        "SELECT id, source, source_url, source_hash, metadata_json FROM nodes"
    ).fetchall():
        if not source:
            continue
        meta = json.loads(meta_json) if meta_json else {}
        self.conn.execute(
            "INSERT INTO node_sources "
            "(node_id, source_type, source_ref, source_url, source_hash, pinned_sha, pinned_lines) "
            "VALUES (?, ?, ?, ?, ?, ?, ?)",
            (
                nid,
                meta.get("source_type", ""),
                source,
                source_url or "",
                source_hash or "",
                meta.get("pinned_sha", ""),
                meta.get("pinned_lines", ""),
            ),
        )
    self.conn.commit()
```

Here `metadata_json` is only the **supplementary** source — the primary fields (`source`, `source_url`, `source_hash`) were already first-class columns on `nodes`. The migration stitches them together with three `metadata_json` extras (`source_type`, `pinned_sha`, `pinned_lines`) to produce one row per source-bearing node. Nodes without a `source` are skipped.

Unlike `node_tags`, this backfill has **no uniqueness guard**: `node_sources` has `rowid INTEGER PRIMARY KEY AUTOINCREMENT` and only a non-unique index (`idx_node_sources_node`), so re-running the block on the same data would create duplicates. It is safe only because the `pre_tables` snapshot prevents re-running. (This is also why `save()` at line ~330 uses a `written_sources` set to avoid duplicating external source rows when it rewrites the network.)

### 7. Seed `network_meta` for brand-new files (lines 223–235)

```python
if self._is_new:
    now = datetime.now(timezone.utc).isoformat(timespec="seconds")
    project_name = self._project_name or self.db_path.stem
    for key, val in [
        ("schema_version", SCHEMA_VERSION),
        ("project_name", project_name),
        ("created_at", now),
        ("updated_at", now),
    ]:
        self.conn.execute(
            "INSERT OR IGNORE INTO network_meta (key, value) VALUES (?, ?)",
            (key, val),
        )
```

`schema_version` is *written* here (and in `save()` at line 360 via `meta.setdefault`), but `_init_schema` never *reads* it to gate a migration — the checks in steps 3–6 are structural.

## Coexistence with `save()`

`_init_schema` is the migration path only. In steady state, `Storage.save()` (line ~237) drops and re-creates `nodes_fts` on every save:

```python
self.conn.execute("DROP TABLE IF EXISTS nodes_fts")
self.conn.execute(FTS_CREATE)
...
self.conn.execute("INSERT INTO nodes_fts (id, text) VALUES (?, ?)", (node.id, node.text))
```

and rebuilds `node_tags` / `node_sources` from the in-memory `Network` (preserving any externally-added rows via the `ext_tags` / `ext_sources` snapshots). So the FTS is fully rebuilt on every save, and the normalized tables are fully rebuilt whenever a `Network` is persisted. `_init_schema`'s backfills only need to run once — on the migration that introduces the table.

## What the observations do **not** show

- **No tests.** `search_migration_tests` returned zero results, so there is no visible test coverage for `_init_schema` backfills of `metadata_json` or the FTS tokenizer upgrade path.
- **No migration version gate.** `SCHEMA_VERSION` from `reasons/metadata.py` is written but never compared in `_init_schema`; it's unclear whether anything else reads it to decide behaviour.
- **No `reasons migrate`-style command** in the diff — migration is implicit on `Storage` construction only.
- The exact value of `FTS_TOKENIZE` before 0.59.0 is referenced only via a comment, not code.

## Topics to Explore

- [file] `reasons/storage.py` — `_init_schema` (158), `save` (238), and `load` (~365) collectively define the whole read/write/migration contract for the SQLite store
- [function] `reasons/storage.py:Storage.save` — Shows how `nodes_fts`, `node_tags`, and `node_sources` are re-materialised from a `Network` every save, including the `ext_tags`/`ext_sources` preservation trick
- [file] `reasons/metadata.py` — Defines `SCHEMA_VERSION` and `build_meta`, which appear in `network_meta` but are not consulted by `_init_schema`
- [general] `fts-tokenizer-upgrade-0.59.0-to-porter-unicode61` — Investigate what tokenizer was used before 0.59.0, why hyphens stayed glued, and how the DDL-string comparison detects it
- [general] `migration-safety-testing` — There is no visible test covering `_init_schema` backfills; designing tests for pre-0.59.0 databases would validate the `pre_tables`-based trigger logic

## Beliefs

- `_init_schema-probes-tables-before-creating-them` — `_init_schema` snapshots existing tables via `sqlite_master` at line 160 before `executescript(SCHEMA)` so it can distinguish fresh creation from migration.
- `node_tags-backfill-requires-node_tags-absent-from-pre_tables` — The `metadata_json.access_tags` → `node_tags` backfill (lines 190–197) runs only when `node_tags` was not in `pre_tables`, i.e. only on the first upgrade that introduces that table.
- `node_sources-backfill-requires-node_sources-absent-from-pre_tables` — The `nodes` columns + `metadata_json` → `node_sources` backfill (lines 199–220) similarly runs only on first upgrade and has no uniqueness guard, relying on `pre_tables` to prevent duplicate rows.
- `nodes_fts-rebuild-requires-tokenizer-mismatch` — `_init_schema` drops and rebuilds `nodes_fts` only when the stored DDL in `sqlite_master` lacks `tokenize='porter unicode61'` (lines 178–186).
- `schema_version-is-tracked-not-enforced` — `network_meta.schema_version` is written but never read by `_init_schema`; migrations are decided by structural probes (`PRAGMA table_info`, table presence, FTS DDL), not version comparison.
- `save-produces-fresh-nodes_fts` — `Storage.save` drops and re-creates `nodes_fts` on every call, so FTS content is always a direct mirror of `Network.nodes`, not an append-only index.
