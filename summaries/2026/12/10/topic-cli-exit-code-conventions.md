---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: Why the CLI uses `0`/`1` (not argparse's default `2`) for user errors, and where in `main` those codes are raised; `run_cli` silently assumes they are integers.

## Why the CLI uses `0`/`1` instead of argparse’s default `2`

The CLI distinguishes two kinds of failure:

- `0` means success.
- `1` means a validly parsed command failed at the application/domain level: missing node, duplicate ID, access denied, unsupported backend, missing file, etc.
- `2` is argparse’s conventional exit code for command-line usage/syntax errors, e.g. bad flags or missing required arguments.

The observed code does not use `parser.error()` for domain failures. Instead, command handlers print an error to `stderr` and call `sys.exit(1)` explicitly. Examples in `reasons/cli.py` include:

- `cmd_init`: `FileExistsError` → `sys.exit(1)`
- `cmd_add`: `ValueError` → `sys.exit(1)`
- `cmd_add_justification`: `KeyError`, `ValueError` → `sys.exit(1)`
- `cmd_show`: `KeyError` / `PermissionError` → `sys.exit(1)`
- Several `cmd_mark_*`, `cmd_defeat_*`, and `cmd_what_if` paths also use `sys.exit(1)` for unsupported backends or invalid user input.

So `1` is being used as the general application-failure code, while argparse’s `2` remains available for actual CLI parsing errors. This is also the contract asserted by `tests/test_cli.py`, which expects `code == 1` for cases like duplicate init, duplicate add, missing nodes, access denied, and missing files, and `code == 0` for successful commands.

## Where the codes are raised

The console entrypoint is:

- `pyproject.toml:27` — `reasons = "reasons.cli:main"`

`main` is defined at:

- `reasons/cli.py:3390` — `def main():`

However, the provided observations only include `main`’s definition, not its body. So the exact dispatch/raise line inside `main` is not available. What is visible is that `main` dispatches into command handlers such as `cmd_init`, `cmd_add`, `cmd_show`, etc., and those handlers are where the observed `sys.exit(1)` calls occur.

In other words, the propagation is effectively:

```text
reasons.cli:main
  -> command handler such as cmd_add / cmd_show / cmd_init
     -> sys.exit(1) on application error
```

`run_cli` in `tests/test_cli.py:18` does not coerce or validate exit codes:

```python
try:
    main()
except SystemExit as e:
    return stdout.getvalue(), stderr.getvalue(), e.code
return stdout.getvalue(), stderr.getvalue(), 0
```

So it silently assumes:

- normal return from `main()` means success → `0`
- `SystemExit.code` is an integer such as `1`
- if argparse raises `SystemExit(2)`, that would also be returned as `2`

If any code path used `sys.exit("error message")`, `e.code` would be a string. If it used bare `sys.exit()`, `e.code` would be `None`. The test helper would return those values unchanged, and `assert code == 1` would fail. That implicit integer assumption is what makes the `0`/`1` contract load-bearing.

One caveat: the observation `find_cli_exit_and_argparse_handling` reports zero matches even though the visible snippet clearly contains `sys.exit(1)` and `import argparse`. That search result is therefore not reliable evidence of absence; the `read_reasons_cli` content is more useful here.

## Topics to Explore

- [function] `reasons/cli.py:main` — Inspect the full `main` body around line 3390 to confirm how argparse dispatches to `cmd_*` handlers and whether it normalizes any `SystemExit` codes.
- [file] `reasons/cli.py` — Review the parser construction and all `sys.exit(1)` sites to distinguish application errors from argparse usage errors.
- [file] `tests/test_cli.py` — Read `run_cli` and the error assertions to understand the exit-code contract the test suite enforces.
- [general] `argparse-exit-code-2-vs-application-exit-code-1` — Explore the distinction between CLI syntax errors and runtime domain errors.
- [file] `pyproject.toml` — Confirm the console-script entry point mapping for the `reasons` executable.

## Beliefs

- `cli-entrypoint-is-main` — The `reasons` console script maps to `reasons.cli:main` via `pyproject.toml:27`.
- `application-errors-exit-1` — Command handlers in `reasons/cli.py` call `sys.exit(1)` for user/domain failures such as duplicate initialization, missing nodes, access denial, and unsupported backends.
- `success-exit-is-0` — `tests/test_cli.py:run_cli` returns `0` when `main()` returns without raising `SystemExit`.
- `run-cli-returns-systemexit-code-unchanged` — `run_cli` returns `e.code` directly and does not coerce or validate it as an integer.
- `tests-enforce-exit-code-1` — `tests/test_cli.py` asserts `code == 1` for application-level failures such as duplicate additions and missing nodes.
