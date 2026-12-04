---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: Search for `getattr(`, `importlib`, `f"repair_`, and `"repair_" +` to rule out runtime construction of `repair_action` / `repair_research`.

The searches were intended to answer one question: **are `repair_action` and `repair_research` written as static literals, or could they be assembled dynamically at runtime?** If they are dynamically constructed, a simple literal search would be incomplete, and the actual metadata key/name might depend on variables, modules, or configuration.

## What the searches show

### 1. `getattr(` usage

The listed `getattr(` matches do not construct `repair_action` or `repair_research`.

- `reasons/api.py:188` uses dynamic method dispatch:

  ```python
  return getattr(pg, method_name)(**kwargs)
  ```

  This is a real dynamic attribute lookup, but the listed evidence shows it dispatches on a Postgres adapter method name, not a `repair_*` string.

- `reasons/api.py:3180` retrieves a fixed node attribute:

  ```python
  getattr(net.nodes.get(nid), "created_at", "")
  ```

  No `repair_*` construction.

- `reasons/cli.py` has many `getattr(args, ...)` calls for argparse namespace fields, e.g.:
  - `reasons/cli.py:22` — `getattr(args, "project_name", "")`
  - `reasons/cli.py:44` — `getattr(args, "access_tags", None)`
  - `reasons/cli.py:56-61` — `namespace`, `any`, `example`, `source_type`, `accepted_pr`
  - `reasons/cli.py:156`, `178`, `200`, `231`, `286`, `323` — `getattr(args, "pg", None)`
  - `reasons/cli.py:209-210` — `defeater_id`, `reason_type`
  - `reasons/cli.py:290` — `node_ids`
  - `reasons/cli.py:329` — `type`
  - `reasons/cli.py:424`, `429`, `457-459` — `text`, `new_id`, `all`, `namespace`, `status`

  These are CLI argument reads with defaults. None target a `repair_*` name.

However, the observation says `search_getattr_calls.total_count` is **137**, while only about 30 matching lines are included. So the listed matches are a subset. Based on the subset, there is no evidence of `repair_*` construction through `getattr`, but the full 137-match list would be needed for an exhaustive audit.

### 2. `importlib` usage

There are only two matches:

- `reasons/metadata.py:17`:

  ```python
  from importlib.metadata import version
  ```

- `reasons/cli.py:13`:

  ```python
  from importlib.metadata import version as _pkg_version
  ```

Both are package-version lookups. There is no `importlib.import_module(...)`, no dynamic module loading, and no indication that `importlib` is used to construct or resolve `repair_action` / `repair_research`.

### 3. `f"repair_` search

Zero matches.

That rules out the direct f-string form:

```python
f"repair_{suffix}"
```

at least for the exact pattern searched.

### 4. `"repair_" +` search

Zero matches.

That rules out the direct concatenation form:

```python
"repair_" + suffix
```

again for the exact pattern searched.

### 5. Literal `repair_action` references

The `repair_action` references are static literals:

- `reasons/repair.py:438` — metadata key `"repair_action"`, value `"search_and_link"`
- `reasons/repair.py:458` — metadata key `"repair_action"`, value `"softened"`
- `reasons/repair.py:470` — metadata key `"repair_action"`, value `"abandoned"`
- `reasons/repair.py:482` — metadata key `"repair_action"`, value `"research"`
- `reasons/api.py:4861` — metadata key `"repair_action"`, value `"rewritten"`
- `reasons/api.py:4870` — metadata key `"repair_action"`, value `"retracted"`

Tests also assert against literal `"repair_action"` keys in `tests/test_repair_premises.py` and `tests/test_research.py`.

These are consistent with a static metadata key. The values vary, but the key itself is written literally.

### 6. Literal `repair_research` references

There are only two observed references:

- `reasons/repair.py:478` — `belief_id, "repair_research",`
- `tests/test_research.py:315` — test assertion involving `"repair_research"`

Again, this appears as a literal string, not a runtime-constructed name.

### 7. `reasons_lib/repair.py`

`reasons_lib/repair.py` is only a compatibility shim:

```python
"""Backwards-compatibility shim — use ``from reasons.repair`` instead."""
from reasons.repair import *  # noqa: F401,F403
```

It does not construct `repair_action` or `repair_research`.

## Conclusion

Based on the provided observations, there is **no evidence that `repair_action` or `repair_research` are constructed at runtime** via `getattr`, `importlib`, f-strings, or string concatenation. The observed production references are static literal strings in `reasons/repair.py` and `reasons/api.py`, with tests asserting against the same static literals.

The main limitation is that `getattr(` has **137 total matches**, but only a subset is shown. Also, the repair module read only returns the first 400 lines of 618, while the key `repair_action` writes occur around lines 438–482. The search also does not cover every possible dynamic mechanism, such as `.format(...)`, `%` formatting, `globals()[...]`, `__getattr__`, environment-driven key names, or dictionary-based dispatch. So the conclusion is strong for the searched patterns, but an exhaustive audit would require the full `getattr` match list and searches for additional dynamic-construction idioms.

## Topics to Explore

- [file] `reasons/repair.py` — Inspect lines ~400–520 to see the full execution path around `repair_action` and `repair_research` writes.
- [function] `reasons/repair.py:repair_beliefs` — Follow how triage patterns are mapped to repair actions and metadata writes.
- [file] `reasons/api.py` — Review the dynamic `getattr(pg, method_name)` dispatch at line 188 and the static metadata writes at lines 4861/4870.
- [general] `remaining-getattr-matches` — Retrieve the full 137 `getattr(` matches to make the runtime-dispatch audit exhaustive.
- [general] `dynamic-string-construction-patterns` — Search for `.format(`, `%`, `globals()`, `__getattr__`, and dictionary-driven key construction to cover patterns not included here.

## Beliefs

- `repair-action-references-are-static-literals` — Every observed `repair_action` reference is a literal string in `reasons/repair.py`, `reasons/api.py`, or tests.
- `repair-research-reference-is-static-literal` — `repair_research` appears only at `reasons/repair.py:478` and `tests/test_research.py:315` as a literal string.
- `importlib-is-only-used-for-package-version-lookup` — The only `importlib` usage is `importlib.metadata.version` in `reasons/metadata.py:17` and `reasons/cli.py:13`.
- `no-repair-prefix-fstring-or-concat-matches` — Searches for `f"repair_` and `"repair_" +` return zero matches.
- `getattr-audit-is-partial` — `search_getattr_calls` reports 137 total matches but only a subset is shown, so full runtime dispatch coverage is not proven by the provided excerpt alone.
