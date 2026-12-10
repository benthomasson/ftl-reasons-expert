---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: How pytest's own capture and `capsys`/`capfd` interact with manually patching `sys.stdout`, and why `StringIO` patching is used instead (also why C-level fd writes would escape capture).

## What the observations show

This repo does **not** use pytest’s built-in capture fixtures. The scan for `capsys|capfd` found **0 matches**, and the scan for `monkeypatch.setattr(... stdout|stderr ...)` also found **0 matches**. `tests/conftest.py` only adds a `pg` marker, checks repo-root cleanliness, and provides `pg_api`; it does not customize or disable pytest capture.

Instead, the tests use a manual helper:

- `tests/test_cli.py:5` imports `StringIO`
- `tests/test_cli.py:23` creates `stdout, stderr = StringIO(), StringIO()`
- `tests/test_cli.py:24-27` patches `sys.argv`, `sys.stdout`, and `sys.stderr`
- `tests/test_cli.py:run_cli` calls `main()`, catches `SystemExit`, and returns `stdout.getvalue(), stderr.getvalue(), e.code`

The same pattern appears in many test modules, e.g. `tests/test_ask.py:29`, `tests/test_ask_mcp.py:146`, `tests/test_contradictions.py:24`, etc.

Production CLI output is ordinary Python-level output: `reasons/cli.py:cmd_init`, `cmd_add`, etc. use `print(...)` and `print(..., file=sys.stderr)`. The broader codebase also emits diagnostics through `print(..., file=sys.stderr)`, e.g. `reasons/ask.py:407-559`. The fd-level scan found **0 matches** for `os.write`, `dup2`, or `fileno`, so there is no current custom C-level/fd writing path.

## Capture layers and how they interact

Think of output capture as three separate layers:

1. **Pytest global capture**
   - Pytest wraps test execution with its capture manager.
   - In fd mode it may redirect OS file descriptors 1/2 via `dup2` and also replace the Python `sys.stdout`/`sys.stderr` objects.
   - In sys mode it replaces the Python stream objects without necessarily redirecting the underlying fds.

2. **`capsys` / `capfd` fixtures**
   - `capsys` captures at the Python `sys.stdout`/`sys.stderr` level. It sees `print()` and other writes that go through those Python objects.
   - `capfd` captures at the file-descriptor level. It sees writes to fd 1/2 even from C extensions or other code that bypasses Python’s `sys.stdout`.
   - A common misunderstanding: `capfd` does **not** see a `print()` if that `print()` was redirected to a `StringIO` and never reached fd 1.

3. **Manual `patch.object(sys, "stdout", StringIO())`**
   - This saves the current Python `sys.stdout` object, installs a `StringIO`, and restores the old object on exit.
   - It is purely Python-level. It does not touch fd 1/2.
   - It works for `print()` because `print()` resolves `file=sys.stdout` at call time.

### Interaction scenarios

| Setup | `print()` to `sys.stdout` | `os.write(1, ...)` / C fd write |
|---|---|---|
| Manual `StringIO` patch only | Goes to `StringIO`; test reads it | Escapes; fd 1 unchanged |
| `capsys` + manual `StringIO` patch | Goes to `StringIO`; `capsys.readouterr()` sees nothing | Escapes `capsys`; may be caught by global fd capture |
| `capfd` + manual `StringIO` patch | Goes to `StringIO`; `capfd` sees nothing | `capfd` sees it; `StringIO` does not |
| Pytest global fd capture + manual `StringIO` patch | Goes to `StringIO`; global pytest capture sees nothing | Global pytest capture may see it, but the test’s `StringIO` does not |

So if you combine `capsys` with `patch.object(sys, "stdout", StringIO())`, the manual patch wins for Python-level output. `capsys` will be empty for that section because its capture object was temporarily replaced by the `StringIO`. The `patch.object` context manager then restores pytest’s capture object when the `with` block exits.

## Why this repo uses `StringIO` instead

