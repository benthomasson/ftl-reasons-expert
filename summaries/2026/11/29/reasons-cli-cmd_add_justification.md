---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Function: cmd_add_justification in reasons/cli.py

## `cmd_add_justification` — Explanation

### Purpose

`cmd_add_justification` is the CLI handler for the `reasons add-justification` subcommand. It wraps `api.add_justification(...)`, normalizes raw `argparse` values (which may be `None`) into empty strings, prints a human-readable summary of the resulting truth-value change and cascade, and emits a "multi-premise" advisory tip when applicable. It exists purely as a formatting/error-handling shim; all belief-network logic lives in `reasons.api`.

### Contract

- **Preconditions**
  - `args` is an `argparse.Namespace` populated by `main()`'s subparser for `add-justification`. It must have `node_id`, and may have `sl`, `cp`, `unless`, `label`, `namespace`, `any`, `db`, and (optionally) `pg` / `domain_id`.
  - The target `node_id` is expected to exist already — this command adds a justification to an **existing** node, it does not create one.
  - Either `--sl`, `--cp`, and/or `--unless` should be supplied; otherwise the antecedent/outlist strings are `""`, which `api.add_justification` will presumably treat as a degenerate (and likely invalid) request.
- **Postconditions**
  - On success: a justification row is inserted (or the API raises). The function prints `Added justification to <node_id>`, the truth-value transition `OLD → NEW`, an optional `Cascade: ...` line, and possibly a `Tip:` block from `_warn_multi_premise`.
  - On failure: an error message is written to `stderr` and the process exits with status 1 (via `sys.exit(1)`).
- **Invariants**
  - The function itself returns `None`; it never returns a result object. The dispatched CLI command has no return contract beyond side effects.
  - The `api.add_justification` return dict is assumed to contain `node_id`, `old_truth_value`, `new_truth_value`, and `changed` (an iterable of node IDs). `premise_count` is optional.

### Parameters

`args` — `argparse.Namespace` with these expected attributes:

| Attribute | Type | Notes |
|---|---|---|
| `node_id` | `str` | Required positional argument |
| `sl` | `str \| None` | Comma-separated antecedents for an SL justification. `None` normalized to `""` |
| `cp` | `str \| None` | Comma-separated antecedents for a CP justification. Same normalization |
| `unless` | `str \| None` | Comma-separated outlist (nodes that must be OUT). Same normalization |
| `label` | `str \| None` | Free-form label for the justification |
| `namespace` | `str \| None` | Passed via `--namespace/-n`. Wrapped in `getattr(..., None)` defensively |
| `any` | `bool` | Set by `--any` (store_true). Wrapped in `getattr(..., False)` defensively |
| `db` | `str` | SQLite path, consumed by `_backend_kwargs` |
| `pg` / `domain_id` | `str \| None` | Optional PG backend override, consumed by `_backend_kwargs` |

The function does **not** validate `node_id` or `sl`/`cp`/`unless` content itself — validation is delegated entirely to `api.add_justification`. Note that `--any` and a multi-premise `--sl` interact: `_warn_multi_premise` uses both to decide whether to print the "requires ALL premises" tip.

