---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: No `DeprecationWarning` is emitted by either shim today; this must be added and released before the package can safely disappear.

## Explanation

The statement is a release-safety requirement: today `reasons_lib` is an importable compatibility package, but it gives users no runtime signal that it is deprecated. Before the package is removed, a published release must emit a `DeprecationWarning` so downstream users can discover the migration path while their code still works.

### Current state: the shims are silent

`reasons_lib/__init__.py` is the package-level shim:

- Line 1: `"""Backwards-compatibility shim — use ``import reasons`` instead."""`
- Line 2: `from reasons import *  # noqa: F401,F403`

There is no `import warnings` and no `warnings.warn(...)`. The same is true for module-level shims such as `reasons_lib/api.py`:

- Line 1: `"""Backwards-compatibility shim — use ``from reasons.api`` instead."""`
- Line 2: `from reasons.api import *  # noqa: F401,F403`

The grep results confirm this globally:

- `deprecation_warning_usage.total_count` is `0`.
- `warnings_imports.total_count` is `0`.
- `shim_references.total_count` is `36`, covering `reasons_lib/__init__.py`, `reasons_lib/api.py`, `reasons_lib/ask.py`, etc.

So the package cannot currently emit a deprecation warning: the warning machinery is not imported, and no `DeprecationWarning` is constructed anywhere in the scanned code.

The only “deprecated” strings shown are unrelated to `reasons_lib` runtime warnings:

- `reasons/cli.py:3402` — a deprecated CLI option alias.
- `reasons/cli.py:4300` — a deprecated CLI subcommand alias.
- `reasons/api.py:4735` — a word list containing `'deprecated'`.
- `CLAUDE.md:35` — documentation describing `reasons_lib/` as a backwards-compat shim.

### Why this blocks safe removal

`pyproject.toml` still ships the shim:

- Line 7: `version = "0.59.0"`
- Line 31: `packages = ["reasons", "reasons_lib"]`

If `reasons_lib` were deleted now, downstream code doing `import reasons_lib` or `from reasons_lib.api import ...` would fail immediately with `ModuleNotFoundError`. That is a hard break, not a deprecation path.

The safe sequence is:

1. Add `DeprecationWarning` emission to `reasons_lib/__init__.py`, and optionally to each module shim if per-module messages are desired.
2. Add tests asserting the warning, e.g. with `pytest.warns(DeprecationWarning)`.
3. Bump the version in `pyproject.toml:7` and release that version.
4. Allow downstream users time to migrate from `reasons_lib` to `reasons`.
5. Only then remove `reasons_lib` from `pyproject.toml:31` and delete the shim files.

A typical implementation in `reasons_lib/__init__.py` would look like:

```python
"""Backwards-compatibility shim — use ``import reasons`` instead."""
import warnings

warnings.warn(
    "reasons_lib is deprecated; use 'import reasons' instead",
    DeprecationWarning,
    stacklevel=2,
)

from reasons import *  # noqa: F401,F403
```

Because importing a submodule such as `reasons_lib.api` first executes `reasons_lib/__init__.py`, a package-level warning would also fire for `import reasons_lib.api`. If you want module-specific migration text, add a similar warning to each `reasons_lib/*.py` shim.

The observations are sufficient to prove the current code emits no warning. They do not show downstream usage telemetry or a release history, so they cannot prove that no external project still imports `reasons_lib`; that still needs an import audit before final removal.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — Entry point where the package-level `DeprecationWarning` should be emitted before re-exporting `reasons`.
- [file] `pyproject.toml` — Controls package inclusion and versioning; removal requires editing line 31 and releasing a new version.
- [general] `deprecation-warning-testing` — How to assert `DeprecationWarning` with `pytest.warns` and verify `stacklevel`.
- [general] `downstream-import-audit` — Whether external users still import `reasons_lib`; needed before deleting the package.
- [file] `CLAUDE.md` — Documents `reasons_lib/` as a backwards-compat shim and will need updating during removal.

## Beliefs

- `reasons-lib-is-a-backwards-compatibility-shim` — `reasons_lib/__init__.py:1` describes it as a backwards-compatibility shim and line 2 re-exports from `reasons`.
- `reasons-lib-emits-no-deprecation-warning` — There are zero `DeprecationWarning` and zero `warnings.warn` matches in the scanned code, and the shim files contain no `warnings` import.
- `reasons-lib-is-still-packaged` — `pyproject.toml:31` includes `reasons_lib` in `[tool.setuptools] packages`, and `pyproject.toml:7` sets version `0.59.0`.
- `reasons-lib-shims-import-reasons` — Module shims such as `reasons_lib/api.py:2`, `reasons_lib/ask.py:2`, and `reasons_lib/cli.py:2` re-export from corresponding `reasons.*` modules.
- `safe-removal-requires-deprecation-warning-release` — The package cannot be safely removed until at least one released version emits a warning while `reasons_lib` remains importable.
