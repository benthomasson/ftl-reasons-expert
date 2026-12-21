---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: There is no integration test hitting a real CLI, so a CLI behavior change (arg parsing, JSON envelope, trust prompt) would pass CI and only fail in production.

# Why CI Is Blind to CLI-Level Breakage

## The short version

Every "CLI" test in this repo runs `reasons.cli.main()` **inside the pytest process**, with `sys.argv`, `sys.stdout`, and `sys.stderr` swapped for in-memory fakes. Nothing in the test suite ever executes the real `reasons` console script — and nothing ever executes the external `gemini` CLI that `reasons/llm.py` shells out to. The production execution path (setuptools' entry-point wrapper, real file descriptors, OS-visible exit codes, the installed-package import context, and the external binary's flag/JSON contract) has zero coverage.

## What the harness actually does

The whole 1,807-line `tests/test_cli.py` file routes through one helper (`run_cli`, lines ~17–30):

```python
def run_cli(*args, db_path=None):
    argv = ["reasons"]
    if db_path:
        argv += ["--db", db_path]
    argv += list(args)
    stdout, stderr = StringIO(), StringIO()
    with patch.object(sys, "argv", argv), \
         patch.object(sys, "stdout", stdout), \
         patch.object(sys, "stderr", stderr):
        try:
            main()
        except SystemExit as e:
            return stdout.getvalue(), stderr.getvalue(), e.code
    return stdout.getvalue(), stderr.getvalue(), 0
```

To be fair, this is better than unit-testing the `cmd_*` handlers directly — it goes through `main()`, so the argparse tree, dispatch, exit codes *raised via `SystemExit`*, and most `print` formatting are exercised in-process (`test_stats_json` even round-trips a JSON envelope with `json.loads(out)`). But three production seams are structurally invisible to it.

## Seam 1: The entry-point wrapper and exit-code conversion

`pyproject.toml` (lines ~25–27) declares the real entry points:

```toml
[project.scripts]
reasons = "reasons.cli:main"
reasons-mcp = "reasons.mcp_server:main"
```

The console script setuptools generates from this is essentially `sys.exit(main())`. Now look at the harness's fallback line: `return ..., 0`. It assumes that a `main()` which returns *without* raising `SystemExit` means "exit 0". If `main()` ever returns a nonzero int instead of calling `sys.exit` — one refactor away — every test still reports code 0 while the installed binary exits nonzero. We can't confirm whether `main()` is disciplined about this because its body is in the unread portion of `reasons/cli.py` (only ~200 of 4,468 lines were read). That's exactly the kind of drift nobody notices without a process-level test.

The same seam hides packaging failures: tests import `from reasons.cli import main` from the source tree, so a typo in the scripts table, a package missing from `packages = ["reasons", "reasons_lib"]`, or a new top-level module would pass CI and produce `command not found` / `ImportError` on a real install. Similarly, `reasons/cli.py` imports `version` from `importlib.metadata` (~line 12), which resolves against an *installed* distribution in production but behaves differently in a source checkout.

## Seam 2: The process boundary

`patch.object(sys, "stdout", StringIO())` replaces the Python-level object, **not file descriptor 1**. Encoding under a non-UTF-8 locale, `BrokenPipeError` when piping to `head`, stdout/stderr interleaving, and interactive `input()` prompts (stdin is never patched) all live only at the fd/process level. Notably, `reasons_lib/cli.py` — a 3-line `from reasons.cli import *` shim that skips underscore names like `_backend_kwargs` and depends on `__all__` — is a second import surface no test touches.

## Seam 3: The external `gemini` CLI contract

The "trust prompt" and half the "JSON envelope" risk live here. `reasons/llm.py:51` and `:188` hardcode the external command:

```python
"gemini": ["gemini", "--skip-trust", "-o", "json", "-p", ""]
```

`--skip-trust` suppresses gemini's interactive trust dialog; `-o json` selects its machine-readable output envelope. And `tests/test_llm.py:30–39` "tests" this by asserting the exact same literals back:

```python
assert resolve_model_cmd("gemini") == ["gemini", "--skip-trust", "-o", "json", "-p", ""]
```

That's a tautology — the test compares the code against itself. If the gemini CLI renames `--skip-trust`, changes its JSON schema, or starts prompting interactively, the constructed argv still matches the hardcoded expectation, CI stays green, and the first real invocation hangs on a prompt or fails to parse output. No test ever runs the gemini binary.

## Tracing the three named risks

