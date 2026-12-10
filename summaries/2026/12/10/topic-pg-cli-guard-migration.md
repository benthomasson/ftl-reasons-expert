---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: Track the drift from six inline `args.pg` guards toward `_require_sqlite`; a new subcommand should default to `_require_sqlite` unless it needs PG, in which case it must add a `_pg_dispatch` branch downstream.

# Six Inline `args.pg` Guards → `_require_sqlite`

## The drift in one paragraph

In `reasons/cli.py`, the "refuse to run under PostgreSQL" check began life as a copy‑pasted inline guard in six early SQLite‑only commands. Later the check was extracted into a helper — `_require_sqlite(args, command_name)` at `reasons/cli.py:1399` — and every newer SQLite‑only command calls the helper. The six originals were never migrated, so today the codebase carries both patterns, plus a third one for PG‑capable commands (`_backend_kwargs` + `_pg_dispatch`).

That's the drift you're tracking: **inline → helper for the refusal check**, and **`_backend_kwargs` + downstream `_pg_dispatch` for anything that needs PG**.

## Pattern 1 — inline guard (legacy, ×6)

All of the six live inside the first ~370 lines of `reasons/cli.py`, i.e. well before `_require_sqlite` is even defined at line 1399:

| # | function | location (from `read_cli_main`) |
|---|---|---|
| 1 | `cmd_mark_duplicate` | ~line 168 |
| 2 | `cmd_mark_superseded` | ~line 193 |
| 3 | `cmd_defeat_justification` | ~line 218 |
| 4 | `cmd_defeat_with_scope` | ~line 253 |
| 5 | `cmd_migrate_defeaters` | ~line 303 |
| 6 | `cmd_classify_defeaters` | ~line 333 |

Each opens with the same shape:

```python
if getattr(args, "pg", None) or os.environ.get("REASONS_PG_CONNINFO"):
    print("Error: <cmd> is not supported with --pg ...", file=sys.stderr)
    sys.exit(1)
```

**Why `find_args_pg_guards` returned 0 matches.** The regex was `args\.pg`, but the code uses `getattr(args, "pg", None)`. That idiom exists so the guard doesn't blow up when argparse didn't attach `pg` to the namespace (a subparser without the global `--pg` flag). The behavior is identical to `args.pg`; only the syntax differs. To confirm the six, re‑run with `getattr\(args, "pg"`.

## Pattern 2 — the extracted helper (modern default)

`_require_sqlite` is defined once at `reasons/cli.py:1399` and called by 22 commands in the same file (plus tests). The list, with line numbers, is in `find_require_sqlite`:

- `check-quotes` (1198), `check-integrity` (1250), `backfill-hashes` (1278), `pin-sources` (1285), `pin-update` (1313), `pin-lines` (1330)
- `embed` (1434), `similar` (1489), `ask` (1550), `cluster-list` (1582), `deduplicate` (1626)
- `derive` (1859), `accept` (1966)
- `build-wiki` (2646), `review-beliefs` (2688), `review-justifications` (2851), `review-premises` (2916)
- `repair-premises` (3028), `propose-update` (3114), `repair-smuggled` (3215), `repair` (3257), `detect-contradictions` (3307)

The contract is pinned by `tests/test_pg_dispatch.py:82-99`:

- `test_no_pg_passes` — no `--pg` argument and no env var → returns normally
- `test_pg_set_exits` — `args.pg` set → `pytest.raises(SystemExit)`
- `test_env_pg_exits` — `REASONS_PG_CONNINFO` set → `SystemExit`

That is *exactly* the semantics of each of the six inline guards — just no longer copy‑pasted.

## Pattern 3 — PG‑capable commands (the escape hatch)

A command like `add`, `status`, `import-json`, `export-markdown`, etc., never calls `_require_sqlite`. Instead:

1. **CLI side** passes `**_backend_kwargs(args)` to the api function. `_backend_kwargs` (tests at `tests/test_pg_dispatch.py:30-72`) resolves to:
   - default → `{"db_path": args.db}`
   - `--pg` + `--domain-id` → `{"pg_conninfo": ..., "domain_id": ...}`
   - `--pg` without `--domain-id` → `SystemExit`
   - Env fallback via `REASONS_PG_CONNINFO` / `REASONS_PROJECT_ID`
   - CLI wins over env
2. **api side** branches inside `reasons/api.py`. `_pg_dispatch(pg_conninfo, domain_id, method_name, **kwargs)` is defined at `reasons/api.py:184`, and each PG‑capable api function contains a downstream call such as `return _pg_dispatch(pg_conninfo, domain_id, "init_db", ...)` (line 204) or `_pg_dispatch(pg_conninfo, domain_id, "get_status", ...)` (line 800). There are dozens of these — see the 58 matches in `find_pg_dispatch`.

