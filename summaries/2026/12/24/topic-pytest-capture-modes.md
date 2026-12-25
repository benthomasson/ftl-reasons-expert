---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: Compare sys-level `capsys`, fd-level `capfd`, and global pytest capture to see which writes each layer observes.

# Capture layers in this suite: sys-level `capsys`, fd-level `capfd`, and global capture

## The baseline: this repo runs pytest's capture defaults

Three pieces of evidence pin down the capture configuration:

1. **`pyproject.toml`** — `[tool.pytest.ini_options]` contains exactly one key: `testpaths = ["tests"]`. No `addopts`, no `--capture` override, no `-s`. So global capture runs at pytest's default mode: **fd-level** (`--capture=fd`), where pytest `dup2`s file descriptors 1 and 2 into temp files around every test.
2. **`tests/conftest.py`** — 71 lines, none touching capture. `pytest_configure` only registers the `pg` marker; `pytest_sessionstart`/`pytest_sessionfinish` enforce repo-root hygiene; the only fixture defined there is `pg_api`, which talks to PostgreSQL, not to streams.
3. **CLAUDE.md** documents the run command `uv run --extra test pytest tests/ -v` — no capture flags there either.

So: **global fd capture implicitly wraps all 211 tests**, and the only per-test capture fixture used anywhere is `capsys`. `capfd` has **zero matches** in the entire codebase.

## The three layers, side by side

| | Global capture (`--capture=fd`, default) | `capsys` | `capfd` |
|---|---|---|---|
| Mechanism | `dup2` fd 1/2 → temp files, session-wide | Replaces `sys.stdout`/`sys.stderr` with in-memory buffers | `dup2` fd 1/2 → temp files, per-test |
| Observes | Every write hitting the OS fds: `print`, C extensions, subprocesses | Only writes resolving `sys.stdout`/`sys.stderr` **at call time** | Same as global capture, but per-test |
| Read API | None in-test; content surfaces only in failure reports ("Captured stdout call") | `readouterr()` → `.out`/`.err`, resets buffer | Same as capsys |
| Lifetime | Whole session; **suspended while a capture fixture is active** | Fixture setup → teardown of one test | Same |
| Used here | Everywhere, implicitly | 7 tests in 3 files | Never |

## Which writes each layer observes — in this repo

Two greps describe the *writer* side of the ledger:

- `subprocess|os\.write|dup2|fileno` → **0 matches**
- `sys\.(stdout|stderr)` → **0 matches**

Combined with `dependencies = []` in `pyproject.toml` (the CLI, `reasons = "reasons.cli:main"`, is stdlib-only), this says: nothing writes at fd level, and nothing binds a reference to `sys.stdout`/`sys.stderr` at import time — the classic capsys escape hatch. All CLI output therefore flows through call-time resolution of `sys.stdout` (`print()` or argparse-style writes), which is exactly the subset `capsys` observes.

| Write kind | Global (fd) | capsys | capfd |
|---|---|---|---|
| `print()` from `reasons.cli` (presumed writer) | ✅ | ✅ | ✅ |
| Stream cached before capsys starts (e.g. module-level `logging.StreamHandler()`) | ✅ | ❌ | ✅ |
| `os.write(1, ...)` | ✅ | ❌ | ✅ |
| Subprocess inheriting fd 1 | ✅ | ❌ | ✅ |
| Any fd-level write **during one of the 7 capsys tests** | ❌ — global capture is suspended; escapes to the terminal | ❌ | would have caught it |

The last row is the trap to remember: when `capsys` is requested, pytest suspends global capture for that test, so fd-level output produced then goes to the real terminal — invisible to the test *and* to the failure report. That's the scenario `capfd` exists for, and it can't arise in this suite today because rows 2–4 are empty sets.

## The seven capsys tests

All 14 matches resolve to 7 tests, each calling `readouterr()` exactly once after running a command:

