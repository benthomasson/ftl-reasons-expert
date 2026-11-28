---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: External consumers of `reasons_lib` are the real deletion risk, not this repo

## What `reasons_lib` actually is

Every file in `reasons_lib/` is a one-line re-export shim. The pattern is uniform across all ~30 modules — `reasons_lib/api.py:2`, `reasons_lib/pg.py:2`, `reasons_lib/cli.py:2`, `reasons_lib/mcp_server.py:2`, etc., all read the same way:

```python
from reasons.api import *  # noqa: F401,F403
from reasons.pg import *   # noqa: F401,F403
from reasons.cli import *  # noqa: F401,F403
```

There is **no logic, no classes, no functions defined inside `reasons_lib`**. It is a pure namespace-alias package: a second import path (`reasons_lib.*`) that resolves to the real implementation in `reasons.*`. The `# noqa: F401,F403` comments are the tell — the linter would otherwise flag every single line as an unused import, because the shim's entire purpose is the side effect of re-binding names.

This is the classic "we renamed the package but kept the old name alive for compatibility" pattern.

## Why the repo cannot measure the deletion risk

The observations contain a decisive negative signal: a repo-wide grep for `reasons_lib` returned **zero matches** (`"total_count": 0`). No test, no module, no script in this repository imports `reasons_lib` — not even the tests. `tests/conftest.py:12` imports `from reasons.pg import PgApi`, and the CLI entry points in `pyproject.toml` point at `reasons.cli:main` and `reasons.mcp_server:main`, both under the *new* namespace. The `reasons_pkg_imports` scan (121 hits) finds the `reasons_lib` shim files only because the shims themselves begin with `from reasons.` — they are the *source* of that grep, not the *results* of it.

So if you delete `reasons_lib/` today:

- `pytest` still passes — nothing in `tests/` imports it.
- The CLI (`reasons`, `reasons-mcp`) still works — entry points target `reasons.*`.
- `reasons/api.py` still imports fine — it pulls from `.justification`, `.pubsub`, `.metadata`, `.network`, `.storage` directly (as shown in `reasons_api_imports.from_imports`).
- The internal "does anything break?" check comes back green.

**That green check is a trap.** It only proves the deletion is safe *for this repository*. It says nothing about anyone outside it.

## Why the published package is where the real risk lives

Two facts in `pyproject.toml` turn this from an internal concern into an external one:

1. **`reasons_lib` is a shipped package, not a dev artifact.** In the `[tool.setuptools]` block near the bottom of the 35-line file:
   ```toml
   packages = ["reasons", "reasons_lib"]
   ```
   Both packages are explicitly listed, so `reasons_lib` is included in every wheel and sdist published to PyPI.

2. **That artifact is publicly consumed.** The README documents `pip install ftl-reasons`, `uv tool install ftl-reasons`, and `uvx ftl-reasons <command>`. Version `0.58.0` means at least 58 published releases carrying the `reasons_lib` namespace.

Anyone who wrote `from reasons_lib.pg import PgApi`, `import reasons_lib.mcp_server`, or `from reasons_lib.api import ...` against any of those releases is depending on the shim package. Deleting `reasons_lib/` and cutting a new release silently breaks them at import time — no deprecation warning, no fallback, just `ModuleNotFoundError`. The blast radius is entirely on PyPI/uvx consumers and off this repo's radar, which is precisely why the in-repo signal is misleading.

## The asymmetry in one sentence

> Internal usage of `reasons_lib` is **zero**; published exposure of `reasons_lib` is **every release since it first shipped**. Deletion risk is set by the second number, not the first — and only the second number is invisible from inside this repo.

## Gaps in the observations

The data cannot confirm the *size* of the exposure, only that it exists:

- **No introduction history.** We can't see when `reasons_lib` first appeared or whether it was ever announced as deprecated (no CHANGELOG, git log, or release notes in the snapshot). The "compatibility alias for a rename" reading is the only one consistent with the shim pattern, but it's inference, not evidence.
- **No external telemetry.** No PyPI download stats, no downstream-dependency scan, no dashboards — nothing quantifying how many users pull `reasons_lib`.
- **No `__all__` inspection.** The shims use `import *`, so whether `reasons_lib.api` re-exports *everything* depends on whether `reasons/api.py` defines `__all__`. The observations show `reasons/api.py`'s imports but not its exports.
- **Possible pre-existing holes.** `reasons/api.py` imports `Justification`, `pubsub`, `build_meta`, `Network`, and `Proposals_SCHEMA`/`Storage` from sibling modules, but the shim list has **no `reasons_lib/storage.py` or `reasons_lib/justification.py`**. If the old package was named `reasons_lib`, consumers doing `from reasons_lib.storage import Storage` may *already* be broken — worth checking before assuming the shim layer is complete.
- **No pinned downstream consumers in this snapshot**, so a truly safe deletion would need a deprecation window plus a scan of dependents.

The correct read of the evidence: `reasons_lib` is a compatibility facade with no internal dependents and full public exposure. Treat deletion as a **public API removal requiring a deprecation cycle**, not a dead-code cleanup.

## Topics to Explore

- [file] `pyproject.toml` — Confirm `packages = ["reasons", "reasons_lib"]` in `[tool.setuptools]` and check whether any deprecation notes or `__all__` config exist; this is the packaging contract that makes the shims public.
- [function] `reasons_lib/api.py:2` — Verify the `from reasons.api import *` shim and whether the target module defines `__all__`, which determines exactly which symbols survive the re-export.
- [general] `reasons_lib-pypi-consumers` — Scan PyPI dependents / download stats / downstream repos for `import reasons_lib` to size the actual external blast radius before any deletion.
- [general] `reasons-rename-history` — Pull git log and CHANGELOG for when `reasons` replaced `reasons_lib`, whether a deprecation was announced, and what version first shipped the alias.
- [file] `tests/conftest.py` — Note line 12 imports `from reasons.pg import PgApi`, confirming the test suite exercises only the new namespace and will not catch a `reasons_lib` deletion.

## Beliefs

- `reasons_lib-is-a-compatibility-facade` — Every `reasons_lib/*.py` file is a one-line `from reasons.<module> import *` re-export with no local logic (e.g. `reasons_lib/api.py:2`, `reasons_lib/pg.py:2`).
- `reasons_lib-has-zero-internal-consumers` — A repo-wide grep for `reasons_lib` returns 0 matches; no file in this repository imports it.
- `reasons_lib-is-published` — `pyproject.toml`'s `[tool.setuptools]` sets `packages = ["reasons", "reasons_lib"]`, so the shim ships in every `ftl-reasons` wheel.
- `reasons_lib-deletion-requires-deprecation` — Because the alias is a published public import path, removing it is a breaking API change governed by external consumers, not by in-repo usage.
- `tests-bypass-reasons_lib` — `tests/conftest.py:12` imports `from reasons.pg import PgApi`, so the test suite cannot detect breakage caused by deleting `reasons_lib`.
