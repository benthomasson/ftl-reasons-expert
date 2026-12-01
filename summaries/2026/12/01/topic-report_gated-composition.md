---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: Determine whether `report_gated` needs its own `PgApi` method or inherits portability from `list_gated`.

## Short answer

No — based on the observations, `report_gated` does not need its own `PgApi` method. It appears to reuse the portability already provided by `list_gated`: `api.report_gated` fetches gated data via `list_gated(**vis, **backend)` at `reasons/api.py:4138`, and `api.list_gated` already dispatches to `PgApi.list_gated` for PostgreSQL at `reasons/api.py:3711`.

The core `report_gated` implementation in `reasons/report_gated.py:161` is a pure formatting/LLM-report function. It receives already-fetched data (`gated_data`, `retracted_premises`, `blocker_details`, counts) and has no database imports — `inspect_report_gated_imports` shows only `datetime.date`.

## Evidence

- `reasons/report_gated.py:161` defines `report_gated(...)` as a function over pre-fetched data, not a database access method.
- `reasons/api.py:4101` defines the API wrapper `report_gated`.
- `reasons/api.py:4113` imports the pure implementation as `_report_gated`.
- `reasons/api.py:4138` calls `gated_data = list_gated(**vis, **backend)`, so it delegates gated-data retrieval through the existing `list_gated` API.
- `reasons/api.py:4150` calls the pure `_report_gated(...)` function after data fetching.
- `reasons/api.py:3700-3711` defines `api.list_gated`, which dispatches to PostgreSQL with `_pg_dispatch(pg_conninfo, domain_id, "list_gated", ...)`.
- `reasons/pg.py:1258` defines `PgApi.list_gated(self, visible_to=None)`.
- `find_report_gated_usages` contains no `reasons/pg.py` match, so there is no observed `PgApi.report_gated` method.
- Tests such as `tests/test_report_gated.py:172` call `api.report_gated(db_path=db)`, while `tests/test_pg.py:378` tests `pg_api.list_gated()` — not `pg_api.report_gated()`.

Strictly speaking, `report_gated` does not “inherit” portability in an OOP sense. It composes/delegates: the API wrapper relies on `list_gated` and any other data-fetch calls being backend-portable. The report-generation layer itself stays backend-agnostic.

## Caveat

To be fully certain, inspect the full body of `reasons/api.py:4101-4160`. The observations show that `gated_data` comes from `list_gated`, but they do not show exactly how `retracted_premises` and `blocker_details` are fetched. If those fetches already go through portable API methods or existing `PgApi` methods, then no `PgApi.report_gated` is needed. If they use SQLite-specific access, the right fix would likely be portable fetchers — not a `PgApi.report_gated` method — because the report generator itself is pure.

## Topics to Explore

- [file] `reasons/api.py` — Inspect the full `report_gated` body around lines 4101–4160 to see how `retracted_premises`, `blocker_details`, and counts are fetched.
- [function] `reasons/api.py:list_gated` — Confirms the PostgreSQL dispatch path through `_pg_dispatch(..., "list_gated", ...)`.
- [function] `reasons/pg.py:list_gated` — The PostgreSQL implementation that `report_gated` indirectly reuses for gated data.
- [function] `reasons/report_gated.py:report_gated` — Pure report-generation function with no database imports.
- [general] `report-gated-pg-coverage` — Check whether every data source needed by `api.report_gated` has a portable API path or `PgApi` method.

## Beliefs

- `report-gated-is-backend-agnostic` — `reasons/report_gated.py:report_gated` receives pre-fetched data and imports only `datetime.date`, so it contains no DB backend logic.
- `api-report-gated-uses-list-gated-for-gated-data` — `reasons/api.py:4138` calls `list_gated(**vis, **backend)` to obtain `gated_data`.
- `list-gated-dispatches-to-pgapi-list-gated` — `reasons/api.py:3711` calls `_pg_dispatch(..., "list_gated", ...)`, and `reasons/pg.py:1258` defines that method.
- `pgapi-has-no-report-gated-method` — No `report_gated` usage appears in `reasons/pg.py`; `PgApi` exposes `list_gated` but not `report_gated`.
- `report-gated-pg-portability-depends-on-other-fetchers` — Full PostgreSQL support also requires the fetches for `retracted_premises` and `blocker_details` in `api.report_gated` to be backend-portable.
