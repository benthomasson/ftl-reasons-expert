---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: The list of SQLite-only commands (via `_require_sqlite` or inline checks) reveals an incomplete PostgreSQL port; tracking which commands are still SQLite-only is the natural entry point for extending PG support.

## How the SQLite-only inventory functions as a PostgreSQL-port roadmap

### The backend selector: one knob, two targets

Every CLI command funnels through `_backend_kwargs(args)` — see `tests/test_pg_dispatch.py` lines ~60-100, which assert it returns `{"db_path": ...}` by default and `{"pg_conninfo": ..., "domain_id": ...}` when `--pg` or `REASONS_PG_CONNINFO`/`REASONS_PROJECT_ID` are set. API functions then either execute SQLite code or, for PG-configured calls, route through `_pg_dispatch(...)` to a `PgApi` method (`reasons/api.py:185`, `reasons/pg.py` — `PgApi` class starts around `reasons/pg.py:~131`).

### Two guard flavors mark commands that have not been ported

**`_require_sqlite`** — defined at `reasons/cli.py:1399` — is the canonical guard. It exits when `args.pg` or `REASONS_PG_CONNINFO` is set (tests `tests/test_pg_dispatch.py:TestRequireSqlite` confirm both paths). Every call site (22 in `cli.py`) therefore marks a command with no PG implementation. From the observations:

| Line | Command |
|---|---|
| 1198 | `check-quotes` |
| 1250 | `check-integrity` |
| 1278 | `backfill-hashes` |
| 1285 | `pin-sources` |
| 1313 | `pin-update` |
| 1330 | `pin-lines` |
| 1434 | `embed` |
| 1489 | `similar` |
| 1550 | `ask` |
| 1582 | `cluster-list` |
| 1626 | `deduplicate` |
| 1859 | `derive` |
| 1966 | `accept` |
| 2646 | `build-wiki` |
| 2688 | `review-beliefs` |
| 2851 | `review-justifications` |
| 2916 | `review-premises` |
| 3028 | `repair-premises` |
| 3114 | `propose-update` |
| 3215 | `repair-smuggled` |
| 3257 | `repair` |
| 3307 | `detect-contradictions` |

**Inline checks** are the second flavor — ad-hoc duplicates of the same logic. In the visible `cli.py` excerpt, `cmd_mark_duplicate`, `cmd_mark_superseded`, `cmd_defeat_justification`, `cmd_defeat_with_scope`, `cmd_migrate_defeaters`, and `cmd_classify_defeaters` each do `if getattr(args, "pg", None) or os.environ.get("REASONS_PG_CONNINFO"): ... sys.exit(1)`. They signal the same state ("no PgApi implementation") but bypass the helper — a refactor target in its own right.

### API-layer mirrors double-lock the gate

`reasons/api.py` raises `NotImplementedError("... not supported with PostgreSQL ...")` at lines 314, 433, 1014 (`add_tags`), 1038 (`remove_tags`), 1065 (`get_tags`), 1085 (`add_source`), 2849 (`check_quotes`), 3281/3283 (`depth`, tag filtering), 3441/3488 (`embed`), 3544 (`similar`), 3879 (unsupported filters from `lookup`), 4244 (`merge`). These are defense-in-depth: even if a CLI guard were removed, the API still blocks. Any command backed by one of these `NotImplementedError` sites requires both an API branch and a matching `PgApi` method — not just the CLI-guard removal.

### The porting recipe is already demonstrated

The "no longer blocked" test classes in `tests/test_pg_dispatch.py` — `TestHashSourcesDispatch`, `TestCheckStaleDispatch`, `TestLookupDispatch`, `TestAddRepoDispatch`, `TestListReposDispatch`, `TestListNegativeDispatch`, `TestImportJsonDispatch`, `TestImportBeliefsDispatch`, `TestImportAgentDispatch`, `TestSyncAgentDispatch` — plus the `TestMaintenanceCliNoLongerBlocked`, `TestRepoAndNegativeCliNoLongerBlocked`, and `TestImportCliNoLongerBlocked` classes are exactly the target shape for each remaining `_require_sqlite` caller: a `mock_pg` fixture, a `_pg_dispatch` assertion that the right `PgApi` method was called with the right kwargs, and the corresponding `_require_sqlite` call removed from `cli.py`. Those commands (`hash-sources`, `check-stale`, `lookup`, `add-repo`, `repos`, `list-negative`, imports) no longer appear in the `_require_sqlite` match list — a concrete before/after example of what "porting a command" looks like.

