---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: Understand why `node.metadata["verified_at"]` and `node.verified_at` are different persistence targets.

## Why `node.metadata["verified_at"]` and `node.verified_at` persist differently

`node.metadata["verified_at"]` and `node.verified_at` are **two independent pieces of state** in this codebase. Neither one automatically updates the other.

### 1. They live on different in-memory fields

`Node` is defined in `reasons/__init__.py:27`, and it has a dedicated attribute:

```python
verified_at: str = ""   # reasons/__init__.py:48
```

Separately, `node.metadata` is a general-purpose dictionary. Code in `reasons/check_stale.py` writes:

```python
node.metadata["verified_at"] = date.today().isoformat()
```

at lines `119`, `154`, `350`, `415`, and `463`. Those assignments mutate only the `metadata` dict. They do **not** assign to `node.verified_at`.

So at runtime these are different values:

```python
node.metadata["verified_at"]  # key inside the metadata dict
node.verified_at              # dedicated Node attribute
```

### 2. SQLite persists them to different columns

The SQLite schema in `reasons/storage.py` has both:

- `metadata_json TEXT DEFAULT '{}'`
- `verified_at TEXT DEFAULT ''`

`Storage.save()` in `reasons/storage.py` serializes the two fields independently:

```python
json.dumps(node.metadata),
...
node.verified_at,
```

around `reasons/storage.py:237-253`. It inserts `node.metadata` into `metadata_json` and `node.verified_at` into the `verified_at` column. There is no code there that does:

```python
node.metadata.get("verified_at") -> verified_at column
```

or vice versa.

`Storage.load()` also reconstructs them independently at `reasons/storage.py:410-427`:

```python
metadata=json.loads(meta_json) if meta_json else {},
...
verified_at=verified_at or "",
```

So a value stored under `metadata_json["verified_at"]` stays inside the JSON blob. It does not populate the `verified_at` column on load.

### 3. PostgreSQL has the same separation

The PostgreSQL schema in `reasons/pg.py` defines:

- `metadata JSONB DEFAULT '{}'`
- `verified_at TIMESTAMPTZ`

around `reasons/pg.py:36`.

The PostgreSQL read paths also select and return `verified_at` separately from metadata, for example at:

- `reasons/pg.py:683-692`
- `reasons/pg.py:732`
- `reasons/pg.py:1348-1376`

The provided observations do not show any PostgreSQL path that copies `metadata->>'verified_at'` into the `verified_at` column.

### 4. The API reads `node.verified_at`, not the metadata key

API serialization uses the dedicated attribute:

```python
"verified_at": node.verified_at
```

at `reasons/api.py:980` and `reasons/api.py:1937`.

API deserialization also writes the dedicated attribute:

```python
node.verified_at = ndata.get("verified_at", "")
```

at `reasons/api.py:2260` and `reasons/api.py:2304`.

Therefore, if `check_stale.py` writes only `node.metadata["verified_at"]`, API output based on `node.verified_at` will not reflect that value unless some other code explicitly synchronizes the two.

### 5. Likely architectural intent vs. observed behavior

The dedicated `verified_at` column appears to be a first-class lifecycle timestamp, alongside:

- `created_at`
- `updated_at`
- `reviewed_at`
- `verified_at`
- `retracted_at`

Those columns are defined together in SQLite at `reasons/storage.py:32` and PostgreSQL at `reasons/pg.py:36`, and they are serialized/read as dedicated fields.

`metadata`, by contrast, is a flexible JSON document used for source provenance, tags, stale-check bookkeeping, and other optional fields. For example, `reasons/storage.py` reads `node.metadata.get("access_tags", [])`, `source_type`, `pinned_sha`, and `pinned_lines`.

So the separation is consistent with an architecture where:

- `node.verified_at` is the canonical lifecycle timestamp
- `node.metadata["verified_at"]` is stale-checker bookkeeping stored in the metadata blob

But the observations also show an inconsistency: `check_stale.py` writes the metadata key without updating the dedicated attribute. No test references exist for `verified_at` in the gathered observations, and no migration/backfill copying `metadata["verified_at"]` into `node.verified_at` is shown. The code therefore allows the two values to diverge silently.

## Topics to Explore

- [file] `reasons/check_stale.py` — Inspect the full functions around lines `119`, `154`, `320`, `350`, `415`, and `463` to determine whether metadata `verified_at` is intended as per-source stale-check bookkeeping or should be the canonical node timestamp.
- [function] `reasons/storage.py:Storage.save` — Confirms that `metadata_json` and the `verified_at` column are written independently and never reconciled.
- [function] `reasons/storage.py:Storage.load` — Confirms that loaded nodes reconstruct `metadata` and `verified_at` as separate fields.
- [file] `reasons/api.py` — Review serialization/deserialization at lines `980`, `1937`, `2260`, and `2304` to see the external API contract for `verified_at`.
- [general] `verified-at-migration-or-backfill` — Search for any migration, cleanup script, or backfill that copies `metadata["verified_at"]` into `node.verified_at`; none is visible in the provided observations.

## Beliefs

- `node-verified-at-is-separate-from-metadata-verified-at` — `node.verified_at` is a dedicated `Node` attribute persisted to a dedicated `verified_at` column, while `node.metadata["verified_at"]` is persisted only inside `metadata_json`/`JSONB`.
- `check-stale-writes-only-metadata-verified-at` — `reasons/check_stale.py` assigns `verified_at` via `node.metadata[...]` at lines `119`, `154`, `350`, `415`, and `463`, not via `node.verified_at`.
- `storage-save-does-not-merge-verified-at-targets` — `Storage.save()` writes `json.dumps(node.metadata)` and `node.verified_at` independently in `reasons/storage.py:237-253`, without copying one into the other.
- `storage-load-keeps-verified-at-targets-separate` — `Storage.load()` reconstructs `metadata` from `metadata_json` and `verified_at` from the dedicated column independently at `reasons/storage.py:410-427`.
- `api-reads-dedicated-verified-at-field` — API serialization and deserialization use `node.verified_at` at `reasons/api.py:980`, `1937`, `2260`, and `2304`, not `node.metadata["verified_at"]`.
