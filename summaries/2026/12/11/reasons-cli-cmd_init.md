---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Function: cmd_init in reasons/cli.py

## `cmd_init` — CLI handler for `reasons init`

### Purpose

`cmd_init` is the thin CLI adapter that implements the `reasons init` subcommand. It exists to:

1. Translate the parsed argparse namespace (`args`) into a call to `api.init_db(...)`.
2. Normalize/normalize-empty the optional `--project-name` argument.
3. Decide how to render the result dict returned by `api.init_db` (SQLite vs PostgreSQL).
4. Convert the expected "database already exists" failure into a clean terminal message and a non-zero exit code.

It performs **no actual initialization work** — that is entirely delegated to `reasons.api.init_db`.

---

### Contract

**Preconditions**
- `args` is the argparse `Namespace` produced by `main()` for the `init` subcommand, so it always contains:
  - `args.force: bool` (from `--force`)
  - `args.db: str` (global `--db`, default `api.DEFAULT_DB`)
  - `args.pg: str | None` (global `--pg`)
  - `args.domain_id: str | None` (global `--domain-id`)
  - `args.project_id: str | None` (deprecated alias for `--domain-id`)
  - `args.project_name: str` (from `--project-name`, default `""`)
- The environment may also supply backend configuration (`REASONS_PG_CONNINFO`, `REASONS_DOMAIN_ID`, `REASONS_PROJECT_ID`).

**Postconditions (success path)**
- A SQLite file is created at `args.db`, **or** a PostgreSQL "domain" is created/initialized.
- Exactly one line is written to stdout:
  - `Initialized RMS database: <path>` when the result contains `"db_path"`, or
  - `Initialized PostgreSQL domain: <id>` when it does not.
- Function returns `None`.

**Postconditions (failure path — expected)**
- When `api.init_db` raises `FileExistsError`:
  - The exception's message and a hint are written to **stderr**.
  - The process exits with status `1` via `sys.exit(1)`.

**Invariants / assumptions not enforced by types**
- `api.init_db(...)` **must** return a dict that contains either `"db_path"` or `"domain_id"`. If neither is present, the `else` branch will raise `KeyError: 'domain_id'`.
- `_backend_kwargs` **may itself call `sys.exit(1)`** (e.g., `--pg` without `--domain-id`). In that case `cmd_init` never runs `api.init_db` and never prints its success line — this is a "hidden exit" from the perspective of `cmd_init`.
- Only `FileExistsError` is treated as recoverable. All other `api.init_db` exceptions are **not** handled here.

---

### Parameters

| Name | Type | Meaning | Edge cases |
|------|------|---------|------------|
| `args` | `argparse.Namespace` | Full parsed CLI arguments for the `init` subcommand. | Must include `.force`; `.project_name` is read via `getattr(args, "project_name", "")` so a missing attribute degrades to `""`. |

Attributes actually consumed (some indirectly, through `_backend_kwargs(args)`):

- `args.force` — `--force`; passed straight through so `init_db` may overwrite an existing database. If omitted, a pre-existing target triggers `FileExistsError`.
- `args.project_name` — `--project-name`; `getattr(...) or ""` also normalizes `None` to `""` (defensive, since argparse default is already `""`).
- `args.db` — SQLite path (default `api.DEFAULT_DB`); consumed only by `_backend_kwargs` in SQLite mode.
- `args.pg` / `REASONS_PG_CONNINFO` — PostgreSQL DSN. Presence flips the whole command into PostgreSQL mode.
- `args.domain_id` / `args.project_id` / `REASONS_DOMAIN_ID` / `REASONS_PROJECT_ID` — PostgreSQL domain selector. Required when `pg` is present, else `_backend_kwargs` exits with `Error: --domain-id is required with --pg`.

---

### Return Value

- Returns `None` on success.
- Never returns on `FileExistsError` — raises `SystemExit(1)` via `sys.exit(1)`.
- May never return at all if `_backend_kwargs` exits first.
- May raise (propagate) any other exception from `api.init_db` (e.g. `PermissionError`, `psycopg2.OperationalError`, `ValueError`) — the caller sees a Python traceback.

The caller (`main`) does nothing with the return value, so the useful "result" is the printed line + exit code.

---

### Algorithm

Step by step:

1. Enter `try`.
2. Build the API call arguments:
   - `force=args.force`
   - `project_name=getattr(args, "project_name", "") or ""`
   - `**_backend_kwargs(args)` — this inspects `--pg` and env vars:
     - If `pg` is truthy:
       - require a domain id (from `--domain-id`, `--project-id`, or env). If missing → print error to stderr and `sys.exit(1)`.
       - return `{"pg_conninfo": pg, "domain_id": did}`.
     - Else return `{"db_path": args.db}` (SQLite mode).
3. Call `api.init_db(...)` — this performs the actual work: create DB file, or create the PG domain, and returns a dict.
4. Branch on result shape:
   - `if "db_path" in result` → SQLite mode → `print(f"Initialized RMS database: {result['db_path']}")`.
   - else → PostgreSQL mode → `print(f"Initialized PostgreSQL domain: {result['domain_id']}")` (raises `KeyError` if `domain_id` absent — signal that `init_db` returned an unexpected shape).
