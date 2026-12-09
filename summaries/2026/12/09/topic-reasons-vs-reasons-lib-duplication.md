---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: Two near-identical packages are both shipped; `reasons_lib` is already missing `merkle.py`. Which is canonical, and is one a legacy rename still retained for compatibility?

## Which package is canonical?

`reasons` is canonical. `reasons_lib` is a compatibility shim, not the source of truth.

Evidence from the observations:

- `pyproject.toml:31` ships both packages:
  `packages = ["reasons", "reasons_lib"]`
- But the CLI entry points at `pyproject.toml:27-28` target `reasons.cli:main` and `reasons.mcp_server:main`, not `reasons_lib`.
- `reasons/__init__.py` contains the actual implementation data model: `Justification`, `Node`, and `Nogood`.
- `reasons_lib/__init__.py:1-2` explicitly says:
  ```python
  """Backwards-compatibility shim — use ``import reasons`` instead."""
  from reasons import *  # noqa: F401,F403
  ```
- `CLAUDE.md:24` says `reasons/` is importable as `import reasons` and “also aliased as reasons_lib for backwards compat.”
- `CLAUDE.md:35` says `reasons_lib/` is a “backwards-compat shim — re-exports from reasons/”.
- `CHANGELOG.md:106-109` records the 0.3.0 rename from `rms` to `reasons` for CLI, library, and package.
- `README.md` documents `reasons` commands and `pip install ftl-reasons`, not `reasons_lib`.

So: **`reasons` is canonical; `reasons_lib` is a retained legacy/compatibility import path.**

## What about the missing `reasons_lib/merkle.py`?

The observed `reasons_lib` is not actually a near-identical duplicate — it is a **3-line root-level shim**. A missing `reasons_lib/merkle.py` is therefore consistent with the shim design, not evidence that `reasons_lib` is canonical.

Important limitation: `from reasons import *` re-exports names defined in `reasons/__init__.py`. It does **not** alias submodules. So:

- `import reasons_lib` can work for root-level names re-exported by `reasons/__init__.py`.
- `import reasons_lib.merkle` will not automatically resolve to `reasons.merkle` unless `reasons_lib` has an explicit submodule alias/file.
- Callers should migrate submodule imports to `reasons.merkle`.

The actual file trees for `reasons/merkle.py` and `reasons_lib/merkle.py`, and any compatibility-import tests, are not included in the observations, so I cannot confirm whether `reasons_lib.merkle` was ever supported or is intentionally unsupported.

## Topics to Explore

- [file] `reasons/merkle.py` — The canonical Merkle implementation, if it exists, to compare against the missing `reasons_lib` counterpart.
- [file] `reasons_lib/__init__.py` — Inspect the full shim; verify whether it defines `__all__` or any submodule aliases.
- [general] `compatibility-import-tests` — Look for tests that assert `import reasons` and legacy `import reasons_lib` behavior, especially submodule imports.
- [file] `pyproject.toml` — Confirm packaging rules and whether any package-data or namespace handling affects `reasons_lib`.
- [general] `reasons-lib-consumers` — Search downstream code for `reasons_lib.*` imports to determine whether the shim needs `merkle` compatibility.

## Beliefs

- `reasons-is-canonical-package` — `reasons` contains the implementation and is the target of the CLI entry points in `pyproject.toml`.
- `reasons-lib-is-backwards-compatibility-shim` — `reasons_lib/__init__.py` explicitly identifies itself as a backwards-compatibility shim and re-exports from `reasons`.
- `reasons-lib-does-not-proxy-submodules` — `from reasons import *` does not create `reasons_lib.merkle`; submodule imports must target `reasons.merkle`.
- `pyproject-ships-both-packages` — `[tool.setuptools].packages` includes both `reasons` and `reasons_lib`.
- `changelog-records-rms-to-reasons-rename` — The 0.3.0 changelog records a rename from `rms` to `reasons` for the CLI, library, and package.
