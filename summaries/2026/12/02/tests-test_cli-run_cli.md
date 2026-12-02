---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Function: run_cli in tests/test_cli.py

# `run_cli` — Test Helper for Invoking the CLI

## Purpose

`run_cli` is a **test harness helper** for the `reasons` CLI. It lets tests invoke the real `main()` entry point as if it were launched from a shell, while giving the test full control over:

- the argument vector (`sys.argv`),
- the database path (`--db`), and
- the streams that output goes to (`sys.stdout` / `sys.stderr`),

and then handing back the captured output plus an exit code for assertions. It exists so every CLI test in `tests/test_cli.py` can be written as `out, err, code = run_cli("add", "a", "...", db_path=...)` instead of shelling out or reimplementing `main()`'s argument parsing.

## Contract

**Preconditions**
- `reasons.cli.main` is importable and callable with no arguments.
- `main()` reads its inputs from `sys.argv` and writes to `sys.stdout` / `sys.stderr` (i.e., it does not take explicit args).
- `main()` communicates success/failure either by **returning normally** or by raising `SystemExit` with an **integer** `code` (the tests assume `0` or `1`).
- Optionally, `--db` is a **top-level** flag accepted *before* the subcommand name (e.g. `reasons --db X init`, not `reasons init --db X`), because the helper inserts `--db <path>` right after `argv[0]`.
- The current thread is the process's owning thread; patching `sys.*` is not thread-safe and concurrent test execution would interleave.

**Postconditions**
- `sys.argv`, `sys.stdout`, and `sys.stderr` are **restored** to their original values (the `with patch.object(...)` context managers guarantee this, even when returning from inside the `try/except`).
- Returns a 3-tuple `(stdout_text, stderr_text, exit_code)`.
- Never raises for normal CLI failures — those are expressed as non-zero `exit_code` in the return tuple.

**Invariants**
- `argv[0]` is always the literal string `"reasons"` (the program name).
- If `db_path` is truthy, `argv[1:3] == ["--db", db_path]`; otherwise `argv[1:]` is exactly `list(args)`.
- The return value is always a 3-tuple with string, string, and (usually) an int-ish code.

## Parameters

- `*args: str` — CLI tokens for the subcommand and its flags. Passed through verbatim into `argv` *after* any `--db` prefix. Callers pass strings; passing non-strings (e.g. `None`, `Path`) would be handed to `argparse` unmodified and could misbehave.
- `db_path: Optional[str] = None` — **Keyword-only** (because of `*args`). When truthy, prepends `--db <db_path>` to the argv. Edge case: an **empty string** is falsy, so `db_path=""` would **not** add `--db`. A `pathlib.Path` is always truthy, so `db_path=Path(...)` **would** be inserted (as a `Path`, which is legal for the list but the eventual argparse/`Storage` needs to accept it).

## Return Value

`(stdout: str, stderr: str, code: int | None | str)`

- `stdout` — everything the CLI wrote to `sys.stdout` (via `print`/`sys.stdout.write`).
- `stderr` — everything written to `sys.stderr`.
- `code`:
  - `0` when `main()` **returns normally** (no `SystemExit`).
  - `e.code` when `main()` raised `SystemExit`. This is normally an `int`, but could be `None` (bare `sys.exit()`) or a `str` (e.g. `sys.exit("msg")`) — the tests assume it is an `int`, so this is an implicit contract.

Callers must handle the possibility that `code` is not a strict `0`/`1` int in exotic cases; but in practice the CLI always exits with integer codes and the tests compare with `== 0` / `== 1`.

## Algorithm (walkthrough)

1. Build the argv list starting with `["reasons"]`.
2. If `db_path` is truthy, append `["--db", db_path]` — note this places `--db` **before** any subcommand.
3. Append all `*args` verbatim.
4. Create fresh `StringIO` buffers for stdout and stderr.
5. Enter three `unittest.mock.patch.object` contexts (left-to-right, exited right-to-left):
   - `sys.argv = argv`
   - `sys.stdout = stdout_buf`
   - `sys.stderr = stderr_buf`
6. Call `main()` inside the contexts.
   - If `main()` raises `SystemExit` (argparse error, explicit `sys.exit`, etc.), capture `e.code` and `return (stdout.getvalue(), stderr.getvalue(), e.code)` — the `with` blocks unwrap first, restoring the real `sys.*` attributes, then the tuple is delivered.
7. If `main()` returns normally, fall out of the `with` block and `return (stdout.getvalue(), stderr.getvalue(), 0)`.
8. Any **non-`SystemExit`** exception (bug, `KeyboardInterrupt`, `OSError`, etc.) propagates — it is *not* swallowed.