5. On `FileExistsError`:
   - `print(str(e), file=sys.stderr)`
   - `print("Use --force to reinitialize.", file=sys.stderr)`
   - `sys.exit(1)`

---

### Side Effects

- **Filesystem**: in SQLite mode, creates/overwrites the file at `args.db` (side effect of `api.init_db`, not of `cmd_init` itself).
- **Network / external service**: in PostgreSQL mode, creates/initializes the target domain in the Postgres server via `api.init_db`.
- **stdout**: one confirmation line on success.
- **stderr**: two lines on `FileExistsError`; also potentially one line from `_backend_kwargs` if the PG config is incomplete.
- **Process exit**: calls `sys.exit(1)` on `FileExistsError`; `_backend_kwargs` may also call `sys.exit(1)` before the try body delivers anything.
- **Environment reads**: `os.environ.get(...)` for `REASONS_PG_CONNINFO`, `REASONS_DOMAIN_ID`, `REASONS_PROJECT_ID` (indirect, via `_backend_kwargs`).

No global or in-process state is mutated by `cmd_init`; it is effectively a pure adapter apart from I/O and exit.

---

### Error Handling

| Exception | Where from | Handling |
|-----------|------------|----------|
| `FileExistsError` | `api.init_db` (database file exists and `--force` not set, or PG domain exists) | Caught: message + hint to stderr, `sys.exit(1)`. |
| `SystemExit` | `sys.exit(1)` inside `_backend_kwargs` (missing domain id with `--pg`) | **Not** caught (SystemExit derives from `BaseException`). Propagates; process exits with the code `_backend_kwargs` requested. |
| `KeyError` | `result["domain_id"]` if result lacks both keys | Not caught; surfaces as traceback. Indicates an `init_db` contract violation. |
| Anything else (`PermissionError`, DB connection error, `ValueError`, …) | `api.init_db` | Not caught; surfaces as traceback. |

**Notable semantic choice:** this handler is **stricter** than most other `cmd_*` functions in the file, many of which catch `(KeyError, ValueError)` and turn them into `Error: ...` messages. `cmd_init` deliberately only catches the "user already has a database" case, so the hint `Use --force to reinitialize.` is the only guidance the user gets from the CLI.

---

### Usage Patterns

- Invoked exclusively by the dispatcher in `main()`:

  ```python
  commands = { ..., "init": cmd_init, ... }
  commands[args.command](args)
  ```

- Typical invocations:
  - `reasons init` → creates `reasons.db` at default path.
  - `reasons init --db ./store.db --project-name "My Net"`
  - `reasons init --force` → wipes and recreates the existing DB.
  - `REASONS_PG_CONNINFO=postgres://... reasons init --domain-id my-domain` → creates a PG domain instead.

- Caller obligation: does **not** need to catch `SystemExit` — the subcommand is expected to terminate the process on this branch. Any code wrapping `reasons init` programmatically (e.g. a test harness) must handle `SystemExit(1)`.

---

### Dependencies

- `reasons.api.init_db` — the actual initialization logic; return dict shape defines the output branch.
- `reasons.cli._backend_kwargs` — resolves `(SQLite vs PG)` and the pg connection/domain identifiers from args + env; may call `sys.exit(1)`.
- `sys` — for `stderr` and `sys.exit(1)`.
- `os` — read inside `_backend_kwargs` for env-var fallbacks.
- argparse (indirect) — popsulates the `args` shape that this function assumes.

---

## Topics to Explore

- [function] `reasons/cli.py:_backend_kwargs` — Central backend router that decides SQLite vs PG and handles the missing-`--domain-id` error before `cmd_init` runs.
- [function] `reasons/api.py:init_db` — Where the actual DB file/domain creation happens, and the exact dict shape returned (which `cmd_init` assumes).
- [file] `tests/test_cli.py` — What the test suite asserts about `init` output text, exit codes, and the `--force` path.
- [function] `reasons/cli.py:main` — How `init` is parsed (`--force`, `--project-name`, global `--db`/`--pg`/`--domain-id`) and dispatched.
- [general] `pg-domain-vs-sqlite-init` — The semantic difference between "domain" in PostgreSQL mode and a SQLite database file, including how `project_name` maps to each.

## Beliefs

- `cmd-init-delegates-to-api-init-db` — All database/domain creation is performed by `api.init_db`; `cmd_init` only formats output and maps errors.
- `cmd-init-branches-on-result-key` — Output shape is chosen by the presence of `"db_path"` in the result dict; when absent the code reads `result["domain_id"]` (raises `KeyError` if neither key is present).
- `cmd-init-only-catches-file-exists-error` — Only `FileExistsError` is handled; permission, connection, and validation errors from `api.init_db` propagate as tracebacks.
- `cmd-init-backend-selection-via-backend-kwargs` — SQLite vs PostgreSQL mode is selected by `_backend_kwargs`, not by `cmd_init`; the command forwards `**_backend_kwargs(args)`.
- `cmd-init-can-exit-before-api-call` — If `--pg` is set without a domain id, `_backend_kwargs` calls `sys.exit(1)` before `api.init_db` is invoked, so `cmd_init` may produce no output on that branch.
