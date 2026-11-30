---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Topic: How the two packages are kept in sync, why `merkle.py` is missing from `reasons_lib`, and whether one is slated for deprecation.

## How the packages are kept in sync

There is no duplicated implementation and no observed sync script. `reasons` is the canonical package, and `reasons_lib` is a thin import-time compatibility shim.

- `pyproject.toml` line 31 installs both packages: `packages = ["reasons", "reasons_lib"]`.
- `reasons_lib/__init__.py` lines 1–2 are the whole observed shim:
  - `"""Backwards-compatibility shim — use ``import reasons`` instead."""`
  - `from reasons import *`
- `CLAUDE.md` line 24 describes `reasons/` as importable as `import reasons` and “also aliased as reasons_lib for backwards compat”.
- `CLAUDE.md` line 35 calls `reasons_lib/` a “backwards-compat shim — re-exports from reasons/”.

So the “sync” is one-directional and runtime-based: importing `reasons_lib` executes a star import from `reasons`, re-exporting whatever public names `reasons/__init__.py` exposes. There is no observed generated file, copy step, or CI sync job; the only workflow is `.github/workflows/tests.yml`.

This also means the shim does **not** automatically alias submodules. Python will not map `reasons_lib.merkle` to `reasons.merkle` just because `reasons_lib/__init__.py` does `from reasons import *`.

## Why `merkle.py` is missing from `reasons_lib`

`merkle.py` is an internal implementation module under `reasons/`, not a separately mirrored file under `reasons_lib/`.

Observed usages are all through the canonical package path:

- `reasons/network.py` line 130: `from .merkle import compute_text_hash, compute_content_hash`
- `reasons/network.py` line 514: `from .merkle import compute_content_hash`
- `reasons/network.py` line 516: `from .merkle import compute_text_hash`
- `reasons/api.py` line 2808: `from .merkle import verify_all`
- `reasons/api.py` line 2822: `from .merkle import backfill_hashes as _backfill`
- `tests/test_merkle.py` line 7: `from reasons.merkle import (...)`
- `reasons/merkle.py` line 52 defines `compute_merkle_hash`.

Because `reasons_lib` is only a root-level `from reasons import *` shim, and because none of the observed `merkle` references use `reasons_lib.merkle`, the absence of `reasons_lib/merkle.py` is consistent with the shim preserving only the top-level compatibility surface, not every internal submodule. If `reasons/__init__.py` does not expose `merkle` or its functions, `from reasons import *` would not re-export them either.

Caveat: the observations do not include the full contents of `reasons/__init__.py` or a complete directory listing for `reasons_lib/`, so we cannot definitively say whether any other `reasons_lib` submodule shims exist. However, no `reasons_lib/merkle.py` appears in the Merkle reference search.

## Is either package slated for deprecation?

`reasons_lib` is clearly treated as a migration layer, but the observed code does **not** show a formal package deprecation or removal schedule.

Evidence:

- `reasons_lib/__init__.py` line 1 says to use `import reasons` instead.
- `CLAUDE.md` line 35 calls it a backwards-compat shim.
- A search for `deprecat` finds only CLI/API-level deprecation text:
  - `reasons/cli.py` line 3211: help text for a deprecated alias for `--domain-id`
  - `reasons/cli.py` line 4027: `"research"` parser described as an alias for `"repair"` and deprecated
  - `reasons/api.py` line 4349 is just a keyword list containing `'deprecated'`, not a package deprecation notice.

So the canonical package is `reasons`; `reasons_lib` is a compatibility shim. But based on the observations, there is no explicit deprecation warning, removal date, or release-note statement that `reasons_lib` is slated for deletion.

One discrepancy worth noting: `CHANGELOG.md` line 136 mentions `reasons_lib.api` as a Python API layer returning dicts, but the observed `reasons_lib/__init__.py` is only a root star-import shim. That CHANGELOG reference may be historical or may indicate an unobserved `reasons_lib/api.py` compatibility file. The observations are insufficient to resolve that.

## Topics to Explore

- [file] `reasons/__init__.py` — Determines exactly which top-level names `reasons_lib` re-exports via `from reasons import *`.
- [file] `reasons_lib/__init__.py` — Confirms the shim behavior and whether any `__all__` or submodule imports exist.
- [file] `pyproject.toml` — Shows both packages are intentionally installed and that `reasons` is the primary console-script package.
- [function] `reasons/merkle.py:compute_merkle_hash` — Explains the internal Merkle-hash behavior that `reasons.network` and `reasons.api` depend on.
- [file] `CHANGELOG.md` — Contains the historical `reasons_lib.api` reference and may clarify whether the compatibility surface was larger previously.

## Beliefs

- `reasons-lib-is-star-import-shim` — `reasons_lib/__init__.py` re-exports `reasons` with `from reasons import *` and contains no implementation code.
- `pyproject-installs-both-packages` — `pyproject.toml` line 31 lists both `reasons` and `reasons_lib` in `[tool.setuptools].packages`.
- `reasons-lib-does-not-create-submodule-aliases` — The observed shim does not provide a `reasons_lib.merkle` module; all observed Merkle imports use `reasons.merkle`.
- `merkle-is-internal-to-reasons` — `reasons/network.py` lines 130, 514, and 516 and `reasons/api.py` lines 2808 and 2822 import from `.merkle`, and tests import `reasons.merkle`.
- `no-package-deprecation-is-declared` — The only `deprecat` hits are CLI alias notes in `reasons/cli.py` and an API keyword list, not a package-level deprecation policy.
