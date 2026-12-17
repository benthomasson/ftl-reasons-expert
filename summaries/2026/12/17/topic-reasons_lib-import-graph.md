---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: Determine which modules import `reasons_lib` and whether plugins are expected to import it directly or transitively.

## Which modules import `reasons_lib`?

Based on the Python import search, **no Python modules in the observed codebase import `reasons_lib` directly**:

- The search pattern `(^|\s)(from reasons_lib|import reasons_lib)` returned `"matches": []` and `"total_count": 0`.
- This applies to normal `import reasons_lib` and `from reasons_lib...` forms across the scanned Python files.

`reasons_lib` still exists as an installed package and backwards-compatibility layer:

- `reasons_lib/__init__.py:1` describes it as a “Backwards-compatibility shim — use `import reasons` instead.”
- `reasons_lib/__init__.py:2` contains `from reasons import *`, so importing `reasons_lib` loads and re-exports the public names from `reasons`.
- `CLAUDE.md:24` says the canonical package is importable as `import reasons` and is “also aliased as reasons_lib for backwards compat.”
- `CLAUDE.md:35` labels `reasons_lib/` as a “backwards-compat shim — re-exports from reasons/.”
- `CHANGELOG.md:136` mentions `reasons_lib.api` as a Python API layer, but this is documentation text, not an import statement found in Python code.

So the direction of dependency is:

```text
external/old code -> reasons_lib -> reasons
```

not:

```text
reasons -> reasons_lib
```

The `reasons` package itself does not appear to depend on `reasons_lib`; instead, `reasons_lib` depends on `reasons`.

## Are plugins expected to import `reasons_lib` directly or transitively?

The observations do **not** establish a plugin contract or plugin architecture.

- The only Python reference matching `plugin|plugins` is `tests/conftest.py:36`, where pytest’s `pluginmanager` is used to get the terminal reporter:
  - `session.config.pluginmanager.get_plugin("terminalreporter")`
- That is a pytest-internal plugin reference, not evidence of an application-level plugin system.
- No plugin modules, plugin registry, plugin loader, or plugin-facing documentation were observed.
- The entry-point search found no matches for `entry_points`, `entry-points`, or `console_scripts`, although `pyproject.toml:27-28` does define console scripts:
  - `reasons = "reasons.cli:main"`
  - `reasons-mcp = "reasons.mcp_server:main"`
- `pyproject.toml:31` includes both packages:
  - `packages = ["reasons", "reasons_lib"]`

Therefore:

1. **No observed module imports `reasons_lib` directly.**
2. **No observed module imports `reasons_lib` transitively** through another module, because there are no direct imports of `reasons_lib` to begin with.
3. **There is no evidence that plugins are expected to import `reasons_lib` directly.** The only stated purpose of `reasons_lib` is backwards compatibility.
4. If an external plugin does import `reasons_lib`, it is directly importing the shim; the shim then transitively imports `reasons` via `from reasons import *`.
5. The documented forward-looking guidance is to use `import reasons`.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — Confirms the shim is only a star re-export and identifies exactly which public names leak through.
- [file] `reasons/__init__.py` — Defines the canonical public API that plugins should depend on.
- [general] `plugin-architecture` — Determine whether any plugin loading exists outside the observed files, such as via configuration, dynamic imports, or package metadata.
- [file] `pyproject.toml` — Shows the packaged modules and console scripts, which define the distribution-level import contract.
- [general] `backwards-compatibility-policy` — Search for a deprecation timeline or migration guidance for moving consumers from `reasons_lib` to `reasons`.

## Beliefs

- `no-python-modules-import-reasons_lib-directly` — The Python import search for `reasons_lib` returned zero matches across the scanned codebase.
- `reasons_lib-reexports-reasons` — `reasons_lib/__init__.py:2` imports `*` from `reasons`, making `reasons_lib` a backwards-compatibility shim.
- `reasons-is-canonical-import-path` — `CLAUDE.md:24` documents `reasons` as the importable package and `reasons_lib` as the backwards-compatible alias.
- `no-plugin-contract-observed` — The only plugin-related Python reference is pytest’s `pluginmanager` in `tests/conftest.py:36`, not an application plugin system.
- `packaging-includes-both-reasons-and-reasons_lib` — `pyproject.toml:31` lists both `reasons` and `reasons_lib` as setuptools packages.
