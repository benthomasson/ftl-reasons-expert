---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: Understand whether `reasons_lib/` is a legacy mirror, a rename shim, or the true source for `reasons/`; this affects whether `[tool.setuptools].packages` needs both.

## Answer

`reasons_lib/` is best understood as a **rename/compatibility shim**, not a legacy mirror and not the true source. The true source is `reasons/`.

Evidence:

1. `reasons/__init__.py` contains the actual public model definitions: `Justification`, `Node`, and `Nogood` dataclasses in the returned 58 of 59 lines. `reasons/api.py` is a 6,702-line implementation module with real internal imports such as `.network`, `.storage`, `.pubsub`, and `.metadata` (`reasons/api.py:1-26`). The console entry points also target the canonical package: `reasons = "reasons.cli:main"` and `reasons-mcp = "reasons.mcp_server:main"` (`pyproject.toml:25-27`).

2. `reasons_lib/__init__.py:1` is only:

   ```python
   from reasons import *  # noqa: F401,F403
   ```

   `reasons_lib/api.py:1` is only:

   ```python
   from reasons.api import *  # noqa: F401,F403
   ```

   There is no duplicated implementation to keep in sync. That rules out the “legacy mirror” interpretation.

3. `pyproject.toml` explicitly packages both top-level directories:

   ```toml
   [tool.setuptools]
   packages = ["reasons", "reasons_lib"]
   ```

   This is around `pyproject.toml:29-30`. It means setuptools will install both packages if this configuration is used.

4. The grep for `reasons_lib` in Python file content returned no usages, and the grep for `from reasons_lib`/`import reasons_lib` returned none. So current internal code does not appear to depend on the shim. The grep for `reasons_lib` importing `reasons` returned no matches, which conflicts with the direct file contents in `reasons_lib/__init__.py` and `reasons_lib/api.py`; the direct file reads are stronger evidence, and the grep may have been scoped or filtered incorrectly.

## Packaging implication

`[tool.setuptools].packages` needs both **only if** the project intentionally keeps the compatibility import path `import reasons_lib` working for external consumers.

- Keep both: if `reasons_lib` is a supported legacy/compatibility alias.
- Keep only `reasons`: if `reasons_lib` is obsolete and can be removed. `import reasons` still works; `import reasons_lib` will fail in an installed distribution.
- `reasons_lib` cannot replace `reasons`: it delegates to `reasons`, so dropping `reasons` from packaging would break both packages.

The observations are sufficient to classify `reasons_lib` as a shim, but not sufficient to prove whether it is still intentionally supported. Missing context: git history, README/changelog/deprecation notes, and external usage data.

## Topics to Explore

- [file] `pyproject.toml` — Confirm whether the package list and entry points intentionally preserve `reasons_lib` compatibility.
- [file] `reasons_lib/api.py` — Inspect whether any module beyond `__init__.py` and `api.py` exists in the shim package.
- [file] `reasons/api.py` — Verify the real implementation surface and public API exported through `reasons.api`.
- [general] `reasons_lib-history` — Check git history or changelog for a rename from `reasons_lib` to `reasons`.
- [general] `external-consumers-of-reasons-lib` — Search docs, issues, and downstream packages before removing the shim.

## Beliefs

- `reasons-is-the-canonical-implementation` — `reasons/__init__.py` defines the core dataclasses and `reasons/api.py` contains the substantive API implementation.
- `reasons-lib-is-a-star-import-shim` — `reasons_lib/__init__.py` and `reasons_lib/api.py` only re-export from `reasons` and `reasons.api`.
- `reasons-lib-requires-reasons` — Importing `reasons_lib` depends on the `reasons` package because all names are delegated through star imports.
- `pyproject-packages-contains-both` — `[tool.setuptools].packages` lists both `reasons` and `reasons_lib`, so both are included in distributions under the current config.
- `internal-code-does-not-import-reasons-lib` — The observed grep results show no Python file content importing or referencing `reasons_lib`.
