---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Function: _normalize_nogoods_json in reasons/import_agent.py

## Overview

`_normalize_nogoods_json` is a small adapter that converts the JSON export representation of nogoods into the internal “normalized nogood dict” shape used by the shared import/sync code.

It does not validate, filter, prefix, or otherwise interpret the nogoods. It simply projects each JSON nogood into the exact four fields that `_import_nogoods` expects:

```python
{
    "id": ...,
    "nodes": [...],
    "discovered": ...,
    "resolution": ...,
}
```

It is the JSON counterpart to `_normalize_nogoods_markdown`.

---

## Purpose

The importer supports both markdown and JSON belief formats. Those formats have different representations for nogoods, but downstream import logic only wants one normalized shape. This function exists to isolate the JSON-specific field extraction.

It is called from:

- `import_agent_json`
- `sync_agent_json`

Both then pass the result into `_import_claims` / `_sync_claims`, which eventually call `_import_nogoods`.

---

## Contract

### Preconditions

- `data` is expected to be a mapping, typically a parsed JSON document, with a `"nogoods"` key.
- `"nogoods"` is optional. If missing, the function returns `[]`.
- If present, `"nogoods"` should be an iterable of nogood mappings.
- Each nogood mapping must contain an `"id"` key.
- Optional fields are:
  - `"nodes"` — expected iterable of node IDs
  - `"discovered"` — expected string
  - `"resolution"` — expected string

### Postconditions

- Returns a new `list` of new `dict` objects.
- Each output dict has exactly these keys:
  - `id`
  - `nodes`
  - `discovered`
  - `resolution`
- Input order is preserved.
- Unknown fields are dropped.
- Node IDs are not prefixed.
- Node IDs are not filtered against the network.
- Nogoods are not checked for semantic validity, e.g. “must have at least two nodes.”
- Duplicate nogood IDs are not detected here.

### Invariants

- Does not mutate `data` or any nogood mapping.
- Does not perform I/O.
- Does not validate schema.
- If `"nodes"` is present, the returned `"nodes"` value references the same list object as the input, not a copy.

---

## Parameters

### `data`

Expected type: `dict` / JSON-like mapping.

The function only reads `data.get("nogoods", [])`.

Edge cases:

- `data` missing `"nogoods"` → returns `[]`.
- `"nogoods": []` → returns `[]`.
- `"nogoods": None` → `TypeError`, because `None` is not iterable.
- `data` is not a mapping → `AttributeError`, because `.get` is unavailable.

### Each `ng` item inside `data["nogoods"]`

Expected type: mapping, e.g.:

```python
{
    "id": "ng-1",
    "nodes": ["a", "b"],
    "discovered": "2025-01-01",
    "resolution": "resolved by ...",
}
```

Required:

- `ng["id"]`

Optional:

- `ng.get("nodes", [])`
- `ng.get("discovered", "")`
- `ng.get("resolution", "")`

Important subtlety: `dict.get(key, default)` only applies the default when the key is absent. If the key is present with value `None`, the result is `None`, not the default.

So:

```python
{"id": "ng-1", "nodes": None}
```

normalizes to:

```python
{"id": "ng-1", "nodes": None, ...}
```

That is not rejected here. It may fail later in `_import_nogoods` when it tries to iterate `ng["nodes"]`.

---

## Return Value

Returns:

```python
list[dict]
```

Each dict has the form:

```python
{
    "id": <required value from ng["id"]>,
    "nodes": <ng.get("nodes", [])>,
    "discovered": <ng.get("discovered", "")>,
    "resolution": <ng.get("resolution", "")>,
}
```

If `data` has no `"nogoods"` key, returns `[]`.

The caller must handle the returned list. In practice, `_import_claims` and `_sync_claims` pass it to `_import_nogoods`, which:

- prefixes each normalized nogood ID with the agent namespace
- prefixes each referenced node ID
- filters node IDs to those present in `network.nodes`
- only creates a `Nogood` if at least two valid nodes remain
- skips nogoods whose prefixed ID already exists in the network

So this function returns raw normalized data; the semantic filtering happens later.

---

## Algorithm

The entire implementation is a list comprehension:

```python
return [
    {"id": ng["id"], "nodes": ng.get("nodes", []),
     "discovered": ng.get("discovered", ""), "resolution": ng.get("resolution", "")}
    for ng in data.get("nogoods", [])
]
```

Step by step:

1. Read `data.get("nogoods", [])`.
   - If the key is absent, use an empty list.
   - If the key exists, use its value as-is.

2. Iterate over each nogood mapping `ng`.

3. Build a new dict for each nogood:
   - `id` comes from `ng["id"]`; this is required.
   - `nodes` comes from `ng.get("nodes", [])`.
   - `discovered` comes from `ng.get("discovered", "")`.
   - `resolution` comes from `ng.get("resolution", "")`.

4. Collect the new dicts into a list and return it.

No transformation of IDs, timestamps, node lists, or strings occurs.

Example:

Input:

```python
{
    "nogoods": [
        {
            "id": "ng-1",
            "nodes": ["a", "b"],
            "discovered": "2025-01-01",
            "resolution": "conflict in evidence",
        },
        {
            "id": "ng-2",
        },
    ]
}
```

