---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: Determine whether external downstream packages still import `from reasons_lib.api import ...`, which would explain why the alias still exists and why wrapper-level tests were deliberately not added.

## Determination

**Short answer: the observations do not prove whether external downstream packages still import `from reasons_lib.api import ...`.** They show that `reasons_lib.api` is intentionally shipped as a backwards-compatibility shim and that the current repository itself does not use it. External usage remains unverified.

### What the observations establish

- `reasons_lib/api.py` is a 3-line shim:
  - It re-exports the canonical API with `from reasons.api import *  # noqa: F401,F403`.
  - Its docstring says: “Backwards-compatibility shim — use `from reasons.api` instead.” See `grep_compatibility_notes` for `reasons_lib/api.py` line 1.
- `reasons_lib/__init__.py` is the same pattern:
  - `from reasons import *  # noqa: F401,F403`
  - Documented as a backwards-compatibility shim.
- The project packaging explicitly ships the shim:
  - `pyproject.toml` has `[tool.setuptools] packages = ["reasons", "reasons_lib"]`.
- There are many sibling shims under `reasons_lib/`:
  - `grep_compatibility_notes` lists `reasons_lib/ask.py`, `reasons_lib/cli.py`, `reasons_lib/network.py`, etc., each line 1 documented as “Backwards-compatibility shim — use `from reasons.<module>` instead.”
- Documentation explicitly frames `reasons_lib` as compatibility:
  - `CLAUDE.md` line 24: `reasons/` is “also aliased as `reasons_lib` for backwards compat”.
  - `CLAUDE.md` line 35: `reasons_lib/` is a “backwards-compat shim — re-exports from `reasons/`”.
  - `CHANGELOG.md` line 136 mentions `reasons_lib.api` historically as the Python API layer returning dicts for CLI and tool-call consumers.

### What the observations do **not** establish

- The repository grep for `reasons_lib.api`, `from reasons_lib import api`, or `import reasons_lib` returns **zero matches**:
  - This means there are no internal consumers in this repo.
  - It does **not** mean there are no external consumers.
- There is no external dependency graph, downstream package list, GitHub code-search result, PyPI dependents report, import telemetry, or deprecation-policy statement in the observations.
- The claim that wrapper-level tests were “deliberately not added” is not directly documented in the provided observations. It is a reasonable inference:
  - `tests/test_api.py` imports `from reasons import api` (around line 6),
  - so existing API tests exercise the canonical `reasons.api` module, not `reasons_lib.api`.
  - The shim itself is a one-line re-export, so testing it would mainly test an import statement rather than behavior.
  - But the observations do not contain a comment or issue note explicitly saying wrapper tests were intentionally omitted.

### Bottom line

The alias still exists because the package intentionally ships a backwards-compatibility layer for external callers. The current repository does not import `reasons_lib.api`, and the tests target the canonical `reasons.api` module. To determine whether external downstream packages still import `from reasons_lib.api import ...`, you need evidence from outside this repo.

## Topics to Explore

- [general] `downstream-package-usage` — Search external repositories, PyPI dependents, or GitHub code search for `from reasons_lib.api import` to confirm real downstream usage.
- [file] `reasons_lib/api.py` — Inspect the full shim, including its docstring and whether `__all__` or additional compatibility logic exists.
- [file] `tests/test_api.py` — Confirm that API tests import `from reasons import api` and do not cover `reasons_lib.api`.
- [file] `CLAUDE.md` — Read the compatibility notes around lines 24 and 35 to understand the intended role of `reasons_lib`.
- [general] `deprecation-policy` — Determine whether the project has a documented plan for retaining or removing `reasons_lib` shims and whether wrapper tests are intentionally avoided.

## Beliefs

- `reasons-lib-api-is-backward-compat-shim` — `reasons_lib/api.py` re-exports `reasons.api` via `from reasons.api import *` and is documented as a backwards-compatibility shim.
- `pyproject-ships-reasons-lib` — `pyproject.toml` explicitly includes both `reasons` and `reasons_lib` in `[tool.setuptools] packages`.
- `repo-has-no-reasons-lib-api-imports` — The repository grep for `reasons_lib.api`, `from reasons_lib import api`, or `import reasons_lib` returns zero matches.
- `api-tests-target-canonical-package` — `tests/test_api.py` imports `from reasons import api`, so existing API tests exercise the canonical module rather than the shim.
- `external-reasons-lib-usage-not-established` — The observations contain no external dependency graph or code-search evidence proving downstream packages still import `reasons_lib.api`.
