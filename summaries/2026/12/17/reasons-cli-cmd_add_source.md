---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Function: cmd_add_source in reasons/cli.py

# `cmd_add_source`

## Purpose

`cmd_add_source` is the CLI handler for the `reasons add-source` subcommand. It is a thin adapter between `argparse` (which produces a `Namespace` from command-line flags) and `reasons.api.add_source` (the backend function that actually persists the source record). It exists so the CLI layer stays free of business logic: parse flags → call `api.add_source` → format a short confirmation for the terminal.

It is registered in the dispatch table in `main()` as:

```python
"add-source": cmd_add_source,
```

and invoked as `commands[args.command](args)`.

## Contract

**Preconditions**
- `args` is the `argparse.Namespace` produced by the `add-source` subparser, and therefore exposes:
  - `node_id` (positional, required)
  - `source_ref` (positional, required)
  - `type`, `url`, `label` (optional, `default=""`)
  - `db` (global default `api.DEFAULT_DB`), and possibly `pg`, `domain_id` / `project_id`
- `args.node_id` refers to an existing node in the target backend (`api.add_source` raises `KeyError` if not — that is the only error this handler anticipates).
- The backend selected by `_backend_kwargs(args)` is reachable.

**Postconditions (success)**
- The source row is persisted by `api.add_source`.
- A single line is printed to stdout: `Added source #<id> to <node_id>`.
- The function returns `None` implicitly.

**Postconditions (error)**
- When `api.add_source` raises `KeyError` (typically "node not found"), the exception string is printed to stderr, and the process exits with code `1`. No confirmation line is printed.

**Invariants**
- The function does not mutate `args`.
- No output is printed to stdout when an error is raised.

## Parameters

A single positional argument, `args`, which is an `argparse.Namespace`. The relevant attributes:

| Attribute | Source | Type | Notes |
|---|---|---|---|
| `node_id` | positional | `str` | Required. Target node ID. |
| `source_ref` | positional | `str` | Required. Free-form string (`repo:path/file.md`, URL, etc.). |
| `type` | `--type` | `str` | Mapped to `source_type`. Default `""`. **No `choices=` constraint**, unlike `add --source-type`. |
| `url` | `--url` | `str` | Mapped to `source_url`. Default `""`. Not validated as a URL. |
| `label` | `--label` | `str` | Free-form human label. Default `""`. |
| `db`, `pg`, `domain_id`, `project_id` | globals | see `_backend_kwargs` | Consumed only to build backend kwargs. |

Because all three optional fields already have `default=""` in the parser, `getattr(args, "type", "")` (and `"url"`, `"label"`) is redundant defensiveness — it exists because many other `cmd_*` functions call `_backend_kwargs` and `getattr` on Namespaces that may lack attributes for older subcommands. Here it can never fall back.

## Return Value

