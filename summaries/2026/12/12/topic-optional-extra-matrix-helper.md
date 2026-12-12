---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: Design the table-driven helper so that adding a new extra forces the author to declare `fire_time`, `exception_type`, `secondary_env_var`, and `meta_of` explicitly.

## What the observations show

The observations do **not** contain an existing table-driven extras helper with the required fields:

- `find_required_fields` searched for `fire_time|exception_type|secondary_env_var|meta_of` and found **0 matches**.
- `find_meta_of_symbol` found **0 definitions** of `meta_of`; `find_meta_of_usages` found **0 usages**.
- `find_extras_table` returned many matches, but the shown matches are unrelated: `reasons/ask.py:111 extract_tool_call`, `reasons/network.py:63 extras = live - exp`, `reasons/repair.py:130 parse_extract_response`, etc. None show a registry/table containing the four required fields.
- The only observed metadata helper is `reasons/metadata.py:build_meta`, which builds export/storage metadata with `schema_version`, `project_name`, `created_at`, `updated_at`, `node_count`, and `generator`. It does not mention `fire_time`, `exception_type`, `secondary_env_var`, or `meta_of`.
- `reasons_lib/metadata.py` is only a backwards-compatibility shim re-exporting `reasons.metadata`.

So I cannot point to the real helper in this evidence. The design below is the pattern to use once the actual extras table is located.

## Recommended design

Use a small required-field spec object, not a plain dict row. A plain dict such as:

```python
{
    "new-extra": {
        "fire_time": "...",
        # missing exception_type etc. is allowed
    }
}
```

does **not** force missing keys to be declared. Instead, define an immutable spec with **no defaults** for the required fields and, ideally, keyword-only initialization:

```python
from dataclasses import dataclass
from types import MappingProxyType
from typing import Any, Callable, Mapping

@dataclass(frozen=True, kw_only=True)
class ExtraSpec:
    fire_time: str
    exception_type: str
    secondary_env_var: str
    meta_of: Callable[[Any], Mapping[str, Any]]  # or Mapping if that is the real type

    def __post_init__(self) -> None:
        for name in (
            "fire_time",
            "exception_type",
            "secondary_env_var",
            "meta_of",
        ):
            value = getattr(self, name)
            if value is None or (isinstance(value, str) and not value):
                raise ValueError(f"ExtraSpec.{name} must be explicitly declared")


_EXTRAS = {
    "example-extra": ExtraSpec(
        fire_time="0 3 * * *",
        exception_type="SomeException",
        secondary_env_var="SOME_ENV_VAR",
        meta_of=lambda belief: {"source": "..."},
    ),
}

EXTRAS: Mapping[str, ExtraSpec] = MappingProxyType(_EXTRAS)
```

Why this forces explicit declaration:

1. `ExtraSpec(...)` requires all constructor fields unless defaults are added.
2. `kw_only=True` forces the author to write `fire_time=...`, `exception_type=...`, etc., so field names are visible at the registration site.
3. Omitting any field raises `TypeError` at import time when the table is built.
4. Passing `None` or an empty string for a required field raises `ValueError` in `__post_init__`.
5. `MappingProxyType` prevents accidental table mutation after import.

If the table must remain a table of dicts for compatibility, add an explicit factory/validator that runs at module import:

```python
REQUIRED_EXTRA_FIELDS = (
    "fire_time",
    "exception_type",
    "secondary_env_var",
    "meta_of",
)

def validate_extra_row(name: str, row: dict) -> dict:
    missing = [f for f in REQUIRED_EXTRA_FIELDS if f not in row]
    if missing:
        raise ValueError(f"{name}: missing extra fields: {missing}")
    return row
```

But the dataclass/spec approach is stronger because the language and type checker enforce it before runtime use.

I would also add a regression test that prevents someone from later adding defaults to these fields:

```python
from dataclasses import MISSING, fields

def test_extra_required_fields_have_no_defaults():
    required = {"fire_time", "exception_type", "secondary_env_var", "meta_of"}
    for field in fields(ExtraSpec):
        if field.name in required:
            assert field.default is MISSING
            assert field.default_factory is MISSING
```

Do **not** copy the default-heavy style of `reasons/metadata.py:build_meta` for these fields. `build_meta` is fine for export metadata, but defaults on `fire_time`, `exception_type`, `secondary_env_var`, or `meta_of` would defeat the requirement.

## Missing from observations

To wire this into the actual codebase, these are still unknown:

- Where the real extras registry/table lives.
- The intended types of `fire_time`, `exception_type`, and `secondary_env_var`.
- Whether `meta_of` is a callable, a mapping, or a metadata dict.
- Which consumers read the extras table and should use `EXTRAS` / `get_extra(...)` instead of raw dicts.

## Topics to Explore

- [file] `reasons/metadata.py` — Existing metadata builder; check whether extra-spec registration belongs here or in a dedicated extras module.
- [function] `reasons/metadata.py:build_meta` — Current metadata contract; compare its output fields against the intended `meta_of` semantics.
- [general] `extras-table-location` — Locate the real extras registry; observations show no table containing the four required fields.
- [general] `import-time-schema-validation` — Decide between dataclass enforcement, `TypedDict` plus validation, or a factory function for table rows.
- [file] `reasons_lib/metadata.py` — Backwards-compatibility shim; update it if the new helper is public API.

## Beliefs

- `required-fields-have-no-observed-matches` — The symbols `fire_time`, `exception_type`, `secondary_env_var`, and `meta_of` have zero matches in the provided search results.
- `meta-of-has-no-definitions-or-usages` — The provided symbol searches found no definitions or usages of `meta_of`.
- `reasons-metadata-provides-build-meta` — `reasons/metadata.py` defines `build_meta`, which constructs export/storage metadata with `schema_version`, `project_name`, `created_at`, `updated_at`, `node_count`, and `generator`.
- `reasons-lib-metadata-reexports-reasons-metadata` — `reasons_lib/metadata.py` is a shim that re-exports from `reasons.metadata`.
- `extras-search-results-do-not-show-required-table` — The shown `extras|EXTRA|extra` matches are extraction functions, set differences, or error strings rather than a table containing the four required fields.
