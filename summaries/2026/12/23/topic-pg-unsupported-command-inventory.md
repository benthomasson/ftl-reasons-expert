---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Build the full list of commands that currently reject `--pg` (helper callers + six inline) and cross-check against the CLI parser to make sure no unsupported command silently falls through to the SQLite path when `REASONS_PG_CONNINFO` is set.

# The `--pg` rejection surface in `reasons/cli.py`: full inventory + parser cross-check

## 1. How PG selection is enforced — three tiers and one hole

Everything hinges on one expression, repeated at **eight checking sites** in `reasons/cli.py`:

```python
pg = getattr(args, "pg", None) or os.environ.get("REASONS_PG_CONNINFO")
```

| Tier | Mechanism | Line | Behavior when pg is set |
|---|---|---|---|
| 1 — PG-routed | `_backend_kwargs(args)` | cli.py:1386 | Returns `{"pg_conninfo": pg, "domain_id": did}` (requires `--domain-id`/`REASONS_DOMAIN_ID`/`REASONS_PROJECT_ID`, else exits 1) |
| 2 — helper-rejected | `_require_sqlite(args, name)` | cli.py:1400 | Prints `Error: <name> is not supported with --pg` to stderr, `sys.exit(1)` |
| 3 — inline-rejected | six hand-rolled guards | cli.py:156, 178, 200, 231, 286, 323 | Same as Tier 2, duplicated inline |
| 4 — **the bug class** | handlers passing `args.db` directly | anywhere | **Silently uses the local SQLite file, ignoring both `--pg` and the env var** |

Two properties make this auditable:

- The env var is consulted at **only eight sites** (the ninth occurrence, cli.py:3398, is argparse help text). Every guarded handler delegates to one of the two helpers, so three greps cover the whole surface: `REASONS_PG_CONNINFO`, `_require_sqlite(`, and `args.db`.
- Env-var enforcement is **independent of argparse** — the guards read `os.environ` directly, so rejection fires even if a subparser never registered a `--pg` flag. Flag registration only matters for explicit `--pg` usage (see §3 anomaly).

The tests pin the intended semantics: `TestBackendKwargs.test_env_var_fallback` (tests/test_pg_dispatch.py:67) and `test_cli_overrides_env` (:75) prove env-var routing and CLI-over-env precedence; `TestRequireSqlite.test_env_pg_exits` (:97) proves env-var rejection without any `--pg` flag.

## 2. The full rejection list

### 2a. The six inline guards

| Line | Handler | Command (parser line) | Message variant |
|---|---|---|---|
| 156 | `cmd_mark_duplicate` | `mark-duplicate` (3406-area, reg. 3454) | `... (no PgApi implementation)` |
| 178 | `cmd_mark_superseded` | `mark-superseded` (reg. 3459) | `... (no PgApi implementation)` |
| 200 | `cmd_defeat_justification` | `defeat-justification` (reg. 3464) | `... (no PgApi implementation)` |
| 231 | `cmd_defeat_with_scope` | `defeat-with-scope` (reg. 3478) | plain `not supported with --pg` |
| 286 | `cmd_migrate_defeaters` | `migrate-defeaters` (reg. 3493) | `... (no PgApi implementation)` |
| 323 | `cmd_classify_defeaters` | `classify-defeaters` (reg. 3498) | plain `not supported with --pg` |

All six correspond to registered subcommands and the guard messages match the registered names exactly. Note they re-implement `_require_sqlite` — the two "plain" messages are already byte-identical to its format — so all six could collapse to one-line `_require_sqlite(args, "<name>")` calls.

### 2b. `_require_sqlite` callers (13 visible in the observed window)