### Why this list is the natural entry point

Each `_require_sqlite` call and each inline `pg`-check in `cli.py` is one work item, and each is discoverable by a single grep. For each, the `api.py` `NotImplementedError` messages reveal whether the missing capability is only the CLI wiring (e.g., `hash-sources` already worked) or also a `PgApi` method + SQL translation (e.g., `check_quotes`, `embed`, `similar`, tags, `add_source`). Porting is therefore tri-partite: (1) add the `PgApi` method in `reasons/pg.py`, (2) add a `_pg_dispatch` branch in the corresponding `reasons/api.py` function, (3) delete the guard in `cli.py` and add a test in `tests/test_pg_dispatch.py`.

### Where the observations fall short

The `find_inline_sqlite_checks` result is truncated (`total_count: 100`, only 30 rows shown), and `read_cli` returned only lines 1-1200 of 4468. So the visible inline-check set (six defeat/maintenance commands) is likely incomplete — a full audit of `reasons/cli.py` for `getattr(args, "pg"` and `REASONS_PG_CONNINFO` literals is needed before treating the table above as exhaustive. Similarly, `find_postgres_dialect_checks` (`total_count: 216`) is truncated, so the `NotImplementedError` inventory in `reasons/api.py` is partial.

## Topics to Explore

- [file] `reasons/cli.py` — Grep the remaining 3,300 lines for `getattr(args, "pg"` and `REASONS_PG_CONNINFO` to complete the inline-check inventory that the truncated `find_inline_sqlite_checks` did not cover.
- [function] `reasons/cli.py:_require_sqlite` — The single guard (line 1399) whose call sites define the current SQLite-only surface; refactoring the six inline checks to use it would consolidate the roadmap into one grep.
- [file] `reasons/pg.py` — The `PgApi` class: check which methods already exist vs. the `NotImplementedError` sites in `reasons/api.py` to size the remaining PG work per command.
- [file] `reasons/api.py` — Grep for `NotImplementedError.*PostgreSQL` to find the exact API entry points still blocked, which often pin down *why* a CLI command still calls `_require_sqlite`.
- [general] `pg-porting-template` — Use `tests/test_pg_dispatch.py:TestHashSourcesDispatch` as the template for how a command graduates from guarded to dispatched; it demonstrates the mock-`PgApi` + `_pg_dispatch` assertion pattern.

## Beliefs

- `sqlite-only-guard-is-a-command-blocklist` — Every caller of `_require_sqlite` in `reasons/cli.py` (22 call sites, lines 1198-3307) corresponds to a CLI command that cannot run against PostgreSQL.
- `backend-kwargs-selects-backend` — `_backend_kwargs(args)` returns either `{db_path}` or `{pg_conninfo, domain_id}`, and is the single knob that determines whether an API call reaches SQLite or `_pg_dispatch`/`PgApi`.
- `api-not-implemented-mirrors-cli-guard` — `reasons/api.py` raises `NotImplementedError(... PostgreSQL ...)` at each point that mirrors a still-blocked CLI command (e.g., `check_quotes` at 2849, `embed` at 3441, `similar` at 3544, `add_tags` at 1014), providing defense-in-depth beyond the CLI guard.
- `pg-ported-commands-have-dispatch-tests` — Commands whose PG port is complete (`hash_sources`, `check_stale`, `lookup`, `add_repo`, `list_repos`, `list_negative`, imports) have explicit dispatch tests in `tests/test_pg_dispatch.py` and no `_require_sqlite` call in `cli.py`.
- `inline-pg-checks-duplicate-require-sqlite` — Six commands in `cli.py` (`mark-duplicate`, `mark-superseded`, `defeat-justification`, `defeat-with-scope`, `migrate-defeaters`, `classify-defeaters`) implement the same "no PgApi implementation" exit inline rather than through `_require_sqlite`, so a complete inventory must scan for both patterns.