`None`. The caller (`main()`'s dispatch) does not inspect a return value; process exit is driven entirely by either `sys.exit(1)` inside the handler or Python returning normally.

## Algorithm

1. Call `_backend_kwargs(args)`:
   - If `--pg` / `REASONS_PG_CONNINFO` is set, require a domain ID (`--domain-id`, deprecated `--project-id`, or env). If missing, print an error and `sys.exit(1)`.
   - Otherwise returns `{"db_path": args.db}`.
2. Call `api.add_source(node_id, source_ref, source_type=..., source_url=..., label=..., **_backend_kwargs)`.
3. If `api.add_source` raises `KeyError`:
   - Print `Error: <exception>` to stderr.
   - `sys.exit(1)`.
4. Print the confirmation line, indexing `result["source_id"]` and `result["node_id"]`.

Note the evaluation order: `_backend_kwargs(args)` runs inside the `try` (as part of the call expression), so a `sys.exit(1)` from missing PG config behaves identically to an expected error path (process exits 1, nothing printed to stdout).

## Side Effects

- **Database mutation**: A source row is inserted via `api.add_source` (SQLite or Postgres, chosen by `_backend_kwargs`).
- **Stdout**: One confirmation line on success.
- **Stderr**: One `Error: ...` line on a caught `KeyError`.
- **Process exit**: `sys.exit(1)` on `KeyError`, or via `_backend_kwargs` if PG is configured without a domain ID.
- No file I/O, no environment changes, no prints on the success path beyond the one line.

## Error Handling

- **Caught**: only `KeyError`, sourced from `api.add_source` — practically "node not found". This matches the pattern in `cmd_retract`, `cmd_tag`, `cmd_untag`, etc.
- **Not caught here but would still exit 1**: `_backend_kwargs` may `sys.exit(1)` if `--pg` is set with no domain ID.
- **Not caught at all**: `ValueError` from `api.add_source` (e.g., invalid source reference) would propagate out of `cmd_add_source` and produce a traceback. Compare `cmd_add_justification` / `cmd_add`, which catch `(KeyError, ValueError)`. This is a real inconsistency — if `add_source` ever learns to raise `ValueError`, this handler will regress into an ugly traceback.
- **Fragile**: `result["source_id"]` and `result["node_id"]` are read **outside** the `try`. If `api.add_source` returns a malformed result dict lacking either key, the `KeyError` will NOT be caught — it will produce an uncaught traceback during string formatting. The `try/except` only guards the API call, not the result formatting.

## Usage Patterns

Dispatched from `main()` for the `add-source` subcommand. Typical CLI:

```bash
reasons add-source belief-42 src/auth/client.py:login \
    --type code --url https://github.com/org/repo/blob/main/src/auth/client.py \
    --label "login implementation"
```

Or in PG mode:

```bash
reasons --pg "postgresql://..." --domain-id my-domain \
    add-source belief-42 docs/foo.md --type document
```

Caller obligations: none beyond providing a valid Namespace; the function controls exit code and output directly.

## Dependencies

- `.api` (`add_source`) — the actual persistence layer.
- `_backend_kwargs(args)` (same file) — selects SQLite vs Postgres and enforces the domain-ID requirement for PG.
- `sys`, `print` — for stderr and exit status.
- `getattr` — used defensively around `type`/`url`/`label`.

## Assumptions Not Enforced by Types

1. **`args.type` is a plain string**, but `add --source-type` validates against `["code", "document", "self-description", "derived"]`. `add-source --type` does not — a typo like `--type documnet` is accepted by the CLI and passed through.
2. **`api.add_source` returns a dict with `source_id` and `node_id`** — there is no schema, and any missing key crashes with an uncaught `KeyError` (see Error Handling).
3. **The node exists** — enforced only at runtime, via whatever `KeyError` happens to surface.
4. **`args` came from the `add-source` parser** — nothing checks that `node_id` and `source_ref` are present; a hand-built Namespace would raise `AttributeError`.
5. **Only `KeyError` represents user-facing failure** — the handler does not know about `ValueError` / `PermissionError` / backend connection errors.

## Topics to Explore

- [file] `tests/test_cli.py` — See how `cmd_add_source` is exercised; whether it covers missing-node, missing-domain-id, and malformed-result paths.
- [function] `reasons/api.py:add_source` — Understand exactly which exceptions it can raise and what its return dict guarantees; this determines whether the current `except KeyError` is correct or under-defensive.
- [function] `reasons/cli.py:_backend_kwargs` — The gatekeeper for SQLite-vs-Postgres selection; it can `sys.exit(1)` before `api.add_source` is even called.
- [general] `cli-error-handling-consistency` — Compare which exceptions each `cmd_*` handler catches; there is an inconsistent mix of `KeyError`, `(KeyError, ValueError)`, and `(KeyError, ValueError, IndexError)` across the file.
- [general] `argparse-type-shadowing` — Why `getattr(args, "type", "")` shadows the builtin and why the `default=""` in the parser already makes the `getattr` fallback unreachable.

## Beliefs

- `cmd-add-source-catches-only-keyerror` — The handler catches `KeyError` from `api.add_source` but lets `ValueError` propagate uncaught, unlike `cmd_add_justification` and `cmd_remove_justification`.
- `cmd-add-source-result-keys-not-in-try` — `result["source_id"]` and `result["node_id"]` are read outside the `try`, so a malformed return dict produces an uncaught `KeyError`.
- `cmd-add-source-type-unvalidated` — The `add-source --type` flag has no `choices=` constraint, while `add --source-type` restricts input to four known values.
- `cmd-add-source-pg-requires-domain-id` — PG mode requires `--domain-id` (or `REASONS_DOMAIN_ID`); `_backend_kwargs` exits with code 1 before `add_source` is called if it is absent.
- `cmd-add-source-node-id-is-positional` — Both `node_id` and `source_ref` are required positionals enforced by argparse, so the handler never has to validate their presence at runtime.
