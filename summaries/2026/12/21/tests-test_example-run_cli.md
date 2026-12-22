---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Function: run_cli in tests/test_example.py

# `run_cli` — In-Process CLI Test Harness

## 1. Purpose

`run_cli` is a test helper that executes the CLI entry point (`reasons.cli.main`) **inside the test process** instead of spawning a `subprocess`. It exists to make CLI-level tests:

- **Fast** — no interpreter startup or process-fork overhead per assertion.
- **Directly assertable** — returns captured stdout/stderr as plain strings plus an exit code, so tests can write `assert "Example:" in stdout` rather than parsing `subprocess.CompletedProcess`.
- **Composable with in-process verification** — because the CLI runs in the same interpreter, tests can immediately check side effects through the `api` layer (e.g., `api.show_node("n1", db_path=db)`).

In this file it's used to verify that `reasons add --example ...` persists an example into node metadata and that `reasons show` renders it.

## 2. Contract

**Preconditions**
- `reasons.cli.main` is importable and callable with **zero arguments** (it must read `sys.argv` itself).
- The CLI's parser accepts `--db` as a **top-level option placed *before* the subcommand**.
- The CLI resolves `sys.stdout` / `sys.stderr` **at write time** (e.g., via `print()`), not through references captured at import time.

**Postconditions**
- Returns `(stdout, stderr, code)`; `sys.argv`, `sys.stdout`, `sys.stderr` are restored to their original values even if `main()` raises.
- The SQLite database at `db_path` may be genuinely created or modified — DB access is **not** mocked.

**Invariants**
- `SystemExit` never escapes this function; it is always converted into the returned exit code.
- Any exception other than `SystemExit` propagates to the test (failing it), but only *after* the patch context restores `sys.*`.

## 3. Parameters

- **`*args`** — variadic strings forming the subcommand and its arguments. These become literal `argv` elements, so **no shell quoting is required or interpreted**: `run_cli("add", "n1", "A belief")` passes `"A belief"` as a single argument (unlike a shell invocation). Edge case: `run_cli()` with no args produces `argv = ["reasons"]`, exercising the CLI's no-subcommand path (typically argparse usage error → exit 2).
- **`db_path`** — keyword-only, optional. If **truthy**, `["--db", db_path]` is inserted at `argv[1]`, i.e., *before* the subcommand. Edge case: any falsy value other than `None` (notably `""`) is silently treated as "no database specified," causing the CLI to fall back to its default DB location — a subtle trap the type system cannot catch.

## 4. Return Value

A 3-tuple `(stdout_text, stderr_text, exit_code)`:

- **`exit_code`** is `0` if `main()` returned normally; otherwise `e.code` from the raised `SystemExit`, with `None` normalized to `0` (matching the shell convention where `sys.exit()` means success).
- Normally `code` is an `int` (argparse errors produce `2`), but **if the CLI calls `sys.exit("some message")`, the string is returned as `code`** — breaking the int contract. Tests in this file only ever assert `code == 0`, so they're unaffected.
- The buffers are drained via `.getvalue()` *after* the `with` block exits. This is safe because the `StringIO` objects are local and independent of the patch state.

## 5. Algorithm

1. **Lazy import** of `main` from `reasons.cli` — defers the (potentially expensive) import until first call; Python's module cache makes subsequent calls cheap.
2. **Build `argv`**: `["reasons"]` (a dummy program name — argparse ignores `argv[0]`), then optionally `["--db", db_path]`, then the caller's args.
3. Allocate two `StringIO` buffers.
4. Enter a compound `patch` context (backslash-continued `with` — pre-3.10 style; parenthesized context managers require 3.10+) replacing `sys.argv`, `sys.stdout`, and `sys.stderr` on the `sys` module object.
5. **Invoke `main()`** inside the try:
   - Normal return → `code = 0`.
   - `SystemExit` → `code = e.code if e.code is not None else 0`.
6. Exit the context (streams restored), return `(stdout.getvalue(), stderr.getvalue(), code)`.

## 6. Side Effects

- **Real CLI execution**: `add`/`update` commands create and mutate the SQLite file at `db_path`. Isolation relies *entirely* on the caller passing a `tmp_path`-based path — the helper provides none itself.
- **Temporary mutation** of `sys.argv`/`sys.stdout`/`sys.stderr`, restored on context exit (including during exception propagation).
- **Module import** of `reasons.cli` on first call.
- **What is *not* redirected**: patching `sys.stdout` swaps a Python attribute, **not file descriptor 1**. Subprocesses spawned by the CLI, or C extensions writing to fd 1/2, bypass capture. Similarly, `logging` handlers created before the patch that hold a reference to the real stderr will not appear in the captured buffer.

