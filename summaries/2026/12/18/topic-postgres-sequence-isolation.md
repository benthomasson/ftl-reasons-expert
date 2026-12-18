---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Explore whether production code or DB constraints rely on shared sequence behavior even if tests do not assert on it.

## Assessment

Based on the observations, there is **no clear evidence that production code or database constraints rely on a shared sequence** across tables, domains, or storage backends.

The only sequence-like mechanisms shown are **per-table surrogate keys**:

- SQLite `AUTOINCREMENT` on `justifications.rowid`, `propagation_log.rowid`, and `node_sources.rowid` in `reasons/storage.py:43-66`.
- PostgreSQL `SERIAL` on `rms_justifications.id` and `rms_propagation_log.id` in `reasons/pg.py:41-62`.

Those are not shared sequences. SQLite `AUTOINCREMENT` is per table, and PostgreSQL `SERIAL` creates a sequence owned by a single column. The observed schema does **not** define a single sequence reused by multiple tables.

The relational constraints that are visible also do **not** depend on generated sequence values:

- SQLite `justifications.node_id` references `nodes(id)` in `reasons/storage.py:43-47`.
- PostgreSQL `rms_justifications` references `rms_nodes(id, domain_id)` in `reasons/pg.py:47-49`.
- `rms_nodes`, `rms_nogoods`, and `rms_network_meta` use text/composite primary keys, not generated IDs: `reasons/pg.py:23-38`, `52-58`, `70-74`.

So, in the visible code, generated sequence values appear to be surrogate storage details, not shared identity or ordering contracts.

## Evidence from the schema

### SQLite: per-table rowid sequences

In `reasons/storage.py`:

- `nodes.id` is `TEXT PRIMARY KEY` at line 26.
- `justifications.rowid` is `INTEGER PRIMARY KEY AUTOINCREMENT` at line 44.
- `nogoods.id` is `TEXT PRIMARY KEY` at line 54.
- `propagation_log.rowid` is `INTEGER PRIMARY KEY AUTOINCREMENT` at line 66.
- `node_sources.rowid` is `INTEGER PRIMARY KEY AUTOINCREMENT` later in the schema.

This means `justifications`, `propagation_log`, and `node_sources` each have their own implicit SQLite rowid allocation. There is no shared SQLite sequence across them.

Additionally, `Storage.save()` in `reasons/storage.py` deletes and rewrites tables:

- `DELETE FROM justifications`
- `DELETE FROM propagation_log`
- later reinserts justifications and log entries

That means SQLite rowid values are **regenerated on save**. Any production code that required rowid stability across saves would be relying on behavior this code does not preserve. The observations do not show such reliance, but `Storage.load()` and other SELECT statements are not fully included, so this should be verified.

### PostgreSQL: per-column SERIAL sequences

In `reasons/pg.py`:

- `rms_justifications.id SERIAL PRIMARY KEY` at line 42.
- `rms_propagation_log.id SERIAL PRIMARY KEY` at line 62.
- `rms_justifications` has a composite foreign key to `rms_nodes(id, domain_id)` at line 49.

Again, these are separate serial sequences. Nothing indicates a shared sequence such as `nextval('shared_seq')`.

The visible production insert path `_add_node_raw()` inserts into `rms_justifications` without `RETURNING id`:

```python
INSERT INTO rms_justifications (node_id, domain_id, type,
antecedents, outlist, label)
VALUES (%s, %s, %s, %s, %s, %s)
```

So the generated justification ID does not appear to be consumed by that path. The search for `lastrowid`, `RETURNING`, `next_id`, `justification_id`, etc. also does not show visible production reads of generated DB sequence values, although the search results are truncated.

## Test coverage gap

The observed tests do not assert sequence values:

- `tests/test_nogood_id.py` focuses on content-derived IDs like `nogood-a-b` and duplicate suffixes like `nogood-a-b-2`.
- `tests/test_storage.py` checks save/load round trips, propagation behavior, nogood persistence, and log presence, but not `rowid` or `SERIAL` values.

Therefore, if production code relied on generated sequence values, the visible tests would likely miss it.

## What remains uncertain

The observations are insufficient to make a complete negative claim because several areas are not shown:

- `Storage.load()` and all SELECT statements in `reasons/storage.py` after line 300. If any query uses `ORDER BY rowid` or assumes row insertion order, that is an implicit sequence/order dependency.
- PostgreSQL query methods beyond the first 300 lines of `reasons/pg.py`. These may use `RETURNING id`, `ORDER BY id`, or assume per-domain serial continuity.
- Migration or backfill code that may read or preserve rowids.
- Tests for PostgreSQL sequence behavior across domains.

The main possible hidden dependency is **ordering**, not shared identity: e.g. `propagation_log` is cleared and reinserted in memory order, and a loader could implicitly rely on `ORDER BY rowid` to reconstruct that order. That is not a shared sequence, but it is sequence/order behavior worth checking.

## Topics to Explore

- [function] `reasons/storage.py:Storage.load` — Check whether SELECTs use `ORDER BY rowid` or rely on insertion order for justifications, propagation logs, or sources.
- [file] `reasons/pg.py` — Inspect queries after line 300 for `RETURNING id`, `ORDER BY id`, and assumptions that `SERIAL` values are contiguous or domain-local.
- [file] `tests/test_pg.py` — Determine whether PostgreSQL tests assert generated IDs, order, or cross-domain sequence behavior.
- [file] `reasons/storage.py` — Review `save()` and `_init_schema()` for rowid-dependent migration, FTS rebuild, or log-ordering assumptions.
- [general] `sqlite-autoincrement-vs-postgresql-serial` — Understand the exact sequence semantics used by these schemas and whether any code treats them as shared or stable identifiers.

## Beliefs

- `sqlite-autoincrement-sequences-are-per-table` — `justifications`, `propagation_log`, and `node_sources` each use independent SQLite `AUTOINCREMENT` rowids.
- `postgres-serial-sequences-are-per-column` — `rms_justifications.id` and `rms_propagation_log.id` each use their own PostgreSQL `SERIAL` sequence.
- `foreign-keys-use-content-or-composite-keys` — Visible foreign keys reference `nodes(id)` or `rms_nodes(id, domain_id)`, not generated sequence IDs.
- `storage-save-regenerates-sqlite-rowids` — `Storage.save()` deletes and reinserts justifications and propagation logs, so SQLite rowid values are not stable across saves.
- `tests-do-not-assert-generated-sequence-values` — The observed storage and nogood-ID tests assert round-trip behavior and content-based IDs, not rowid or `SERIAL` values.
