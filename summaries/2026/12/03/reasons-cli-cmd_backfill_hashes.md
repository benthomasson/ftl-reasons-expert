---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Function: cmd_backfill_hashes in reasons/cli.py

## `cmd_backfill_hashes` — CLI command wrapper

### Purpose

`cmd_backfill_hashes` is the CLI handler for the `reasons backfill-hashes` subcommand. Its sole job is to:

1. Guard against running under the PostgreSQL backend (the operation is SQLite-only).
2. Delegate all real work to `api.backfill_hashes(db_path=args.db)`.
3. Print the two counters returned by the API so operators can see how many rows were touched.

It exists to let users remediate a database state flagged by `check-integrity` — that command prints *"Missing hashes: N (run 'reasons backfill-hashes' to compute)"* — by walking every node and justification whose Merkle hash column is empty and computing/storing the hash.

### Contract

**Preconditions**
- `args` is an `argparse.Namespace` with at least a `db` attribute (a filesystem path string). This is guaranteed by `main()`, which defines `--db` with `default=api.DEFAULT_DB` on the root parser, so `args.db` is always present.
- The backend is SQLite: neither `args.pg` nor the `REASONS_PG_CONNINFO` environment variable may be set.
- The database at `args.db` exists and has been initialized (has nodes/justifications tables). **This is not checked here** — it is assumed and will surface as an exception from the API layer if violated.

**Postconditions**
- Every node and justification row missing a Merkle hash in the SQLite DB has one computed and persisted (side effect performed inside the API call).
- Two lines are printed to stdout reporting `nodes_updated` and `justifications_updated`.

**Invariants**
- The command is read-only with respect to its `args` object.
- The command does not call into any backend-agnostic glue (`_backend_kwargs`); it passes `db_path` directly because the PG path is already excluded by `_require_sqlite`.

### Parameters

- `args` (`argparse.Namespace`) — the parsed CLI namespace. Only `args.db` (str) is consumed by this function. `args.pg` may optionally be present (it is defined on the root parser). No other attributes are touched.

Edge cases:
- `args.pg` being `None` on the namespace but `REASONS_PG_CONNINFO` set in the environment → still treated as PostgreSQL mode and rejected.
- `args.db` pointing to a non-existent file → not caught here; will raise through the API.

### Return Value

None. All results are emitted via `print()` to stdout; errors are emitted via `sys.exit(1)` (in `_require_sqlite`) or propagated as exceptions from `api.backfill_hashes`.

### Algorithm

Step-by-step:

1. **Backend guard** — `_require_sqlite(args, "backfill-hashes")`:
   - Reads `getattr(args, "pg", None)` and `os.environ.get("REASONS_PG_CONNINFO")`.
   - If either is truthy, prints `Error: backfill-hashes is not supported with --pg` to stderr and calls `sys.exit(1)`. Control never returns.
2. **API delegation** — `api.backfill_hashes(db_path=args.db)` runs the actual Merkle-hash computation and returns a dict with `nodes_updated` and `justifications_updated` keys.
3. **Result formatting** — Prints the two counts as plain human-readable lines.

There is no iteration, no filtering, no assembly of arguments beyond the single `db_path`.

### Side Effects

- **Mutates persistent state**: the SQLite database is rewritten with computed hashes (performed inside `api.backfill_hashes`).
- **stdout**: two `print` calls emitting `Nodes updated: <n>` and `Justifications updated: <n>`.
- **stderr** (error path only): error diagnostic before `sys.exit(1)`.
- **process exit**: `sys.exit(1)` when invoked under PostgreSQL.

### Error Handling