`check-quotes`, `check-integrity`, `backfill-hashes`, `pin-sources`, `pin-update`, `pin-lines`, `embed`, `similar`, `ask`, `cluster-list`, `deduplicate`, `derive`, `accept` — each guard sits at the top of its `cmd_*` handler, after which the handler freely uses `db_path=args.db` (safe because the guard already exited under PG). Note that `cmd_derive`'s helper `_derive_one_round` and `cmd_accept` both call `api.export_network(db_path=args.db)` / `apply_proposals(..., db_path=args.db)` — guarded transitively by the top-of-handler check.

**Caveat:** the observations only returned cli.py lines 1–~2000 of 4468. These 13 are what's visible; handlers in the ~2000–3400 gap (e.g., the hive-proposal family around `cmd_reject_proposal` at cli.py:2218) are unobserved, so this half of the list is provisional until you grep `_require_sqlite(`.

**Known-good Tier-1 context:** `tests/test_pg_dispatch.py` documents commands that already migrated from rejection to PG dispatch (`TestImportCliNoLongerBlocked`, `TestMaintenanceCliNoLongerBlocked`, `TestRepoAndNegativeCliNoLongerBlocked`): `import-json`, `import-beliefs`, `hash-sources`, `check-stale`, `lookup`, `add-repo`, `list-repos`, `list-negative`, plus dispatch tests for `import-agent`, `sync-agent`, `export_markdown`.

## 3. Cross-check against the CLI parser

The parser registers **96 subcommands** (`add_parser` matches), of which only the first 36 are visible (cli.py:3406–3608); the handler dispatch registry sits near cli.py:4405 (`"reject-proposal": cmd_reject_proposal,`). The cross-check invariant is:

> For every registered subcommand, its handler must either (a) spread `**_backend_kwargs(args)` into an api call that dispatches via `_pg_dispatch`, (b) call `_require_sqlite`, or (c) carry one of the six inline guards. Any other use of `args.db` is a silent SQLite fall-through.

Running this over the visible window yields **two confirmed violations and one unverified**:

### Finding A — `supersede --text` (write path, severe)

```python
def cmd_supersede(args):
    ...
    if text:
        result = api.supersede_with_text(
            args.old_id, text, new_id=custom_id, db_path=args.db, ...)   # ← Tier 4
    else:
        result = api.supersede(args.old_id, new_id, transitive=transitive,
                               **_backend_kwargs(args))                  # ← Tier 1
```

`supersede` is registered at cli.py:3571, has **no guard**, and its two branches route to different backends depending on flags. With `REASONS_PG_CONNINFO` set, `reasons supersede old --text "..."` silently **writes to the local SQLite file** while `reasons supersede old new-id` goes to PG — silent data divergence within a single command.

### Finding B — `search-sources` (read path)

`cmd_search_sources` calls `search_source_chunks(args.query, args.db, top_k=args.top_k)` with no guard and no `_backend_kwargs`. Under the env var it queries an unintended local DB and reports "No matching chunks found" — a silent, confusing failure rather than a loud rejection.

### Finding C — `reject-proposal` (unverified)

`api.reject_proposal` (api.py:6619) **does** dispatch to PG (`_pg_dispatch(...)` at api.py:6629), but the CLI handler body at cli.py:2218–2220 is inside the unobserved region. If it spreads `_backend_kwargs(args)` it's Tier 1; if it passes bare `db_path=args.db`, it's a third fall-through.

### The `--pg` registration anomaly

The literal-string search for `--pg` returned **zero matches**, yet cli.py:3398 is clearly the help text of a pg argument, positioned immediately before the first `add_parser` at 3406 — implying common args (`--db`, `--pg`, `--domain-id`) are attached to subparsers via a loop or parent parser whose registration line the search missed. The helpers' defensive `getattr(args, "pg", None)` suggests not every namespace is guaranteed to carry the flag. This doesn't weaken env-var enforcement (§1), but it means the audit can't yet confirm every subparser *accepts* `--pg` explicitly.

## 4. What the observations can't answer (the gaps)

