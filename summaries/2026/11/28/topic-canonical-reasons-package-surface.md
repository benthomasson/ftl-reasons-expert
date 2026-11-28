---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: The shim set maps directly to modules available under the canonical `reasons` package.

The observed `reasons_lib` package is a thin backwards-compatibility facade over the canonical `reasons` package. The mapping is by module path: the shim named `reasons_lib.<module>` delegates to `reasons.<module>`.

| Shim module | Delegates to | Evidence |
|---|---|---|
| `reasons_lib` | `reasons` | `reasons_lib/__init__.py:2` uses `from reasons import *` |
| `reasons_lib.api` | `reasons.api` | `reasons_lib/api.py:2` uses `from reasons.api import *` |

Key details:

- `reasons_lib/__init__.py:1` explicitly labels the package as a “Backwards-compatibility shim — use ``import reasons`` instead.” Line 2 re-exports the public names from `reasons`.
- `reasons_lib/api.py:1` labels the submodule as a shim and directs callers to `from reasons.api`; line 2 performs the wildcard re-export.
- The `# noqa: F401,F403` comments on those wildcard imports indicate the imports are intentional re-exports, not unused imports.
- The canonical `reasons/__init__.py` is the implementation target for the top-level shim. Its observed 59 lines define `Justification`, `Node`, and `Nogood`, so those public names are what the top-level shim makes available under the legacy package name.
- Packaging includes both trees: `pyproject.toml:31` lists `packages = ["reasons", "reasons_lib"]`, so the shim package is shipped alongside the canonical package.
- Entry points already target the canonical package, not the shim: `pyproject.toml:27-28` define `reasons = "reasons.cli:main"` and `reasons-mcp = "reasons.mcp_server:main"`.
- Documentation agrees: `CLAUDE.md:24` says the package is importable as `import reasons` and aliased as `reasons_lib` for backwards compatibility; `CLAUDE.md:35` describes `reasons_lib/` as the backwards-compat shim re-exporting from `reasons/`.

One caveat: the observations show only `reasons_lib/__init__.py` and the representative `reasons_lib/api.py`, so they establish the mapping pattern but do not prove every shim module in the full package tree. Also, the reported `shim_package_transitive_imports.total_count` of `0` appears inconsistent with `reasons_lib/api.py:2`, which clearly matches a `from reasons...` pattern. That count should be treated as scope-limited or unreliable unless the scan configuration is clarified.

## Topics to Explore

- [general] `shim-module-inventory` — Enumerate every file under `reasons_lib/` and compare it to the corresponding module under `reasons/` to prove the full one-to-one mapping.
- [file] `reasons/api.py` — Confirm the canonical module behind `reasons_lib/api.py` and inspect what public names it exports.
- [file] `reasons/__init__.py` — Review the canonical top-level API that `reasons_lib/__init__.py` re-exports via wildcard import.
- [file] `pyproject.toml` — Verify package inclusion and entry point targets that keep `reasons` canonical and `reasons_lib` as a shipped shim.
- [function] `reasons/cli.py:main` — Follow the canonical CLI entry point referenced by the `reasons` project script.

## Beliefs

- `reasons-lib-init-reexports-reasons` — `reasons_lib/__init__.py:2` imports all public names from `reasons`.
- `reasons-lib-api-maps-to-reasons-api` — `reasons_lib/api.py:2` re-exports all public names from `reasons.api`.
- `reasons-lib-is-backwards-compatibility-shim` — Both observed `reasons_lib` files identify themselves as backwards-compatibility shims in their docstrings.
- `packaging-ships-both-packages` — `pyproject.toml:31` lists both `reasons` and `reasons_lib` in the setuptools package list.
- `entrypoints-target-canonical-reasons-modules` — `pyproject.toml:27-28` point the `reasons` and `reasons-mcp` scripts at `reasons.cli:main` and `reasons.mcp_server:main`, not at `reasons_lib`.