## 7. Error Handling

- **`SystemExit`** → caught and converted to the return value. This covers argparse failures (`parser.error()` → `SystemExit(2)` with usage on stderr), `sys.exit(n)`, and bare `sys.exit()` (None → 0).
- **Everything else propagates**: ordinary exceptions *and* other `BaseException`s like `KeyboardInterrupt` (only `SystemExit` is caught). These fail the test — by design, since an unhandled exception in `main()` is a bug worth surfacing.
- Nothing is retried or swallowed silently.

## 8. Usage Patterns

```python
db = str(tmp_path / "test.db")
stdout, stderr, code = run_cli(
    "add", "n1", "A belief", "--example", "reasons add n1 'A belief'",
    db_path=db,
)
assert code == 0
node = api.show_node("n1", db_path=db)          # verify side effect
assert node["metadata"]["example"] == "..."
```

Caller obligations:
- Unpack all three return values.
- Always pass `db_path` backed by pytest's `tmp_path` — omitting it points the CLI at whatever default database it uses.
- Verify outcomes either via stdout string assertions or via the `api` layer.
- Do **not** expect shell semantics: no quoting, globbing, or env-var expansion happens.

## 9. Dependencies

- Module-level imports in the test file: `sys`, `io.StringIO`, `unittest.mock.patch`.
- The system under test: `reasons.cli.main` (lazy).
- Structural dependency on the CLI's argparse layout: `--db` must be defined before subparsers for the constructed `argv` to parse.
- The surrounding *tests* (not the helper) also depend on `reasons.api`.

## Implicit Assumptions (not enforced by types)

1. `main()` takes no parameters and reads `sys.argv` at call time — if it accepted an `argv` argument, patching would be unnecessary; if it cached argv, patching would be ineffective.
2. Output goes through dynamically-resolved `sys.stdout`/`sys.stderr`. Patterns like `from sys import stdout`, module-level `out = sys.stdout`, or pre-built `logging.StreamHandler`s would evade capture.
3. `--db` is a global (pre-subcommand) argparse option — placing it after the subcommand would break every call that passes `db_path`.
4. `SystemExit.code` is `int` or `None`; string exit codes leak through as strings.
5. Truthiness of `db_path` equals presence; `""` silently means "use the default DB."
6. `main()` is finished writing when it returns — no lingering threads/async tasks writing to stdout after the patch context exits.

---

## Topics to Explore

- [function] `reasons/cli.py:main` — The entry point under test; confirm it reads `sys.argv`, defines `--db` before subparsers, and how it dispatches to the `api` layer.
- [file] `tests/test_cli.py` — The broader CLI test suite; compare its harness (likely a `run_cli` variant) and see which flags/edge cases this file doesn't cover.
- [function] `reasons/api.py:add_node` — The API layer used for setup/verification; compare its `example`/`access_tags` handling with the CLI's flag surface.
- [general] `in-process-cli-testing` — Trade-offs of patching `sys.*` vs. `subprocess.run`, click's `CliRunner`, and pytest's `capsys`/`capfd` (the latter captures at fd level, fixing the logging/subprocess gap).
- [general] `argparse-global-options` — How top-level arguments interact with subparsers, and why `--db` placement in `argv` must match the parser definition order.

## Beliefs

- `run_cli-converts-systemexit-to-code` — `run_cli` never lets `SystemExit` propagate; it returns `e.code`, normalizing `None` to `0`, so a CLI "process exit" becomes an ordinary return value inside the test.
- `run_cli-requires-write-time-stream-resolution` — Output capture works only because `main()` resolves `sys.stdout`/`sys.stderr` at write time; cached references (e.g., `from sys import stdout`, pre-built logging handlers) bypass the capture silently.
- `run_cli-places-db-before-subcommand` — The `--db` flag is inserted at `argv[1]` before the subcommand, which requires the CLI to declare it as a top-level argparse option rather than a per-subcommand option.
- `run_cli-performs-unmocked-db-writes` — Commands executed through `run_cli` mutate the real SQLite file at `db_path`; test isolation depends entirely on callers passing a `tmp_path`-backed path.
- `run_cli-returns-string-code-on-string-exit` — If the CLI invokes `sys.exit("message")`, `run_cli` returns the message string as the exit code, violating the int contract that the `code == 0` assertions rely on.