1. **cli.py lines ~2000–4468** — remaining handlers, ~60 subparser registrations, and the full dispatch registry at 4405. Without these, the 96-command cross-check cannot be closed.
2. **A `_require_sqlite(` caller grep** — confirms whether the 13 visible callers are exhaustive.
3. **An `args.db` grep outside guards** — the mechanical test for Finding-A/B-class bugs in the dark region.
4. **Full `PgApi` method inventory** (reasons/pg.py observed only through ~line 800) — Tier-1 handlers whose api call lacks a PgApi method fail *loudly* inside `_pg_dispatch`, but the failure mode should be confirmed as loud (AttributeError) rather than a silent SQLite fallback.
5. **`cmd_reject_proposal`'s call body** (cli.py:2220) — resolves Finding C.
6. **Name-drift check** — each `_require_sqlite` call hard-codes a command-name string ("cluster-list", "pin-update", …); verify each matches its registered subcommand so error messages aren't misleading.

**Recommended completion:** turn the cross-check into a regression sweep — iterate every registered subcommand with `patch.dict("os.environ", {"REASONS_PG_CONNINFO": "postgresql://env"})` (the pattern already proven at tests/test_pg_dispatch.py:67–97), mock `PgApi`, and assert each command either reaches the mock or exits with "not supported with --pg". That permanently guards against Tier-4 regressions like Findings A and B.

---

## Topics to Explore

- [file] `reasons/cli.py` — The unobserved region (lines ~2000–4468) holds the hive-proposal handlers (`cmd_reject_proposal` at 2218), the remaining ~60 subparser registrations, and the dispatch registry at 4405 needed to close the 96-command cross-check.
- [function] `reasons/cli.py:cmd_reject_proposal` — Determine whether it spreads `_backend_kwargs(args)` or passes bare `db_path=args.db` into `api.reject_proposal`, which dispatches to PgApi at api.py:6629.
- [function] `reasons/api.py:_pg_dispatch` — The single choke point for all PG routing; confirm its failure mode when a dispatched method is missing on PgApi (loud error vs. silent SQLite fallback).
- [file] `reasons/pg.py` — Inventory the full PgApi method set beyond the observed first ~800 lines to verify which `_backend_kwargs`-routed commands (supersede, summarize, set-metadata, convert-to-premise, …) truly have PG implementations.
- [general] `pg-guard-regression-sweep` — Extend the env-var patch pattern from tests/test_pg_dispatch.py into a CLI-wide test asserting every subcommand either dispatches to PgApi or exits with "not supported with --pg".

## Beliefs

- `pg-env-checks-live-at-eight-cli-sites` — In `reasons/cli.py`, `REASONS_PG_CONNINFO` is consulted at exactly eight checking sites: `_backend_kwargs` (line 1386), `_require_sqlite` (line 1400), and six inline guards (lines 156, 178, 200, 231, 286, 323); the only other occurrence (line 3398) is argparse help text.
- `supersede-text-branch-bypasses-pg-dispatch` — `cmd_supersede` routes through `_backend_kwargs` only in the new_id branch; the `--text` branch passes `db_path=args.db` directly to `api.supersede_with_text`, silently targeting SQLite when `REASONS_PG_CONNINFO` is set.
- `search-sources-ignores-pg-entirely` — `cmd_search_sources` hands `args.db` to `search_source_chunks` without consulting `args.pg` or `REASONS_PG_CONNINFO`, so the command always uses the SQLite backend.
- `inline-pg-guards-duplicate-require-sqlite` — The six inline guards re-implement `_require_sqlite`'s check; two (defeat-with-scope, classify-defeaters) use its exact message format, and all six could delegate to it.
- `unblocked-commands-have-dispatch-tests` — `tests/test_pg_dispatch.py`'s "NoLongerBlocked" classes record the commands migrated from `--pg` rejection to PG dispatch: import-json, import-beliefs, hash-sources, check-stale, lookup, add-repo, list-repos, and list-negative.
