---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: How the PostgreSQL path normalizes inputs client-side vs. what the SQLite path defers to `reasons/import_agent.py`; check `tests/test_pg_dispatch.py` and `tests/test_import_agent.py`.

## Overview

The split is about **where normalization is invoked**, not different normalization rules. The shared normalization helpers live in `reasons/import_agent.py`, but the PostgreSQL path calls them from `api.py` before dispatch, while the SQLite path calls `reasons/import_agent.py` functions that normalize internally.

### PostgreSQL path: normalize before dispatch

- `api.import_agent` starts at `reasons/api.py:1996`.
- It imports the normalizers directly:
  - `_normalize_json`, `_normalize_markdown` at `reasons/api.py:2021`
  - `_normalize_nogoods_json`, `_normalize_nogoods_markdown` at `reasons/api.py:2022`
- The PostgreSQL branch normalizes input in the API process before touching the DB, e.g.:
  - `claims = _normalize_json(data, only_in)` at `reasons/api.py:2027`
- It then dispatches the already-normalized data through:
  - `_pg_dispatch(pg_conninfo, domain_id, "import_agent", ...)` at `reasons/api.py:2043`
- `_pg_dispatch` is a generic router. The tests show it simply calls the matching `PgApi` method with kwargs:
  - `tests/test_pg_dispatch.py:TestPgDispatch.test_dispatch_calls_pgapi_method`
  - `tests/test_pg_dispatch.py:TestPgDispatch.test_dispatch_passes_kwargs`
- `PgApi.import_agent` at `reasons/pg.py:2534` is explicitly documented as taking “pre-normalized claim dicts from `import_agent._normalize_*`” (`reasons/pg.py:2537`). The JSON variant at `reasons/pg.py:2667` has the same contract.

So the PostgreSQL path is **client-side normalization**: raw input is parsed/normalized in the Python API process, then `PgApi` receives normalized claim/nogood dicts and performs storage/import work transactionally.

### SQLite path: defer to `reasons/import_agent.py`

- When `api.import_agent` uses `db_path`, it calls the SQLite/import-agent implementation:
  - `_import_agent_json` at `reasons/api.py:2048` / returned at `reasons/api.py:2054`
  - `_import_agent` at `reasons/api.py:2062` / returned at `reasons/api.py:2078`
- Those functions live in `reasons/import_agent.py` and perform normalization themselves:
  - `_normalize_markdown` at `reasons/import_agent.py:95`
  - `_normalize_json` at `reasons/import_agent.py:131`
  - `import_agent` uses them at `reasons/import_agent.py:542`
  - `import_agent_json` uses them at `reasons/import_agent.py:559`
  - `sync_agent` uses them at `reasons/import_agent.py:580`
  - `sync_agent_json` uses them at `reasons/import_agent.py:597`
- The normalization comment at `reasons/import_agent.py:88-92` explains that both formats produce the same claim structure:
  - `{id, text, is_out, source, source_hash, date, metadata, raw_justifications}`
  - with unprefixed IDs and filtering already applied.

So the SQLite path does **not** pre-normalize in `api.py`; it delegates to `reasons/import_agent.py`, which parses, filters, normalizes, and then imports into the in-memory `Network`.

### What the tests confirm

`tests/test_pg_dispatch.py` mostly verifies routing/plumbing:

- `TestPgDispatch` mocks `reasons.pg.PgApi` and checks `_pg_dispatch` calls the right method and passes kwargs.
- `TestBackendKwargs` checks CLI backend selection between SQLite and PostgreSQL.
- `TestRequireSqlite` checks commands that are SQLite-only reject PG configuration.
- `TestExportMarkdownPgPath` checks `export_markdown(..., pg_conninfo=...)` through `export_network`.

The visible portion of `tests/test_pg_dispatch.py` does **not** directly test `import_agent` normalization; it imports `import_agent`, but the shown tests focus on dispatch and export.

`tests/test_import_agent.py` is the behavior suite for the SQLite/import-agent path:

- It creates a real temporary SQLite DB via `api.init_db(db_path=db_path)` in the `db` fixture.
- It calls `api.import_agent(..., db_path=db)` at `tests/test_import_agent.py:55`.
- It asserts normalization consequences such as:
  - namespace prefixing: `test_import_agent_namespaces_beliefs` at `tests/test_import_agent.py:74`
  - dependency remapping
  - stale/OUT retraction behavior
  - `only_in` filtering
  - `OUT` truth-value preservation
  - `outlist` preservation

### Caveat

The full bodies of `api.import_agent` and `PgApi.import_agent` were not provided, and only the first 200 lines of `tests/test_pg_dispatch.py` were returned. The exact markdown-vs-JSON branch inside the PostgreSQL `api.import_agent` path is therefore inferred from imports and line references, not fully visible. The remaining `test_pg_dispatch.py` lines could contain additional PG import-agent tests.

## Topics to Explore

- [file] `reasons/api.py` — Inspect the full `import_agent` and `sync_agent` bodies to confirm the exact PG vs SQLite branching and which normalizers run where.
- [function] `reasons/pg.py:PgApi.import_agent` — See how pre-normalized claims are namespaced, topologically sorted, and written transactionally.
- [file] `tests/test_pg_dispatch.py` — Read lines 201–573 for any PostgreSQL import-agent tests not included in the first 200 lines.
- [function] `reasons/import_agent.py:_normalize_json` — Compare antecedent filtering vs. outlist filtering and `only_in` behavior in the JSON normalizer.
- [general] `pg-vs-sqlite-normalization-boundary` — Trace the public API through dispatch to confirm where normalization responsibility lives for each backend.

## Beliefs

- `pg-import-agent-receives-pre-normalized-claims` — `PgApi.import_agent` and `PgApi.import_agent_json` are documented to accept claim dicts already normalized by `reasons.import_agent._normalize_*` (`reasons/pg.py:2534-2537`, `reasons/pg.py:2667`).
- `sqlite-import-agent-normalizes-in-import-agent-module` — `reasons/import_agent.py` calls `_normalize_markdown` / `_normalize_json` inside `import_agent`, `import_agent_json`, `sync_agent`, and `sync_agent_json` (`reasons/import_agent.py:542`, `559`, `580`, `597`).
- `pg-dispatch-tests-mock-pgapi` — `tests/test_pg_dispatch.py` patches `reasons.pg.PgApi` and asserts dispatch method/kwargs, so its visible tests exercise routing rather than normalization.
- `sqlite-import-agent-tests-use-real-db` — `tests/test_import_agent.py` initializes a temporary SQLite database and calls `api.import_agent(..., db_path=db)` at line 55, exercising the `reasons/import_agent.py` path end-to-end.
- `only-in-filtering-happens-during-normalization` — Both `_normalize_markdown` and `_normalize_json` apply `only_in` filtering before claim import (`reasons/import_agent.py:95-99`, `reasons/import_agent.py:131-136`).
