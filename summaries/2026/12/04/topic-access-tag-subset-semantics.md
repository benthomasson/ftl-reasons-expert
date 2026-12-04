---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: The precise rule for “access_tags are a subset of visible_to” and whether an empty allowed-tag list restricts to untagged nodes.

## Precise rule

`visible_to` is an “allowed tags” list. The effective visibility predicate is equivalent to:

```python
if visible_to is None:
    return True  # no access filtering

tags = metadata.get("access_tags", [])

if not tags:
    return True  # missing/null/empty access_tags are treated as untagged

return set(tags).issubset(set(visible_to))
```

Evidence:

- `reasons/api.py:36` defines `_is_visible(node, visible_to)`, with `reasons/api.py:43` showing `if not tags:`.
- `reasons/pg.py:3690` defines `_is_visible(self, metadata, visible_to)`, with `reasons/pg.py:3692` showing `if not tags:`.
- Call sites guard with `if visible_to is not None` before applying the check, e.g. `reasons/pg.py:666`, `reasons/pg.py:696`, `reasons/pg.py:775`.
- The PostgreSQL list path implements the same rule at `reasons/pg.py:1202-1205`:
  - missing `access_tags`
  - JSON `null`
  - empty JSON array
  - OR `n.metadata->'access_tags' <@ %s::jsonb`

So a tagged node is visible only when **every** tag in its `access_tags` is present in `visible_to`. Extra tags in `visible_to` are fine. This matches `tests/test_access_tags.py:151` and `tests/test_access_tags.py:160`, where a multi-tag node requires all of its tags.

## Empty allowed-tag list: `visible_to=[]`

An explicit empty `visible_to=[]` is **not** the same as omitting `visible_to` or passing `None`.

- `visible_to=None` disables access filtering.
- `visible_to=[]` enables filtering with no allowed tags.

Under the predicate above:

- Untagged nodes pass because `not tags` returns `True`.
- Nodes with missing/null/empty `access_tags` pass.
- Any node with at least one non-empty `access_tags` value fails, because a non-empty set cannot be a subset of the empty set.

The SQL at `reasons/pg.py:1202-1205` supports this: missing/null/empty access tags are explicitly admitted; a non-empty `access_tags` array would not be contained in `[]::jsonb`.

So yes: **an empty allowed-tag list restricts visibility to untagged / empty-tag nodes.**

Caveat: the observations do not include a test that explicitly calls `visible_to=[]`. The conclusion follows from the `visible_to is not None` guards, the `if not tags` early-return behavior, and the SQL containment clause.

## Topics to Explore

- [function] `reasons/pg.py:_is_visible` — Confirm the exact Python predicate and behavior for `None` vs `[]`.
- [file] `reasons/pg.py` — Inspect SQL filtering around `reasons/pg.py:1200-1207` and other call sites.
- [file] `tests/test_access_tags.py` — Add or inspect coverage for `visible_to=[]`, empty `access_tags`, and `visible_to=None`.
- [function] `reasons/network.py:_inherit_access_tags` — Understand how derived nodes acquire tags before visibility checks.
- [general] `visible-to-empty-list-semantics` — Verify whether all API surfaces treat `visible_to=[]` consistently.

## Beliefs

- `visible-to-none-disables-access-filter` — Passing `visible_to=None` bypasses `_is_visible` checks and access-tag filtering.
- `untagged-nodes-always-visible` — Missing, null, or empty `metadata.access_tags` is treated as untagged and passes all access filters.
- `non-empty-access-tags-require-subset-of-visible-to` — A node with non-empty `access_tags` is visible only when every tag is contained in `visible_to`.
- `empty-visible-to-restricts-to-untagged` — Explicit `visible_to=[]` permits only untagged or empty-tag nodes.
- `access-tag-inheritance-produces-restricted-derived-nodes` — Derived nodes inherit the union of antecedent `access_tags`, making them subject to the same subset visibility rule.