- **Arg parsing**: flag renames and bad-arg errors *would* mostly be caught in-process (argparse's `SystemExit(2)` is captured, and tests assert on codes/strings). What slips through: return-vs-raise exit-code semantics, entry-point resolution, `importlib.metadata` behavior, and anything fd-level.
- **JSON envelope**: `stats --json` is round-tripped via `json.loads` — but against a `StringIO`, and only for `stats`. Suspiciously, the repo search for `envelope|json\.dumps` returned **0 matches** despite `json.loads(out)` implying a `json.dumps` somewhere in the unread 4,268 lines — so we can't even enumerate the other `--json` emitters. The gemini `-o json` envelope is entirely untested against real output, and the MCP server (`reasons-mcp`, which speaks JSON-RPC over stdio) has no observed tests at all.
- **Trust prompt**: the only trust-related CLI surface in the observations is `--skip-trust` for the external gemini binary (`reasons/llm.py:51,188`). The `"beliefs are trusted"` strings at `reasons/api.py:235,346` and `reasons/import_agent.py:52` are node *text*, not prompts. If an interactive trust confirmation exists inside `reasons` itself, it's in the unread code — and Seam 2 means the harness would be blind to it anyway.

## Confirming evidence and what's missing

The search for `subprocess|CliRunner|sys\.argv|console_script` across the tests returned **0 matches** — nothing anywhere in the test suite spawns a process (the harness's `patch.object(sys, "argv", ...)` doesn't even contain the literal `sys.argv`, but the absence of `subprocess`/`CliRunner` is the decisive signal). However, the observations are insufficient to fully characterize the risk:

1. **`main()`'s body** (`reasons/cli.py` beyond ~line 200 of 4,468) — can't confirm exit-code discipline or enumerate subparsers/`--json` flags.
2. **Lines 300–1807 of `tests/test_cli.py`** — the search suggests no subprocess tests, but the rest of the file is unseen.
3. **`.github/workflows/tests.yml`** — the sole workflow, unread. Does CI `pip install .` and invoke the installed `reasons`, or just run `pytest` from source? If the latter, the console script is never even *generated* in CI.
4. **How `reasons/llm.py` executes the gemini command and parses its JSON** — the round-trip contract is invisible.
5. **Any tests for `reasons-mcp`** — none appear in the observations.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — The sole CI workflow; check whether it installs the package and ever invokes the `reasons`/`reasons-mcp` console scripts, or only runs pytest from the source tree.
- [function] `reasons/cli.py:main` — How exit codes are produced (return value vs `sys.exit`), how the argparse tree is assembled, and where `json.dumps` emits the `--json` envelopes.
- [file] `reasons/llm.py` — How the gemini command list is executed and how its `-o json` output is parsed; the full external-CLI contract including `--skip-trust`.
- [file] `tests/test_cli.py` — Lines 300–1807, to confirm no subprocess-based tests exist and to inventory which `--json` outputs are round-tripped.
- [general] `console-script-packaging` — How `[project.scripts]` wrappers are generated (`sys.exit(main())`) and why in-process `main()` tests can't cover entry-point resolution, installed imports, or `importlib.metadata` version lookups.

## Beliefs

- `cli-tests-invoke-main-in-process` — Every CLI test drives `reasons.cli.main()` inside pytest with patched `sys.argv`/`sys.stdout`/`sys.stderr`, and a search of the tests for `subprocess`, `CliRunner`, or `console_script` returns zero matches, so no test executes the installed `reasons` executable.
- `run-cli-fallback-masks-nonzero-returns` — `run_cli` reports exit code 0 whenever `main()` returns without raising `SystemExit`, while the console-script wrapper generated from `[project.scripts]` applies `sys.exit(main())`, so the harness and the real CLI agree only if `main()` always returns `None` or exits via `SystemExit`.
- `llm-tests-assert-argv-literals` — `tests/test_llm.py:30–39` asserts `resolve_model_cmd` returns the exact hardcoded argv `["gemini", "--skip-trust", "-o", "json", "-p", ""]` (matching `reasons/llm.py:51` and `:188`), verifying only string construction, not that the gemini binary accepts those flags or emits the expected JSON.
- `pyproject-declares-two-console-scripts` — pyproject.toml declares both `reasons = "reasons.cli:main"` and `reasons-mcp = "reasons.mcp_server:main"`, and no observed test covers `reasons-mcp` or the wrapper generation itself.
- `stats-json-envelope-tested-in-process-only` — The `stats --json` envelope is validated via `json.loads(out)` in `test_stats_json`, but only through the StringIO harness, and the repo search for `envelope|json\.dumps` returned no matches, leaving all other JSON emission points in `cli.py` unenumerated.
