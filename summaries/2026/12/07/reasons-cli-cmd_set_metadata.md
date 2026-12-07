---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Function: cmd_set_metadata in reasons/cli.py

## Purpose

`cmd_set_metadata` is the CLI handler for the `set-metadata` subcommand. It is a thin adapter between `argparse` and `reasons.api.set_metadata`:

- takes a belief/node ID, metadata key, and metadata value from CLI arguments,
- forwards them to the API with the correct backend connection arguments,
- prints a short confirmation on success.

It does not implement metadata storage, validation, transaction handling, or truth-value propagation itself. Those responsibilities belong to `api.set_metadata`.

## Contract

Preconditions:

- `args` is expected to be an `argparse.Namespace` containing:
  - `args.node_id` — the target belief ID,
  - `args.key` — the metadata key,
  - `args.value` — the metadata value,
  - backend arguments accepted by `_backend_kwargs`, especially `args.db` for SQLite or `args.pg` / `args.domain_id` for PostgreSQL.
- The target node must be resolvable by `api.set_metadata`; otherwise the API is expected to raise `KeyError`.
- The API is expected to return a dict-like object containing at least `"key"` and `"node_id"`.

Postconditions on success:

- `api.set_metadata(...)` has been called and is responsible for persisting the metadata update.
- stdout receives exactly one confirmation line:
  `Set <result["key"]> on <result["node_id"]>`
- The handler returns `None`.

Postconditions on `KeyError`:

- stderr receives `Error: <exception>`.
- The process exits with status `1` via `sys.exit(1)`.
- No success confirmation is printed.

Invariant:

- This handler does not explicitly trigger propagation, cascades, or truth-value recomputation. Any such behavior would have to be internal to `api.set_metadata`.

## Parameters

| Parameter | Expected type | Meaning | Notes / edge cases |
|---|---:|---|---|
| `args.node_id` | `str` | Belief/node ID whose metadata should be changed | Passed as-is to the API. No local existence check. |
| `args.key` | `str` | Metadata key to set | No local validation. Empty strings are possible if the shell/parser allows them. |
| `args.value` | `str` | Metadata value to set | The CLI parser declares this as a plain positional argument with no type conversion, so values such as `true`, `42`, or JSON text arrive as strings unless the API parses them. |
| `args.db` | `str` / path | SQLite database path | Required when not using PostgreSQL, because `_backend_kwargs` returns `{"db_path": args.db}`. |
| `args.pg` | `str` / `None` | PostgreSQL connection string | Can also come from `REASONS_PG_CONNINFO`. |
| `args.domain_id` / `args.project_id` | `str` / `None` | PostgreSQL domain ID | Can also come from `REASONS_DOMAIN_ID` or `REASONS_PROJECT_ID`. Required when PostgreSQL is selected. |

The `value` argument is especially important: this CLI does not parse JSON, booleans, numbers, or any typed value. It passes the raw string to `api.set_metadata`.

Values beginning with `-` may also interact badly with `argparse` option parsing unless the `--` separator is used.

## Return Value

On success, `cmd_set_metadata` has no explicit `return`, so it returns `None`.

It does **not** return the API result dict. The result is only used to format the confirmation line.

On API `KeyError`, it raises `SystemExit(1)` via `sys.exit(1)`.

Other exceptions are not converted into a clean CLI error. They propagate unless caught elsewhere in the process.

## Algorithm

1. Enter a `try` block.
2. Evaluate the call:
   ```python
   api.set_metadata(
       args.node_id,
       args.key,
       args.value,
       **_backend_kwargs(args),
   )
   ```
   During this call, `_backend_kwargs(args)` decides whether to use SQLite or PostgreSQL.
3. If `_backend_kwargs` finds PostgreSQL configuration without a domain ID, it prints an error and calls `sys.exit(1)`. That `SystemExit` is not caught by the `except KeyError`.
4. `api.set_metadata` performs the actual metadata update.
5. If `api.set_metadata` raises `KeyError`, the handler prints:
   ```python
   Error: <e>
   ```
   to stderr and calls `sys.exit(1)`.
6. On success, print:
   ```python
   Set {result['key']} on {result['node_id']}
   ```
   to stdout.
7. Return implicitly with `None`.

A subtle detail: the success `print` happens **outside** the `try/except`. If the API returns a malformed result missing `"key"` or `"node_id"`, that `KeyError` is not handled by this function.

## Side Effects

