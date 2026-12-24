---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Why `cmd_mark_duplicate` bypasses `_backend_kwargs` while `cmd_mark_superseded` (its sibling) does too, and what that means if PG support is ever added.

# Why the dedup pair bypasses `_backend_kwargs` — and what it costs later

## First, a correction to the premise

The question's framing suggests an asymmetry between the siblings, but there isn't one. **Both** commands bypass `_backend_kwargs`:

- `cmd_mark_duplicate` (`reasons/cli.py:155`) calls `api.mark_duplicate(` at `:160`
- `cmd_mark_superseded` (`reasons/cli.py:177`) calls `api.mark_superseded(` at `:182`

You can see the dead zone in the `_backend_kwargs` usage map: call sites run through `reasons/cli.py:141` (`api.retract_node(..., **_backend_kwargs(args))`) and then jump straight to `:361` (`api.assert_node(..., **_backend_kwargs(args))`). Both dedup handlers sit in that gap.

So the real question isn't "why does one sibling differ" — they're lockstep twins (adjacent definitions at 155/177, adjacent registrations at 4376/4377, adjacent API definitions at `reasons/api.py:1312`/`:1353`, mirrored test suites in `tests/test_deduplication.py`). The question is why this *pair* differs from the ~30 other handlers in the observed range that route through `_backend_kwargs`.

## The cause: dedup is SQLite-only at every layer below the CLI

`_backend_kwargs` isn't neutral plumbing — it's the **backend selector**. Per `TestBackendKwargs` in `tests/test_pg_dispatch.py`:

- No `--pg`, no env vars → `{"db_path": args.db}`
- `--pg` + `--domain-id` (or `REASONS_PG_CONNINFO` + `REASONS_PROJECT_ID`) → `{"pg_conninfo": ..., "domain_id": ...}` — note, **no `db_path` at all**
- `--pg` without a domain id → `SystemExit`

Routing the dedup commands through it *today* would be actively wrong: in PG mode it emits kwargs the API functions don't accept and withholds `db_path`. The bypass is consistent with the layers below:

1. **API layer**: every call to `api.mark_duplicate`/`api.mark_superseded` in `tests/test_deduplication.py` passes `db_path=str(db)` (`:17`, `:40`, `:70`, `:92`, …) — these functions are SQLite-only.
2. **PG layer**: `reasons/pg.py`'s `PgApi` class (`retract_node` :357, `assert_node` :402, `challenge` :576, `defend` :582, `hash_sources` :798, `lookup` :940, `list_negative` :1082, …) defines **no** `mark_duplicate` or `mark_superseded`. The repo-wide reference maps (18 and 17 matches) contain zero hits in `reasons/pg.py`.

This codebase maintains a tight three-way correspondence: handler uses `_backend_kwargs` ⟺ API function accepts `pg_conninfo`/`domain_id` and routes through `_pg_dispatch` ⟺ `PgApi` has a same-named method (the dispatch tests mock `PgApi` and assert e.g. `mock_pg.show_node.assert_called_once_with(node_id="a")`). The dedup feature was built with only the SQLite leg of that tripod; the CLI bypass is the top-of-stack symptom.

What makes the omission conspicuous is the neighborhood: dedup is semantically adjacent to retract/assert, and its file-neighbors at `:141` and `:361` both route correctly.

## The repo has a lifecycle for this — and the dedup pair skipped a stage

`tests/test_pg_dispatch.py` documents a migration pattern:

1. **SQLite-only, guarded**: the handler calls `_require_sqlite(args, "cmd")`, which raises `SystemExit` when `--pg` or `REASONS_PG_CONNINFO` is set (`TestRequireSqlite`). Fails loudly.
2. **PG-enabled**: guard removed, `**_backend_kwargs(args)` added, `_pg_dispatch` branch added in `api.py`, method added to `PgApi`. The test file memorializes these migrations with classes literally named `TestImportCliNoLongerBlocked` and `TestMaintenanceCliNoLongerBlocked`.

The dedup pair appears to be in *neither* state: the grep rules out `_backend_kwargs`, and nothing in the observations shows a `_require_sqlite` call in their bodies. If the guard is absent, these commands don't *refuse* PG mode — they **ignore** it.

## What it means if PG support is added

**The CLI change is trivial; everything else isn't.**

