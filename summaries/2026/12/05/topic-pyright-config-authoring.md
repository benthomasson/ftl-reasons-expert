---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Choosing `typeCheckingMode`, `pythonVersion`, and `reportWildcardImportFromLibrary` for a repo whose public surface is two wildcard shims

## Recommendation

The repo currently has **no pyright configuration**: the scan found no `typeCheckingMode`, `pythonVersion`, or `pyright` entries in `pyproject.toml`; the only matches were unrelated files like `.git/hooks/pre-rebase.sample` and `LICENSE`. Add an explicit `[tool.pyright]` section rather than relying on IDE defaults:

```toml
[tool.pyright]
pythonVersion = "3.10"
typeCheckingMode = "basic"
reportWildcardImportFromLibrary = "none"
```

Use `typeCheckingMode = "standard"` instead of `"basic"` if the team is ready to triage a broader set of diagnostics in the large `reasons/api.py` module, which is 6,318 lines. Do not start with `"strict"`.

### `pythonVersion`

Set it to the project’s minimum supported runtime, not the developer’s runtime. `pyproject.toml` declares:

```toml
requires-python = ">=3.10"
```

That is `pyproject.toml` line 11. The code also relies on 3.10-era typing: `reasons/__init__.py` line 36 has:

```python
supporting_justification: int | None = None
```

`int | None` is valid from Python 3.10 onward, so `pythonVersion = "3.10"` is the correct floor. Setting `3.11` or `3.12` would let pyright accept syntax or stdlib behavior that would break users on 3.10; setting `3.9` would incorrectly flag valid code.

### `typeCheckingMode`

Use `"basic"` as the initial mode because:

- `reasons/api.py` is very large and returns many dict-shaped values; strict mode would create a large cleanup project.
- The `reasons_lib` shims are intentionally loose re-exports.
- `"basic"` still catches real errors such as undefined names, bad calls, and incompatible assignments without requiring full annotation coverage.

If the repo already has clean annotations and CI can tolerate more warnings, move to `"standard"`. `"strict"` is a poor fit until the wildcard shims are replaced or explicitly typed.

### `reportWildcardImportFromLibrary`

This rule specifically reports `from <library> import *` when pyright cannot see the library’s source.

Here, the shims import sibling packages, not third-party libraries. For example:

- `reasons_lib/__init__.py:2`: `from reasons import *`
- `reasons_lib/api.py:2`: `from reasons.api import *`

Since `reasons` is part of this repo and both `reasons` and `reasons_lib` are declared in `[tool.setuptools] packages`, a correctly configured pyright workspace should resolve those imports and likely not treat them as library imports.

So there are two reasonable choices:

1. **Preferred if pyright resolves local packages correctly**: leave the rule enabled and ensure both packages are included in the pyright workspace.
2. **Pragmatic for this repo**: set `reportWildcardImportFromLibrary = "none"` because the shims are intentional and numerous. The observation shows `find_wildcard_imports_in_packages` found **33 wildcard imports**, not just two. `reasons_lib/__init__.py:2` and `reasons_lib/api.py:2` are examples; the same pattern repeats across the shim package.

Also note that `# noqa: F401,F403` on `reasons_lib/__init__.py:2` suppresses flake8/ruff warnings, not pyright diagnostics. If you keep the pyright rule enabled, use `# pyright: ignore[reportWildcardImportFromLibrary]` on each shim line or configure the rule at the project level.

### Important correction

The prompt says the public surface is “two wildcard shims,” but the observations show **33 wildcard imports in `reasons_lib`**. The config should therefore be chosen for a whole shim package, not just two lines. Also, `reasons/__init__.py` contains no `__all__`, so wildcard imports may re-export names like `dataclass` and `field` in addition to `Justification`, `Node`, and `Nogood`. That is a public-surface design issue separate from pyright settings.

## Topics to Explore

- [file] `pyproject.toml` — Add `[tool.pyright]` and verify package discovery for both `reasons` and `reasons_lib`
- [file] `reasons_lib/__init__.py` — The top-level backward-compatibility shim and its public re-export behavior
- [file] `reasons/__init__.py` — Core dataclasses and the missing `__all__`, which affects wildcard re-exports
- [general] `pyright-path-resolution` — Whether pyright treats `reasons` as local source or as an external library in CI
- [general] `wildcard-shim-policy` — Whether to keep wildcard shims, add explicit re-exports, or generate stubs

## Beliefs

- `pyright-config-missing` — No pyright configuration exists in `pyproject.toml`; the search found no `typeCheckingMode`, `pythonVersion`, or `pyright` entries.
- `python-minimum-is-3-10` — `pyproject.toml` declares `requires-python = ">=3.10"`, and `reasons/__init__.py` line 36 uses `int | None`, which requires Python 3.10.
- `reasons-lib-has-33-wildcard-imports` — The observed wildcard-import scan reports 33 wildcard imports under `reasons_lib`, starting with `reasons_lib/__init__.py:2`.
- `wildcard-shims-import-local-packages` — The shim imports target sibling package `reasons`, e.g. `from reasons import *` and `from reasons.api import *`, rather than third-party libraries.
- `reasons-init-lacks-all` — `reasons/__init__.py` defines no `__all__`, so wildcard imports can re-export incidental names such as `dataclass` and `field`.