- **Backend mismatch** (PG mode): handled by `_require_sqlite`, exit code 1, message to stderr. This is the only error this function actively handles.
- **API exceptions**: `api.backfill_hashes` may raise (e.g., `sqlite3.OperationalError` if the DB file does not exist, `FileNotFoundError`, or a `KeyError` if the underlying dict is unexpectedly shaped). `cmd_backfill_hashes` does **not** wrap the call in `try/except`, so these propagate to `main()` and out to the interpreter. Contrast with sibling commands like `cmd_add` / `cmd_check_stale` that catch `KeyError`/`FileNotFoundError` explicitly — this asymmetry is worth noting.
- **Missing return dict keys**: if `api.backfill_hashes` ever returned a dict without `nodes_updated` or `justifications_updated`, a `KeyError` would propagate from the f-string evaluation. Nothing here validates the shape.

### Usage Patterns

- Invoked exclusively via `main()`, which dispatches through the `commands` table:
  ```python
  "backfill-hashes": cmd_backfill_hashes,
  ```
  at the end of the `main()` function, after the subcommand `backfill-hashes` is registered.
- It is also the *referenced remediation* for the `check-integrity` output: when that command reports `Missing hashes: N (run 'reasons backfill-hashes' to compute)`, this is the intended follow-up.
- Callers should not expect any return; they should parse the printed counts or use genuine logging wrappers if they need structured output.
- Because there is no `try/except`, callers who want graceful handling of a missing DB file must check `args.db` (or the DB file) before invocation.

### Dependencies

- `reasons.api` — imported at module top (`from . import api`); specifically `api.backfill_hashes`.
- `_require_sqlite` (same module) — enforces the SQLite-only invariant, and itself depends on `os.environ` (`REASONS_PG_CONNINFO`) and `sys.exit`.
- `args.pg` / `args.db` — originating from `argparse` configuration in `main()`.

### Assumptions not enforced by the type system

1. `args.db` points at an initialized reasons database — no existence or schema check is done in this wrapper.
2. The API result dict has exactly the two keys consumed; no `.get()` fallback or schema validation.
3. `_require_sqlite` actually exits the process on PG mode — the wrapper relies on that (there is no `return`-based guard).
4. The API call is assumed safe/idempotent enough to run without a `--dry-run` flag (unlike `migrate-defeaters` / `classify-defeaters`, which offer dry runs).

## Topics to Explore

- [function] `reasons/api.py:backfill_hashes` — The actual Merkle-hash computation and persistence loop that this command delegates to.
- [function] `reasons/cli.py:_require_sqlite` — The SQLite-only guard pattern reused across `check-integrity`, `pin-sources`, `pin-update`, `pin-lines`, `derive`, `accept`, and others.
- [function] `reasons/cli.py:cmd_check_integrity` — The companion command whose `missing_hashes` counter tells users to run `backfill-hashes`.
- [file] `reasons/api.py` — Home of the hash/provenance primitives that `backfill_hashes` operates on (contrast with `hash_sources` and `check_stale`, which are different hash subsystems: source-content vs. Merkle-text).
- [general] `merkle-hash-integrity-model` — How the text/chain hash store enables mutation detection and why a backfill is a necessary migration step.

## Beliefs

- `cmd-backfill-hashes-requires-sqlite` — The command calls `_require_sqlite` before any API work, so `--pg` or `REASONS_PG_CONNINFO` causes `sys.exit(1)` with a stderr message.
- `cmd-backfill-hashes-delegates-to-api` — All hash computation and persistence is performed by `api.backfill_hashes(db_path=args.db)`; the CLI contains no hashing logic itself.
- `cmd-backfill-hashes-produces-two-counters` — The command emits exactly two stdout lines reporting `Nodes updated: N` and `Justifications updated: M`.
- `cmd-backfill-hashes-does-not-catch-api-errors` — Unlike `cmd_add` and `cmd_check_stale`, this handler has no `try/except`, so API-layer exceptions propagate to `main()`.
- `backfill-hashes-is-remediation-for-check-integrity` — `cmd_check_integrity` prints a hint pointing users to `reasons backfill-hashes` when `missing_hashes > 0`.
- `cmd-backfill-hashes-bypasses-backend-kwargs` — The handler passes `db_path=args.db` directly instead of `**_backend_kwargs(args)`, because PG mode is already excluded by the guard.
