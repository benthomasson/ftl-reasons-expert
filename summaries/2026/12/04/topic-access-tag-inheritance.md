---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: `_is_visible` + `_inherit_access_tags` determine whether `[]` is returned for a node, which silently prunes the explanation tree.

## Explanation

`_is_visible` is the gate; `_inherit_access_tags` is the setup that makes the gate meaningful.

1. **Access tags are propagated before visibility is checked.**  
   `_inherit_access_tags` is defined at `reasons/network.py:204` and `reasons/pg.py:3696` (the locate query returned 0, but the usage list shows those definitions). It is called during node/dependency/justification insertion at:
   - `reasons/network.py:136`, `:230`, `:520`
   - `reasons/pg.py:272`, `:332`, `:1768`

   This means a node’s effective access tags are established by inheritance before query-time visibility is evaluated.

2. **Visibility is enforced by `_is_visible`.**  
   There are two relevant predicates:
   - `reasons/api.py:36` — `_is_visible(node, visible_to)`
   - `reasons/pg.py:3690` — `_is_visible(self, metadata, visible_to)`

   At the observed call sites, filtering is generally skipped when `visible_to is None`, e.g.:

   ```python
   if visible_to is not None and not self._is_visible(meta, visible_to):
   ```

   Examples include `reasons/pg.py:666`, `696`, `775`, `986`, `1102`, `1309`, `1361`, `1849`, `2157`, `3446`, `3581`, and many API call sites such as `reasons/api.py:814`, `957`, `2983`, `3024`, `3537`, `3720`, `4412`.

3. **The prune is silent because it is expressed as filtering/guarding, not errors.**  
   The API uses `_is_visible` in list filtering and inclusion checks:
   - `reasons/api.py:1147` filters premises:
     ```python
     premises = [p for p in premises if p in net.nodes and _is_visible(net.nodes[p], visible_to)]
     ```
   - `reasons/api.py:1941` and `:1954` include nodes/subgraphs only if visible.
   - `reasons/api.py:3165` and `:3228` include nodes by visibility.
   - `reasons/api.py:2673` and `:2743` conditionally include nodes.

   So if a node fails `_is_visible`, it is omitted. If all premises/children fail, the resulting child list is empty. If the requested root node fails, no tree entry is emitted. That empty result is the `[]` that silently prunes the explanation tree.

### Important caveat

The observations do not include the function bodies, so the exact literal `return []` path is not directly visible. The grep for `return []` found no matches. Also, `grep_access_tags_in_api` returned zero matches even though `find_is_visible_usages` lists many `_is_visible` usages in `reasons/api.py`, so that grep is inconsistent. The observed mechanism is clearly filter/guard based, but confirming the exact empty-list return requires inspecting the function bodies around `reasons/api.py:814`, `957`, `1147`, `1941`, `1954`, and the PG call sites.

## Topics to Explore

- [function] `reasons/api.py:_is_visible` — Read the predicate body to confirm exact tag-matching behavior and how `visible_to` is interpreted.
- [function] `reasons/network.py:_inherit_access_tags` — Inspect how tags are propagated onto node metadata during insertion.
- [function] `reasons/pg.py:_inherit_access_tags` — Compare the database-backed inheritance path and how justifications affect tags.
- [file] `reasons/api.py` — Trace the visibility filters and early guards around lines 814, 957, 1147, 1941, 1954, and 4412 to see where empty results are produced.
- [general] `explanation-tree-pruning` — Follow how invisible premises/children become omitted tree nodes instead of explicit errors.

## Beliefs

- `visibility-filter-skipped-when-visible-to-none` — Observed call sites only invoke `_is_visible` when `visible_to is not None`, e.g. `reasons/api.py:814` and `reasons/pg.py:666`.
- `is-visible-filters-premises` — `reasons/api.py:1147` filters premises with `_is_visible`, so no visible premises yields an empty premises list.
- `inherit-access-tags-called-during-node-addition` — `_inherit_access_tags` is invoked during node/justification insertion at `reasons/network.py:136`, `:230`, `:520` and `reasons/pg.py:272`, `:332`, `:1768`.
- `inherit-access-tags-has-two-implementations` — Separate `_inherit_access_tags` implementations exist at `reasons/network.py:204` and `reasons/pg.py:3696`.
- `api-visibility-guards-prevent-node-emission` — API entry guards at `reasons/api.py:814`, `957`, `2983`, `3024`, `3537`, `3720`, and `4412` skip nodes when `_is_visible` returns false.