- **`tests/test_roundtrip.py`** — `test_show_displays_accepted_pr(self, db, capsys)` (line 108) reads at 118; `test_show_omits_when_absent(self, db, capsys)` (121) reads at 130. Both assert on `show` output.
- **`tests/test_search_sources.py`** — `test_text_output(tmp_path, capsys)` (110→120), `test_json_output` (124→134), `test_no_results_message` (139→149). These keep only `.out` and discard `.err`.
- **`tests/test_source_type.py`** — `test_show_displays_source_type(self, db, capsys)` (52→61), `test_show_omits_when_absent(self, db, capsys)` (64→73) — a structural mirror of the roundtrip pair.

Two shapes worth noticing:

- The `(self, db, capsys)` signatures only work for **pytest-style classes** (plain classes named `Test*`); pytest does not inject fixtures into `unittest.TestCase` methods.
- `readouterr()` empties the buffer. Since each test reads once at the end, there's no incremental-capture pattern — a future test running two commands would need to read between them.

Why `capsys` and not global capture? Global capture has no programmatic read API — it exists for failure reports. Why not `capfd`? It observes strictly more, but everything it would add is provably absent, and the narrowest layer that sees 100% of the writes under test is the right default. Here that's sys-level.

## What the observations don't establish

- **The actual emission code.** `reasons/cli.py` was never read and `print(` was never grepped. "All output is sys-level" is an inference from zero-match greps plus `dependencies = []`, not a confirmed fact.
- **How the tests invoke the CLI.** Only matched lines were shown, not bodies. Zero `subprocess` matches strongly suggests in-process invocation, but that's the single fact the whole "capsys suffices" argument rests on.
- **Where `db` is defined.** `tests/conftest.py` defines only `pg_api`; the `db` fixture used at `test_roundtrip.py:108` and `test_source_type.py:52` must live in the test modules or a nested conftest.
- **Grep scope** for the writer patterns (tests/ vs whole repo) isn't stated, though the capsys/capfd greps clearly covered tests/.
- **CI invocation.** If CI passed `-s` or `--capture=no`, the global layer would vanish; only the local command in CLAUDE.md was observed.

## Topics to Explore

- [function] `reasons/cli.py:main` — Confirm how `show` and `search` emit output (`print` vs argparse); this decides whether capsys's sys-level swap can observe every byte the tests assert on.
- [file] `tests/test_search_sources.py` — Read the full bodies of the three capsys tests to confirm the CLI runs in-process and see how `tmp_path` source files feed the search output.
- [general] `db-fixture-origin` — Track down where the `db` fixture (requested at tests/test_roundtrip.py:108 and tests/test_source_type.py:52) is defined, since tests/conftest.py only provides `pg_api`.
- [general] `capture-matrix-experiment` — Write a throwaway test mixing `print()`, `os.write(1, ...)`, and a subprocess under capsys vs capfd to empirically verify the observation matrix above.
- [repo] `pytest` — Read `_pytest/capture.py` (`CaptureManager.suspend_global_capture`, `FDCapture`, `SysCapture`) to confirm the suspend/resume interplay and what happens to unread fixture output at teardown.

## Beliefs

- `global-capture-runs-at-fd-default` — The suite runs with pytest's default fd-level global capture: `pyproject.toml`'s `[tool.pytest.ini_options]` sets only `testpaths`, and `tests/conftest.py` never modifies capture.
- `capsys-is-the-only-capture-fixture` — capsys is the only capture fixture in the suite (7 tests across test_roundtrip.py, test_search_sources.py, test_source_type.py); capfd appears nowhere in the repo.
- `no-writer-bypasses-capsys` — Greps for `subprocess|os\.write|dup2|fileno` and `sys\.(stdout|stderr)` return zero matches, so no code path writes below the sys level that capsys could miss.
- `output-assertions-target-show-and-search` — The seven capsys tests assert on CLI output only for the `show` command (4 tests) and the `search` command (3 tests).
- `db-fixture-not-in-root-conftest` — The `db` fixture used in test_roundtrip.py and test_source_type.py is not defined in tests/conftest.py (which defines only `pg_api`), so it must live in the test modules or a nested conftest.
