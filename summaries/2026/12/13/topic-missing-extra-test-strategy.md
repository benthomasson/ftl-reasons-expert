---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: Explore whether missing-extra behavior could be tested through subprocesses, importlib, or CI install matrices instead of `monkeypatch` / `sys.modules`.

## Explanation

The observations do **not** show any existing `monkeypatch` or `sys.modules` usage in tests: both searches returned `total_count: 0`. They also show no observed tests for `ModuleNotFoundError`, `ImportError`, `ImportWarning`, or optional-dependency markers such as `importorskip`, `skipif`, `optional`, `extra`, or `missing`. So the question is less “replace an existing monkeypatch approach” and more “add missing-extra coverage in a more realistic way.”

The packaging side is clear: `pyproject.toml:11` has `dependencies = []`, and `pyproject.toml:13-23` defines the optional extras: `test`, `pg`, `test-pg`, `cluster`, `mcp`, `api`, `vertex`, `langfuse`, `openai`, and `llm`. Pytest is configured to collect from `tests` at `pyproject.toml:32-33`. A CI workflow exists at `.github/workflows/tests.yml`, but its contents were not provided, so we cannot tell whether it already has install-matrix coverage.

### What should test “missing-extra” behavior?

Yes, missing-extra behavior can be tested without `monkeypatch` / `sys.modules`, but the right tool depends on what behavior is being tested.

1. **CI install matrix — best primary approach**

   Use jobs/install combinations such as:

   - base install: `pip install -e ".[test]"` with no optional runtime extra
   - per-extra install: `pip install -e ".[test,pg]"`, `".[test,cluster]"`, etc.

   This is the most faithful way to test whether the package imports and behaves correctly when an optional dependency is genuinely absent or present. It exercises `pyproject.toml` metadata, packaging, and real import resolution. For missing-extra behavior, the base-only job should assert that ordinary imports succeed and that optional-feature use fails with a clear error or graceful fallback. Extra-enabled jobs should assert the positive path.

   This is especially important because `dependencies = []` at `pyproject.toml:11` means the base install deliberately excludes all optional runtime dependencies.

2. **Subprocesses — best for real import-time behavior**

   A subprocess can run a fresh Python interpreter:

   ```python
   subprocess.run([sys.executable, "-c", "import reasons"], ...)
   ```

   or invoke a CLI entry point such as `reasons` from `pyproject.toml:25-27`. This avoids `sys.modules` caching and better simulates a user’s environment. It is useful for verifying:

   - top-level package imports without optional extras
   - optional feature modules fail with an actionable error
   - CLI commands fail or degrade cleanly
   - import warnings appear as expected

   The limitation is that the subprocess inherits the current environment. If the optional extra is installed locally, the subprocess will still see it. A base-only CI job or a temporary virtualenv is needed to guarantee absence.

3. **`importlib` — useful for availability checks, weaker for full behavior**

   `importlib.util.find_spec("psycopg")` can assert that an optional dependency is absent in a base-only environment. `importlib.import_module(...)` can then exercise the actual import path in a fresh interpreter/subprocess.

   However, `importlib` alone cannot hide an installed package without custom import hooks or `sys.modules` manipulation. For “missing extra” testing, `importlib` is best used as a precondition check inside a CI matrix or subprocess test, not as a replacement for environment isolation.

### Practical recommendation

Use a **CI install matrix as the source of truth**, with **subprocess-based tests** for import-time and CLI behavior. Use `importlib.util.find_spec` to assert environment preconditions or to branch tests between “extra installed” and “extra missing” jobs. Avoid adding `monkeypatch` / `sys.modules` unless there is a specific lazy-import unit test that cannot be exercised through an isolated process.

Because the observed source search for `ModuleNotFoundError|ImportError|except ImportError|TYPE_CHECKING` returned zero matches, we cannot currently identify the exact optional-import guard sites. That may mean optional imports are dynamic, absent, or implemented in a form not caught by the pattern. The target modules and expected error messages still need to be located.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — The workflow exists but its install/test matrix is not visible; inspect whether base-only and per-extra jobs already exist.
- [file] `pyproject.toml` — The extras at `pyproject.toml:13-23` define the possible CI matrix dimensions and optional dependency groups.
- [general] `missing-extra-import-sites` — Search source for lazy imports, dynamic imports, CLI error paths, and optional feature modules to identify what behavior should be asserted.
- [general] `subprocess-test-harness` — Design a small helper that runs `sys.executable -c` or CLI commands with controlled environment variables and asserts exit codes/stderr.
- [general] `optional-dependency-test-strategy` — Decide which assertions belong in base-only jobs versus extra-enabled jobs, and how to avoid skipping missing-extra tests accidentally.

## Beliefs

- `base-project-dependencies-are-empty` — `[project].dependencies` is `[]` at `pyproject.toml:11`, so optional runtime features must come from extras.
- `optional-dependencies-defined-in-pyproject` — `pyproject.toml:13-23` defines `test`, `pg`, `test-pg`, `cluster`, `mcp`, `api`, `vertex`, `langfuse`, `openai`, and `llm` extras.
- `no-monkeypatch-or-sys-modules-test-usage-observed` — The observed test searches for `monkeypatch` and `sys.modules` both returned zero matches.
- `no-import-error-or-optional-marker-tests-observed` — The observed searches for `ModuleNotFoundError|ImportError|ImportWarning` and `importorskip|skipif|optional|extra|missing` returned zero matches in tests.
- `ci-workflow-content-not-observed` — `.github/workflows/tests.yml` exists, but its contents were not provided, so its current install matrix cannot be assessed.
