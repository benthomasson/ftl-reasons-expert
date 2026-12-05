---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Understand how explicit `packages = [...]` differs from package discovery for modules versus subpackages.

## How explicit `packages` works here

`pyproject.toml:31` contains:

```toml
[tool.setuptools]
packages = ["reasons", "reasons_lib"]
```

This is an **explicit package-name allowlist**, not a recursive discovery rule. The surrounding observations show no `setup.py`/`setup.cfg`, no `py-modules`, no `package-dir`, and no `[tool.setuptools.packages.find]` config — the `find_packaging_config` search found only the `packages` line. So setuptools is being told exactly which top-level packages to install: `reasons` and `reasons_lib`.

Both directories are regular packages because they contain `__init__.py` (`reasons/__init__.py`, `reasons_lib/__init__.py`). Their direct Python modules, such as `reasons/cli.py`, `reasons/mcp_server.py`, and `reasons_lib/api.py`, are included as modules of those listed packages. That is why the script entry points in `[project.scripts]` — `reasons.cli:main` and `reasons.mcp_server:main` — are covered by the explicit `reasons` package entry.

### Modules vs subpackages

- **Direct modules inside a listed package**: automatically included with the parent package. For example, `reasons/cli.py` ships because `"reasons"` is listed.
- **Top-level modules**: not covered by `packages = [...]`. A file like `foo.py` at the repository root is a top-level module, not a member of `reasons` or `reasons_lib`; it would need `py-modules = ["foo"]` or full auto-discovery. The observed root has no top-level `.py` modules.
- **Subpackages**: not recursively included by an explicit parent entry. If `reasons/plugins/__init__.py` existed, `packages = ["reasons", "reasons_lib"]` would omit `reasons.plugins`; you would need `"reasons.plugins"` in the list or a `packages.find` configuration. Discovery would recursively find such subpackages, subject to include/exclude and namespace rules.
- **`tests/`**: exists at the root but is not listed, so it is not packaged as a package. Explicit configuration makes that exclusion clear.

The observed `reasons/` and `reasons_lib/` layouts contain only direct files and `__init__.py`, with no nested package directories. So the current explicit list is consistent with the visible layout. The observations do not include built wheel contents or setuptools debug output, so artifact contents cannot be empirically confirmed without building and inspecting the wheel.

## Topics to Explore

- [file] `pyproject.toml` — Inspect the only packaging configuration, especially `[tool.setuptools]` and `[project.scripts]`.
- [general] `setuptools-packages-find` — Compare explicit `packages = [...]` with `[tool.setuptools.packages.find]` for recursive subpackage discovery.
- [general] `wheel-artifact-contents` — Build a wheel and inspect it to verify exactly which modules and packages are installed.
- [general] `package-layout-drift` — Check whether `reasons` and `reasons_lib` are intended to duplicate modules; `reasons_lib` lacks `merkle.py` in the observed listing.
- [function] `reasons/cli.py:main` — Verify that the declared script entry point is present in the explicitly listed `reasons` package.

## Beliefs

- `explicit-packages-are-allowlist` — `pyproject.toml:31` explicitly lists `reasons` and `reasons_lib`, so setuptools does not auto-discover additional top-level packages.
- `packages-list-excludes-top-level-modules` — A top-level `.py` module would require `py-modules`, because `packages = [...]` names packages, not standalone modules.
- `explicit-parent-package-omits-subpackages` — Any nested `reasons.*` or `reasons_lib.*` subpackage would need its own dotted entry or a `packages.find` configuration.
- `direct-modules-covered-by-parent-package` — Direct modules such as `reasons/cli.py` and `reasons_lib/api.py` are included by the explicit parent package entries.
- `pyproject-is-authoritative-packaging-config` — The repository has no `setup.py`/`setup.cfg`; packaging comes from `pyproject.toml`.
