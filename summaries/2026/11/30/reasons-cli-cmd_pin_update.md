---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Function: cmd_pin_update in reasons/cli.py

## `cmd_pin_update` — CLI handler for `reasons pin-update`

### Purpose

`cmd_pin_update` is the argument-parser entry point for the `pin-update` subcommand. It re-pins one or more beliefs' `pinned_sha` metadata to the **current** HEAD commit of their source file(s) in git, then reports per-node success/failure and a summary.

It exists in the same "source-drift management" family as `cmd_pin_sources` (initial pinning), `cmd_check_stale` (detect drift), and `cmd_pin_lines` (line range pinning). Unlike `pin-sources`, it doesn't require `--force` semantics — it's an explicit "bump me to HEAD" command that a human or automation runs after a commit lands, without modifying the belief's text.

### Contract

- **Preconditions**
  - Backend must be SQLite. `_require_sqlite(args, "pin-update")` enforces this by checking `args.pg` and `REASONS_PG_CONNINFO`.
  - `args.node_ids` is a non-empty list of node IDs (argparse `nargs="+"` guarantees ≥1).
  - `args.db` is a SQLite path (or unset, in which case argparse's default `api.DEFAULT_DB` applies).
- **Postconditions**
  - For each requested node, either `pinned_sha` is updated in the DB (via `api.pin_update`) **or** an error string is recorded for that node.
  - Human-readable per-item report plus a trailing summary is printed to stdout.
- **Invariants assumed about `api.pin_update`'s return value** (not enforced by types):
  - `result["updated"]` is a list; each element is either `{"node_id", "error", ...}` **or** `{"node_id", "old_sha", "new_sha"}`.
  - `result["count"]` is an integer (the number of successful updates, per the summary wording).
  - `result["errors"]` is an integer count (not a list).

### Parameters

- `args` — an `argparse.Namespace` produced by `main()`. The pieces used here:
  - `args.node_ids` (`list[str]`): positionals passed after `pin-update` (e.g. `reasons pin-update belief-a belief-b`).
  - `args.db` (`str`): SQLite file path; set by the global `--db` flag, defaults to `api.DEFAULT_DB`.
  - `args.pg` (`str | None`): global `--pg` connection string; only read via `_require_sqlite`.

Edge cases:
- Empty `node_ids` is blocked by argparse — you cannot call this function with zero nodes without manually fabricating a `Namespace`.
- Duplicate node IDs in `args.node_ids` are **not** deduplicated here; the api layer is responsible for either idempotent re-pinning or reporting per-duplicate errors.
- Individual node IDs that don't exist, have no `source`, or whose source isn't in a git repo are expected to surface through `result["updated"]` items with an `"error"` key — not through raised exceptions.

### Return Value

Returns `None` in the normal path (after printing the report).

- Exits via `sys.exit(1)` **only** through `_require_sqlite` when a PostgreSQL backend is configured.
- Does **not** exit with a non-zero code even when some nodes failed to update (`result["errors"] > 0`). Callers relying on shell exit status will see success even for partial failures — this differs from `cmd_check_stale`, which calls `sys.exit(1)` when staleness is found.

### Algorithm

1. **Backend guard** — `_require_sqlite(args, "pin-update")` reads `args.pg` and `REASONS_PG_CONNINFO`. If either is set, it prints `Error: pin-update is not supported with --pg` to stderr and calls `sys.exit(1)`.
2. **Delegate** — `api.pin_update(node_ids=args.node_ids, db_path=args.db)` returns a dict with `"updated"`, `"count"`, and `"errors"`. Note: only `node_ids` and `db_path` are passed — no `force` or other flags — so every requested node is attempted.
3. **Per-item report** — iterate `result["updated"]`:
   - If `"error"` in `item`: print `  ERROR  {node_id}: {error}`. This is the only signal to the user that a specific node failed; the error text is opaque to the CLI and treated as a pass-through string.
   - Otherwise, format the transition:
     - `old = item['old_sha'][:12] if item['old_sha'] else "(none)"` — `old_sha` is allowed to be empty/`None` (node had no prior `pinned_sha`), and truncates to 12 chars for display.
     - `item['new_sha'][:12]` — the current HEAD SHA truncated to 12 chars. Python slicing tolerates shorter strings, so no length assumption is strictly required.
   - Print `  UPDATED  {node_id}  {old} -> {new}`.
4. **Summary line** — if `result["errors"]` is truthy, print `\n{count} updated, {errors} errors`; otherwise just `\n{count} updated`.

### Side Effects

- **DB writes** via `api.pin_update` (updates `pinned_sha` metadata on each node).
- **stdout output**: one line per node plus a trailing summary.
- **stderr output**: only from `_require_sqlite` (PG error message).
- **Process exit**: `sys.exit(1)` on the PG path.

### Error Handling

| Failure source | Behavior |
|---|---|
| PostgreSQL backend in use | `_require_sqlite` prints to stderr, `sys.exit(1)` |
| A specific node fails to pin (missing source, no git repo, unknown ID, etc.) | Represented as `{"node_id", "error"}` inside `result["updated"]`; printed as `ERROR` line; does **not** abort the loop |
| `api.pin_update` raises (e.g. `FileNotFoundError`, `sqlite3.Error`) | **Not caught** — the exception propagates up through `commands[args.command](args)` in `main()` and terminates the process with a traceback. Compare with `cmd_pin_lines`, which explicitly catches `KeyError`/`ValueError` |
| Malformed `result` dict (missing `"updated"`, missing `"new_sha"`, etc.) | Will raise `KeyError`/`TypeError`; not guarded |

The split between per-item errors (caught by the api and returned as data) and process-level exceptions (propagated) means callers cannot assume a single, uniform failure channel: some errors surface as printed `ERROR` lines with exit 0, others as process crashes.

### Usage Patterns

- Invoked from `main()`'s `commands` dispatch table: `commands[args.command](args)`.
- Typical CLI use:
  ```bash
  reasons pin-update belief-a belief-b belief-c
  ```
  After landing commits that touch the source files those beliefs point to, so their `pinned_sha` reflects a newer HEAD (without declaring them stale — that's `check-stale`'s job).
- Caller obligations:
  - Must not be on `--pg`; must use SQLite.
  - Must supply at least one node ID.
  - Should inspect stdout (or parse the summary) to detect partial failures, since the process exit code does **not** reflect them.

### Dependencies

- `_require_sqlite` — local helper; enforces SQLite-only backends (also used by `pin-sources`, `check-integrity`, `backfill-hashes`, etc.).
- `api.pin_update` — from `reasons.api`; owns the actual DB mutation and the shape of the result dict.
- `argparse.Namespace` — supplies `args.node_ids`, `args.db`, `args.pg`.
- `sys` — used by `_require_sqlite` for `exit`.

### Assumptions not enforced by the type system

- `result["updated"]` items follow one of two mutually exclusive shapes (`{error}` or `{node_id, old_sha, new_sha}`); anything else raises `KeyError` during formatting.
- `result["errors"]` is an `int`, not a list; it's used as a truthy test **and** formatted directly into the summary line. If the api returned a list, the truthiness check would work but the interpolation would print a Python list repr.
- `result["count"]` reflects **successful** updates (consistent with the "N updated, M errors" phrasing) rather than `len(updated)`. The CLI trusts the api to keep these consistent — it does not derive `count` from `len(updated) - errors`.
- Every node in `args.node_ids` is attempted; the CLI passes no filter/force flag. Node-level skipping (e.g. "already at HEAD") would have to be encoded as errors or omitted entirely by the api.
- Partial failure is deliberately **not** reflected in the process exit code — callers that need machine-readable status must parse output or be updated to check `result["errors"]`.

## Topics to Explore

- [function] `reasons/cli.py:_require_sqlite` — Backend guard used across SQLite-only commands; explains how `--pg` / `REASONS_PG_CONNINFO` detection works and why it calls `sys.exit(1)`.
- [function] `reasons/api.py:pin_update` — Source of the `{updated, count, errors}` result dict; reveals the actual failure semantics (unknown ID vs. no source vs. not in git) and what `count` really counts.
- [function] `reasons/cli.py:cmd_check_stale` — Companion command; shows how staleness is *detected* but also how the CLI uses `sys.exit(1)` for partial results, contrasting with `pin-update`'s exit-0-on-partial-failure behavior.
- [file] `reasons/cli.py` — The `commands` dispatch table at the bottom maps every CLI subcommand name to its handler; worth skimming to see the full command surface and which handlers follow the same `_require_sqlite` + `api.<verb>` + print pattern.
- [file] `tests/test_cli.py` — Existing test coverage for `pin-update` will show what the current "contract" actually asserts (exit codes, output substrings, error handling edge cases).

## Beliefs

- `pin-update-requires-sqlite-backend` — `cmd_pin_update` calls `_require_sqlite` and exits with code 1 when `--pg` or `REASONS_PG_CONNINFO` is set.
- `pin-update-does-not-catch-api-exceptions` — Unlike `cmd_pin_lines`, `cmd_pin_update` has no `try/except`, so exceptions raised by `api.pin_update` propagate to `main()` as uncaught errors.
- `pin-update-exits-zero-on-partial-failure` — Per-node errors are reported inside `result["updated"]` and counted in `result["errors"]`, but the process still exits with code 0 unless the SQLite guard trips.
- `pin-update-trusts-api-result-shape` — The function assumes `api.pin_update` returns a dict with keys `updated`, `count`, and `errors`, and that each `updated` element is either `{node_id, error}` or `{node_id, old_sha, new_sha}`.
- `pin-update-truncates-sha-to-12-chars` — Both `old_sha` (when present) and `new_sha` are rendered as their first 12 characters, with `(none)` substituted when `old_sha` is falsy.
