---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: Determine whether `reasons_lib` is documented as a deprecated/legacy alias and whether it should be removed.

# Is `reasons_lib` Documented as Deprecated/Legacy — and Should It Be Removed?

## Verdict

`reasons_lib` is clearly documented as a **backwards-compatibility shim**, but not formally as **deprecated/legacy** in the traditional sense (no `DeprecationWarning`, no `Deprecated`/`Removed` section in `CHANGELOG.md`, no deprecation timeline). Whether it *should* be removed depends on audience — the observations strongly suggest it is removable for internal use, but external consumers are a blind spot.

## Evidence that it *is* an intentional compat/alias layer

- **`CLAUDE.md:24`** — Explicitly describes the package as "aliased as `reasons_lib` for backwards compat."
- **`CLAUDE.md:35`** — Describes `reasons_lib/` as a "backwards-compat shim — re-exports from `reasons/`."
- **`reasons_lib/__init__.py`** — Module docstring literally says `"Backwards-compatibility shim — use ``import reasons`` instead."` and the only body statement is `from reasons import *  # noqa: F401,F403`. The "use `import reasons` instead" wording is a direct instruction to migrate, functionally equivalent to a deprecation notice even though no `warnings.warn(...)` is emitted.
- **`CHANGELOG.md:136`** (v0.1.0) — References `reasons_lib.api` as the original "Python API layer" at project inception, which explains *why* a top-level `reasons_lib` exists at all: it was the original import name before the `rms → reasons` rename in **v0.3.0** ("Renamed from `rms` to `reasons`...").

## Evidence that it is *not* formally deprecated

- The search pattern `reasons_lib|deprecat|legacy|alias` returned matches **only for `"reasons_lib"`** (in `CLAUDE.md` and `CHANGELOG.md`) plus one indirect "aliased". No standalone occurrences of `deprecat` or `legacy` exist anywhere in the indexed docs. So the codebase never literally calls it "deprecated" or "legacy."
- **`CHANGELOG.md`** has no `### Deprecated` or `### Removed` heading for `reasons_lib`. It is treated as an undocumented-to-the-public compat artifact rather than a versioned deprecation.
- **`reasons_lib/__init__.py`** does not emit a `DeprecationWarning` (only two statements: the docstring and `from reasons import *`).
- **`pyproject.toml:31`** still ships it: `packages = ["reasons", "reasons_lib"]` — so it is a first-class installed package, not a deprecation-only stub.

## Should it be removed?

Arguments **in favor** of removal:

- **No internal consumers.** `search_code_for_reasons_lib` returned **0 matches** across the codebase — no Python source imports `reasons_lib`. So no self-referential breakage.
- **Trivial shim.** The entire body is one wildcard re-export. Unlike a real API it adds no functionality.
- **Wildcard leak.** `reasons/__init__.py` does **not** define `__all__`, so `from reasons import *` re-exports `dataclass` and `field` (imported at the top of `reasons/__init__.py`) in addition to `Justification`, `Node`, and `Nogood`. That means `reasons_lib` currently leaks `dataclass` and `field` — arguably a bug that only exists because of the shim.

Arguments **against** removal (or at least requiring more due diligence):

- **`ftl-reasons` is on PyPI** (per `pyproject.toml`, `version = "0.58.0"`). External code that still writes `import reasons_lib` or `from reasons_lib.api import ...` would break. The `CHANGELOG.md:136` reference to `reasons_lib.api` is a concrete signal that this was a documented public import path at v0.1.0.
- **`reasons_lib.api` is a gap.** The observed `reasons_lib/__init__.py` only does `from reasons import *`. Unless there is a physical `reasons_lib/api.py`, `from reasons_lib.api import X` would already be broken (unless `api` is exported through `reasons/__init__.py`, which the observed content does not show). Before removing, you must confirm whether `reasons_lib.api` still exists — if it does not, the shim is already only partially backwards-compatible.
- **No removal history.** No prior `CHANGELOG` entry attempts to remove it, so there is no evidence of an announced deprecation period for external users.

**Recommendation from the observations alone:** removing it is **safe with respect to the internal codebase** but is a **breaking change for external importers** unless a deprecation window is first published (e.g., add a `DeprecationWarning` in `reasons_lib/__init__.py`, add a `### Deprecated` entry to `CHANGELOG.md`, keep shipping it for one minor version, then drop from `pyproject.toml:31` and delete the directory). The observations do not include PyPI download stats, a list of external consumers, or an `api.py` check, so they are **insufficient to prove** that removal is safe for third parties.

## What the observations do *not* cover

- Whether `reasons_lib/api.py` (or other submodules) still exists on disk.
- Whether the current `reasons/__init__.py` defines `__all__` (it does not, per the read) — confirming the wildcard leak.
- Whether any test suite imports `reasons_lib` for coverage.
- Whether any published/announced deprecation timeline exists outside `CHANGELOG.md` (e.g., GitHub issues, release notes).
- PyPI usage data to estimate external blast radius.

## Topics to Explore

- [file] `reasons_lib/api.py` — Confirm whether the historical `reasons_lib.api` submodule referenced in `CHANGELOG.md:136` still exists; if not, the shim is already only partially backwards-compatible.
- [file] `reasons/__init__.py` — Check whether `__all__` is defined; currently absent, so `from reasons import *` leaks `dataclass` and `field` through `reasons_lib`.
- [function] `reasons_lib/__init__.py` — Verify there is no `warnings.warn(DeprecationWarning)` before deciding on removal; adding one is the standard first step of a deprecation window.
- [general] `reasons-lib-deprecation-timeline` — Search release notes / GitHub issues for any announced removal version so you can decide whether removal is overdue or premature.
- [general] `pypi-download-and-import-usage` — Estimate external import of `reasons_lib` (download stats, `pip` reinstall tests against pre-v0.3.0 code) before publishing a removal.

## Beliefs

- `reasons-lib-is-shim-re-exporting-reasons` — `reasons_lib/__init__.py` contains exactly one executable statement, `from reasons import *`, and no other logic.
- `reasons-lib-has-no-internal-imports` — The `search_code_for_reasons_lib` result shows 0 matches in the codebase; no Python source imports `reasons_lib`.
- `reasons-lib-is-packaged-in-pyproject` — `pyproject.toml:31` lists `packages = ["reasons", "reasons_lib"]`, so the shim is installed as a first-class package, not a deprecation stub.
- `reasons-lib-docstring-advises-import-reasons-instead` — The `reasons_lib` module docstring instructs users to use `import reasons` instead, but the module does not emit a `DeprecationWarning`.
- `reasons-lib-not-marked-deprecated-in-changelog` — `CHANGELOG.md` contains no `Deprecated` or `Removed` entry naming `reasons_lib`, so removal would be an undocumented breaking change for external importers.