Edge cases:
- All of `sl`/`cp`/`unless` empty → most likely rejected by the API with `ValueError`.
- Unknown `node_id` → API raises `KeyError`, which is caught.
- `--pg` without `--domain-id` → `_backend_kwargs` calls `sys.exit(1)` *before* entering the try body (well, actually it's evaluated as part of the call expression), so the process exits without the specific `Error:` prefix from this handler.

### Return Value

Returns `None` in all code paths. The CLI dispatcher (`commands[args.command](args)` in `main()`) ignores the return value. Callers must inspect stdout/stderr and the process exit code instead.

### Algorithm

1. Enter a `try` block.
2. Build kwargs for `api.add_justification`:
   - `node_id` straight from args.
   - `sl`, `cp`, `unless`, `label` normalized with `or ""`.
   - `namespace` and `any_mode` fetched via `getattr` to tolerate alternate callers (test harnesses, programmatic invocation) that may not populate those attributes.
   - Spread `**_backend_kwargs(args)`, which returns `{"db_path": args.db}` for SQLite or `{"pg_conninfo": ..., "domain_id": ...}` for PostgreSQL.
3. Call `api.add_justification`. The returned dict must have at least `node_id`, `old_truth_value`, `new_truth_value`, `changed`.
4. Print the "Added justification to X" line.
5. Print `  Truth value: OLD → NEW` using the string values from the result dict.
6. If `result["changed"]` is truthy (non-empty list), print `  Cascade: a, b, c` — the join of node IDs that flipped due to the re-propagation.
7. Call `_warn_multi_premise(premise_count, any_mode)` — which prints multiple `Tip:` lines only when `premise_count >= 3` and `--any` was **not** used. `premise_count` is read with `.get(..., 0)`, defaulting to 0 if the API didn't populate it.
8. `except (KeyError, ValueError)`: print `Error: <message>` to `stderr` and call `sys.exit(1)`.

### Side Effects

- **Database mutation** — via `api.add_justification`. Adding a justification triggers truth-value re-propagation, which may cascade to dependent nodes.
- **Stdout writes** — several `print()` calls on success.
- **Stderr write + process exit** — `print(..., file=sys.stderr)` followed by `sys.exit(1)` on error.
- **Potential early exit from `_backend_kwargs`** — if `pg` is set without a domain id, `_backend_kwargs` itself calls `sys.exit(1)` (a `SystemExit`, which is *not* caught by `except (KeyError, ValueError)`). This bypasses the local error message and produces the `_backend_kwargs` message instead.

### Error Handling

| Source | Exception | Handled? |
|---|---|---|
| `api.add_justification` when `node_id` is unknown | `KeyError` | ✅ caught → stderr + exit 1 |
| `api.add_justification` for invalid antecedent IDs / malformed SL / bad `--any` combination | `ValueError` | ✅ caught → stderr + exit 1 |
| `_backend_kwargs` for missing domain id in PG mode | `sys.exit(1)` (SystemExit) | ❌ not caught, exits with the helper's message |
| API-level database/file errors, `TypeError` from unexpected dict shape, `BrokenPipeError` from `print` | other | ❌ propagate to Python's default traceback |

One subtle inefficiency: the exception handler prints only `str(e)`. If the underlying `KeyError` produced a tuple-style message, users still see the raw repr-like output — acceptable here because the API is expected to raise well-formed key errors like `KeyError("Unknown node: foo")` so `str(e)` yields `'Unknown node: foo'` (with quotes). This is a minor cosmetic issue, but worth noting when reading outputs.

### Usage Patterns

Invoked from `main()`:

```python
commands = { ..., "add-justification": cmd_add_justification, ... }
commands[args.command](args)
```

Typical CLI usage:

```bash
reasons add-justification my-node --sl a,b,c --label "from-rule-7"
reasons add-justification my-node --sl a,b,c --any          # OR semantics
reasons add-justification my-node --cp a,b --unless blocker
reasons --pg "host=..." --domain-id dom1 add-justification my-node --sl a,b
```

Caller obligations:
- Argument parser must set all attributes described above.
- The `node_id` must already exist, or the command exits with code 1.
- Tests can pass a namespace-like object via `SimpleNamespace` or similar — the `getattr` guards on `namespace` and `any` exist specifically to make that safe.

### Dependencies

- `from . import api` — the sole semantic dependency (`api.add_justification`).
- `import sys` — `stderr`, `exit(1)`.
- `_backend_kwargs(args)` — resolves the `db_path` vs `pg_conninfo`/`domain_id` split.
- `_warn_multi_premise(premise_count, any_mode)` — prints the multi-premise advisory.
- `argparse` — supplies the namespace, but only the shape is relied on; nothing from argparse is imported in this function.

### Assumptions Not Enforced by Types

- `args.sl`, `args.cp`, `args.unless`, `args.label` may be `None` or strings; treated as strings via `or ""`. If a caller passed e.g. a list, code would silently produce odd results.
- `result` is assumed to be a `dict` with the exact keys used; there is no schema validation. A rename in `api.add_justification`'s return dict would cause a `KeyError` inside the `try` block — but note that `KeyError` is caught here, so the user would see `Error: 'changed'` instead of a clean explanation. This is a latent debugging hazard.
- `result["changed"]` is assumed to be an iterable of strings.
- `_warn_multi_premise` is called even when the API call produced an `--any` expansion — in that case the count passed in as `premise_count` is expected to reflect the *original* premise count (or 0 if absent), not the number of justifications created. The `.get(..., 0)` absorbs the case where `--any` mode doesn't put `premise_count` in the dict.
- Assumes printing to stdout is safe; a broken pipe will bubble up as an uncaught `BrokenPipeError`.

## Topics to Explore

- [function] `reasons/api.py:add_justification` — The real implementation whose return dict shape this function depends on; a good place to verify what `changed`, `premise_count`, and the truth-value fields actually contain.
- [function] `reasons/cli.py:_backend_kwargs` — Decides SQLite vs PostgreSQL; the silent `sys.exit(1)` inside this helper is the one path in `cmd_add_justification` that bypasses the local `except` handler.
- [function] `reasons/cli.py:_warn_multi_premise` — Explains the exact threshold (`premise_count >= 3` and `not any_mode`) and the guidance it prints.
- [file] `tests/test_cli.py` — Covers dispatch, argparse wiring, and (likely) asserts the print format that `cmd_add_justification` emits — useful for understanding the implicit output contract.
- [general] `sld-resolution-semantics` — The underlying semantics of SL/CP justifications and outlists, which explain why a single justification can flip a node's truth value and cascade to dependents.

## Beliefs

- `cmd-add-justification-is-a-thin-cli-wrapper` — `cmd_add_justification` calls `api.add_justification` and only formats its return dict; all belief-network logic lives in `reasons.api`.
- `cmd-add-justification-requires-existing-node` — The function never creates a node; a missing `node_id` manifests as a `KeyError` raised by the API, caught here, and results in `sys.exit(1)`.
- `backend-kwargs-may-exit-outside-exception-handler` — `_backend_kwargs(args)` may call `sys.exit(1)` on its own (when `--pg` is given without a domain id), and this `SystemExit` is **not** caught by the local `except (KeyError, ValueError)` clause.
- `any-mode-suppresses-multi-premise-tip` — When `args.any` is true, `_warn_multi_premise` is a no-op even if `premise_count >= 3`, because `--any` expands the SL into per-premise justifications rather than a single multi-premise AND.
- `premise-count-is-optional-in-result-dict` — The handler reads `result.get("premise_count", 0)`, so `api.add_justification` is allowed to omit `premise_count` from its return dict without triggering a `KeyError`.
