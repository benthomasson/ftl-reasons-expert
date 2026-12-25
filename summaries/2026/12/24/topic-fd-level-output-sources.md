---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: If adding tests, search for subprocesses, C extensions, `os.write`, or `sys.stdout.buffer` usage because `StringIO` will not capture those.

# Why `StringIO` capture misses subprocess output — and what that means for this repo

## The mechanism

When a test does something like:

```python
buf = io.StringIO()
monkeypatch.setattr(sys, "stdout", buf)
```

it replaces the **Python-level `sys.stdout` object**. Only writes that flow through that object, in the same interpreter, land in `buf`. Four things bypass it entirely:

1. **Subprocesses.** A child spawned by `subprocess.run(...)` inherits the **OS file descriptor** (fd 1), not your Python object. The child writes straight to whatever fd 1 points at — the terminal, or pytest's own fd-level capture. It never passes through the parent's `sys.stdout`. (With `stdout=PIPE`/`capture_output=True`, the output lands in `CompletedProcess.stdout` — still not in your `StringIO`.)
2. **C extensions** (`ctypes`/`cffi`/`Cython`) that write via C-level `printf`/`fwrite`, which target fd 1 directly.
3. **`os.write(1, ...)`** — fd-level, skips `sys.stdout` entirely.
4. **`sys.stdout.buffer.write(...)`** — writes to the underlying binary buffer. If `sys.stdout` is a `StringIO`, this line doesn't silently misbehave; it explodes with `AttributeError: 'StringIO' object has no attribute 'buffer'`. That error in a test is the tell-tale signature of a low-level write path.

Also note: passing `stdout=sys.stdout` to `subprocess.run` fails under a `StringIO` patch, because `StringIO` has no `fileno()`.

## What the observations show for this codebase

**The subprocess hazard is real and pervasive. The other three are absent.**

- `os.write` / `sys.stdout.buffer` search: **0 matches**.
- `ctypes` / `cffi` / `Cython` search: **0 matches**.
- `subprocess` search: **182 matches** (a sample was returned). The core offenders:
  - **`reasons/llm.py`** — the module docstring says it outright: *"Shared LLM invocation via CLI subprocesses and API providers"* (line 1). The invoke function documented at line 282 ("Invoke an LLM via CLI subprocess or API") calls `subprocess.run` at **line 308** and raises `subprocess.TimeoutExpired` at **line 243**. Any test that tries to capture an LLM CLI's chatter with `StringIO` will see nothing.
  - **`reasons/check_stale.py`** — five `subprocess.run` call sites (lines **405, 423, 435, 513, 545**), each paired with a `subprocess.TimeoutExpired` handler (lines **444, 519, 551**).
  - **`reasons/ask.py`** — imports `subprocess` at line 11; timeout handlers at lines **469, 522, 574**.
  - **`reasons/cli.py`** — imports `subprocess` at line **1687**, timeout handling at line **1762**. Since the console entry point is `reasons = "reasons.cli:main"` (pyproject.toml), even an "in-process" call to `main()` in a test can still spawn children whose output a `StringIO` won't see.
  - **`reasons/derive.py`** — imports `subprocess` at line 13.

**No prior capture infrastructure exists.**

- `StringIO|BytesIO` search: **0 matches** — nobody currently monkeypatches stdout with `StringIO`.
- `capsys|capfd|CliRunner` search: **0 matches** — pytest's built-in capture fixtures are unused too (and `CliRunner` is moot: the project has no click/typer dependency; `dependencies = []`).
- `tests/conftest.py` (71 lines) contains only the `pg`/`skip_no_pg` PostgreSQL fixtures and the repo-root cleanliness hooks (`pytest_sessionstart`/`pytest_sessionfinish`). There is no capture fixture to lean on.

**The established test pattern sidesteps capture entirely.**

`tests/test_classify_defeaters.py` patches the subprocess **at its call site** rather than trying to capture anything:

