---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: Classify the 283 references into `from reasons_lib... import ...`, `import reasons_lib...`, and attribute access so a reference-level test can be designed.

# Classifying `reasons_lib` References

## The surprising finding: there are no `reasons_lib` references

The three classification buckets in the task correspond to the three regexes in the observations:

| Bucket | Regex | What it captures |
|---|---|---|
| From-import | `from\s+reasons_lib` | `from reasons_lib import X` / `from reasons_lib.mod import X` |
| Direct import | `\bimport\s+reasons_lib` | `import reasons_lib` / `import reasons_lib.mod` |
| Attribute access | `reasons_lib\.` | `reasons_lib.api`, `reasons_lib.pg`, etc. |

All three returned **0 matches** across the searched Python files (`all_reasons_lib_references_py` also returned `total_count: 0`). There is no 283-count anywhere in the observations. So the premise in the question — “the 283 references” — is not supported by the gathered data.

## What `reasons_lib` actually is

`reasons_lib/__init__.py` (3 total lines, 2 content lines) is a pure re-export shim:

```
"""Backwards-compatibility shim — use ``import reasons`` instead."""
from reasons import *  # noqa: F401,F403
```

Its docstring explicitly says “use `import reasons` instead”. It contains **one** import of `reasons`, no `reasons_lib` self-reference, and no submodules of its own. The package is shipped solely because `pyproject.toml` line 35 lists it:

```toml
packages = ["reasons", "reasons_lib"]
```

So the shim is installed but is not referenced by any of the observed Python code — not by `tests/conftest.py` (which uses `from reasons.pg import PgApi`), not by `tests/test_api.py` (which uses `from reasons import api`).

## What the “283” probably counts

Since `reasons_lib` is a shim, the 283 figure almost certainly refers to **`reasons`-package** references (`from reasons import ...`, `import reasons`, `reasons.api`, `reasons.pg`, etc.), not `reasons_lib`. The observations do not include a `reasons` reference count or a file listing, so the exact split cannot be computed from what was provided.

## What a reference-level test should check instead

Two viable reference-level test designs exist, given the shim structure:

1. **Shim equivalence test** — verify the shim's contract still holds for every public name exported by `reasons`:
   ```python
   import importlib, inspect, reasons, reasons_lib
   for name in getattr(reasons, "__all__", [n for n in dir(reasons) if not n.startswith("_")]):
       assert getattr(reasons_lib, name) is getattr(reasons, name)
   ```
   This is the right test to design *because* the shim is empty of logic; its only behavior is `from reasons import *`.

2. **Codemod-style test** — parse all `.py` files with `ast`, assert none contain `ImportFrom(module="reasons_lib")`, `Import(name="reasons_lib")`, or `Attribute(value=Name(id="reasons_lib"))`. If the goal is deprecating the shim, this test would enforce “no new `reasons_lib` usage”. Currently that test would trivially pass, matching the 0/0/0 observation.

## What’s missing to actually classify 283 references

- **The 283-reference list itself** — neither the file paths nor the line/column of each reference was returned by the search.
- **The scope of the search** — which directories/extensions were scanned (`*.py`? also `.pyi`, `.md`, notebooks, `sed`-based configs? The `_py` suffix on the first key suggests Python-only, but a pip `requirements` or docs may still reference `reasons_lib`).
- **A `reasons`-package reference count** — needed to confirm the hypothesis that 283 is the `reasons` count, not the `reasons_lib` count.
- **`reasons/__init__.py`** — needed to know what `from reasons import *` actually re-exports (and therefore what the shim’s public surface is).

---

## Topics to Explore

- [file] `reasons_lib/__init__.py` — The entire shim is two content lines; confirm the `from reasons import *` semantics and whether `__all__` is defined upstream.
- [file] `reasons/__init__.py` — Determines the shim’s public attribute surface; the reference-level test in option 1 should mirror its exports.
- [file] `pyproject.toml:35` — `packages = ["reasons", "reasons_lib"]` is the only reason the shim is installed; check for `deprecation` markers or runtime warnings planned by the maintainers.
- [file] `tests/test_api.py` — Representative test uses `from reasons import api`; confirms the test suite is not exercising the shim at all.
- [general] `reference-count-provenance` — Where the “283” figure came from (which tool, which glob, which commit); needed before any classification can be validated.

## Beliefs

- `reasons-lib-is-a-shim` — `reasons_lib/__init__.py` contains only a docstring and `from reasons import *`; it defines no names of its own.
- `reasons-lib-has-zero-python-references` — No Python file in the observed search matched `from reasons_lib`, `import reasons_lib`, or `reasons_lib.` (all three totals are 0).
- `tests-use-reasons-not-reasons_lib` — `tests/conftest.py` imports `PgApi` from `reasons.pg` and `tests/test_api.py` imports `api` from `reasons`; neither touches `reasons_lib`.
- `pyproject-ships-both-packages` — `pyproject.toml` line 35 lists `packages = ["reasons", "reasons_lib"]`, so the shim is installed even though it is not imported by observed code.
- `reasons-lib-inherits-reasons-public-surface` — Because the shim is a single `from reasons import *`, the set of attributes `reasons_lib` exposes is exactly what `reasons.__init__` exports, and any shim-equivalence test must derive its expected names from `reasons` rather than hard-coding them.
