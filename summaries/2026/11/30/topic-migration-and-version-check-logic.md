---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Topic: Search for comparisons, branching, or migration dispatch keyed on schema version outside `metadata.py`.

## Search Results: Schema-Version Branching Outside `metadata.py`

### Short answer

**No schema-version-keyed comparison, branching, or migration dispatch exists outside `metadata.py`.** The `SCHEMA_VERSION` constant is effectively **write-only** at the call sites outside `metadata.py`. Every migration in the codebase is *structural* (table/column existence probes), not *version-keyed*.

### What `SCHEMA_VERSION` is actually used for outside `metadata.py`

The constant is either **imported** or **written**, never **read and compared**:

| File:line | Usage | Classification |
|---|---|---|
| `reasons/storage.py:13` | `from .metadata import SCHEMA_VERSION, build_meta` | import |
| `reasons/storage.py:195` | `("schema_version", SCHEMA_VERSION)` in `_init_schema` | write (seed `network_meta`) |
| `reasons/storage.py:326` | `meta.setdefault("schema_version", SCHEMA_VERSION)` in `save()` | write (stamp before persisting) |
| `reasons/pg.py:129` | `from .metadata import SCHEMA_VERSION` (inside `init_db`) | import |
| `reasons/pg.py:151` | `("schema_version", SCHEMA_VERSION)` in `init_db` | write (seed `rms_network_meta`) |
| `reasons/export_card.py:68` | `f'schema_version: "{meta["schema_version"]}"'` | serialize (read from dict, write to YAML) |
| `reasons/export_markdown.py:25` | `f'schema_version: "{meta["schema_version"]}"'` | serialize (read from dict, write to YAML) |
| `reasons/network.py:25` | `# schema_version, project_name, etc.` | comment only |

None of these are `if schema_version == ...` or `if schema_version < ...` or `match schema_version:`. The value flows in one direction: constant → metadata dict → serialized output / DB row.

### The three `for key in ("schema_version", ...)` sites are key-walkers, not dispatch

At `reasons/import_beliefs.py:183`, `reasons/pg.py:2250`, `reasons/pg.py:2398`, and `reasons/api.py:2199`, the code iterates over a small key tuple rather than evaluating the *value*:

```python
for key in ("schema_version", "project_name", "created_at"):
    ...
```

This is the shape of a whitelist/blacklist loop (e.g. "copy these meta keys", "preserve these keys on re-save"). The `schema_version` text is just one of several keys being copied or preserved — the loop **does not compare versions** and will keep working if `SCHEMA_VERSION` changes to "2.0", because the semantics are "move this key along," not "decide based on this value." I couldn't see the bodies of these loops beyond the header line, so I can't confirm the branch bodies — but nothing in the snippets indicates value-based branching. (This is a gap in the observations.)

### The migration logic in `storage.py` is structural, not version-keyed

`reasons/storage.py:136-182` is the closest thing to schema migration dispatch in the codebase, and it explicitly keys on **table existence** and **column existence**, not on `schema_version`:

```python
# storage.py:136
# Check which tables exist before SCHEMA creates them (for migration)
pre_tables = set(r[0] for r in self.conn.execute(
    "SELECT name FROM sqlite_master WHERE type='table'"
).fetchall())
self.conn.executescript(SCHEMA)

# storage.py:141  – column-existence probes on `nodes`
cols = [c[1] for c in self.conn.execute("PRAGMA table_info(nodes)").fetchall()]
if "source_url" not in cols:
    self.conn.execute("ALTER TABLE nodes ADD COLUMN source_url TEXT DEFAULT ''")
for col in ("created_at", "updated_at", "reviewed_at", "verified_at", "retracted_at"):
    if col not in cols:
        self.conn.execute(f"ALTER TABLE nodes ADD COLUMN {col} TEXT DEFAULT ''")
if "supporting_justification" not in cols:
    ...
if "text_hash" not in cols:
    ...

# storage.py:154  – column probe on `justifications`
j_cols = [c[1] for c in self.conn.execute("PRAGMA table_info(justifications)").fetchall()]
if "content_hash" not in j_cols:
    ...

# storage.py:159, 169  – table-existence probes on node_tags / node_sources
if "node_tags" not in pre_tables:
    ...
if "node_sources" not in pre_tables:
    ...
```

The "version" the migrator uses is *the current set of columns*, i.e. the physical shape of the table — **not** the value in `network_meta['schema_version']`. The header comment at line 136 confirms this intent.

`Storage.load()` (`storage.py:355-420`) uses the same trick for reads:

```python
has_source_url    = "source_url"    in cols
has_timestamps    = "created_at"    in cols
has_supporting    = "supporting_justification" in cols
has_text_hash     = "text_hash"     in cols
...
has_content_hash  = "content_hash" in j_cols
```

…and then composes one of four `SELECT` statements based on those booleans. This is branching on **shape**, not on `schema_version`.

### The PostgreSQL path mirrors the same structural approach

