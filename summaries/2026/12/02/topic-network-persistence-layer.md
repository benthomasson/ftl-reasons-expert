---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: Search the repo for `to_dict`/`from_dict`/`load_network`/`save_network`/`psycopg` usage; `Network` itself has no persistence API, and the `pg` optional dependency in `pyproject.toml` implies a separate module owns this

# Persistence Ownership: What the Search Actually Tells Us

## TL;DR

The repo's `Network` class (`reasons/network.py`) is a pure in-memory dependency graph — it exposes **no** `to_dict`, `from_dict`, `save_network`, or `load_network` methods. Persistence is delegated to **two sibling modules**: `reasons/storage.py` (SQLite) and `reasons/pg.py` (PostgreSQL), the latter being the sole reason `psycopg` appears in `pyproject.toml`. A third entry point, `reasons/hf.py:download_network`, provides remote JSON fetch which the API layer ingests, but it is not a `Network` method either.

---

## 1. The `Network` class has no persistence API

`reasons/network.py` (1002 lines, first 200 shown) defines:

- `Network.__init__` (line 21) — fields `nodes`, `nogoods`, `repos`, `log`, `meta`. All in-memory.
- `_rebuild_dependents`, `verify_dependents`, `add_node`, `retract`, `assert_node`, `_propagate`, etc.

There is **no** `to_dict`, `from_dict`, `save_network`, `load_network`, or any `*_json` method on `Network`. The module docstring (lines 1-7) frames it strictly as a TMS algorithm implementation ("Doyle's (1979) TMS algorithm…"). Its only imports are `collections.deque`, `datetime`, and the local `Node/Justification/Nogood`.

This is intentional: `Network` owns *semantics*, not *bytes on disk*.

## 2. `psycopg` usage is fully contained in `reasons/pg.py`

The pattern hits split cleanly:

| Pattern | Where it lives | Role |
|---|---|---|
| `psycopg` | `reasons/pg.py` lines 6, 16-19, 90-94, 105-107 | Sole usage site |
| `load_network` | **Nowhere real** — substring of `download_network` (hf.py) and `_load_network` (test helper) | False positives |
| `to_dict`/`from_dict`/`save_network` | **Zero hits** | `Network` has no serialization |

In `reasons/pg.py`:

- Line 6 docstring: `Requires psycopg v3: pip install 'psycopg[binary]>=3.1'`
- Lines 14-17: `import psycopg` / `from psycopg.rows import dict_row`, wrapped in `try/except ImportError` that sets `psycopg = None` (line 19) — this is the "soft dependency" pattern.
- Lines 90-94: `_require_psycopg()` raises `ImportError("psycopg is required for PostgreSQL support. Install it with: pip install 'psycopg[binary]>=3.1'")`.
- Lines 105-107: `PgApi.__init__` calls `_require_psycopg()` before opening the connection via `psycopg.connect(conninfo, autocommit=False)`.

The `PgApi` docstring (lines 100-103) is the design contract: **"Each method executes as a SQL transaction. No in-memory Network object."** There is no whole-network load/save because the model is per-operation transactions — that is a deliberate architectural difference from `Storage`.

## 3. `reasons/storage.py` is the SQLite owner

`reasons/storage.py` (482 lines, first 200 shown) is where the *other* persistence backend lives:

- Module docstring: **"SQLite persistence for the dependency network."**
- Lines 11-14 import `Network`, `Node`, `Justification`, `Nogood`, `SCHEMA_VERSION`, `build_meta` — i.e. it depends on `Network`, not the other way around. This is the correct direction for a repository layer.
- `SCHEMA` (lines 17-85) defines `nodes`, `justifications`, `nogoods`, `repos`, `propagation_log`, `network_meta`, plus `nodes_fts` (FTS5) and `node_tags`/`node_sources`.
- `class Storage` (line 118) — `__init__` opens `sqlite3.connect`, applies WAL, runs `_init_schema()` with migrations.

**Caveat (insufficient data):** Only lines 0-200 of 482 were returned. So we can't rule out `Storage.load()`/`Storage.dump()`-style methods further down — but the file's role is unambiguous: `Storage` is what turns a `Network` into bytes and back. The name `_load_network` in `tests/test_roundtrip.py:19` is a test-local helper, not an API.

## 4. `download_network` is an import path, not a `Network` method

`reasons/hf.py:57` defines `download_network(repo_id, token=None) -> str` — it returns a JSON *string*. It's consumed in `reasons/api.py:2383-2385`:

```python
from .hf import download_network
...
json_str = download_network(repo_id, token=token)
```

