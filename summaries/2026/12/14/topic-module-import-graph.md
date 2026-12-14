---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Topic: Verify whether the intended dependency direction is actually enforced across the flat package.

## Verification: Is the `reasons_lib → reasons` direction enforced?

### Intent

Per `CLAUDE.md` ("Project Structure"), `reasons_lib/` is described as a **"backwards-compat shim — re-exports from reasons/"**, and the `reasons_lib/__init__.py` docstring says "use `import reasons` instead." So the intended direction is:

```
reasons_lib  ──depends on──▶  reasons
reasons      ──must NOT depend on──▶  reasons_lib
```

Both are flat top-level packages (no subpackages), confirmed by `pyproject.toml`:

```toml
[tool.setuptools]
packages = ["reasons", "reasons_lib"]
```

`reasons` is also the only package wired into entry points (`reasons = "reasons.cli:main"`, `reasons-mcp = "reasons.mcp_server:main"`).

### Evidence the direction currently holds

1. **`reasons_lib` → `reasons` is present.**
   - `reasons_lib/__init__.py:2` — `from reasons import *` (line 2 of the 3-line file).
   - `reasons_lib/api.py` — `from reasons.api import *` (shown in `imports_in_reasons_lib_api.from_imports[0]`).
   Both shim files re-export the real package.

2. **`reasons` → `reasons_lib` is absent.**
   - `reasons_depends_on_reasons_lib` grep for `reasons_lib` across `reasons/`: `total_count: 0`, `matches: []`.
   - `imports_in_reasons_api` (the only inspected `reasons` module) shows only relative imports resolved to `reasons` internals — `Justification` (from `reasons/__init__.py`), `Network` (from `.network`), `Storage`/`PROPOSALS_SCHEMA` (from `.storage`), plus `pubsub` — **none** reference `reasons_lib`.

So the dependency arrow points the correct way in the current source.

### Important caveat: one observation is internally inconsistent

The `reasons_lib_imports_reasons` grep reports **`total_count: 0`, `matches: []`** with pattern `^\s*(from|import)\s+reasons\b`. That contradicts the file content we already hold:

- `from reasons import *` — `^from reasons` + word boundary at the space → **should match**.
- `from reasons.api import *` — `^from reasons` + word boundary at `.` → **should match**.

This means the automated pattern search either (a) didn't include these files in its scope (e.g., excluded `__init__.py`, or searched a different working tree), or (b) the regex anchoring stripped newlines or ran on a subset. **Do not rely on that particular metric.** Manual inspection of the same files confirms the direction; the grep is unreliable for this question.

### Is it *enforced*, or just *observed*?

Right now it is **observed but not mechanically enforced**:

- `pyproject.toml` has no `[tool.ruff]`, `[tool.mypy]`, `[tool.importlinter]`, or any layered-import config. The only tool config is `[tool.pytest.ini_options]`.
- `pyproject.toml` `dependencies = []` and the `reasons_lib` package being co-installed means nothing at the packaging level prevents `import reasons_lib` inside `reasons/`; the shim would simply resolve.
- No test in the described `tests/` tree asserts that `reasons` is shim-free (CLAUDE.md lists functional tests, none about import layering).

So an accidental `from reasons_lib import ...` added to e.g. `reasons/network.py` would pass CI. The invariant currently rests on **convention and current source state**, not on an automated guard.

### What is missing to fully close this out

The observations only show `reasons/api.py`'s imports. To be fully confident, we need the import lists for **every** top-level module listed in `CLAUDE.md` — `network.py`, `storage.py`, `cli.py`, `import_beliefs.py`, `export_markdown.py`, `check_stale.py`, `merkle.py`, `compact.py`, `mcp_server.py` — to confirm each is also shim-free. The `reasons_depends_on_reasons_lib` metric implies this holds, but that same generation step produced the contradictory `reasons_lib_imports_reasons` result, so it should be re-verified with a scoped grep or an import-linter rule.

## Topics to Explore

- [file] `reasons/api.py` — Confirm the empty-module `from_imports` (`Justification`, `pubsub`, `Network`, `Storage`) are relative imports within `reasons`, not top-level absolute imports of an external `metadata`/`network`/`storage` module.
- [general] `import-linter-config` — Would be the natural place to encode `reasons → reasons_lib` as a forbidden contract; currently absent from `pyproject.toml`.
- [file] `reasons/mcp_server.py` — Second console-script entry point; verify it does not reach into `reasons_lib` at import time.
- [general] `grep-scope-verification` — Explain why `reasons_lib_imports_reasons` reports 0 despite the file content clearly importing `reasons` (search root, `__init__.py` exclusion, or regex anchoring).
- [file] `tests/` — Check whether any test imports both packages or asserts the shim relationship; adding one would convert the convention into enforcement.

## Beliefs

- `reasons-lib-requires-reasons` — Both shim modules (`reasons_lib/__init__.py`, `reasons_lib/api.py`) import and re-export from `reasons` and `reasons.api` respectively.
- `reasons-does-not-depend-on-reasons-lib` — No occurrence of `reasons_lib` exists in the `reasons` package (`reasons_depends_on_reasons_lib total_count: 0`).
- `reasons-lib-is-backwards-compat-shim` — Per its module docstring and `CLAUDE.md`, `reasons_lib` exists only for backwards compatibility; the canonical import is `reasons`.
- `packaging-includes-both-flat-packages` — `pyproject.toml` `[tool.setuptools] packages = ["reasons", "reasons_lib"]` installs both as top-level flat packages with no subpackages.
- `no-mechanical-dependency-enforcement` — `pyproject.toml` contains no import-linter, ruff, mypy, or layering config, so the shim direction is enforced only by convention and current source state.
- `reasons-lib-imports-reasons-grep-is-unreliable` — The `reasons_lib_imports_reasons` pattern search reports 0 matches despite `reasons_lib/__init__.py:2` and `reasons_lib/api.py` clearly matching the pattern.