`reasons/pg.py:124-190` (`PgApi.init_db`) uses `information_schema.columns` probes rather than reading `schema_version`:

```python
# pg.py ~137
cur.execute(
    "SELECT column_name FROM information_schema.columns "
    "WHERE table_name = 'rms_nodes' AND column_name = 'source_url'"
)
if not cur.fetchone():
    cur.execute("ALTER TABLE rms_nodes ADD COLUMN source_url TEXT DEFAULT ''")
for col in ("updated_at", "reviewed_at", "verified_at", "retracted_at"):
    ...  # same information_schema probe per column
```

Again: **structural probe → ALTER**, not **version probe → dispatch**.

### The `migrat*` hits are domain migration, not schema migration

The only `migrat*` identifiers outside `storage.py`/`pg.py` schema-init are unrelated to schema versioning:

- `reasons/api.py:1621` — `migrate_retract_to_defeaters(...)` transforms `retract_reason` string metadata into graph-native defeater nodes. The `defeater_type` is literally `"migrated-retraction"`. This is a **domain-model** migration (retraction semantics), not a storage-schema migration. There is no version gate inside it — it discovers work by scanning for `retract_reason` metadata (`tests/test_migrate_defeaters.py::test_skip_no_retract_reason` and `test_skip_unsatisfied_justification` confirm the discovery criteria).
- `reasons/cli.py:285-3303` — `cmd_migrate_defeaters` + the `migrate-defeaters` subparser. CLI surface for the above; explicitly rejects `--pg` at line 287 (`migrate-defeaters is not supported with --pg`).
- `reasons/storage.py:136` — the only "migration" comment, already covered: structural.

### What this means architecturally

1. **`SCHEMA_VERSION` is a stamp, not a router.** Nothing in the codebase reads it to decide how to interpret or migrate a database or exported artifact.
2. **Migrations are idempotent shape-augmentations.** `ALTER TABLE ... ADD COLUMN` gated on `PRAGMA table_info` / `information_schema.columns`. Running `Storage()("db")` twice is safe because the column probe is idempotent — as long as the code can still write the older column set.
3. **Bumping `SCHEMA_VERSION` to "2.0" today would not change behavior.** Old DBs won't be classified as "1.0 → needs path A" and new DBs as "2.0 → needs path B". They'd all be handled by the same column-probe code. If a future schema change is *not* expressible as additive columns (e.g., a column rename or a value-semantics change), the current migrator would silently mis-handle it.
4. **`version_refs_in_reasons` returning 0** is a tooling quirk of the search — the earlier `schema_refs` pattern clearly hit `schema_version` in `reasons/*.py`. Whatever regex the second probe used for the bare word "version" didn't match the `_version` suffix; don't read that null result as evidence of absence.

### What's missing to fully confirm

I could not see the **bodies** of the three `for key in ("schema_version", ...)` loops (`api.py:2199`, `pg.py:2250`, `pg.py:2398`, `import_beliefs.py:183`). The key-tuple form strongly implies dict-key copying/preservation, but to be 100% sure there's no `if value == "1.0"` nested inside, those loop bodies should be read. All evidence so far points to "no version comparison," but that's the one code shape that could hide it.

## Topics to Explore

- [file] `reasons/storage.py:136` — `_init_schema`'s full migration block: the canonical example of shape-keyed (not version-keyed) migration in the codebase.
- [function] `reasons/api.py:migrate_retract_to_defeaters` — How domain migration discovers work and why it bypasses any version gate; contrast with schema migration.
- [file] `reasons/pg.py:124` — `PgApi.init_db`: confirm the PG path uses `information_schema.columns` probing in the same spirit as SQLite's `PRAGMA table_info`.
- [general] `schema-version-governance` — Decide whether `SCHEMA_VERSION` should become a load-time gate before it's bumped to `"2.0"`; today it's cosmetic for readers.
- [file] `reasons/import_beliefs.py:183` — Verify the `for key in ("schema_version", ...)` loop body contains no value comparison (the only plausible hiding spot for version dispatch).

## Beliefs

- `schema-version-is-write-only-outside-metadata-py` — `SCHEMA_VERSION` is imported, stamped into metadata dicts / DB rows / export frontmatter, but never read and compared outside `metadata.py`.
- `storage-migration-is-shape-keyed` — `Storage._init_schema` and `Storage.load` branch on `PRAGMA table_info(...)` column presence, not on `network_meta['schema_version']`.
- `pg-migration-is-shape-keyed` — `PgApi.init_db` probes `information_schema.columns` per column and issues `ALTER TABLE ... ADD COLUMN` conditionally, with no version-value check.
- `migrate-defeaters-is-domain-migration` — `migrate_retract_to_defeaters` migrates `retract_reason` metadata to defeater nodes; it is unrelated to storage schema version and gated on metadata presence, not version.
- `bumping-schema-version-has-no-effect-on-branching` — Raising `SCHEMA_VERSION` to `"2.0"` would change only the stored stamp and exported YAML; no reader currently routes on that value.