**"Downstream"** in your instruction means *inside `reasons/api.py`*, not in `reasons/cli.py`. The cli wrapper stays uniform; the branch that decides "run SQL or PG" lives next to the api contract.

## The decision rule for a new subcommand

```
new subcommand
├── SQLite-only (no PgApi method exists)
│   └── top of cmd_<name>:  _require_sqlite(args, "<subcommand-name>")
└── needs PG (PgApi method exists / will be added)
    ├── cli: call api.<fn>(..., **_backend_kwargs(args))  — do NOT call _require_sqlite
    └── api: inside api.<fn>, if pg_conninfo/domain_id are present →
             return _pg_dispatch(pg_conninfo, domain_id, "<method>", **kwargs)
```

Two corollaries you should call out in review:

- **Don't copy the six inline guards.** If you're touching any of `cmd_mark_duplicate`, `cmd_mark_superseded`, `cmd_defeat_justification`, `cmd_defeat_with_scope`, `cmd_migrate_defeaters`, or `cmd_classify_defeaters`, replace the inline `if` with `_require_sqlite(args, "<name>")`. Error wording is the only thing to reconcile.
- **Don't call `_require_sqlite` in a command that later wants PG.** It terminates the process before your downstream `_pg_dispatch` branch can ever run. The existing 22 callers are effectively declaring "this command will never support PG."

## What the observations don't contain

- The **body** of `_require_sqlite` at `reasons/cli.py:1399` — only the signature is visible. Tests imply `SystemExit` on `--pg`/`REASONS_PG_CONNINFO`, but the exact stderr message and exit code aren't shown.
- **Line numbers for the six inline guards** are inferred from `read_cli_main`, not from a targeted grep. A precise `grep -n 'getattr(args, "pg"' reasons/cli.py` would pin them down and confirm the count is exactly six.
- **`hash-sources` appears only in `tests/test_pg_dispatch.py:88/93/99`**, not in any `_require_sqlite` call site and not in the six guards. Either the command lives past the 500‑line window that was read, or the test is ahead of the implementation. Worth a quick check.
- The full list of **which `api.*` functions have a `_pg_dispatch` branch** vs which are SQLite‑only isn't shown — you only see the dispatch sites (line numbers 204–1893 in `reasons/api.py`).

## Topics to Explore

- [file] `reasons/cli.py` — Confirm the six inline guards by grepping `getattr(args, "pg"` and compare them to the 22 `_require_sqlite` call sites; the drift story lives entirely in this file.
- [function] `reasons/cli.py:_require_sqlite` — Read the body at line 1399 to lock down the exact error message and exit code; the six inline guards must match it when migrated.
- [function] `reasons/api.py:_pg_dispatch` — The downstream half of the PG-capable contract; understand how `method_name` maps to `PgApi` methods so you know when a new command needs it.
- [general] `backend-parameter-plumbing` — Trace `_backend_kwargs` (~line 1399 region of `reasons/cli.py`) through to the `pg_conninfo`/`domain_id` signatures in `reasons/api.py`.
- [diff] `tests/test_pg_dispatch.py` — Serves as the executable spec for `_backend_kwargs`, `_require_sqlite`, and per-command PG dispatch; use it as the template for tests on any new subcommand.

## Beliefs

- `six-inline-guards-use-getattr` — All six legacy guards use `getattr(args, "pg", None) or os.environ.get("REASONS_PG_CONNINFO")`, which is why the `args\.pg` regex returned zero matches.
- `require-sqlite-encapsulates-inline-guard` — `_require_sqlite(args, command_name)` performs the same `--pg`/`REASONS_PG_CONNINFO` check as the six inline guards and exits via `SystemExit` when either is set.
- `new-sqlite-command-requires-require-sqlite` — Any new SQLite‑only subcommand should call `_require_sqlite(args, "<cmd>")` at the top of its `cmd_<cmd>` function, matching the 22 existing call sites in `reasons/cli.py`.
- `pg-capable-command-requires-backend-kwargs` — A PG‑capable subcommand must pass `**_backend_kwargs(args)` to its api function instead of calling `_require_sqlite`, or the process exits before any PG branch can run.
- `pg-capable-command-requires-pg-dispatch-branch` — A PG‑capable command's api‑side function must add a `_pg_dispatch(pg_conninfo, domain_id, "<method>", **kwargs)` branch downstream, mirroring `reasons/api.py:184` and its ~58 dispatch call sites.
