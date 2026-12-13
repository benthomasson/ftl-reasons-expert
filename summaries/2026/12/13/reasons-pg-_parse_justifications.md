---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Function: _parse_justifications in reasons/pg.py

## `_parse_justifications` in `reasons/pg.py`

### Purpose

`_parse_justifications` is a private helper on `PgApi` that converts the API/CLI-style string arguments `sl`, `cp`, `unless`, and `label` into the normalized list-of-dicts representation used by the PostgreSQL backend.

It exists to keep justification parsing separate from database insertion, reference validation, namespace rewriting, and truth-value computation. The returned dicts are later inserted into `rms_justifications` or passed through `_add_node_raw`.

It does **not** validate that referenced node IDs exist, deduplicate them, apply namespaces, or interpret the semantics of `SL` vs `CP`.

---

### Contract

**Preconditions**

- `sl`, `cp`, and `unless` are expected to be strings or falsey values such as `None` / `""`.
- If `sl`, `cp`, or `unless` is truthy, it must support `.split(",")`.
- Node IDs are assumed to be comma-separated; there is no escaping mechanism for IDs containing commas.
- `label` is accepted as-is. It is expected to be a string, but the function does not enforce that.

**Postconditions**

- Returns a list containing zero, one, or two justification dicts.
- If `sl` is truthy, one `{"type": "SL", ...}` dict is produced.
- If `cp` is truthy, one `{"type": "CP", ...}` dict is produced.
- If both are truthy, SL appears before CP.
- If neither is truthy, the result is `[]`, even if `unless` is non-empty.
- Each dict has exactly these keys:
  - `"type"`: `"SL"` or `"CP"`
  - `"antecedents"`: list of stripped, non-empty comma-separated tokens
  - `"outlist"`: parsed list from `unless`
  - `"label"`: the original `label` value
- Order of tokens is preserved.
- Duplicate tokens are preserved.
- Empty tokens are dropped.
- Surrounding whitespace is stripped from tokens.

**Important invariant: shared `outlist` object**

The `outlist` list is created once and assigned to every generated justification. If both `sl` and `cp` are provided, the returned SL and CP dicts both reference the same `outlist` list object. In-place mutation through one dict would affect the other. Existing caller code generally reassigns `j["outlist"]` rather than mutating it in place, so this does not normally cause cross-contamination.

---

### Parameters

#### `sl`

A comma-separated string of antecedent node IDs for an `SL` justification.

Examples:

```python
sl="a, b, c"
# antecedents -> ["a", "b", "c"]
```

Edge cases:

- `""`, `None` → no SL justification is created.
- `"   "` is truthy, so an SL justification is created with `antecedents=[]`.
- `"a,,b"` → `["a", "b"]`.
- `" a , b "` → `["a", "b"]`.

#### `cp`

Same parsing behavior as `sl`, but produces a justification with `"type": "CP"`.

#### `unless`

A comma-separated string of outlist node IDs.

Examples:

```python
unless="blocker1, blocker2"
# outlist -> ["blocker1", "blocker2"]
```

Edge cases:

- `""`, `None` → `outlist=[]`.
- `"   "` is truthy, but after splitting/stripping/filtering it becomes `[]`.
- Empty tokens are dropped.
- The same `outlist` is applied to both SL and CP justifications if both are created.

#### `label`

A label attached to every generated justification. It is not stripped or validated.

Important detail: because the key is always present in the returned dict, downstream code like `j.get("label", "")` will return `None` if `label=None`, not `""`. The database column is nullable, so this may insert `NULL` rather than an empty string.

---

### Return Value

Returns:

```python
[
    {
        "type": "SL",
        "antecedents": [...],
        "outlist": [...],
        "label": label,
    },
    ...
]
```

Possible outcomes:

| Input condition | Return |
|---|---|
| both `sl` and `cp` falsey | `[]` |
| only `sl` truthy | one SL dict |
| only `cp` truthy | one CP dict |
| both truthy | SL dict followed by CP dict |

The caller must decide what an empty result means:

- In `add_node`, an empty result usually means the node is a premise, unless namespace logic later injects an SL justification.
- In `add_justification`, an empty result raises `ValueError("No justification specified ...")`.

The caller is also responsible for:

- validating referenced node IDs via `_validate_refs`,
- applying namespace prefixes,
- inserting rows,
- inheriting access tags,
- recomputing truth values,
- propagating changes.

---

### Algorithm

1. Initialize `justs = []`.
2. Parse `unless`:
   - If `unless` is truthy, split on commas.
   - Strip whitespace from each token.
   - Drop empty tokens.
   - Otherwise use `[]`.