The tests in `tests/test_import_hf.py` (`_parse_repo_id`, `_resolve_token`, URL handling, token forwarding) confirm this is a **remote fetch/transport** layer, not a `Network` serializer. Round-tripping back to a `Network` happens in `api.py` (see `import_json` used in `tests/test_pg_dispatch.py`), not on `Network`.

## 5. The `pg` optional dependency in `pyproject.toml` is the packaging mirror

```toml
[project.optional-dependencies]
pg      = ["psycopg[binary]>=3.1"]
test-pg = ["psycopg[binary]>=3.1", "pytest", "pytest-cov"]
```

The base `dependencies = []` line is empty — so `psycopg` is **never** installed for users who don't opt in. The `try/except ImportError` in `pg.py` (lines 14-19) plus the explicit `_require_psycopg()` message are exactly what makes that optional dependency safe.

## 6. Dispatch layer confirms the separation

`tests/test_pg_dispatch.py` shows the routing seam:

- `reasons.api._pg_dispatch` (imported at test line 12) instantiates `reasons.pg.PgApi` (patched in `test_dispatch_calls_pgapi_method`) and calls a method by name.
- `reasons.cli._backend_kwargs` (imported at test line 16) resolves CLI/env precedence into either `{"db_path": ...}` (SQLite) or `{"pg_conninfo": ..., "domain_id": ...}` (PostgreSQL).
- `_require_sqlite` blocks SQLite-only commands when `REASONS_PG_CONNINFO` is set.

So the routing is: **CLI/API → (Storage | PgApi)**, with `Network` never in the persistence path.

---

## What the observations *don't* prove

1. **Full absence of `load`/`save` in `Storage`** — only 200/482 lines were shown. The class likely has a `load() -> Network` and `save(net) -> None` further down; the file is too small to hold only schema.
2. **Full `PgApi` surface** — 200/3736 lines returned. We saw `init_db` and `_add_node_raw`; the read/export side (e.g. `export_network`, which the dispatch tests exercise) wasn't shown.
3. **Whether `api.py` owns a whole-network `export_network`/`import_json`** — the tests prove they exist, but not the exact call chain.

Treat "`Network` has no persistence API" as **firmly established** (the class body/imports are visible and clean); treat "`storage.py`/`pg.py` provide load/save" as a **strong inference** pending the remaining lines.

---

## Topics to Explore

- [file] `reasons/storage.py` — Read lines 200-482 to find the `load()`/`save()` (or equivalent) methods and confirm the `Network ↔ SQLite` round-trip contract.
- [function] `reasons/pg.py:PgApi` — Skim the full `PgApi` method list (37 methods' worth) to see the read/export API that complements the write-only `_add_node_raw`.
- [function] `reasons/api.py:_pg_dispatch` — The routing seam that decides `Storage` vs `PgApi`; trace how `export_network`, `import_json`, and operator commands fan out.
- [file] `tests/test_roundtrip.py` — The `_load_network` helper and round-trip assertions define the actual persistence contract that `Network` consumers rely on.
- [general] `hf-import-flow` — Follow `reasons/hf.py:download_network` → `reasons/api.py:import_json` to see how a remote JSON string becomes a `Network`.

---

## Beliefs

- `network-has-no-persistence-api` — The `Network` class in `reasons/network.py` defines `nodes`, `nogoods`, `repos`, `log`, and `meta` but no `to_dict`, `from_dict`, `save_network`, or `load_network` methods.
- `storage-owns-sqlite-persistence` — `reasons/storage.py` imports `Network` (line 12) and defines `Storage`, which owns the SQLite `SCHEMA` and migrations; dependency flows from storage → network, never the reverse.
- `pg-requires-psycopg-v3` — `reasons/pg.py:105` invokes `_require_psycopg()`, which raises `ImportError` when the module-level `psycopg` fallback is `None` (lines 14-19, 90-94).
- `pg-dependency-is-optional` — `pyproject.toml` declares `psycopg[binary]>=3.1` only under `optional-dependencies.pg` and `optional-dependencies.test-pg`; base `dependencies = []` never pulls it.
- `pg-api-is-transactional-per-operation` — `reasons/pg.py:PgApi` docstring (lines 100-103) specifies "Each method executes as a SQL transaction. No in-memory Network object," so `PgApi` intentionally has no whole-network load/save.
- `download-network-is-hf-transport` — `reasons/hf.py:download_network` returns a JSON `str` consumed by `reasons/api.py:2383-2385`; it is a remote fetch helper, not a `Network` method.
