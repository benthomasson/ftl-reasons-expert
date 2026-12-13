---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: Why `cmd_verify` (and `cmd_derive`, `cmd_review_*`) deliberately swallow no exceptions while `cmd_retract`, `cmd_show`, `cmd_add` catch `KeyError`/`ValueError` and call `sys.exit(1)`.

The short answer is: **the CLI is not applying one global exception policy; it distinguishes “expected, user-actionable command errors” from “workflow/environment/programmer errors.”** Single-object CRUD/read commands such as `cmd_add`, `cmd_retract`, and `cmd_show` translate expected domain exceptions into a clean stderr message plus exit code 1. Orchestration commands such as `cmd_derive` and likely `cmd_verify`/`cmd_review_*` either handle failures deeper in the call stack, report them via returned status/values, or let unexpected exceptions propagate so a traceback exposes the bug.

One important caveat: the provided `reasons/cli.py` excerpt returns only lines 1–2000, so the actual bodies of `cmd_verify` (`reasons/cli.py:2537`) and `cmd_review_beliefs` / `cmd_review_justifications` / `cmd_review_premises` (`reasons/cli.py:2687`, `2850`, `2915`) are **not visible**. The exact behavior of those functions cannot be confirmed from the observations alone.

## What the visible code shows

### Simple commands catch expected API errors

`cmd_add` starts at `reasons/cli.py:42` and wraps `api.add_node(...)`:

```python
try:
    result = api.add_node(...)
    ...
except ValueError as e:
    print(f"Error: {e}", file=sys.stderr)
    sys.exit(1)
```

This matches the test expectation in `tests/test_cli.py` that a duplicate add exits with code 1 and prints an error.

`cmd_retract` at `reasons/cli.py:139` does the same for `KeyError` around `api.retract_node(...)`, and `cmd_show` at `reasons/cli.py:531` catches both `KeyError` and `PermissionError` around `api.show_node(...)`.

Those exceptions are expected command-level failures:

- missing node → `KeyError`
- invalid input / duplicate node → `ValueError`
- access denial → `PermissionError`

For those commands, the desired CLI UX is a one-line error, not a Python traceback.

### `cmd_derive` does not follow the same pattern, but it is not exception-free

`cmd_derive` starts at `reasons/cli.py:1858`. It does **not** catch `KeyError`/`ValueError` around its whole body, but it is not “no exception handling” either:

- It explicitly validates things like missing prompt files, mutually exclusive flags, and cluster import failures, printing an error and calling `sys.exit(1)`.
- It delegates most work to `_derive_one_round`, which catches broad `Exception` around `api.export_network(...)` and returns `-1`.
- `_derive_one_round` also catches `FileNotFoundError`, `subprocess.TimeoutExpired`, and generic `Exception` around `invoke_model(...)`, returning `-1`.
- `cmd_derive` checks `if added < 0: sys.exit(1)`.

So `cmd_derive` uses a different error model: **handle high-risk external/workflow failures near the operation that can fail, return a status, and let unexpected programming errors in parsing/validation/application bubble up.** Catching only `KeyError`/`ValueError` at the top of `cmd_derive` would be too narrow and could hide which round or stage failed.

### The exception-pattern search result is unreliable

The observation `cli_exception_patterns_reasons` reports zero matches for:

```text
except (KeyError|ValueError)|sys\.exit\(1\)
```

But the provided `reasons/cli.py` content clearly contains many `except (KeyError, ValueError)` blocks and `sys.exit(1)` calls. That means the search summary is not valid evidence for “`cmd_verify` catches nothing.” The pattern itself or its escaping appears wrong. Do not rely on that zero-match result.

## Likely design rationale

The visible code supports this convention:

1. **Catch exceptions where the API contract makes them expected user/domain errors.**
   - `cmd_add`, `cmd_retract`, `cmd_show`, `cmd_add_justification`, etc. sit directly on top of one API call whose failure modes are known.
   - A `KeyError` or `ValueError` usually means “you typed a bad ID” or “that operation is invalid,” so exit 1 with a concise message is appropriate.

2. **Do not broadly catch in multi-stage workflow commands.**
   - Commands like `cmd_derive` perform network export, prompt building, model invocation, proposal parsing, proposal validation, application, and report writing.
   - A `KeyError` in that pipeline may be a bug in proposal parsing or validation, not a user typo.
   - Swallowing it into `Error: ...` and `sys.exit(1)` would make debugging harder and might skip report/cost-summary paths.

3. **Use result/status-driven exits for check/review-style commands.**
   - The codebase already uses “result says there is a problem, then exit 1” patterns elsewhere, e.g. `cmd_check_stale`, `cmd_check_quotes`, and `cmd_check_integrity`.
   - `cmd_verify` and `cmd_review_*` are likely in that family: they inspect many nodes and report findings, rather than translating one API `KeyError` into a single CLI error.

4. **The premise is only partly supported.**
   - `cmd_derive` has explicit validation exits and helper-level broad catches.
   - `cmd_verify` and `cmd_review_*` are outside the returned excerpt, so the claim that they “deliberately swallow no exceptions” cannot be verified from the supplied observations.

## Topics to Explore

- [function] `reasons/cli.py:cmd_verify` — Inspect the actual body at line 2537; the excerpt stops before it, so determine whether it uses result-based exit codes or lets exceptions propagate.
- [function] `reasons/cli.py:_derive_one_round` — Study how it returns `-1` on network/model failures and how `cmd_derive` converts that into `sys.exit(1)`.
- [function] `reasons/cli.py:cmd_review_beliefs` — Compare the three `cmd_review_*` commands to see whether they aggregate per-node errors rather than aborting on the first exception.
- [file] `tests/test_cli.py` — Check coverage for `verify`, `derive`, and `review-*`; the provided search found no direct test references, so behavior may be under-tested.
- [general] `cli-error-handling-convention` — Search all command handlers to separate “catch expected API exceptions” commands from “return status and exit nonzero” commands.

## Beliefs

- `cli-command-boundary-translates-domain-errors` — `cmd_add`, `cmd_retract`, and `cmd_show` catch expected API errors such as `ValueError`, `KeyError`, and `PermissionError`, print to stderr, and call `sys.exit(1)`.
- `derive-delegates-workflow-failures-to-return-status` — `cmd_derive` relies on `_derive_one_round` returning negative values for load/model failures and exits when `added < 0`.
- `derive-helper-catches-broad-exceptions` — `_derive_one_round` catches broad `Exception` around `api.export_network` and `invoke_model`, converting those failures into return value `-1`.
- `verify-review-handlers-are-not-in-observation` — The provided `reasons/cli.py` content covers only lines 1–2000, so the implementations of `cmd_verify` at line 2537 and `cmd_review_*` at lines 2687+ are unavailable.
- `exception-pattern-search-is-invalid` — The reported zero matches for the exception-pattern search contradicts the visible `except (KeyError, ValueError)` blocks in `reasons/cli.py`, so that search result should not be used as evidence.
