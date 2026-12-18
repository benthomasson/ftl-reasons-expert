---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Evaluate the `_dataclass` / `_field` aliasing pattern for preventing accidental module-level exports.

## Evaluation

The `_dataclass` / `_field` aliasing pattern would look like this:

```python
from dataclasses import dataclass as _dataclass, field as _field

@_dataclass
class Thing:
    x: int = _field(default=0)
```

This is a defensive convention, not true encapsulation. An underscore-prefixed name is still bound in the module namespace and still appears in `dir(module)`. Its real effect is that `from module import *` skips it when `__all__` is absent. So it reduces accidental wildcard exports of implementation details, but it does not prevent explicit access such as `module._dataclass` or `from module import _field`.

Based on the observations, **the pattern is not actually implemented here**:

- `find_dataclass_alias` found zero matches for `_dataclass`.
- `find_field_alias` found 11 matches, but they are incidental test names/strings, not alias usage. For example, `tests/test_metadata.py:17` is `def test_basic_fields(self):` and `tests/test_review.py:759` is `def test_list_includes_review_fields(self, db_path):`.
- The actual dataclass imports are unaliased:
  - `reasons/__init__.py:3`: `from dataclasses import dataclass, field`
  - `reasons/pubsub.py:13`: `from dataclasses import dataclass`
- There are no `__all__` matches anywhere in the observed code, so there is no explicit export list compensating for the unaliased imports.
- The export-doc matches are unrelated: `CHANGELOG.md:17` refers to nogood filtering in exports, and `CLAUDE.md:35` refers to a backwards-compat shim re-exporting from `reasons/`.

So the current code likely leaves `dataclass` and `field` visible as module-level names in `reasons/__init__.py`, and `dataclass` visible in `reasons/pubsub.py`. Unless those names are later deleted, `from reasons import *` would include `dataclass` and `field`, and `from reasons.pubsub import *` would include `dataclass`. The aliasing pattern would prevent that specific wildcard-import leak, but it is not present in the codebase as observed.

The best robust alternative is usually an explicit `__all__` list. Underscore aliases are a lightweight local guard, but they do not document the public API and do not hide names from `dir()`. They are most useful in small modules where maintaining `__all__` feels heavy.

There is also a data-quality caveat: `find_export_tests` reports zero matches even though its pattern includes `_field`, while `find_field_alias` found `_field` matches in tests. That likely means the export-test search was scoped differently or misconfigured. It should not be used to conclude that export behavior is tested.

What is missing to fully evaluate the risk: full contents of `reasons/__init__.py` and `reasons/pubsub.py`, runtime inspection of `dir(reasons)`, package-level public API documentation, lint/export policy configuration, and any tests that perform wildcard imports or inspect `__all__`/`dir()`.

## Topics to Explore

- [file] `reasons/__init__.py` — Check whether `dataclass` and `field` are intentionally public, later deleted, or used to define many internal dataclasses.
- [file] `reasons/pubsub.py` — Verify whether `dataclass` is an internal implementation detail or part of a module surface intended for wildcard import.
- [general] `runtime-public-namespace-audit` — Run `python -c "import reasons; print([n for n in dir(reasons) if not n.startswith('_')])"` to confirm what is actually exposed.
- [general] `python-star-import-semantics` — Confirm behavior for underscore-prefixed imports and how `__all__` overrides that convention.
- [general] `module-export-policy` — Decide whether this project should standardize on explicit `__all__`, underscore aliases, or both.

## Beliefs

- `no-dataclass-alias-present` — `_dataclass` does not appear anywhere in the observed codebase; only unaliased `dataclass` imports exist at `reasons/__init__.py:3` and `reasons/pubsub.py:13`.
- `reasons-init-binds-dataclass-and-field-unaliased` — `reasons/__init__.py` imports both `dataclass` and `field` as non-underscore module-level names.
- `no-__all__-defined` — The observed codebase contains zero `__all__` occurrences, so wildcard exports are not explicitly controlled.
- `field-alias-search-is-false-positive` — All reported `_field` matches are test names or strings, not actual `_field` alias usage.
- `underscore-alias-prevents-star-import-export` — Underscore aliases would suppress `dataclass` and `field` from `from module import *`, but they would not remove them from `dir(module)` or explicit access.
