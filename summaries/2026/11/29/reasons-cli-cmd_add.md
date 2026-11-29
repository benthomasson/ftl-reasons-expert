---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Function: cmd_add in reasons/cli.py

# `cmd_add` — `reasons/cli.py`

## Purpose

`cmd_add` is the CLI handler for the `reasons add` subcommand. It is a **thin wrapper** around `reasons.api.add_node`: it normalizes a handful of string arguments coming from `argparse`, delegates the actual belief-creation logic to the API layer, prints a one-line confirmation, and optionally prints a hint about multi-premise SL assumptions.

The file's docstring states the design intent: "Thin wrappers around reasons.api — each command calls an api function and formats the result dict for terminal output." `cmd_add` follows this exactly — it contains almost no business logic.

## Contract

- **Preconditions**
  - `args` is an `argparse.Namespace` produced by the `add` subparser in `main()`. Required attributes: `node_id`, `text`. Other expected attributes are populated by the parser (`sl`, `cp`, `unless`, `label`, `source`, `source_url`, `namespace`, `any`, `access_tags`, `example`, `source_type`, `accepted_pr`, `db`, and optionally `pg`/`domain_id`/`project_id`).
  - `_backend_kwargs(args)` must be able to resolve a backend — either `db_path` (SQLite default) or `pg_conninfo` + `domain_id`. If `--pg` is set but `--domain-id` is missing, `_backend_kwargs` calls `sys.exit(1)` before this function reaches `api.add_node`.
- **Postconditions (success)**: the belief is persisted, one line is written to stdout, and possibly a multi-premise tip is printed. Returns `None`.
- **Postconditions (failure)**: a `ValueError` from `api.add_node` is caught, an error line is written to stderr, and the process exits with code `1`. No return value.
- **Invariants**
  - `access_tags` (the local variable) is either `None` or a `list[str]` of non-empty stripped tokens.
  - Fields normalized with `or ""` are never `None` when passed to the API (`sl`, `cp`, `unless`, `label`, `source`, `source_url`, `source_type`, `accepted_pr`).
  - Fields carried via `getattr(..., default)` and *not* `or ""`-normalized (`namespace`, `example`) may be `None`.

## Parameters

`args` — an `argparse.Namespace`. Relevant attributes:

| Attribute | Type | Notes |
|---|---|---|
| `node_id` | `str` | Positional. Required by `api.add_node`. |
| `text` | `str` | Positional. Belief text. |
| `sl`, `cp`, `unless` | `str \| None` | Comma-separated antecedent IDs. `None` becomes `""`. |
| `label` | `str \| None` | Justification label. Normalized to `""`. |
| `source` | `str \| None` | Provenance string (`repo:path`). Normalized to `""`. |
| `source_url` | `str \| None` | Normalized to `""`. |
| `namespace` | `str \| None` | Passed through unchanged (None allowed). |
| `any` | `bool` | `--any` flag; forwarded as `any_mode`. Also used for the tip check. |
| `access_tags` | `str \| None` | Comma-separated string, *not* a list. Split/stripped here before forwarding. |
| `example` | `str \| None` | Passed through unchanged. |
| `source_type` | `str \| None` | One of `code`, `document`, `self-description`, `derived` (parser-enforced). `None` → `""`. |
| `accepted_pr` | `str \| None` | Normalized to `""`. |
| `db`, `pg`, `domain_id`, `project_id` | mixed | Consumed by `_backend_kwargs`. |

Edge cases:
- `args.access_tags = ""` → treated as falsy, so `access_tags` stays `None`.
- `args.access_tags = "a, b ,,c"` → `["a", "b", "c"]`.
- `--pg` without `--domain-id` → `_backend_kwargs` exits before this function runs.
- `args.any` is read via `getattr(args, "any", False)` — defensive against reuse from other subparsers, but in practice the parser always defines it.

## Return Value

Always returns `None`. Control flow diverges via side effects only:
- Success path: prints `Added <id> [<truth_value>] (<type>)` to stdout. Optionally calls `_warn_multi_premise`, which may print additional lines.
- Error path: prints `Error: <e>` to stderr and raises `SystemExit(1)`.

Callers (the dispatcher in `main()`) do not inspect the return value; the exit code is the observable result.

## Algorithm

1. **Parse access tags.** Initialize `access_tags = None`. If `getattr(args, "access_tags", None)` is truthy, split on `,`, strip each token, and drop empty strings. The result is a `list[str]` or `None` — never `[]` (because `"".split(",")` is `[""]`, which gets filtered, but the outer guard means we only enter when the raw value is truthy).
2. **Call the API.** Construct a single call to `api.add_node` with all fields. Note three distinct forwarding strategies:
   - **Required fields**: `node_id`, `text` passed raw.
   - **`or ""` normalization**: `sl`, `cp`, `unless`, `label`, `source`, `source_url`, `source_type`, `accepted_pr` — treats `None` and `""` identically.
   - **Plain passthrough**: `namespace`, `example` — preserve `None` so the API can distinguish "not set" from "empty".
   - **`getattr` + default**: `namespace`, `example`, `source_type`, `accepted_pr`, `any` — defensive for reusability.
   - **`**_backend_kwargs(args)`** expands to `{"db_path": ...}` or `{"pg_conninfo": ..., "domain_id": ...}`.
