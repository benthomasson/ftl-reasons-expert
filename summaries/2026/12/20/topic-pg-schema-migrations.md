---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Find the `CREATE TABLE` that stores proposals or updates; check whether the timestamp columns are `timestamp` (tz-naive) or `timestamptz`, and whether defaults are set in-schema or in Python.

# Where proposals and updates live

There are two distinct answers to "the table that stores proposals or updates," and they live in **different backends**:

1. **Proposals** (pending LLM-proposed changes) — `CREATE TABLE IF NOT EXISTS proposals (` at **`reasons/storage.py:119`**, in the SQLite backend. There is **no equivalent table in the PostgreSQL backend**: the `SCHEMA` string in `reasons/pg.py` defines only `rms_nodes` (line 23), `rms_justifications` (41), `rms_nogoods` (52), `rms_propagation_log` (61), and `rms_network_meta` (70). Of the 21 `CREATE TABLE` matches, `storage.py:119` is the only one for proposals.

2. **Applied updates** — tracked not in a separate table but as lifecycle timestamp columns on the node tables: `created_at`, `updated_at`, `reviewed_at`, `verified_at`, `retracted_at` on `rms_nodes` in pg.py (and presumably on `nodes` at `storage.py:25`, though that DDL body isn't in the observations). The proposal *producer* is `reasons/propose_update.py` (`parse_update_proposals` normalizes LLM output into records with `id`, `action`, `proposed_text`, `failure_mode`, `basis`, `evidence`, `comment` — **no timestamp field in the visible code**, so any proposal timestamp must be stamped at persistence time, in the unread tail of that file or in an api.py/cli.py caller).

# Timestamp column types: timestamptz vs naive

In the Postgres backend, the node lifecycle columns are **tz-aware**:

```sql
-- reasons/pg.py, SCHEMA (rms_nodes), created_at at line 33
created_at TIMESTAMPTZ DEFAULT now(),
updated_at TIMESTAMPTZ,
reviewed_at TIMESTAMPTZ,
verified_at TIMESTAMPTZ,
retracted_at TIMESTAMPTZ,
```

⚠️ **Grep artifact warning:** the search for `timestamptz` returned 0 matches only because it was **case-sensitive** — the schema spells it uppercase `TIMESTAMPTZ`, and `init_db`'s migration loop also adds the four nullable columns via `ALTER TABLE rms_nodes ADD COLUMN {col} TIMESTAMPTZ`. There are at least nine occurrences that grep missed; don't trust that zero.

Not everything is a real timestamp type even in pg.py: `rms_propagation_log` (line 61) declares `timestamp TEXT NOT NULL` — log times are Python-formatted strings stored as text. And per `network.py:997`, those strings are stamped with **tz-naive** `datetime.now()`.

For the `proposals` table itself, **the observations are insufficient**: we have only the header line at `storage.py:119`, not the column list. Note that in SQLite the tz-naive/tz-aware distinction is really about the *string content* Python writes (`...+00:00` suffix vs. none), since SQLite has no native `timestamptz` — so the Python call sites below determine the semantics regardless of the declared type.

# Where defaults are set: Python, almost entirely

- **In-schema defaults: exactly one** — `created_at TIMESTAMPTZ DEFAULT now()` (`reasons/pg.py:33`). Nothing in `storage.py` matched the default-timestamp pattern, though that pattern would also miss SQLite idioms like `DEFAULT (datetime('now'))`, so it's weak evidence.
- **Even that one default is shadowed.** `_add_node_raw` in pg.py always computes timestamps in Python and includes them in the INSERT:

  ```python
  now_ts = datetime.now(timezone.utc)
  ts_created = created_at or now_ts.isoformat(timespec="seconds")
  ts_updated = updated_at or ts_created
  ```

  Since `created_at`/`updated_at` are always in the INSERT column list, the database-side `DEFAULT now()` never fires through this path. The effective default is Python-side.

- **Python-side stamping is pervasive**: 42 `datetime.now(...)` call sites. The dominant form is `datetime.now(timezone.utc).isoformat(timespec="seconds")` (pg.py:148 in `init_db`, network.py:96/161/196, api.py:1091/1308/1467/1601/1703 for `updated_at`, etc.). But **at least nine sites are tz-naive** `datetime.now()` — network.py:404 (nogood `discovered`), network.py:997, api.py:5132/5344, and cli.py:1897/2695/2923/3035/3123 — producing local-time strings with no offset. api.py:4685 uses a third format entirely (`strftime("%Y-%m-%dT%H:%M:%SZ")`).

# What's missing

1. The column definitions of `proposals` (`storage.py:119` onward) — names, declared types, defaults. This is the single biggest gap for the literal question.
2. `storage.py`'s other DDLs (`nodes` at :25, etc.) for the SQLite-side answer.
3. The tail of `propose_update.py` (lines ~200–332 of 332) — where parsed proposals get persisted and whether a timestamp is stamped there.
4. The caller that inserts into `proposals` — likely among api.py's many `now = ...` sites (e.g., 6070 onward) — to confirm where proposal timestamps originate.
5. A case-insensitive re-grep for `TIMESTAMPTZ` to enumerate all tz-aware columns across the full pg.py file.

## Topics to Explore

- [file] `reasons/storage.py` — The `proposals` DDL body starting at line 119 (plus `nodes` at line 25) holds the missing half of this question: column names, declared timestamp types, and any DEFAULT clauses in the SQLite backend.
- [file] `reasons/propose_update.py` — Lines ~200–332 are unread and likely contain the persistence path where parsed proposals (and their timestamps) are written.
- [function] `reasons/pg.py:_add_node_raw` — The reference pattern for Python-side timestamp stamping that shadows the schema default; compare with how api.py:1308/1467/1601/1703 write `updated_at`.
- [general] `tz-naive-stamp-audit` — The nine tz-naive `datetime.now()` sites produce local-time strings without offsets; check whether they collide with aware comparisons like the cutoff at api.py:3890.
- [general] `proposals-write-path` — Trace which module inserts into the `proposals` table to confirm where proposal timestamps are stamped and in which format.

## Beliefs

- `proposals-ddl-appears-only-in-storage-py` — Among all 21 `CREATE TABLE` matches, `proposals` appears only at `reasons/storage.py:119`; the PostgreSQL `SCHEMA` in `reasons/pg.py` defines five `rms_*` tables and no proposals table.
- `rms-nodes-lifecycle-timestamps-are-timestamptz` — All five lifecycle timestamp columns on `rms_nodes` (`created_at`, `updated_at`, `reviewed_at`, `verified_at`, `retracted_at`) are declared `TIMESTAMPTZ`, and only `created_at` has an in-schema default (`now()`).
- `node-timestamp-defaults-are-stamped-in-python` — `_add_node_raw` computes `ts_created`/`ts_updated` in Python and always includes them in its INSERT, so the schema-level `DEFAULT now()` on `rms_nodes.created_at` is never exercised through that code path.
- `nine-stamp-sites-are-tz-naive` — At least nine call sites (network.py:404/997, api.py:5132/5344, cli.py:1897/2695/2923/3035/3123) use tz-naive `datetime.now()`, producing local-time ISO strings without UTC offsets.
- `propagation-log-timestamp-is-text` — `rms_propagation_log` (`reasons/pg.py:61`) declares its `timestamp` column as `TEXT NOT NULL`, so log times are Python-formatted strings even in the PostgreSQL backend.