1. **`PgApi` needs real methods, not stubs.** The tests exercise cascade behavior (`test_mark_duplicate_with_cascade` at `tests/test_deduplication.py:53`, `test_mark_superseded_with_cascade` at `:80`), so this isn't a single-row status flip — dependents are affected and truth values recompute. `PgApi` implements propagation in SQL (`_cascade_depth_pg` at `reasons/pg.py:559`, `_collect_what_if_results` at `:529`), and it's tenant-scoped (`__init__(self, conninfo, domain_id)` at `:104`), so a PG `mark_duplicate` needs a domain-scoped, SQL-native rewrite-and-recompute. That's the bulk of the work.
2. **`api.py` needs dispatch branches**: `mark_duplicate`/`mark_superseded` gain `pg_conninfo`/`domain_id` parameters and route through `_pg_dispatch`, mirroring `retract_node`.
3. **The CLI swap is mechanical** — replace the hardcoded SQLite call at `:160`/`:182` with `**_backend_kwargs(args)`. But note the testing blind spot: `_pg_dispatch` resolves methods by name at runtime, so a *partial* wiring (CLI + API params, no `PgApi` method) passes every existing SQLite test and only fails when someone actually passes `--pg`. New dispatch tests mocking `PgApi` (the `TestPgDispatch` pattern) are mandatory.
4. **Migrate the pair together.** They're mirrored at every layer; fixing one leaves an asymmetric CLI where `mark-superseded` honors `--pg` and `mark-duplicate` silently doesn't — the same bug class as today, just smaller.

**The interim hazard**: because `_backend_kwargs` honors env vars (`test_env_var_fallback`), a user can be in "PG mode" without typing a flag. In that session, `retract`, `assert`, `show`, `lookup` all transparently hit PostgreSQL while `mark-duplicate` writes to a local SQLite file — a silent split-brain where the belief network fragments across two backends and the dedup decision is invisible to every subsequent PG query. Until PG support lands, the cheap defensive fix is the `hash-sources` precedent: `_require_sqlite(args, "mark-duplicate")` guards, so the commands fail loudly instead of misroute.

## What the observations don't establish

- The full bodies of `cmd_mark_duplicate` (155–176) and `cmd_mark_superseded` (177–~200): whether they hardcode `db_path=args.db`, call `_require_sqlite`, or rely on an API default. This decides whether today's behavior under `--pg` is "silent misroute" (bad) or "loud refusal" (safe).
- The signatures of `api.mark_duplicate` (`reasons/api.py:1312`) and `api.mark_superseded` (`:1353`) — the tests imply `db_path`-only, but the parameter lists aren't shown.
- The full `_backend_kwargs` map (75 total matches reported, only ~30 shown), so the dedup pair can only be confirmed as outliers in the 142–360 range, not the whole file.

## Topics to Explore

- [function] `reasons/cli.py:cmd_mark_duplicate` — Read the full handler body (lines 155–176) to see whether it hardcodes `db_path=args.db`, calls `_require_sqlite`, or relies on an API default — this determines whether `--pg` today fails loudly or silently writes to SQLite.
- [function] `reasons/api.py:mark_duplicate` — Compare its signature and cascade implementation (line 1312) against `retract_node`'s PG dispatch branch to scope exactly what a `_pg_dispatch` route would require.
- [file] `reasons/pg.py` — Study the SQL-side propagation machinery (`retract_node` :357, `_cascade_depth_pg` :559, `_collect_what_if_results` :529) and `domain_id` scoping that a future `PgApi.mark_duplicate` must build on.
- [file] `tests/test_pg_dispatch.py` — The dispatch test conventions (`TestPgDispatch`, `TestBackendKwargs`, `TestRequireSqlite`, `*NoLongerBlocked` classes) document the repo's SQLite→PG migration lifecycle and the mock pattern for testing new dispatch branches.
- [general] `split-brain-backend-hazard` — Trace what happens in a session with `REASONS_PG_CONNINFO` set when `_backend_kwargs`-routing commands and the dedup pair are mixed: retracts land in PostgreSQL while dedup decisions land in a local SQLite file.

## Beliefs

- `pgapi-lacks-dedup-methods` — The `PgApi` class in `reasons/pg.py` defines no `mark_duplicate` or `mark_superseded` method; all references to those symbols live in `reasons/cli.py`, `reasons/api.py`, and `tests/test_deduplication.py`.
- `dedup-commands-cannot-route-to-pg` — The handlers at `reasons/cli.py:155` and `:177` call their API functions without `_backend_kwargs(args)`, so neither `--pg`/`--domain-id` nor `REASONS_PG_CONNINFO`/`REASONS_PROJECT_ID` can direct `mark-duplicate` or `mark-superseded` to PostgreSQL.
- `backend-kwargs-selects-exactly-one-backend` — `_backend_kwargs` returns either `{"db_path": args.db}` (SQLite) or `{"pg_conninfo", "domain_id"}` (PostgreSQL) — never both — and raises `SystemExit` when PG is requested without a domain id.
- `pg-dispatch-requires-pgapi-method` — `_pg_dispatch(conninfo, domain_id, method_name, **kwargs)` opens a `PgApi` context manager and invokes the same-named method with the forwarded kwargs, so PG-enabling an API function requires a matching `PgApi` method or dispatch fails at runtime.
- `env-vars-enable-pg-mode` — Setting `REASONS_PG_CONNINFO` and `REASONS_PROJECT_ID` routes `_backend_kwargs`-using commands to PostgreSQL with no CLI flags, and explicit `--pg`/`--domain-id` take precedence over the env vars.
