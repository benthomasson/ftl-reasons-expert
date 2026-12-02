---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: Why two parallel packages ship, whether one is deprecated, and how to keep them in sync

## Short answer

`reasons/` is the canonical implementation package. `reasons_lib/` is not a second implementation — it is a **backwards-compatibility shim** that re-exports the public top-level API from `reasons`:

- `reasons_lib/__init__.py:1-2` says: `"Backwards-compatibility shim — use ``import reasons`` instead."`
- `reasons_lib/__init__.py:3` does `from reasons import *`.
- `pyproject.toml:31` ships both: `packages = ["reasons", "reasons_lib"]`.
- `CLAUDE.md:24` and `CLAUDE.md:35` explicitly describe `reasons_lib` as the backwards-compat alias/shim.

So both packages ship because legacy consumers may still `import reasons_lib`, while new code should `import reasons`.

## Is one deprecated?

`reasons_lib` is **legacy/compatibility-only** in intent, but the observed code does **not** show a hard deprecation mechanism.

Evidence:

- The shim docstring tells users to use `reasons` instead (`reasons_lib/__init__.py:1-2`).
- It is described as “backwards-compat” in `CLAUDE.md:24` and “backwards-compat shim — re-exports from reasons/” in `CLAUDE.md:35`.
- No `warnings.warn`, deprecation decorator, project classifier, or removal date appears in the observations.

So the practical answer is: **treat `reasons_lib` as deprecated-by-guidance, not formally deprecated by code.** `reasons` is the source of truth.

## How to keep them in sync

The sync mechanism is re-export, not copying.

1. **Keep implementation only in `reasons/`.**
   The data model lives in `reasons/__init__.py`, e.g. `Justification` starts at `reasons/__init__.py:7` and `Node` at `reasons/__init__.py:27`. Do not add independent classes or logic to `reasons_lib/`.

2. **Let the shim delegate.**
   `reasons_lib/__init__.py:3` already does:
   ```python
   from reasons import *
   ```
   That means top-level names exported by `reasons/__init__.py` are automatically available from `reasons_lib` — subject to Python’s wildcard-import rules.

3. **Define `__all__` in `reasons/__init__.py` if you want precise exports.**
   No `__all__` is visible in the observation. Without it, `from reasons import *` also re-exports non-underscore imported names such as `dataclass` and `field` from `reasons/__init__.py:3`. Adding `__all__` would make the shim’s public surface explicit.

4. **Do not assume submodule aliases work from the `__init__` wildcard alone.**
   `from reasons import *` only covers names in `reasons/__init__.py`; it does not automatically make `reasons_lib.api` work unless `reasons_lib` has explicit submodule shims or `sys.modules` aliasing. This matters because `CHANGELOG.md:136` references historical `reasons_lib.api` usage. The observations do not prove whether such submodule compatibility exists.

5. **Keep packaging in sync.**
   `pyproject.toml:31` must continue to list both packages while the shim is supported:
   ```toml
   packages = ["reasons", "reasons_lib"]
   ```
   Removing `reasons_lib` there is a breaking change.

6. **No automated sync workflow was found.**
   The search for sync/rsync/copy/generated workflow logic returned zero matches. The shim is kept aligned by wildcard re-export, not by a sync script.

## Missing information

The observations do not include a full directory listing of `reasons_lib/`, tests that exercise legacy imports, or any deprecation-policy docs. In particular, verify whether `reasons_lib.api` or other historical submodule imports are expected to work. If they are, `from reasons import *` in `reasons_lib/__init__.py:3` is not sufficient by itself.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — The entire compatibility shim; verify how far its wildcard re-export actually reaches.
- [file] `pyproject.toml` — Packaging source for both packages; line 31 controls whether the shim ships.
- [general] `reasons-lib-submodule-compatibility` — Check whether historical imports like `reasons_lib.api` still work or need explicit aliasing.
- [function] `reasons/__init__.py:Justification` — Canonical public data model that the shim re-exports; changes here affect `reasons_lib` users.
- [general] `deprecation-policy` — Search for warnings, release notes, and removal plans to decide whether `reasons_lib` is formally deprecated or just legacy.

## Beliefs

- `reasons-is-canonical-package` — `reasons/` contains the implementation, while `reasons_lib/` re-exports from it.
- `reasons-lib-is-backwards-compatibility-shim` — `reasons_lib/__init__.py` explicitly documents itself as a backwards-compatibility shim and directs users to `import reasons`.
- `pyproject-ships-both-packages` — `pyproject.toml:31` includes both `reasons` and `reasons_lib` in `[tool.setuptools].packages`.
- `reasons-lib-uses-wildcard-reexport` — Sync is maintained by `from reasons import *`, not by duplicated code or a sync workflow.
- `reasons-lib-init-wildcard-does-not-alias-submodules` — `from reasons import *` only covers top-level names, so historical `reasons_lib.api` imports require separate compatibility handling.
