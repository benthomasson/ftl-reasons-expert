---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Topic: Determine whether `reasons_lib` is expected to mirror every canonical module or only selected modules.

## Answer

`reasons_lib` is **not expected to mirror every canonical module**. It is documented and implemented as a **backwards-compatibility shim** for selected public names/legacy import paths, not as a parallel package tree.

The strongest evidence is:

- `CLAUDE.md:35` describes `reasons_lib/` as a “backwards-compat shim — re-exports from `reasons/`”.
- `CLAUDE.md:24` says `reasons/` is importable as `import reasons` and is “also aliased as `reasons_lib` for backwards compat”.
- `reasons_lib/__init__.py:1` contains only `from reasons import *`, which re-exports names from `reasons/__init__.py` into the `reasons_lib` namespace.
- `pyproject.toml:31` ships both packages with `packages = ["reasons", "reasons_lib"]`, but that only confirms `reasons_lib` is distributed; it does not imply every `reasons/*.py` module has a corresponding `reasons_lib/*.py` module.

Important nuance: `from reasons import *` is **symbol-level re-export**, not **module-level mirroring**. It does not automatically make `reasons_lib.api`, `reasons_lib.network`, or `reasons_lib.storage` work as aliases for `reasons.api`, `reasons.network`, etc. Those would require separate shim files or explicit module-alias registration.

There is one ambiguity: `CHANGELOG.md:136` mentions `reasons_lib.api`, while the visible shim only does `from reasons import *`. That suggests at most a **selected legacy module path** was expected, not a full mirror. The observations do not show a `reasons_lib/api.py` shim or module alias, so `reasons_lib.api` may be stale documentation or an unsupported/missing compatibility path.

**Conclusion:** treat `reasons_lib` as a compatibility facade for selected top-level symbols and, if required, selected legacy module paths. Do not assume every canonical `reasons.*` module has a `reasons_lib.*` counterpart.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — Confirms the shim currently exposes only `from reasons import *` and no explicit submodule aliases.
- [general] `reasons-lib-import-tests` — Search tests and downstream imports for `reasons_lib.*` usage to determine which legacy module paths are actually required.
- [file] `reasons/api.py` — Canonical functional API that would need a selected shim if `reasons_lib.api` is still supported.
- [general] `package-module-alias-mechanism` — Check whether `reasons/__init__.py`, `sys.modules`, or packaging metadata registers submodule aliases; otherwise `reasons_lib.api` will not resolve.
- [file] `pyproject.toml` — Shows both packages are shipped, but does not declare a module-by-module mirroring scheme.

## Beliefs

- `reasons-lib-is-backwards-compat-shim` — `CLAUDE.md` describes `reasons_lib/` as a backwards-compat shim that re-exports from `reasons/`, not as a mirrored package.
- `reasons-lib-init-star-imports-reasons` — `reasons_lib/__init__.py:1` uses `from reasons import *`, so it exposes top-level names from `reasons/__init__.py`.
- `reasons-lib-does-not-auto-alias-submodules` — A star import in `reasons_lib/__init__.py` does not create `reasons_lib.api`, `reasons_lib.network`, or other submodule aliases.
- `reasons-package-exports-core-dataclasses` — `reasons/__init__.py` defines `Justification`, `Node`, and `Nogood` as the visible top-level API.
- `reasons-lib-api-reference-is-unverified` — `CHANGELOG.md:136` mentions `reasons_lib.api`, while the observed `reasons_lib/__init__.py` only contains a star import from `reasons`.