3. **Print confirmation.** `result` is expected to be a dict with `node_id`, `truth_value`, and `type` keys. Accesses with `[]` (KeyError if missing — not caught).
4. **Warn on multi-premise SL.** `result.get("premise_count", 0)` defaults to `0`. Passed with `args.any` (via `getattr`) to `_warn_multi_premise`, which prints advice if count ≥ 3 and `any` is False.
5. **On `ValueError`** from `api.add_node`, print the message to stderr and `sys.exit(1)`. The exception is *not* re-raised.

## Side Effects

- **Database mutation** via `api.add_node` (SQLite write or Postgres transaction).
- **stdout**: one success line; possibly additional tip lines from `_warn_multi_premise`.
- **stderr**: error line on `ValueError`.
- **Process termination**: `sys.exit(1)` on `ValueError`; also possible `sys.exit(1)` from `_backend_kwargs` if `--pg` is used without `--domain-id`.
- **No filesystem access directly** — the CLI relies on `api` for all I/O.

## Error Handling

| Source | Exception | Handling |
|---|---|---|
| `api.add_node` | `ValueError` | Caught, printed to stderr, `sys.exit(1)` |
| `api.add_node` | `KeyError`, `RuntimeError`, `PermissionError`, etc. | **Uncaught** — propagates as a Python traceback |
| `result['node_id']`, `result['truth_value']`, `result['type']` | `KeyError` if API response is malformed | Uncaught |
| `_backend_kwargs` | `sys.exit(1)` for missing `--domain-id` under `--pg` | No recovery |
| `args.access_tags.split` | `AttributeError` if not a string | Uncaught (assumes argparse produces a string) |

This is the typical CLI pattern: catch the domain-level error type (`ValueError`) that `api` uses to signal validation problems, let programming errors surface as tracebacks. Note the asymmetry with `cmd_add_justification`, which catches `(KeyError, ValueError)` because that API path can raise `KeyError` for missing node IDs.

## Usage Patterns

Invoked exclusively via the dispatcher at the bottom of `main()`:

```python
commands = { ..., "add": cmd_add, ... }
...
commands[args.command](args)
```

Typical invocation:
```
reasons add my-belief "Belief text" --sl a,b --source repo:file.py --access-tags public,internal
```
which becomes `cmd_add(args)` where `args.access_tags == "public,internal"` and the local variable `access_tags == ["public", "internal"]`.

**Caller obligations**: none beyond constructing a valid namespace. The caller does not need to inspect any return value.

## Dependencies

- `reasons.api.add_node` — the actual belief creation
- `reasons.cli._backend_kwargs` — resolves SQLite vs Postgres backend, may exit the process
- `reasons.cli._warn_multi_premise` — the multi-premise SL hint helper
- `sys` (via `sys.stderr`, `sys.exit`) and the `add` subparser in `main()` (defines which attributes exist)

## Assumptions Not Enforced by Types

- `args.access_tags`, if present, is a **string** — the function calls `.split(",")` directly. If someone reused `cmd_add` with a pre-split list, it would fail with `AttributeError`.
- `api.add_node` returns a dict with keys `node_id`, `truth_value`, `type` (accessed via `[]`, not `.get()`); missing keys become `KeyError` tracebacks.
- The `add` subparser is the only caller — `getattr` fallbacks exist but aren't strictly needed. Any future reuse from `propose-add` or similar would only be safe if all defaults match.
- `--pg` requires `--domain-id` to be set (`_backend_kwargs` enforces this by exiting the process).
- `api.add_node` signals bad user input via `ValueError` specifically — other error classes are pass-through.

## Topics to Explore

- [function] `reasons/api.py:add_node` — Where the belief is actually persisted; the shape of the returned dict and the semantics of `premise_count` live here.
- [function] `reasons/cli.py:_backend_kwargs` — The SQLite-vs-Postgres selection logic that all commands depend on; also the source of the `--domain-id` requirement.
- [function] `reasons/cli.py:_warn_multi_premise` — The heuristic that suggests `--any` for 3+ premise SL justifications; explains CLI's UX contract around multi-premise.
- [file] `tests/test_cli.py` — Shows how `cmd_add`'s stdout format and error paths are asserted (e.g. `Added X [IN] (SL)` line).
- [file] `reasons/cli.py` (the `add` subparser in `main()`) — Enumerates the exact attribute names and allowed values (`source_type` choices, etc.) that `cmd_add` assumes exist.

## Beliefs

- `cmd-add-catches-only-valueerror` — `cmd_add` catches only `ValueError` from `api.add_node`; all other exception types propagate.
- `cmd-add-exits-on-valueerror` — On `ValueError`, `cmd_add` writes to stderr and calls `sys.exit(1)`; it never returns a value.
- `access-tags-is-none-or-list` — The local `access_tags` variable is always `None` or a `list[str]` of stripped, non-empty tokens — never an empty list.
- `cmd-add-normalizes-optional-strings` — Fields `sl`, `cp`, `unless`, `label`, `source`, `source_url`, `source_type`, `accepted_pr` are normalized to `""` before the API call; `namespace` and `example` are not.
- `cmd-add-requires-domain-id-for-pg` — When `--pg` is set, `cmd_add` cannot proceed without `--domain-id`, because `_backend_kwargs` exits the process first.
