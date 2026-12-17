---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: Investigate `Shelf.dict` and dbm backend behavior for extracting raw value bytes without unpickling.

# Investigation: `Shelf.dict` and dbm backend behavior

## TL;DR — the premise doesn't match the codebase

The observations do **not** support the existence of a `Shelf` class, a `Shelf.dict` attribute, a dbm backend, or any pickling in this repository. The investigation searches come up empty or find only unrelated coincidental matches:

| Search | Result |
|---|---|
| `locate_shelf_class` | 0 definitions found |
| `find_shelf_dict_usage` | 19 matches, **all** `unittest.mock.patch.dict(...)` in tests — no `Shelf.dict` and no `def dict` |
| `find_dbm_backend_behavior` | 67 matches, but every match is a plain `open(...)` or `urlopen(...)`; **no** `dbm`, `whichdb`, or `shelve` calls |
| `find_pickle_and_raw_value_paths` | 0 matches for `pickle.(loads\|dumps\|load\|dump)\|unpickl\|raw value\|raw bytes` |

So there is no `shelve`-style `Shelf` object whose underlying `Shelf.dict` could be reached to read raw pickled bytes. The persistence layer in this repo is **SQLite**, not dbm, and values are serialized with **JSON**, not pickle.

## What the repo actually does

### `reasons_lib/storage.py` is a shim
`reasons_lib/storage.py` (3 lines) is just:

```python
"""Backwards-compatibility shim — use ``from reasons.storage`` instead."""
from reasons.storage import *  # noqa: F401,F403
```

It re-exports everything from `reasons.storage`. The real implementation lives there.

### `reasons/storage.py` — SQLite, not dbm
`reasons/storage.py` (516 lines) implements a class `Storage` that:

- Constructor: `Storage.__init__(self, db_path, project_name="")` opens with `sqlite3.connect(str(self.db_path))` and enables WAL + foreign keys. See the `Storage.__init__` method near the top of the `Storage` class.
- Schema: `SCHEMA`, `EMBEDDINGS_SCHEMA`, and `PROPOSALS_SCHEMA` define plain SQLite tables (`nodes`, `justifications`, `nogoods`, `repos`, `propagation_log`, `network_meta`, `node_embeddings`, `proposals`, `node_tags`, `node_sources`, and an FTS5 virtual table `nodes_fts`).
- `Storage.save(self, network)` clears and rewrites tables, then inserts rows. Structured fields are serialized with **`json.dumps`** — e.g. `json.dumps(node.metadata)`, `json.dumps(j.antecedents)`, `json.dumps(j.outlist)`, `json.dumps(nogood.nodes)`. Vectors for embeddings are stored as `BLOB` (`vector BLOB NOT NULL`) but the save/load code path shown never touches `node_embeddings`.
- `Storage.load(self)` reconstructs a `Network` using **`json.loads`** for every structured field. There is no `pickle.loads` anywhere in the shown 500 lines.

The only "raw bytes" column in the schema is `node_embeddings.vector BLOB`, and no `pickle` is involved in storing or reading it.

### Tests confirm the SQLite contract
`tests/test_storage.py` imports `from reasons.storage import Storage` and exercises save/load round trips (`TestRoundTrip.test_premises`, `test_derived_nodes`, `test_retracted_state`, `test_nogoods_persisted`, `test_log_persisted`, `test_metadata_persisted`, `test_propagation_works_after_load`, `test_save_overwrites`). Nothing in the tests references shelve, dbm, or pickle. This is the authoritative statement of how the persistence layer is used.

## Why the "raw bytes without unpickling" question doesn't apply here

In the Python stdlib, `shelve.Shelf` wraps a dbm file and pickles values. `Shelf.dict` is the underlying dbm mapping whose values are the pickled bytes, so reading `shelf.dict[key]` gives you the raw pickle without invoking `pickle.loads`. That is the technique the question is describing.

**None of that exists in this codebase.** The observations are sufficient to rule it out, but they are *insufficient* to answer the question as asked of this repository, because:

1. There is no `Shelf` symbol (0 definitions located).
2. There is no dbm/whichdb usage in the source tree — the `open(` matches in `reasons/derive.py`, `reasons/build_wiki.py`, `reasons/api.py`, `reasons/cli.py`, etc., are ordinary file I/O for reports and outputs, not dbm.
3. There is no `pickle` usage in the source tree (0 matches on the pickle/unpickl/raw pattern).

If you actually need to answer the stdlib question, you would look at `shelve.Shelf.__getitem__` / `Shelf.dict` in CPython's `Lib/shelve.py` — not here. To reproduce the "raw bytes" trick against *this* repo's storage you would instead query SQLite directly, e.g. `SELECT vector FROM node_embeddings WHERE node_id=? AND model=?`, because the only blob column is the embedding vector.

## Topics to Explore

- [file] `reasons/storage.py` — The full SQLite persistence implementation; confirm no `dbm`/`shelve`/`pickle` and understand the schema, FTS migration, and node_tags/node_sources sync behavior.
- [function] `reasons/storage.py:Storage.save` — Shows exactly which fields are serialized as JSON and how the tables are cleared/rewritten, which is the real analog of "how are values stored" in this repo.
- [function] `reasons/storage.py:Storage.load` — The inverse; confirms deserialization uses `json.loads` and there is no unpickling path to bypass.
- [file] `tests/test_storage.py` — The contract tests that pin down what "round trip" means for this Storage; useful if you intend to migrate to a different backend.
- [general] `python-stdlib-shelve` — If the real goal is the stdlib `Shelf.dict` raw-bytes technique, review CPython's `Lib/shelve.py` (and `dbm` backend selection) rather than this codebase.

## Beliefs

- `reasons-storage-is-sqlite` — `reasons.storage.Storage` persists state via `sqlite3.connect(...)` and SQL DDL/DML, not `shelve` or `dbm`.
- `reasons-lib-storage-is-a-shim` — `reasons_lib/storage.py` re-exports `reasons.storage` and contains no independent implementation.
- `storage-serializes-with-json-not-pickle` — `Storage.save`/`Storage.load` use `json.dumps`/`json.loads` for structured fields; no `pickle` calls exist in the source tree.
- `no-shelf-or-dbm-in-codebase` — Searches for `Shelf`, `shelve`, `dbm`, and `whichdb` return zero source matches; the only `patch.dict` hits are `unittest.mock` tests.
- `node-embeddings-vector-is-the-only-blob-column` — The schema declares `node_embeddings.vector BLOB` as the sole binary column, and it is not accessed through any pickle path.
- `storage-contract-is-tested` — `tests/test_storage.py` exercises `reasons.storage.Storage` round-trips and defines the observable persistence behavior.