```python
patch("reasons.llm.subprocess.run", return_value=mock_result)   # lines 15, 26, 37, 47, 77, 93, 107
patch("reasons.llm.subprocess.run", side_effect=Exception("timeout"))  # line 54
```

Because `subprocess.run` is mocked, no real child is spawned, no fd is inherited, and there is nothing to capture. This is the pattern to follow for the LLM/CLI subprocess paths.

## Practical guidance when adding tests here

1. **Default to patching the call site** (`reasons.llm.subprocess.run`, or wherever `check_stale.py`/`ask.py`/`cli.py` invoke `subprocess.run`) and asserting on the mocked `CompletedProcess`. Follow `tests/test_classify_defeaters.py`.
2. **If you need the child's real output**, use pytest's `capfd` (fd-level capture), not `StringIO` or `capsys` — `capfd` observes inherited-fd writes from children; `capsys` has the same blind spot as `StringIO`.
3. **If the call uses `capture_output=True`**, assert on `result.stdout` from the (real or mocked) `CompletedProcess` — that's the child's output, and it's deterministic under patching.
4. Since there are **zero** `os.write`, `sys.stdout.buffer`, and C-extension usages, plain `StringIO`/`capsys` is sufficient for anything the *parent process itself* prints. The subprocess family (`llm.py`, `check_stale.py`, `ask.py`, `cli.py`, `derive.py`) is the only leak risk.

## Gaps in the observations

- The subprocess search reports **182 matches** but only a sample was returned. Files outside the sample (e.g., possibly `reasons/mcp_server.py`, since MCP servers communicate over stdio) may also spawn processes — a full audit needs the complete match list.
- We see the `subprocess.run` call sites but **not their arguments** — whether they use `capture_output=True`, `stdout=PIPE`, or inherit fds determines where child output actually lands.
- We haven't observed how `reasons/cli.py:main` emits its own output, though the zero-match low-level-writes search suggests ordinary `print`-style usage.

## Topics to Explore

- [file] `reasons/llm.py` — The subprocess-backed LLM invocation layer (docstring line 1, `subprocess.run` at line 308, `TimeoutExpired` raised at line 243); its redirection arguments determine what any test could ever capture.
- [file] `reasons/check_stale.py` — Five separate `subprocess.run` sites (lines 405–545), each with timeout handling; decide whether to patch each site or refactor them behind a single seam.
- [file] `tests/test_classify_defeaters.py` — The exemplar for testing subprocess-dependent code here: patch `reasons.llm.subprocess.run` with a mock result or exception instead of capturing output.
- [function] `reasons/cli.py:main` — The console entry point that itself imports `subprocess` (line 1687) and handles `TimeoutExpired` (line 1762); in-process CLI tests still hit child processes.
- [general] `capfd-vs-capsys-capture-semantics` — The difference between pytest's fd-level (`capfd`) and sys-level (`capsys`) capture, and why only the former sees subprocess output.

## Beliefs

- `subprocess-output-bypasses-stringio` — Output written by a child spawned via `subprocess.run` goes to the inherited OS file descriptor and is invisible to a `StringIO` installed as `sys.stdout`.
- `llm-invokes-models-via-subprocess` — `reasons/llm.py` invokes LLMs via CLI subprocesses (`subprocess.run` at line 308) in addition to API providers, and raises `subprocess.TimeoutExpired` on timeout (line 243).
- `test-classify-defeaters-patches-subprocess-run` — Every subprocess-dependent test in `tests/test_classify_defeaters.py` works by patching `reasons.llm.subprocess.run` (lines 15–107), never by capturing child-process output.
- `codebase-has-no-low-level-output-paths` — The codebase contains zero matches for `os.write`/`sys.stdout.buffer` and zero for `ctypes`/`cffi`/`Cython`, so subprocesses are the only output source that a `StringIO` capture would miss.
- `tests-have-no-capture-fixtures` — No test uses `StringIO`/`BytesIO`, `capsys`, `capfd`, or `CliRunner`, and `tests/conftest.py` provides only the `pg_api` fixture plus repo-root cleanliness hooks, so any output-capture strategy must be introduced fresh.