3. If `sl` is truthy:
   - Split `sl` on commas.
   - Strip and filter tokens.
   - Append an `SL` justification dict using those antecedents and the shared `outlist`.
4. If `cp` is truthy:
   - Split `cp` on commas.
   - Strip and filter tokens.
   - Append a `CP` justification dict using those antecedents and the shared `outlist`.
5. Return `justs`.

Notably, the function does **not** create a justification when only `unless` is supplied. `unless` only becomes an outlist on justifications created from `sl` or `cp`.

---

### Side Effects

None outside of local object creation.

- No database access.
- No logging.
- No validation.
- No mutation of `self`.
- No mutation of caller-owned objects, except for the shared `outlist` reference described above.

It is effectively a pure parser/helper.

---

### Error Handling

There are no explicit exception handlers or validation errors in this function.

It can raise:

- `AttributeError` if `sl`, `cp`, or `unless` is truthy but not a string-like object with `.split`.

It does **not** raise for:

- nonexistent node IDs,
- duplicate IDs,
- empty antecedent lists caused by whitespace-only `sl`/`cp`,
- comma-only strings,
- `unless` without `sl`/`cp`.

Later validation is performed by callers, especially `_validate_refs`, which raises `KeyError` if referenced nodes do not exist.

---

### Usage Patterns

This helper is called from:

- `PgApi.add_node(...)`
- `PgApi.add_justification(...)`

Typical `add_node` flow:

1. Parse justifications.
2. If using a namespace, prefix antecedents/outlist entries.
3. If namespace is active and no justifications were supplied, synthesize a default SL justification using `"{namespace}:active"`.
4. Validate referenced nodes.
5. Insert node and justifications.
6. Compute truth value.
7. Inherit access tags if applicable.

Typical `add_justification` flow:

1. Parse justifications.
2. Raise if no `sl` or `cp` was supplied.
3. Apply namespace prefixes.
4. Validate references.
5. Insert justifications.
6. Recompute truth and propagate changes.

One subtle edge case: `sl="   "` or `cp="   "` is truthy, so the function produces a justification with `antecedents=[]`. In `add_justification`, this is not treated as “no justification supplied”; it inserts an empty-antecedent justification. Because `_compute_truth` treats an empty antecedent list as satisfied, this can make a node unconditionally valid unless blocked by an outlist.

Another subtlety: `_compute_truth` currently does not branch on `"SL"` vs `"CP"`. Both are evaluated the same way; the type is mostly stored/display metadata in the current implementation.

---

### Dependencies

Internal dependencies:

- Returned dict shape is consumed by `_add_node_raw` and `add_justification`.
- Reference validation is handled by `_validate_refs`.
- Truth computation is handled by `_compute_truth`.
- Namespace prefixing is handled by callers in `add_node` and `add_justification`.

External/schema dependencies:

- `rms_justifications.type` has a check constraint allowing only `'SL'` and `'CP'`.
- `antecedents` and `outlist` are stored as JSONB.
- Callers serialize the parsed lists with `json.dumps(...)`.

The function itself relies only on Python built-ins.

---

## Topics to Explore

- [function] `reasons/pg.py:_validate_refs` — Shows how parsed antecedent/outlist IDs are checked for existence before insertion.
- [function] `reasons/pg.py:_compute_truth` — Explains how justification antecedents and outlist blockers determine `IN`/`OUT`.
- [function] `reasons/pg.py:add_node` — Demonstrates namespace prefixing, premise detection, and default namespace justification injection.
- [function] `reasons/pg.py:add_justification` — Shows why an empty parse result is an error for adding justifications to an existing node.
- [file] `tests/test_pg.py` — Exercises PostgreSQL backend behavior and parser integration.

## Beliefs

- `parser-returns-empty-list-when-sl-and-cp-are-falsey` — `_parse_justifications` returns `[]` if both `sl` and `cp` are falsey, even when `unless` is non-empty.
- `parser-shares-outlist-between-generated-justifications` — When both `sl` and `cp` are provided, the returned SL and CP dicts reference the same `outlist` list object.
- `parser-preserves-token-order-and-duplicates` — Parsed antecedent and outlist tokens preserve input order and duplicates while stripping surrounding whitespace and dropping empty tokens.
- `parser-does-not-validate-node-references` — `_parse_justifications` performs no existence check; callers validate references later via `_validate_refs`.
- `parser-propagates-label-unchanged` — The `label` value is copied into every generated justification unchanged, including `None` if passed as `None`.