Output:

```python
[
    {
        "id": "ng-1",
        "nodes": ["a", "b"],
        "discovered": "2025-01-01",
        "resolution": "conflict in evidence",
    },
    {
        "id": "ng-2",
        "nodes": [],
        "discovered": "",
        "resolution": "",
    },
]
```

---

## Side Effects

None.

- No mutation of `data`.
- No mutation of individual nogood mappings.
- No I/O.
- No network state changes.
- No calls into `Network`, `Nogood`, or import machinery.

There is one aliasing detail: if `ng["nodes"]` exists, the returned dict stores the same list object. So if a caller mutates `normalized[0]["nodes"]`, it can mutate the original JSON data’s list as well. The function itself does not mutate it.

---

## Error Handling

There is no explicit error handling and no validation layer. Malformed data raises normal Python exceptions.

Possible failures:

- `AttributeError`
  - `data` is not dict-like and does not have `.get`.

- `TypeError`
  - `data["nogoods"]` is `None` or otherwise not iterable.
  - An item inside `"nogoods"` is not subscriptable by string key, e.g. a string or list.

- `KeyError`
  - A nogood is missing the required `"id"` key.

Additional failures may occur later in `_import_nogoods`, for example:

- `TypeError` if `"nodes"` is `None` or not iterable.
- Invalid node IDs are not caught here; `_import_nogoods` filters them after prefixing.

So this function is intentionally permissive and assumes relatively well-formed JSON.

---

## Usage Patterns

Typical call path:

```python
def import_agent_json(network, agent_name, data, only_in=False, source_path=""):
    claims = _normalize_json(data, only_in)
    nogoods = _normalize_nogoods_json(data)
    return _import_claims(network, agent_name, claims, source_path, nogoods)
```

and:

```python
def sync_agent_json(network, agent_name, data, only_in=False, source_path=""):
    claims = _normalize_json(data, only_in)
    nogoods = _normalize_nogoods_json(data)
    return _sync_claims(network, agent_name, claims, source_path, nogoods)
```

Caller obligations:

- Pass in parsed JSON data, not a JSON string.
- Ensure each nogood has an `"id"`.
- Ensure `"nodes"`, if present, is iterable.
- Do not expect this function to filter out invalid nogoods.
- Do not expect node IDs to be namespaced here; `_import_nogoods` does that later.

This is an internal helper. It is not part of the public import/sync API.

---

## Dependencies

The function itself depends only on built-in Python mapping/list behavior.

It is indirectly coupled to:

- `_import_nogoods`, which consumes the normalized shape.
- `Nogood`, which stores the final nogood in the network.
- `import_agent_json`
- `sync_agent_json`
- `_normalize_nogoods_markdown`, which produces the same conceptual normalized shape for markdown input.

No external libraries are used.

---

## Assumptions Not Enforced by the Type System

Several assumptions are not encoded or validated:

1. `data` is a mapping with `.get`; there are no type hints.
2. `"nogoods"` is either absent or an iterable, not `None`.
3. Every nogood mapping has an `"id"`.
4. `"id"` is expected to be usable as a string later, but no type check occurs.
5. `"nodes"` is expected to be an iterable of node ID values.
6. `"discovered"` and `"resolution"` are expected to be strings, but `null` passes through unchanged.
7. The JSON node IDs are expected to match local belief IDs after agent-name prefixing.
8. Extra fields on a JSON nogood are intentionally discarded.
9. The function does not enforce that a nogood has at least two nodes; `_import_nogoods` does that later.

---

## Topics to Explore

- [function] `reasons/import_agent.py:_import_nogoods` — Shows how normalized nogoods are prefixed, filtered against existing network nodes, deduplicated, and converted into `Nogood` objects.
- [function] `reasons/import_agent.py:_normalize_nogoods_markdown` — Compare the markdown normalizer to confirm which fields are shared across formats.
- [function] `reasons/import_agent.py:import_agent_json` — Follow the JSON import path that consumes this helper.
- [function] `reasons/import_agent.py:sync_agent_json` — Follow the JSON sync path and see how nogoods participate in updates.
- [file] `tests/test_import_agent.py` — Review expected behavior and edge cases for JSON import/sync nogood normalization.

## Beliefs

- `_normalize_nogoods_json-requires-nogood-id` — Every JSON nogood must contain an `id` key or normalization raises `KeyError`.
- `_normalize_nogoods_json-defaults-optional-fields` — Missing `nodes`, `discovered`, and `resolution` become `[]`, `""`, and `""` respectively.
- `_normalize_nogoods_json-does-not-prefix-or-filter` — It returns node IDs unprefixed and unfiltered; `_import_nogoods` handles prefixing and filtering later.
- `_normalize_nogoods_json-outputs-only-four-fields` — The returned dicts contain only `id`, `nodes`, `discovered`, and `resolution`; unknown fields are dropped.
- `_normalize_nogoods_json-shares-nodes-list` — When `nodes` is present, the returned dict references the same list object rather than copying it.
