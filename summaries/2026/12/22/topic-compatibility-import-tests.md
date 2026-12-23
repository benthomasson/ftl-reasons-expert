---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: Look for tests that assert `import reasons` and legacy `import reasons_lib` behavior, especially submodule imports.

# Import-behavior tests for `reasons` / `reasons_lib`: the finding

**Short answer: there are no such tests.** The legacy `reasons_lib` shim exists and still ships in the distribution, but the test suite never imports it, never asserts its re-exports, and never programmatically verifies importability of either package — including submodules. There's also one inconsistency in the grep evidence you should know about before trusting the "zero matches" numbers.

(Line numbers below are 0-indexed, matching the observation tooling's `start_line: 0` convention.)

## What the shim actually does (and what a test *would* need to assert)

`reasons_lib/__init__.py` is 3 lines, and its entire implementation is one star-import:

```python
"""Backwards-compatibility shim — use ``import reasons`` instead."""   # line 0
from reasons import *  # noqa: F401,F403                                # line 1
```

Meanwhile `reasons/__init__.py` (59 lines) is deliberately minimal: its only import is `from dataclasses import dataclass, field` (line 2), and it defines exactly three dataclasses — `Justification` (line 6), `Node` (line 26), `Nogood` (line 52). No `__all__`, no submodule imports at package level.

That combination produces this legacy behavior matrix, none of which is tested:

| Legacy call | Result | Why |
|---|---|---|
| `from reasons_lib import Node` | ✅ works | star-import copies the three dataclasses |
| `reasons_lib.Node is reasons.Node` | ✅ same object | star-import copies references |
| `import reasons_lib.pg` (any submodule) | ❌ `ModuleNotFoundError` | the shim is a single module with no submodules — star-import copies *names*, not package structure |
| `reasons_lib.pg` attribute access | ⚠️ **order-dependent** | `from reasons import *` snapshots `reasons.__dict__` at shim-import time and never loads submodules; `pg` is only present if `reasons.pg` was imported *first* |
| `reasons_lib.dataclass` | ✅ (accidentally) | no `__all__`, so `dataclass`/`field` leak through too |

The order-dependence is the classic untested trap: legacy code doing `import reasons_lib; reasons_lib.pg` gets an `AttributeError` or a module object depending on import ordering elsewhere in the process. Nothing pins this down.

## The grep evidence — and its one contradiction

1. **`reasons_lib` in tests → 0 matches.** Nothing in the searched test scope references the shim at all. No test imports it; no test would catch its deletion.
2. **`importlib|__import__|import_module|subprocess` in tests → 0 matches.** No smoke test like `importlib.import_module("reasons_lib")`, and no subprocess-based check (which is also how you'd smoke-test the `reasons` / `reasons-mcp` console scripts declared at `pyproject.toml:26–27`).
3. **`import reasons|from reasons` in tests → 0 matches — but this is contradicted by the file we read in full.** `tests/conftest.py` contains `from reasons.pg import PgApi` inside the `pg_api` fixture (fixture defined at line 48, import at line 53). Either the grep was scoped to `test_*.py` files and excluded conftest.py, or the pattern was matched literally instead of as a regex alternation. Since conftest.py is unambiguously part of the suite (`testpaths = ["tests"]` at `pyproject.toml:33`, and its `pytest_sessionfinish` hook at line 29 runs in every session), treat grep #3's zero as an artifact, not a fact.

So the **only observed import of the `reasons` package anywhere in the suite** is the lazy, `DATABASE_URL`-gated `from reasons.pg import PgApi` in `tests/conftest.py:pg_api`. And note what that is: a *use* of an import path, not an *assertion about import behavior*. It proves `reasons.pg` imports when psycopg is installed; it says nothing about `reasons_lib`, nothing about whether `import reasons` stays lightweight, and nothing about `reasons.cli`, `reasons.mcp_server`, or any other submodule.

## The packaging contract is equally unguarded

`pyproject.toml:30` — `packages = ["reasons", "reasons_lib"]` — means the shim ships in the `ftl-reasons` 0.59.0 wheel. That makes `import reasons_lib` a *published* public contract with zero test coverage. Two silent-breakage scenarios no test would catch:

- **Deleting the shim** (or dropping it from `packages`) breaks external legacy users while the suite stays green.
- **Adding a heavy import to `reasons/__init__.py`** — say, psycopg for convenience — would drag optional-dependency machinery into a base install that declares `dependencies = []` (`pyproject.toml:11`). The lightweight-import invariant (`import reasons` pulls in nothing beyond `dataclasses`) is implicitly relied on by conftest's deferred `reasons.pg` import, but never asserted.

Note also that `[project.scripts]` (lines 25–27) points only into `reasons.cli` and `reasons.mcp_server` — there is no legacy CLI alias, so the shim protects the *Python* import surface only.

## What's missing from these observations

- A **directory listing of `tests/`** — we only saw conftest.py, so we can't confirm how the actual test files import the package (given the grep artifact, they almost certainly do, at module level).
- **Re-run greps with real regex** over every file in `tests/`, including conftest.py.
- **Git history of `reasons_lib/`** — if it was once a real package with submodules, then `import reasons_lib.pg` was a supported legacy path that the star-import migration silently broke, and a test should document (or fix) that.
- **Non-test references to `reasons_lib`** (README, internal modules) — the greps covered tests only.

## Topics to Explore

- [repo] `tests/` — Inventory the test directory and re-grep with proper regex (including conftest.py) to resolve the contradiction between the zero-match grep and the `from reasons.pg import PgApi` line; this determines how the suite actually imports the package.
- [diff] `reasons_lib/` — Git history of the shim directory: was `reasons_lib` ever a full package with submodules (e.g., `reasons_lib/pg.py`)? If so, `from reasons import *` silently broke `import reasons_lib.pg` for legacy users.
- [function] `tests/conftest.py:pg_api` — The only observed `reasons` import in the suite; its lazy, `DATABASE_URL`-gated structure encodes the implicit "import reasons must stay lightweight" contract.
- [general] `star-import-snapshot-semantics` — `from reasons import *` copies names at import time and never loads submodules, making `reasons_lib.pg` attribute access order-dependent; worth a spike to write the missing test.
- [file] `reasons/cli.py` — Entry point for the `reasons` console script (`pyproject.toml:26`); check whether any non-test code or docs still reference `reasons_lib`, since the greps covered only tests.

## Beliefs

- `reasons-lib-reexports-reasons-dataclasses` — `reasons_lib/__init__.py:1` executes `from reasons import *`, so `reasons_lib.Node`, `reasons_lib.Justification`, and `reasons_lib.Nogood` are identical to their `reasons` counterparts.
- `reasons-lib-submodule-import-fails` — `import reasons_lib.pg` (or any `reasons_lib.*` submodule) raises `ModuleNotFoundError`, because the shim is a single module with no submodules.
- `import-reasons-loads-no-optional-dependencies` — `import reasons` executes only `from dataclasses import dataclass, field` (`reasons/__init__.py:2`), so psycopg, langchain, mcp, and sentence-transformers never enter `sys.modules` at package import time.
- `reasons-lib-ships-in-ftl-reasons-0.59.0` — `pyproject.toml:30` lists `reasons_lib` in `[tool.setuptools] packages`, so the built wheel still installs the legacy import path.
- `reasons-lib-deletion-breaks-no-tests` — Zero `reasons_lib` references and zero `importlib`/`subprocess` usages in the test scope mean deleting the shim (or removing it from `packages`) would leave the current test suite green.
