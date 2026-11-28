---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: External search (PyPI dependents, GitHub code search) for `from reasons_lib` to quantify real breakage risk if the shim were removed.

## External search for `from reasons_lib` — quantified breakage risk

### What the shim actually is

- `reasons_lib/__init__.py` (3 lines, line 2) is a pure re-export: `from reasons import *`.
- `reasons_lib/api.py` (3 lines, line 2) is a pure re-export: `from reasons.api import *`.
- `pyproject.toml` line 32 ships **both** top-level packages: `packages = ["reasons", "reasons_lib"]`. Distribution name is `ftl-reasons` at version `0.58.0`.
- Neither shim file emits a `DeprecationWarning` — the only signal is the docstring ("Backwards-compatibility shim — use `import reasons` instead"). External users have **no runtime cue** that removal is planned.

### What the observations prove (internal scope only)

| Signal | Value | Interpretation |
|---|---|---|
| `from reasons_lib` matches in repo | **0** | No first-party code (tests, examples, CLI) depends on the shim |
| `reasons_lib` mentions in docs | **3** | `CHANGELOG.md:136`, `CLAUDE.md:24`, `CLAUDE.md:35` |
| Deprecation notes in CHANGELOG | **1** (feature mention only) | No announced deprecation/removal schedule |

`CHANGELOG.md:136` is the important one: it describes `reasons_lib.api` as *"Python API layer … for CLI and tool-call consumers"* — i.e. it was presented as a **public, documented entry point**, not an internal alias. That raises the prior that *someone outside the repo* may still import it.

Internal risk of removal: **effectively zero** — no Python file, test, or script imports `reasons_lib`, and the two shim files can be deleted without touching `reasons/`.

### What the observations do **not** prove (the actual question)

The requested signal is **external breakage risk**, which requires data the observations do not contain:

1. **PyPI dependents** — the `ftl-reasons` page on PyPI / libraries.io / deps.dev would list packages that declare `ftl-reasons` (or a successor) as a dependency. None of that is included above.
2. **GitHub code search** for `"from reasons_lib"` (and variants `import reasons_lib`, `reasons_lib.api`) — not included.
3. **Download statistics per version** — a spike in downloads around 0.40–0.58 (when the `reasons` rename likely landed) would corroborate outside usage.
4. **Whether `reasons_lib` was ever the *only* documented import path** — the CHANGELOG only shows one mention at line 136; the full history is needed to know how long `reasons_lib` was the canonical name.

Given the current data, the honest conclusion is:

> **Internal breakage risk = none. External breakage risk = unmeasured.** The shim exists precisely because it was once a public name, it emits no deprecation warning, and PyPI/GitHub signals were not gathered. Removing it now would be a silent breaking change for any downstream `from reasons_lib import …`.

### Practical recommendation before removal

1. Run the two external searches (PyPI dependents API + GitHub code search) and record the result in the CHANGELOG.
2. If non-zero hits exist, first add a `DeprecationWarning` inside `reasons_lib/__init__.py` (line 2 area) and `reasons_lib/api.py`, ship for one minor version, then remove.
3. If both searches return zero, removal is safe — but still note it in `CHANGELOG.md` so future readers know the alias was retired deliberately.

## Topics to Explore

- [general] `pypi-dependents-query` — Query pypi.org/project/ftl-reasons and libraries.io for reverse dependencies to count downstream consumers of the shim.
- [general] `github-code-search-reasons-lib` — Search GitHub for `"from reasons_lib"`, `"import reasons_lib"`, and `"reasons_lib.api"` to catch real-world imports the package index misses.
- [file] `CHANGELOG.md` — Read the full history around line 136 to see when `reasons` became canonical and whether `reasons_lib` was ever the primary public name.
- [file] `reasons_lib/__init__.py` — Confirm there is no `DeprecationWarning`; this is the cheapest intervention before removal.
- [general] `shim-deprecation-lifecycle` — Standard pattern: warn → wait one minor → remove → document removal in CHANGELOG.

## Beliefs

- `reasons-lib-shim-emits-no-deprecation-warning` — Both `reasons_lib/__init__.py:2` and `reasons_lib/api.py:2` re-export silently with no `warnings.warn` call.
- `reasons-lib-replaces-reasons-imports` — `reasons_lib` exposes the same public surface as `reasons` via wildcard `from reasons import *`.
- `reasons-lib-has-zero-internal-python-usage` — No Python file in the repo matches `from reasons_lib` (0 matches in `py_usage_of_shim`).
- `pyproject-ships-reasons-lib-as-top-level-package` — `pyproject.toml:32` lists `reasons_lib` alongside `reasons`, so it is installed as an importable top-level module.
- `changelog-documents-reasons-lib-as-public-api` — `CHANGELOG.md:136` labels `reasons_lib.api` as a "Python API layer" for CLI consumers, implying external exposure.
- `external-breakage-risk-is-unmeasured` — No PyPI-dependents or GitHub-code-search data is present in the observations to quantify external consumers.
