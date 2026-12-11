---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Function: cmd_import_beliefs in reasons/cli.py

# `cmd_import_beliefs` — CLI handler for `reasons import-beliefs`

## 1. Purpose

Thin CLI wrapper around `api.import_beliefs`. It loads a `beliefs.md` registry (and an optional `nogoods.md` companion file) into the current belief network, then prints a short human-readable summary. It exists so users can bulk-import a belief file from another agent/repo without writing Python. It is the un-namespaced sibling of `cmd_import_agent`: `import-agent` applies a namespace prefix and creates an `ns:active` premise, while `import-beliefs` imports the file as-is.

## 2. Contract

- **Precondition (implicit, enforced by argparse):** `args` is a parsed namespace containing `beliefs_file` (required positional in the parser), `nogoods_file` (from `--nogoods`), plus the backend attributes consumed by `_backend_kwargs` (`db`, `pg`, `domain_id`, `project_id`).
- **Precondition (not enforced):** `api.import_beliefs` must return a dict containing the four keys `claims_imported`, `claims_retracted`, `claims_skipped`, `nogoods_imported`.
- **Postcondition on success:** The database has been mutated by the import; stdout has a 2–4 line summary; the function returns `None`.
- **Postcondition on missing file:** A message is written to stderr and the process terminates with exit code `1`.
- **Invariant:** The function is backend-agnostic — the choice of SQLite (`db_path`) vs PostgreSQL (`pg_conninfo` + `domain_id`) is delegated entirely to `_backend_kwargs`; this function never branches on backend.

## 3. Parameters

`args` (argparse `Namespace`):

- `args.beliefs_file` (**str, required**): path to the `beliefs.md` file. Passed through verbatim; existence is *not* checked here — `api.import_beliefs` raises `FileNotFoundError` if the file (or an auto-detected nogoods companion) is missing.
- `args.nogoods_file` (**str | None**): from `--nogoods`. If `None`, the api layer *may* auto-detect a `nogoods.md` next to the beliefs file. The CLI itself does nothing with the `None`.
- `args.db` (**str**): SQLite path, consumed by `_backend_kwargs` when PG is not in use.
- `args.pg` / `REASONS_PG_CONNINFO` (**str | None**): if present, indicates PostgreSQL backend.
- `args.domain_id` / `args.project_id` / `REASONS_DOMAIN_ID` / `REASONS_PROJECT_ID`: required when `--pg` is set, otherwise `_backend_kwargs` calls `sys.exit(1)`.

Edge cases handled *only* by the api/`_backend_kwargs` layers, not here:
- Malformed beliefs.md contents → the api layer may raise `ValueError`/`KeyError`/`RuntimeError` — **not caught by this function**.
- `--pg` without a domain id → `_backend_kwargs` prints to stderr and exits before the api call.

## 4. Return Value

Returns `None`. `main()` looks up `commands[args.command]` and calls it without inspecting the return value. The only observable outputs are stdout/stderr writes and the process exit code (0 by default, 1 on `FileNotFoundError`).

## 5. Algorithm

1. Enter `try` block.
2. Evaluate the call arguments left-to-right:
   - `beliefs_file=args.beliefs_file` (attribute lookup; if missing → `AttributeError`, uncaught).
   - `nogoods_file=args.nogoods_file`.
   - `**_backend_kwargs(args)` — computes `{"pg_conninfo": …, "domain_id": …}` or `{"db_path": …}`. May call `sys.exit(1)`; `SystemExit` is a `BaseException` and is not swallowed by the `except FileNotFoundError`.
3. Call `api.import_beliefs(...)`, which performs the actual import and returns a status dict.
4. Catch `FileNotFoundError`: print `Error: <e>` to stderr and `sys.exit(1)`.
5. Print `Imported N claims (M retracted)` — always.
6. If `result['claims_skipped']` is truthy, print `Skipped N (already in network)`.
7. If `result['nogoods_imported']` is truthy, print `Imported N nogoods`.

Note: the function prints `(0 retracted)` even when zero, because `claims_retracted` is interpolated unconditionally, whereas `claims_skipped` and `nogoods_imported` are suppressed when zero.

## 6. Side Effects

- **Process:** may call `sys.exit(1)` — terminal.
- **I/O:** prints to stdout (summary lines) and stderr (error line).
- **State:** the database is mutated by `api.import_beliefs` (new nodes, retracted nodes, recorded nogoods). This function has no transaction guard of its own — atomicity is whatever the api layer provides.
- **No filesystem side effects** beyond what the api layer does (it may `read_text()` the beliefs/nogoods files).

