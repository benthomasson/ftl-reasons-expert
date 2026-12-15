---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: Download or search candidate packages for actual `from reasons_lib` / `import reasons_lib` usage.

# Searching for `from reasons_lib` / `import reasons_lib` usage

## What the grep results actually say

The two direct searches both came back empty:

- `from reasons_lib` — **0 matches**
- `import reasons_lib` — **0 matches**

Between them, these two patterns cover the realistic forms an in-repo import could take — `from reasons_lib import api`, `from reasons_lib.api import X`, `import reasons_lib`, `import reasons_lib.api`, plus any occurrences in comments or docstrings. Zero hits on both means **no Python file, test, script, or doc in this repository imports the `reasons_lib` package**.

The broader `from reasons\b` search (299 total matches) is the interesting one, because its hits split cleanly into two categories — and **neither category is a consumer of `reasons_lib`**:

**1. Real internal imports of `reasons` itself:**

| Location | Statement |
|---|---|
| `reasons/mcp_server.py:23` | `from reasons import api` |
| `reasons/pg.py:943` | `from reasons.api import _STOP_WORDS` |
| `reasons/pg.py:1324` | `from reasons.api import _TOPIC_STOP_WORDS` |

These are the only three hits outside the shim directory, and all three import `reasons.*`, not `reasons_lib`. Even the tests don't reach for the shim — `tests/conftest.py` does `from reasons.pg import PgApi` inside the `pg_api` fixture.

**2. The shim package importing from `reasons`:**

Every module under `reasons_lib/` follows an identical two-line pattern. Using `reasons_lib/api.py` as the representative example:

```python
"""Backwards-compatibility shim — use ``from reasons.api`` instead."""   # line 1
from reasons.api import *  # noqa: F401,F403                            # line 2
```

`reasons_lib/__init__.py:2` does the same at package level: `from reasons import *`. So the shim is entirely *downstream* of `reasons` — it is the only thing importing `reasons_lib`-adjacent names, and its direction is `reasons_lib → reasons`, never `reasons → reasons_lib`.

## Why the package still exists

`pyproject.toml` is the only place the name appears that isn't a shim file:

```toml
[tool.setuptools]
packages = ["reasons", "reasons_lib"]
```

The project is `ftl-reasons` version `0.59.0`, and both `reasons` and `reasons_lib` are packaged into the wheel. The `reasons_lib` package therefore ships to users and resolves at runtime (`import reasons_lib` works because `__init__.py` re-exports `from reasons import *`, and `import reasons_lib.api` works because of the per-module shims). The compatibility contract is preserved for external consumers who wrote `from reasons_lib.api import ...` before the rename — while the codebase itself moved entirely to `reasons.*`.

Note the entry points only reference `reasons`: `reasons = "reasons.cli:main"` and `reasons-mcp = "reasons.mcp_server:main"`. There is no `reasons_lib` CLI.

## The gap: external evidence is missing

The task title mentions **"download or search candidate packages."** The observations contain only *intra-repo* evidence:

- No PyPI dependents list, download stats, or `pip index` output.
- No GitHub code-search results for third parties importing `reasons_lib`.
- No runtime import logs from a deployed install.
- No dynamic-import audit (`importlib.import_module("reasons_lib")`, `__import__`, string-based plugin loading) — word-boundary grep misses those.
- No README/CHANGELOG content is included to show the shim is documented as deprecated.

**Conclusion from the data we have:** within this repository, `reasons_lib` has **zero active consumers**; it is purely a shipped deprecation shim. Whether any *external* package depends on it cannot be answered from these observations and requires a registry/dependents search that isn't included.

## Topics to Explore

- [file] `pyproject.toml` — Only place `reasons_lib` is named outside the shim; confirms both packages ship in the wheel and shows version 0.59.0 for dependents lookup.
- [file] `reasons_lib/api.py` — Canonical two-line shim template (`__doc__` deprecation + wildcard re-export) repeated across all ~30 shim modules.
- [file] `reasons/__init__.py` — Defines `Justification`, `Node`, `Nogood`, the public surface that `reasons_lib/__init__.py` re-exports via `import *`.
- [general] `external-consumer-search` — PyPI dependents / GitHub code search for `from reasons_lib` needed to measure third-party usage; absent from these observations.
- [general] `dynamic-import-audit` — String-based imports (`importlib.import_module`, `__import__`, plugin loaders) that grep for the literal pattern would not catch.

## Beliefs

- `reasons-lib-has-no-in-repo-imports` — Both `from reasons_lib` and `import reasons_lib` return zero matches, so nothing in this repository consumes the shim package.
- `reasons-lib-is-a-backcompat-shim` — Every `reasons_lib/*.py` file is a two-line re-export from the matching `reasons.*` module (e.g., `reasons_lib/api.py:2` is `from reasons.api import *`); it contains no implementation of its own.
- `reasons-is-the-source-of-truth` — All internal imports target `reasons.*` (`reasons/mcp_server.py:23`, `reasons/pg.py:943`, `reasons/pg.py:1324`), and `reasons_lib/__init__.py:2` itself imports from `reasons`.
- `reasons-lib-is-shipped-in-wheel` — `[tool.setuptools] packages = ["reasons", "reasons_lib"]` in `pyproject.toml` installs both packages, so the shim reaches users even though no internal code uses it.
- `reasons-lib-prevents-breaking-imports` — The shim makes `import reasons_lib` and `import reasons_lib.<module>` resolve to the same symbols as `reasons`, preserving the pre-rename import path for external code.
