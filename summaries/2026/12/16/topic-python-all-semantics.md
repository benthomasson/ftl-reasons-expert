---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: Confirm the exact interaction between `__all__`, `dir()`, `from module import *`, and re-export lint rules (pylint `unused-import` in `__init__.py`).

## Short answer

`__all__` controls `from module import *`. It does **not** control `dir(module)` by default. This repo has **no `__all__` anywhere** (`find_all_definitions` returned zero matches), so star imports fall back to Python’s default rule: import every name in the module namespace that does not start with `_`.

That means `reasons_lib/__init__.py:2`:

```python
from reasons import *  # noqa: F401,F403
```

re-exports not only `Justification`, `Node`, and `Nogood`, but also `dataclass` and `field`, because `reasons/__init__.py` imports them at line 2 and does not define `__all__`.

For linting, the `# noqa: F401,F403` is a flake8/ruff suppression. It is **not** a Pylint suppression. Pylint uses `# pylint: disable=...`. Also, Pylint’s `unused-import` (`W0611`) is not the message for `import *`; wildcard imports are handled by Pylint’s `wildcard-import` / `unused-wildcard-import` messages. In `__init__.py`, Pylint treats explicit imports as re-exports rather than ordinary unused imports by default.

## Mechanism-by-mechanism

### `__all__`

`__all__` is only a public-export declaration used by `from module import *` and by some tools. If defined, it must be a sequence of names:

```python
__all__ = ["Justification", "Node", "Nogood"]
```

- `from reasons import *` would then import exactly those names.
- Names in `__all__` are also treated as “used” by Pylint’s `unused-import` check.
- `__all__` does **not** automatically change `dir(reasons)`.

This repo has no `__all__` definitions at all.

### `dir(module)`

For a module with no custom `__dir__`, `dir(module)` returns the sorted keys of the module’s `__dict__`. It includes dunder names, imported names, and defined names. It is not filtered by `__all__`.

No custom `__dir__` or standalone built-in `dir()` usage was found. The `find_dir_usage` matches are calls like `mkdir(...)` and `listdir(...)`, not module-level `dir(...)` calls.

So, statically, we can say:

- `dir(reasons)` would include module dunders plus likely `dataclass`, `field`, `Justification`, `Node`, and `Nogood`.
- `dir(reasons_lib)` after importing `reasons_lib` would include its module dunders plus the names imported by `from reasons import *`: `dataclass`, `field`, `Justification`, `Node`, and `Nogood`.
- The exact dunder list cannot be known without importing, but the public/imported names follow from `reasons/__init__.py`.

### `from module import *`

Python’s rule is:

1. If the source module defines `__all__`, import exactly those names.
2. Otherwise, import every name in the module namespace that does not start with `_`.

Because `reasons/__init__.py` has no `__all__`, this:

```python
from reasons import *
```

imports:

- `dataclass`
- `field`
- `Justification`
- `Node`
- `Nogood`

It does **not** automatically import submodules such as `reasons.api`, `reasons.cli`, etc., unless those submodules have already been imported and attached to the `reasons` package namespace.

### Applied to this repo

`reasons/__init__.py` contains:

```python
from dataclasses import dataclass, field
```

and then defines the three dataclasses. There is no `__all__`. Therefore `from reasons import *` re-exports the imported `dataclass` and `field` helpers too.

`reasons_lib/__init__.py:2` does:

```python
from reasons import *  # noqa: F401,F403
```

So `reasons_lib` inherits that accidental public surface. If `reasons/__init__.py` later gets:

```python
__all__ = ["Justification", "Node", "Nogood"]
```

then `reasons_lib/__init__.py` would stop binding `dataclass` and `field` through the star import.

The other 32 star imports found are in modules like `reasons_lib/api.py:2`, `reasons_lib/ask.py:2`, etc. They are proxy modules:

```python
from reasons.api import *  # noqa: F401,F403
```

Those are not `__init__.py` files, so Pylint’s `__init__.py` re-export special-case does not apply to them.

## Pylint re-export lint rules

The observed repository has no Pylint config: `find_pylint_config` returned zero matches.

Important distinctions:

- `unused-import` is Pylint `W0611`. It applies to explicit imports like `from reasons import Justification`.
- `wildcard-import` is Pylint `W0401`. It applies to `from reasons import *`.
- `unused-wildcard-import` is Pylint `W0614`. It can apply to names brought in by a wildcard import that are not used.
- `# noqa: F401,F403` suppresses flake8/ruff codes, not Pylint codes.
- Pylint uses `# pylint: disable=...` or configuration in `pyproject.toml`, `pylintrc`, etc.

For `reasons_lib/__init__.py:2`, Pylint’s `unused-import` (`W0611`) is not the relevant check. The relevant Pylint checks would be wildcard-import-related. The `# noqa` comment will not suppress Pylint.

For explicit re-exports inside `__init__.py`, Pylint’s default behavior is re-export-friendly: it does not treat explicit imports in `__init__.py` as ordinary unused imports. If you wanted Pylint to understand the intended public API more precisely, define `__all__` or add explicit `# pylint: disable` comments.

## What’s missing

To confirm the exact Pylint behavior for the installed Pylint version, we would need:

- the Pylint version,
- whether Pylint is actually run in CI,
- the full Pylint configuration, if any exists outside the observed files.

The observations are enough to confirm the Python import behavior and the absence of `__all__` / Pylint config, but not the exact diagnostics emitted by a specific Pylint release.

## Topics to Explore

- [file] `reasons/__init__.py` — Add or evaluate an `__all__` declaration to stop `dataclass` and `field` from being re-exported by `from reasons import *`.
- [file] `reasons_lib/__init__.py` — Decide whether the compatibility package should keep the wildcard re-export or use explicit re-exports with `__all__`.
- [file] `pyproject.toml` — Check the package configuration and add a `[tool.pylint]` section if Pylint is part of CI.
- [general] `pylint-init-reexport-defaults` — Verify the exact Pylint version’s default handling of `unused-import` and wildcard imports in `__init__.py`.
- [general] `reasons-lib-proxy-pattern` — Understand why every `reasons_lib/*.py` module mirrors a `reasons/*.py` module with a star import.

## Beliefs

- `no-all-definitions` — `find_all_definitions` found zero `__all__` definitions in the repository.
- `reasons-init-star-exposes-dataclass-field` — Because `reasons/__init__.py` lacks `__all__`, `from reasons import *` imports `dataclass` and `field` as public names.
- `reasons-lib-init-is-star-reexport` — `reasons_lib/__init__.py:2` re-exports `reasons` through `from reasons import *`.
- `no-pylint-config` — `find_pylint_config` found zero Pylint-related configuration matches.
- `noqa-does-not-suppress-pylint` — The `# noqa: F401,F403` comments suppress flake8/ruff codes, not Pylint messages.
