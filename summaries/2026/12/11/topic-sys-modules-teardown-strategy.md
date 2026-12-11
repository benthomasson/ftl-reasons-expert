---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: Decide whether tests use `monkeypatch.delitem(sys.modules, ...)` (auto-restored, recommended) vs manual `del sys.modules[...]` (leaks between tests).

## Decision

Based on the gathered observations, the tests use **neither** pattern:

- Manual `del sys.modules[...]`: **0 matches**
- `monkeypatch.delitem(sys.modules, ...)`: **0 matches**
- Any `sys.modules` reference in tests: **0 matches**
- Any `delitem` usage in tests: **0 matches**

`tests/conftest.py` also contains no `sys.modules` manipulation. Its cleanup behavior is limited to:

- `pytest_sessionfinish(...)` at **lines 30–41**, which detects new files/directories in the repository root, not Python module cache leaks.
- The `pg_api` fixture at **lines 48–70**, which creates and deletes PostgreSQL test data, not imported modules.

So, for the searched test scope, there is **no evidence that tests manipulate `sys.modules` at all**. The recommended pattern, `monkeypatch.delitem(sys.modules, ...)`, is not currently used, and there is also no manual `del sys.modules[...]` leakage to fix.

If future tests need to remove entries from `sys.modules`, they should use `monkeypatch.delitem(sys.modules, module_name, raising=False)` because `monkeypatch` restores the entry automatically after the test. Manual `del sys.modules[...]` should be avoided because it can leak module-cache state between tests.

Caveat: the observations do not describe the full search configuration or whether “in_tests” covered every possible test helper. But within the reported data, including `tests/conftest.py`, there is no usage of either pattern.

## Topics to Explore

- [file] `tests/conftest.py` — Shared fixtures only manage database state and repository-root artifacts, not Python import/module-cache cleanup.
- [general] `test-search-scope` — Confirm which directories and globs were covered by the “in_tests” searches, especially helpers outside `tests/`.
- [general] `monkeypatch-usage-patterns` — Search all `monkeypatch.` usage to see whether pytest’s auto-restoring fixture is used for other resources.
- [general] `module-import-isolation-policy` — Check whether the project has conventions for dynamically imported modules, `importlib.reload`, or import-cache isolation.
- [general] `sys-modules-leak-detection` — Consider whether a lint rule or test assertion should detect future `sys.modules` mutations if module-cache isolation becomes important.

## Beliefs

- `tests-do-not-reference-sys-modules` — The gathered test search reports zero matches for `sys.modules` in tests.
- `tests-do-not-use-manual-sys-modules-deletion` — The gathered search reports zero matches for `del sys.modules`.
- `tests-do-not-use-monkeypatch-delitem-for-sys-modules` — The gathered search reports zero matches for `monkeypatch.delitem(sys.modules`.
- `conftest-does-not-clean-module-cache` — `tests/conftest.py` contains no `sys.modules` manipulation and only cleans database state plus repository-root artifacts.
- `session-finish-guard-detects-file-artifacts-not-module-leaks` — `pytest_sessionfinish` in `tests/conftest.py` lines 30–41 compares repository-root entries and does not inspect Python module state.
