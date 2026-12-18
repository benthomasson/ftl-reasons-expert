---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Understand F401, F403, and why `noqa` is per-line and per-code.

The `reasons_lib` package is a compatibility shim. For example, `reasons_lib/__init__.py:2` contains:

```python
from reasons import *  # noqa: F401,F403
```

The same pattern appears across the observed shim files, e.g. `reasons_lib/api.py:2`, `reasons_lib/ask.py:2`, `reasons_lib/cli.py:2`, etc. The real package exports objects such as `Justification`, `Node`, and `Nogood` from `reasons/__init__.py`, so these shim files intentionally re-export names rather than define or use them locally.

### F401: imported but unused

`F401` is the “imported but unused” warning. In a normal module, if you write:

```python
from reasons import *
```

and never reference the imported names in that same file, a linter can report the import as unused. That is misleading here because `reasons_lib/__init__.py` exists specifically to re-export the names from `reasons`. The linter does not infer that intent from the star import alone.

### F403: wildcard import

`F403` is the “wildcard import” warning. It fires on the `*` in:

```python
from reasons import *
```

because the linter cannot statically determine which names are being imported. This makes analysis harder and is generally discouraged outside deliberate re-export shims. The `reasons_lib` files are exactly the kind of compatibility layer where a star import may be intentional.

### Why both codes appear on the same line

The physical line `reasons_lib/__init__.py:2` triggers both concerns:

- `F403` because of `import *`.
- `F401` because the shim does not use the imported names itself.

So the directive lists both:

```python
# noqa: F401,F403
```

### Why `noqa` is per-line

`# noqa` is a line-level suppression comment. It applies to the physical line where it appears, not to the whole file and not to the next line. That is why every shim file places it directly on line 2 next to the star import, e.g. `reasons_lib/api.py:2`. If there were another import on line 3 with the same problem, it would need its own `# noqa` directive. File-level suppression would use a different mechanism, such as `# flake8: noqa` or the linter’s file-level equivalent.

### Why `noqa` is per-code

The part after the colon restricts suppression to the listed codes. `# noqa: F401,F403` suppresses only `F401` and `F403` on that line. If the same line also produced, say, `E501` for line length, that warning would still be reported. Writing plain `# noqa` would suppress all warnings on that line, which is broader and hides more than intended. Listing the codes keeps the exception narrow and documents exactly which lint rules are being intentionally ignored.

The observations do not show a `[tool.ruff]` or `[tool.flake8]` section in `pyproject.toml`, and no workflow contents are included, so they do not prove which linter is running. However, `# noqa: F401,F403` is the standard flake8/ruff-style line suppression syntax.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — The top-level compatibility shim; verify whether `__all__` or explicit re-exports would be safer than `import *`.
- [file] `reasons/__init__.py` — Defines the public objects such as `Justification`, `Node`, and `Nogood` that the shims re-export.
- [general] `flake8-noqa-semantics` — How line-level `# noqa`, file-level ignores, and per-code suppression differ across flake8 and ruff.
- [file] `.github/workflows/tests.yml` — Check whether CI actually runs a linter and which linter/codes are enforced.
- [general] `python-star-import-pitfalls` — Namespace pollution, missing `__all__`, and explicit re-export alternatives.

## Beliefs

- `reasons-lib-reexports-reasons-public-names` — The observed `reasons_lib` shim files use `from reasons... import *` on line 2 to re-export public names from the corresponding `reasons` module.
- `noqa-directive-is-line-scoped` — The `# noqa: F401,F403` directive on `reasons_lib/__init__.py:2` suppresses warnings only for that physical line.
- `f403-flags-wildcard-imports` — The `import *` syntax on `reasons_lib/__init__.py:2` is what triggers F403.
- `f401-flags-unused-imports-in-shims` — The star import is reported as F401 because the shim file does not otherwise reference the imported names.
- `pyproject-has-no-observed-lint-config` — The observed `pyproject.toml` content contains no `[tool.ruff]` or `[tool.flake8]` section and no text matching `ruff|flake8|lint`.
