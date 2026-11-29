---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Function: _is_visible in reasons/pg.py

## Purpose
`_is_visible` is a private access-control predicate for `PgApi`. It answers: “Given a node’s decoded `metadata` and the set of access tags the caller is allowed to see, should this node be visible?” It exists so the PostgreSQL backend can apply consistent tag-based filtering in Python after fetching rows, especially in read/search/export paths where dynamic traversal makes SQL filtering awkward.

The semantics are simple: an untagged node is public; a tagged node is visible only if the caller holds **all** of its tags.

## Contract
- **Precondition:** `metadata` is expected to be a mapping, typically the decoded JSONB `metadata` object from `rms_nodes`.
- **Precondition:** if `metadata["access_tags"]` exists, it is expected to be a list/tuple of strings. The type system does not enforce this.
- **Precondition:** when `access_tags` is non-empty, `visible_to` must be a container/iterable supporting membership tests, typically a `set` or list of granted tags.
- **Postcondition:** returns `True` iff:
  - `metadata.get("access_tags", [])` is falsy, or
  - every tag in `access_tags` is present in `visible_to`.
- **Postcondition:** returns `False` when the node has at least one tag and at least one of those tags is missing from `visible_to`.
- **Invariant:** tags are conjunctive, not disjunctive. A node tagged `["a", "b"]` requires both `a` and `b`; holding only `a` is insufficient.
- **Invariant:** matching is exact membership. There is no wildcard, hierarchy, case-folding, or inheritance logic in this function.
- **Invariant:** the helper has no side effects and does not mutate `metadata` or `visible_to`.

## Parameters
- `metadata`
  - Expected: a dict-like object, usually decoded from the node’s JSONB metadata.
  - Relevant key: `access_tags`.
  - If `access_tags` is missing, empty, `None`, or otherwise falsy, the node is treated as visible.
  - If `metadata` is `None`, a string, or another non-mapping object, `.get(...)` will fail.
  - If `access_tags` is a non-empty string rather than a list, the function will iterate its characters. This is not intended.

- `visible_to`
  - Expected: a collection of tags granted to the caller, e.g. `{"public", "team-a"}`.
  - If `access_tags` is empty, `visible_to` may be `None` or anything else because `if not tags` returns early.
  - If `access_tags` is non-empty and `visible_to` is `None`, `t in None` raises `TypeError`.
  - A `set` is the natural choice for performance; a list works but membership is linear.

## Return Value
Returns a Python `bool`:
- `True` for untagged nodes: no `access_tags`, empty list, `None`, or any other falsy value.
- `True` for tagged nodes only when `all(t in visible_to for t in tags)` is true.
- `False` for tagged nodes when any required tag is absent from `visible_to`.

Callers must treat `False` according to their API semantics: some filter the node out silently, while `show_node` and `trace_access_tags` raise `PermissionError`.

## Algorithm
1. Read `tags = metadata.get("access_tags", [])`.
2. If `tags` is falsy, return `True` immediately. This covers missing tags, `[]`, `None`, and other falsy values.
3. Otherwise evaluate `all(t in visible_to for t in tags)`.
4. `all` short-circuits on the first missing tag, returning `False`; if every tag is found, it returns `True`.

Equivalently, for valid inputs:

```python
not tags or set(tags).issubset(set(visible_to))
```

except that the actual implementation uses `all(...)` and exact `in` membership.

## Side Effects
None. The function performs no database I/O, logging, mutation, caching, or exception handling. It only reads `metadata` and `visible_to`.

## Error Handling
No exceptions are explicitly raised or caught. Potential implicit exceptions:
- `AttributeError` if `metadata` is not a mapping, e.g. `None` or a raw JSON string.
- `TypeError` if `access_tags` is non-empty and `visible_to` is `None` or otherwise not a membership-supporting container.
- `TypeError` can also occur if `visible_to` is a `set` and a tag is unhashable, though access tags are expected to be strings.

A missing `access_tags` key does **not** raise `KeyError` because `.get` is used. The function does not normalize bad data; invalid metadata shape is the caller’s responsibility.

## Usage Patterns
Typical usage is with an explicit guard for the optional filter:

```python
if visible_to is not None and not self._is_visible(meta, visible_to):
    continue
```

or, for single-node access:

```python
if visible_to is not None and not self._is_visible(meta, visible_to):
    raise PermissionError(...)
```

Caller obligations:
- Decode JSONB/string metadata before calling.
- Do not call with a non-empty tag set and `visible_to=None`.
- Keep the Python-side semantics consistent with the SQL-side visibility predicate used in `list_nodes`, which uses JSONB containment.
- Treat `False` as “hidden” or “access denied” depending on the read API.

## Dependencies
- Built-in `all` and membership checks only.
- Depends on the metadata schema convention: `metadata["access_tags"]` is a list of strings.
- Semantically related to `_inherit_access_tags`, which unions access tags from antecedents into derived nodes.
- No direct dependency on `psycopg`, the database connection, or external modules.

## Topics to Explore
- [function] `reasons/pg.py:_inherit_access_tags` — Shows how derived nodes union tags from their antecedents, which is what makes `_is_visible` meaningful transitively.
- [function] `reasons/pg.py:list_nodes` — Contains a separate SQL implementation of access-tag visibility that should remain semantically equivalent to `_is_visible`.
- [file] `tests/test_pg.py` — Exercises PostgreSQL backend behavior, including visibility filtering across read APIs.
- [general] `access-tag-inheritance` — Explore how tags propagate through justifications and how missing, empty, and `None` tags are treated across Python and SQL paths.
- [file] `reasons/pg.py` — The full `PgApi` uses this predicate in multiple read/search/export paths and raises or filters depending on the method.

## Beliefs
- `is-visible-returns-true-for-empty-access-tags` — `_is_visible` returns `True` when `metadata["access_tags"]` is missing or falsy.
- `is-visible-requires-all-tags` — A node with multiple access tags is visible only if every tag is present in `visible_to`.
- `is-visible-performs-exact-membership` — Tag checks use exact `in` membership with no hierarchy, wildcard, or case normalization.
- `is-visible-assumes-visible-to-when-tagged` — When access tags are non-empty, passing `None` or a non-container as `visible_to` raises `TypeError`.
- `is-visible-has-no-side-effects` — The helper performs no database I/O, mutation, logging, or exception handling.
