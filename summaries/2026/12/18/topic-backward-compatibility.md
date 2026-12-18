---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Assess whether downstream consumers outside this repo may rely on `reasons.dataclass` or `reasons.field`.

## Assessment

`reasons.dataclass` and `reasons.field` are **technically exposed today**, so downstream consumers *may* rely on them. However, the repository shows **no evidence that they are intended public API**; they look like accidental re-exports of stdlib names used internally for dataclass declarations.

### Evidence that they are exposed

- `reasons/__init__.py` imports them at module scope:

  ```python
  from dataclasses import dataclass, field
  ```

  Because `dataclass` and `field` are bound as names in `reasons/__init__.py`, Python makes them available as package attributes: `reasons.dataclass` and `reasons.field`.

- The full `reasons/__init__.py` is 59 lines and contains **no `__all__`**. Therefore, `from reasons import *` will include `dataclass` and `field` along with `Justification`, `Node`, and `Nogood`.

- `reasons_lib/__init__.py` line 2 does:

  ```python
  from reasons import *
  ```

  Since `reasons` has no `__all__`, the compatibility shim also re-exports `dataclass` and `field` under `reasons_lib`, unless later hidden by an `__all__` not present in the observed file.

### Evidence that they are probably not intended public API

- `find_dataclass_symbol_definition` and `find_field_symbol_definition` both returned **zero definitions**. These symbols are not defined by this repo; they come from Python’s `dataclasses` module.

- `search_qualified_reasons_dataclass_field_usage` found **zero matches** for `reasons.dataclass`, `reasons.field`, or `from reasons import ... dataclass/field`. No internal code relies on these names via the package namespace.

- Documentation does not describe them as exports. `CLAUDE.md` line 25 mentions only:

  ```text
  __init__.py         # Node, Justification, Nogood dataclasses
  ```

  The other markdown matches are unrelated: `.claude/skills/reasons/SKILL.md` line 159 refers to a `source` field, and README lines 131–133 refer to CLI text such as `strong-field`.

- `pyproject.toml` packages `reasons` and `reasons_lib`, but does not define any explicit public API or export list.

### Practical conclusion

A downstream consumer could currently write:

```python
import reasons
reasons.dataclass(...)
reasons.field(...)
```

or:

```python
from reasons import dataclass, field
```

and it would work. So there is a real compatibility surface.

But this appears to be an accidental namespace leak from `from dataclasses import dataclass, field`, not a documented API. Removing or hiding these names could break downstream code that happens to depend on them, but the local evidence does not show that they are intentionally supported.

To know whether external consumers *actually* rely on them, you would need external evidence: PyPI dependents, GitHub code search, user reports, release notes, or downstream package tests. Those are not available in the observations above.

For compatibility, the safest interpretation is: **treat `reasons.dataclass` and `reasons.field` as accidental but potentially used exports.** If changing them, preserve them temporarily or deprecate explicitly before removing. New code should import `dataclass` and `field` from `dataclasses`, not from `reasons`.

## Topics to Explore

- [file] `reasons/__init__.py` — Confirm there is still no `__all__` and understand exactly which stdlib names are leaked into the package namespace.
- [file] `reasons_lib/__init__.py` — Verify how the wildcard compatibility shim re-exports `reasons` names, including `dataclass` and `field`.
- [general] `downstream-import-search` — Search external repositories and dependents for `from reasons import dataclass`, `from reasons import field`, or direct `reasons.field` usage.
- [general] `public-api-deprecation-policy` — Decide whether accidental exports should be preserved, hidden, or deprecated before removal.
- [file] `pyproject.toml` — Review package/versioning metadata when assessing backward-compatibility expectations for version `0.59.0`.

## Beliefs

- `reasons-imports-dataclass-and-field-from-stdlib` — `reasons/__init__.py` imports `dataclass` and `field` from Python’s `dataclasses` module.
- `reasons-exposes-dataclass-and-field-as-package-attributes` — Because those names are bound at package module scope and no `__all__` is present, `reasons.dataclass` and `reasons.field` are runtime-accessible.
- `reasons-lib-extends-reasons-exports-via-wildcard` — `reasons_lib/__init__.py` uses `from reasons import *`, so it also re-exports the names exposed by `reasons`.
- `reasons-has-no-internal-consumers-of-dataclass-or-field` — The qualified-usage search found no in-repo use of `reasons.dataclass`, `reasons.field`, or `from reasons import ... dataclass/field`.
- `reasons-docs-omit-dataclass-and-field-exports` — Documentation mentions `Node`, `Justification`, and `Nogood` dataclasses, but not `reasons.dataclass` or `reasons.field` as public exports.