Because patches are applied *before* `main()` is called and returned from *inside* the `with`, the restore happens deterministically on every path where `main()` returns or raises `SystemExit`.

## Side Effects

- Temporarily mutates the process-global `sys.argv`, `sys.stdout`, `sys.stderr` (restored on exit of the `with`).
- Runs `main()`, which will execute real CLI logic (creating/opening SQLite databases when `init`/`add`/etc. are called, writing files for `export`, etc.).
- The `argv` list object is passed by reference to `patch.object`; if `main()` mutated `sys.argv` in place, the local `argv` list would be mutated too (it is local, so no cross-call leak).
- Not thread-safe / not reentrant-safe in the sense that patching `sys` attributes while another thread reads them is racy. Safe under pytest's normal serial execution.

## Error Handling

- **`SystemExit`** — caught and converted to the third element of the return tuple. No exception escapes.
- **Any other exception** — propagates unchanged. If `main()` has a bug and raises `AttributeError` or `RuntimeError`, the test will see the traceback rather than a fake exit code. This is intentional: it surfaces real failures.
- No explicit error message translation: stderr text comes purely from whatever `main()` writes.
- **Assumption not enforced by types**: `e.code` is numeric. If some path used `sys.exit("message")`, `code` would be that string; tests comparing to `== 0` would quietly fail rather than raising an obvious error.

## Usage Patterns

Typical call from a test:

```python
run_cli("init", db_path=db_path)
out, err, code = run_cli("add", "a", "Premise A", "--sl", "b", db_path=db_path)
assert code == 0
assert "Added a [IN]" in out
```

Caller obligations / gotchas:

- Always pass `db_path=` by keyword (it is keyword-only due to `*args`).
- Order of tokens matters as it does for the real CLI: `run_cli("init", db_path=p)` builds `reasons --db p init`.
- `--db` is placed *before* subcommand args, so any subcommand-level `--db` in `*args` would collide/override; tests do not do this.
- Do not treat a truthy `code` as an "exception"; it is data.
- Do not rely on `sys.stdout` inside the test body — it is restored after `run_cli` returns, but the assertion content is in the returned `out` string.

## Dependencies

- Standard library: `sys`, `io.StringIO`, `unittest.mock.patch`.
- Application: `reasons.cli.main` (imported at module top of `tests/test_cli.py`).
- Used indirectly by every test in `tests/test_cli.py` (plus the `db_path` pytest fixture that produces the temp SQLite path).

## Topics to Explore

- [function] `reasons/cli.py:main` — Understand what `main` actually parses, and whether `--db` is registered as a global (pre-subcommand) option or a per-subcommand option; this determines whether the argument ordering used by `run_cli` is intentional or accidental.
- [general] `cli-exit-code-conventions` — Why the CLI uses `0`/`1` (not argparse's default `2`) for user errors, and where in `main` those codes are raised; `run_cli` silently assumes they are integers.
- [function] `tests/test_cli.py:db_path` — The fixture that materializes a per-test temp SQLite path passed as `db_path=`, which is the reason `run_cli` needs to insert `--db` at all.
- [general] `pytest-stdio-capture-interaction` — How pytest's own capture and `capsys`/`capfd` interact with manually patching `sys.stdout`, and why `StringIO` patching is used instead (also why C-level fd writes would escape capture).
- [file] `reasons/storage.py` — The SQLite storage layer whose state the tests inspect directly (e.g. `Storage(db_path).load().nodes[...].text = ...`) between `run_cli` calls; understanding it explains why these tests need a real on-disk DB per test.

## Beliefs

- `run-cli-patches-global-stdio` — `run_cli` replaces `sys.argv`, `sys.stdout`, and `sys.stderr` for the duration of the `main()` call and restores them via `patch.object` on exit.
- `run-cli-returns-triple` — `run_cli` always returns a 3-tuple `(stdout_str, stderr_str, exit_code)`.
- `run-cli-returns-zero-on-normal-return` — If `main()` returns without raising `SystemExit`, `run_cli` reports an exit code of `0`.
- `run-cli-captures-systemexit-code` — `SystemExit` raised by `main()` is caught, and its `e.code` is returned as the third tuple element rather than propagating.
- `run-cli-does-not-swallow-other-exceptions` — Exceptions other than `SystemExit` (e.g. `AttributeError`, `OSError`) propagate out of `run_cli`.
- `run-cli-places-db-before-subcommand` — When `db_path` is truthy, `--db <db_path>` is inserted immediately after `argv[0]`, i.e. before the subcommand tokens from `*args`.
- `run-cli-assumes-integer-exit-code` — The tests compare `code` to integers; `run_cli` does not normalize `e.code`, so a non-int exit (e.g. `sys.exit("msg")`) would silently break assertions.