- Calls `api.set_metadata`, which mutates persistent state in the selected backend.
- Reads backend configuration through `_backend_kwargs`, including environment variables:
  - `REASONS_PG_CONNINFO`
  - `REASONS_DOMAIN_ID`
  - `REASONS_PROJECT_ID`
- Writes to stdout on success.
- Writes to stderr on `KeyError` or backend configuration errors.
- May terminate the process with exit status `1`.
- Does not print the metadata value in the confirmation line; it prints only the key and node ID.

## Error Handling

Caught:

- `KeyError` from `api.set_metadata` is converted into:
  - stderr message,
  - `sys.exit(1)`.

Not caught:

- `PermissionError` — if the API enforces metadata-write permissions, it will propagate.
- `ValueError` — if the API rejects a key/value combination, it will propagate.
- Backend/database exceptions such as connection errors or SQLite errors.
- `SystemExit` from `_backend_kwargs`, because `SystemExit` derives from `BaseException`, not `Exception`.
- `KeyError` from the success-formatting line if `result` lacks `"key"` or `"node_id"`.

The handler assumes `KeyError` is a user-facing error, for example an unknown node. The exact conditions that produce `KeyError` are defined by `api.set_metadata`.

## Usage Patterns

Typical usage:

```bash
reasons set-metadata belief-1 source "https://example.com"
reasons --db /tmp/reasons.db set-metadata belief-1 reviewed_by "alice"
```

PostgreSQL usage:

```bash
reasons --pg "postgresql://..." --domain-id my-domain \
  set-metadata belief-1 source "docs/readme.md"
```

or with environment variables:

```bash
REASONS_PG_CONNINFO="postgresql://..." \
REASONS_DOMAIN_ID="my-domain" \
reasons set-metadata belief-1 source "docs/readme.md"
```

Because the global backend flags are defined on the top-level parser, they are normally supplied before the subcommand:

```bash
reasons --db reasons.db set-metadata node-1 key value
```

The caller should expect that an API `KeyError` results in process termination rather than a normal Python return. In-process tests typically need to assert `SystemExit` for error cases.

## Dependencies

- `sys` — for stderr and `sys.exit(1)`.
- `reasons.api.set_metadata` — the actual metadata mutation API.
- `_backend_kwargs` from `reasons/cli.py` — selects SQLite vs PostgreSQL and validates PostgreSQL domain configuration.
- `main` / `argparse` setup in `reasons/cli.py` — defines the `set-metadata` subcommand and dispatches to this handler.

## Assumptions Not Enforced by Types

- `args` has the expected `node_id`, `key`, and `value` attributes.
- `args.db` exists whenever the SQLite path is selected.
- `api.set_metadata` raises `KeyError` for user-facing errors such as an unknown node.
- The API result contains `"key"` and `"node_id"` and those values are printable.
- Metadata values are stored or interpreted correctly by the API as raw strings.
- The API handles transactionality and atomicity; the CLI does not roll back on failure.
- The API decides whether setting metadata has any effect on belief truth values or propagation.

## Topics to Explore

- [file] `reasons/api.py` — Contains the real implementation of metadata storage and backend-specific behavior.
- [function] `reasons/api.py:set_metadata` — Shows exactly when `KeyError` is raised, how values are stored, and whether values are parsed.
- [function] `reasons/cli.py:_backend_kwargs` — Explains SQLite vs PostgreSQL dispatch and the early `sys.exit(1)` path for missing domain IDs.
- [file] `tests/test_cli.py` — Demonstrates expected CLI output, error behavior, and likely monkeypatching of `api.set_metadata`.
- [general] `postgres-domain-backend` — Explains why PostgreSQL commands require a domain ID and how environment-variable fallback works.

## Beliefs

- `cmd-set-metadata-catches-only-keyerror` — `cmd_set_metadata` catches `KeyError` from `api.set_metadata` and converts it to stderr output plus `sys.exit(1)`, but other exceptions propagate.
- `cmd-set-metadata-passes-backend-kwargs` — The command forwards `_backend_kwargs(args)` to `api.set_metadata`, so backend selection follows the global `--pg` / `--domain-id` and SQLite `--db` rules.
- `cmd-set-metadata-prints-api-return-values` — The success confirmation uses `result['key']` and `result['node_id']` from the API result rather than the original CLI arguments.
- `cmd-set-metadata-returns-none-on-success` — On success the handler has no explicit return value and prints `Set <key> on <node_id>` to stdout.
- `cmd-set-metadata-passes-value-as-string` — The CLI parser defines `value` as a positional argument with no type conversion, so `api.set_metadata` receives the value as a string.