The `run_cli` helper in `tests/test_cli.py` wants a deterministic, per-call text buffer:

- It runs `main()` directly.
- It catches `SystemExit` and returns the exit code.
- It needs exact `out` and `err` strings for assertions like `"Initialized" in out`.
- It is a plain function, not a pytest fixture, so every test does not need to accept a `capsys` parameter.
- Each `run_cli(...)` call gets a fresh `StringIO`, which is convenient when one test performs several CLI operations in sequence, e.g. `init`, then `add`, then `status`.

Given that the CLI emits everything through `print()` and `file=sys.stderr`, `StringIO` is sufficient. `capsys` would also work, but would require fixture plumbing and careful `readouterr()` calls between multiple CLI invocations. `capfd` would be unnecessary because there are no fd-level writes in the observed code.

## Why C-level fd writes escape `StringIO`

`StringIO` is a Python object, not an OS file descriptor. It has no real `fileno()` and cannot intercept writes made to fd 1/2.

Code like:

```python
os.write(1, b"hello")
```

or a C extension calling `printf()` writes directly to the process file descriptor. Patching `sys.stdout` does not change fd 1. Therefore:

- `print("hello")` respects `sys.stdout` and is captured by `StringIO`.
- `os.write(1, b"hello")` ignores `sys.stdout` and escapes `StringIO`.
- `capfd` would be needed to capture that fd-level write.
- `capsys` would not capture it either, because `capsys` is Python-stream-level.

The observations show no `os.write`, `dup2`, or `fileno` usage in this codebase, so the `StringIO` approach is aligned with the current implementation. If future code adds subprocess output, C-extension output, or explicit fd writes, the tests would need `capfd` or a separate fd-capture mechanism.

**Missing from the observations:** the exact pytest configuration (`pyproject.toml`, `pytest.ini`, `setup.cfg`, or CLI flags) is not shown, so the precise global capture mode cannot be confirmed. However, the test suite’s manual `StringIO` patching is independent of that global mode: it captures Python-level writes and ignores fd-level writes regardless of pytest’s global capture setting.

## Topics to Explore

- [file] `tests/test_cli.py` — Defines `run_cli`, the central helper that patches `sys.argv`, `sys.stdout`, and `sys.stderr` with `StringIO` and normalizes `SystemExit`.
- [function] `reasons/cli.py:main` — Entry point invoked by `run_cli`; inspect how command handlers print to stdout/stderr and call `sys.exit`.
- [general] `pytest-capture-modes` — Compare sys-level `capsys`, fd-level `capfd`, and global pytest capture to see which writes each layer observes.
- [file] `tests/conftest.py` — Confirms there is no project-specific capture configuration; only marker registration, root hygiene, and the `pg_api` fixture are present.
- [general] `fd-level-output-sources` — If adding tests, search for subprocesses, C extensions, `os.write`, or `sys.stdout.buffer` usage because `StringIO` will not capture those.

## Beliefs

- `tests-use-stringio-not-capsys` — The observed test suite contains zero uses of `capsys` or `capfd` and instead patches `sys.stdout`/`sys.stderr` with `StringIO`.
- `run-cli-patches-python-streams` — `tests/test_cli.py:run_cli` replaces `sys.argv`, `sys.stdout`, and `sys.stderr` using `unittest.mock.patch.object` and returns `StringIO.getvalue()` plus the `SystemExit` code.
- `stringio-capture-requires-python-level-writes` — `StringIO` capture only sees writes made through `sys.stdout`/`sys.stderr`; it does not alter OS file descriptors 1/2.
- `cli-output-uses-print-and-sys-stderr` — CLI command handlers in `reasons/cli.py` emit normal output via `print(...)` and errors via `print(..., file=sys.stderr)`, matching the `StringIO` helper.
- `no-fd-level-writes-observed` — The observed codebase has zero matches for `os.write`, `dup2`, or `fileno`, so no current production output bypasses Python-level streams.
