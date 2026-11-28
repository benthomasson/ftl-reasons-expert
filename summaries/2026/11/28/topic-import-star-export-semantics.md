---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: Why `from reasons import *` without `__all__` leaks `dataclass` and `field` into `reasons_lib`'s namespace.

## Why `dataclass` and `field` leak

1. **`reasons/__init__.py` imports them as module-level names.**  
   At `reasons/__init__.py:3`, the file executes:

   ```python
   from dataclasses import dataclass, field
   ```

   That binds `dataclass` and `field` as attributes of the `reasons` module. They are used later for `@dataclass` and `field(default_factory=...)`, but Python does not remove imported names after class definitions run. So after `reasons` is imported, these are true:

   ```python
   reasons.dataclass  # exists
   reasons.field      # exists
   ```

2. **`from reasons import *` uses `reasons.__all__` if present; otherwise it imports all public names.**  
   The observation `find_dunder_all_in_reasons` found zero `__all__` definitions in `reasons`. Therefore `from reasons import *` imports every module-level name in `reasons` that does not start with `_`.

   Since `dataclass` and `field` do not start with `_`, they are included in the star import.

3. **`reasons_lib/__init__.py` performs the star import.**  
   At `reasons_lib/__init__.py:2`, the shim does:

   ```python
   from reasons import *
   ```

   Because `reasons` has no `__all__`, this binds all public `reasons` names into `reasons_lib`, including:

   - `dataclass`
   - `field`
   - `Justification`
   - `Node`
   - `Nogood`

   So after importing `reasons_lib`, these exist:

   ```python
   reasons_lib.dataclass
   reasons_lib.field
   ```

   That is the leak.

4. **`reasons_lib` also has no `__all__`.**  
   The observation `find_dunder_all_in_reasons_lib` found zero `__all__` definitions in `reasons_lib`. So a later `from reasons_lib import *` would also re-export the leaked `dataclass` and `field` names.

5. **The `# noqa` comment is irrelevant to runtime behavior.**  
   `reasons_lib/__init__.py:2` has:

   ```python
   from reasons import *  # noqa: F401,F403
   ```

   That suppresses linter warnings only. It does not change Python’s star-import semantics.

### Fix options

Add an explicit public API to `reasons/__init__.py`:

```python
__all__ = ["Justification", "Node", "Nogood"]
```

Then `from reasons import *` will import only those names.

Alternatively, make the shim explicit:

```python
from reasons import Justification, Node, Nogood
```

Note: `find_dataclass_field_imports_in_reasons` reported zero matches, but `read_reasons_package_init` and `inspect_reasons_init_imports` both show the `from dataclasses import dataclass, field` import. The behavior above follows from the actual file content shown in those observations.

## Topics to Explore

- [file] `reasons/__init__.py` — Shows the `dataclass` and `field` import at module scope and the absence of `__all__`
- [file] `reasons_lib/__init__.py` — Shows the compatibility shim using `from reasons import *` on line 2
- [general] `python-star-import-semantics` — Explains how `import *` uses `__all__` when present and public names otherwise
- [general] `explicit-public-api-with-all` — Covers using `__all__` or explicit re-exports to prevent accidental namespace leaks

## Beliefs

- `reasons-init-imports-dataclass-field` — `reasons/__init__.py` imports `dataclass` and `field` from `dataclasses` at module scope.
- `reasons-init-lacks-all` — `reasons/__init__.py` does not define `__all__`, so `from reasons import *` imports every non-underscore module-level name.
- `reasons-lib-star-import-binds-dataclass-field` — `reasons_lib/__init__.py` line 2 binds `dataclass` and `field` into the `reasons_lib` namespace via `from reasons import *`.
- `reasons-lib-lacks-all` — `reasons_lib/__init__.py` also lacks `__all__`, so leaked names are not protected from downstream star imports.
- `noqa-comments-do-not-change-runtime` — The `# noqa` comment suppresses linter warnings only and does not alter import behavior.