## 7. Error Handling

- **`FileNotFoundError`** — caught → stderr message + `sys.exit(1)`.
- **`SystemExit`** from `_backend_kwargs` (missing `--domain-id` with `--pg`) — propagates, terminating the process before the api call. (This is correct: `SystemExit` is not `Exception`.)
- **`AttributeError`** if `args.beliefs_file` or `args.nogoods_file` is missing from the namespace. Only possible if the parser is refactored; currently the parser guarantees these attributes exist.
- **Any other exception** from `api.import_beliefs` (e.g. `ValueError` on malformed markdown, `KeyError` missing result keys, database errors) — **not caught**; the process crashes with a traceback. This is in contrast to `cmd_add`, `cmd_retract`, etc., which catch `ValueError`/`KeyError`. The apparent assumption is that imports that reach the api layer only fail on missing files.

## 8. Usage Patterns

Typical invocation:

```
reasons import-beliefs path/to/beliefs.md [--nogoods path/to/nogoods.md]
reasons --pg "postgresql://…" --domain-id mydomain import-beliefs beliefs.md
```

The dispatcher in `main()` maps `"import-beliefs"` → `cmd_import_beliefs`. Callers are expected to have the file on disk; if they want to *create* a namespace-scoped import, they should use `import-agent`/`sync-agent` instead. The command does not print an agent/namespace prefix, so it should be used for raw imports of belief registries into the local network.

## 9. Dependencies

- `api.import_beliefs` (in `reasons/api.py`) — the actual importer.
- `_backend_kwargs` (same module) — translates CLI flags/env into `db_path` or `pg_conninfo`+`domain_id` and enforces the `--pg` requires `--domain-id` rule.
- `sys` (for `stderr` and `exit`).
- Argparse parser setup in `main()` (defines `beliefs_file` positional and `--nogoods` with `dest="nogoods_file"`).

## Implicit assumptions not enforced by types

- `result` is a dict with at least `claims_imported`, `claims_retracted`, `claims_skipped`, `nogoods_imported`. A version of `api.import_beliefs` that renamed or omitted a key would cause an uncaught `KeyError` here.
- `claims_retracted` is assumed to be an `int` that is always safe to format; `claims_skipped` / `nogoods_imported` are assumed to be integer counts (truthy == nonzero). If they were ever `None`, the `if ...:` guard would skip printing them (fine) but the f-string would still print `claims_retracted` as `None` if it were `None`.
- The behavioral contract that `api.import_beliefs` raises `FileNotFoundError` for a *missing* beliefs file (and, in practice, for a missing nogoods file it tries to auto-detect) is assumed rather than verified — e.g. a `PermissionError` on the beliefs file would escape unhandled rather than being reported cleanly.

## Topics to Explore

- [function] `reasons/api.py:import_beliefs` — What markdown structure it parses, how it detects the `nogoods.md` companion, and what mutations it performs (retraction, propagation).
- [function] `reasons/cli.py:_backend_kwargs` — The rule that `--pg` requires `--domain-id`, and how `db_path` is used for the SQLite path.
- [function] `reasons/cli.py:cmd_import_agent` — Same import path but with namespace prefixing and an `ns:active` premise, useful for contrast.
- [file] `tests/test_cli.py` — Existing CLI coverage for import commands; check whether the `FileNotFoundError` and `--pg`-without-`--domain-id` paths are tested.
- [general] `cli-error-handling-strategy` — Why some CLI commands catch `ValueError`/`KeyError`/`IndexError` and others (like this one) only catch `FileNotFoundError`.

## Beliefs

- `import-beliefs-requires-beliefs-file-argument` — `beliefs_file` is a required positional argument in the argparse parser for the `import-beliefs` subcommand.
- `cmd-import-beliefs-is-backend-agnostic` — The function never branches on SQLite vs PostgreSQL; backend selection is fully delegated to `_backend_kwargs(args)`.
- `cmd-import-beliefs-only-catches-file-not-found` — Only `FileNotFoundError` is caught; other `api.import_beliefs` exceptions (e.g. `ValueError`, `KeyError`) propagate as uncaught tracebacks.
- `cmd-import-beliefs-exits-on-missing-file` — On `FileNotFoundError` the process terminates with `sys.exit(1)` after writing to stderr.
- `cmd-import-beliefs-has-no-namespacing` — Unlike `cmd_import_agent`, this command imports beliefs without a namespace prefix or `ns:active` premise, so its output does not include the agent-prefix/active-node summary lines.
