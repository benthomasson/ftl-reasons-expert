---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: How Postgres JSONB round-tripping and SQLite `json.dumps`/`json.loads` might produce differing nested dict shapes for `metadata`.

## Explanation

The two backends are not storing the same representation of `metadata`.

- PostgreSQL stores `rms_nodes.metadata` as `JSONB` (`reasons/pg.py:31`).
- SQLite stores `nodes.metadata_json` as `TEXT` (`reasons/storage.py:34`), written with `json.dumps(node.metadata)` (`reasons/storage.py:282`) and read with `json.loads(meta_json)` (`reasons/storage.py:456`).

That difference matters for nested dicts because `JSONB` is a canonicalized binary JSON type, while SQLite is just preserving the text emitted by Python’s `json` module.

### PostgreSQL path

`PgApi._add_node_raw` builds metadata and inserts it into the `JSONB` column:

- `reasons/pg.py:166-187` — `_add_node_raw`
- `reasons/pg.py:185-186` — passes `json.dumps(meta)` into the `metadata` `JSONB` column

Postgres parses that JSON text into `JSONB`. `JSONB` does not preserve the original JSON text verbatim: it canonicalizes whitespace, duplicate object keys, object key order, and numeric representation. This canonicalization applies recursively, including nested dicts inside `metadata`.

On reads, psycopg may hand back a Python `dict`/`list` for a `JSONB` value rather than a raw string. The visible code anticipates both cases:

- `reasons/pg.py:356-370` — `retract_node` selects `metadata`, then only calls `json.loads(metadata)` if `isinstance(metadata, str)`
- `reasons/pg.py:380-382` — re-serializes with `json.dumps(metadata)` on update
- `reasons/pg.py:401-426` — `assert_node` has the same `isinstance(metadata, str)` guard and re-dumps with `json.dumps(metadata)`

So if Postgres returns a dict, mutation happens against the already-decoded `JSONB` structure. If it returns a string, the code decodes it first. Either way, subsequent PG writes are re-canonicalized by `JSONB`.

### SQLite path

SQLite does a Python `json` round-trip:

- `reasons/storage.py:239-289` — `save`
- `reasons/storage.py:282` — `json.dumps(node.metadata)`
- `reasons/storage.py:382-456` — `load`
- `reasons/storage.py:456` — `json.loads(meta_json) if meta_json else {}`
- `reasons/storage.py:190-207` — migration code also decodes `metadata_json` with `json.loads`

Python dicts preserve insertion order, and `json.dumps`/`json.loads` preserve that order for normal object keys. SQLite itself does not normalize the JSON; it stores whatever text `json.dumps` produced.

### How nested shapes can diverge

1. **Nested object key order**
   - Python `json.dumps` preserves dict insertion order.
   - `JSONB` canonicalizes object key order, including nested objects.
   - Therefore a nested dict like `{"b": {"z": 1, "a": 2}, "a": 3}` may serialize differently after a PG round-trip than after a SQLite round-trip.
   - Dict equality ignores order, but `json.dumps(metadata)` string comparison, export output, hashing, or snapshot comparisons will not.

2. **Duplicate keys**
   - `JSONB` removes duplicate object keys, keeping the last value.
   - SQLite stores the text from `json.dumps`; `json.loads` also takes the last duplicate on read, but `json.dumps` from a Python dict normally cannot create duplicates in the first place.
   - If metadata ever enters the system as raw JSON text rather than a Python dict, the difference matters.

3. **Numeric and whitespace canonicalization**
   - `JSONB` canonicalizes JSON formatting and numeric representation.
   - SQLite stores the exact text emitted by `json.dumps`.
   - After a PG round-trip, re-dumping the decoded value may produce different nested text than the original Python `json.dumps` output.

4. **Decoded type before handling**
   - SQLite `load` always gets a string from `metadata_json` and calls `json.loads` at `reasons/storage.py:456`.
   - PG may return a dict/list directly from `JSONB`; the `isinstance(metadata, str)` checks in `retract_node` and `assert_node` show the code expects that.
   - Any PG code path that assumes `metadata` is a string and calls `json.loads(metadata)` unguarded would fail on a decoded dict. Any SQLite path that assumes a dict without decoding would also fail.

5. **Non-standard JSON values**
   - Python `json.dumps` defaults to `allow_nan=True`, so SQLite can store `NaN`/`Infinity` text and `json.loads` can read it back.
   - PostgreSQL `JSONB` rejects `NaN`/`Infinity` as invalid JSON.
   - If nested metadata contains such floats, SQLite may round-trip while PG fails.

6. **Tuple/custom object normalization**
   - Both paths call `json.dumps` on write in the visible code (`reasons/pg.py:185-186`, `reasons/storage.py:282`), so Python tuples become JSON arrays, datetimes would fail unless already strings, etc.
   - After both round-trips, tuples become lists. That is a shape change shared by both backends, not a PG-vs-SQLite difference.

### Limits of the observations

The pattern-search observations are inconsistent: they report zero matches for `JSONB|metadata` and `json.dumps|json.loads`, but the provided file snippets clearly contain those terms. The file reads are the useful evidence here.

Also, only the first 500 lines of `reasons/pg.py` are shown out of 3738 total. The full PG read/load/export path is missing, so we cannot verify every place where `metadata` is decoded or serialized. There is also no visible PG round-trip test; `tests/test_roundtrip.py` exercises SQLite `Storage` through `_load_network` (`tests/test_roundtrip.py:12-17`) and does not cover JSONB behavior.

## Topics to Explore

- [file] `reasons/pg.py` — Read the remaining PG read/show/export/load methods to see whether `metadata` is always decoded as dict/list or sometimes left as a string.
- [function] `reasons/pg.py:retract_node` — Shows the guarded `isinstance(metadata, str)` + `json.loads` handling for JSONB.
- [function] `reasons/storage.py:save` — Writes nested metadata through `json.dumps(node.metadata)` into SQLite `TEXT`.
- [general] `psycopg-jsonb-adaptation` — Determine exactly how psycopg3 adapts and loads `JSONB` values in this project’s version.
- [general] `metadata-nested-fields` — Find real nested `metadata` fields such as `example` to test key order, duplicate keys, and NaN behavior across both backends.

## Beliefs

- `postgres-metadata-column-is-jsonb` — `rms_nodes.metadata` is declared as `JSONB DEFAULT '{}'` in `reasons/pg.py:31`.
- `sqlite-metadata-column-is-text` — `nodes.metadata_json` is declared as `TEXT DEFAULT '{}'` in `reasons/storage.py:34`.
- `sqlite-save-uses-json-dumps-for-metadata` — `Storage.save` writes `json.dumps(node.metadata)` to `metadata_json` at `reasons/storage.py:282`.
- `sqlite-load-uses-json-loads-for-metadata` — `Storage.load` reads `metadata_json` and calls `json.loads(meta_json)` at `reasons/storage.py:456`.
- `postgres-retract-handles-metadata-as-str-or-dict` — `PgApi.retract_node` only calls `json.loads(metadata)` when `metadata` is a `str` at `reasons/pg.py:369-370`.
- `jsonb-canonicalization-can-reorder-nested-keys` — PostgreSQL `JSONB` does not preserve object key order, so nested metadata key order may differ from SQLite’s Python `json.dumps` order.
