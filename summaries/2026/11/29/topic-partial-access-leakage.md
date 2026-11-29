---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: Consider whether a caller with a *subset* of a derived node's tags can still see the derived node's text/metadata during `search`/`list`, since `multi_tag_requires_all` only guarantees exclusion, not the inverse.

## Answer

For `list_nodes`, a caller with only a subset of a derived node’s tags **cannot** see that node’s row/text/metadata. The test at `tests/test_access_tags.py:157` (`test_list_nodes_multi_tag_requires_all`) creates a node tagged `["finance", "hr"]` and asserts:

- `list_nodes(visible_to=["finance"])` returns `count == 0`
- `list_nodes(visible_to=["finance", "hr"])` returns `count == 1`

So for `list_nodes`, the “requires all” behavior is directly covered: subset caller is excluded, full-tag caller is included. `test_list_nodes_subset_match` also shows a caller with extra tags can see a node with fewer tags.

The underlying mechanism is the SQL predicate in `reasons/pg.py:1202-1205`:

```sql
(n.metadata->'access_tags' IS NULL
 OR n.metadata->'access_tags' = 'null'::jsonb
 OR jsonb_array_length(n.metadata->'access_tags') = 0
 OR n.metadata->'access_tags' <@ %s::jsonb)
```

PostgreSQL’s `<@` is JSONB containment. Here it means the node’s `access_tags` array must be contained in the caller’s `visible_to` array. For a node tagged `["finance", "hr"]`:

- caller `["finance"]` → `["finance", "hr"] <@ ["finance"]` is false → excluded
- caller `["finance", "hr"]` → true → included
- caller `["finance", "hr", "ops"]` → true → included

Derived nodes get these tags via `reasons/network.py:_inherit_access_tags` (lines 204-216) and `_propagate_access_tags` (lines 218-231), plus the storage-side equivalents at `reasons/pg.py:272`, `reasons/pg.py:332`, and `reasons/pg.py:1768`. So a derived node’s persisted metadata contains the union of its antecedents’ tags and its own explicit tags.

For `search`, the observations are less conclusive. `test_search_respects_visible_to` shows that search filters a single-tag restricted node. However, there is no observed multi-tag `search` test. `test_search_neighbors_filtered` only asserts that the restricted neighbor `secret` is absent; it does **not** assert that the derived node `public` itself is absent. The observed `grep_search_list_defs` found no `search`/`list_nodes` definitions, so the exact search query was not captured.

Therefore:

- **`list_nodes`**: subset caller cannot see the derived node. This is directly tested.
- **`search`**: if `search` reuses the same `<@` visibility predicate on matched result rows, subset caller also cannot see the derived node. If search only filters neighbors/antecedents and not the matched node itself, it could leak. The observations are insufficient to prove the search path for multi-tag derived nodes; inspect the actual `search` query.

Also note that `multi_tag_requires_all` is not a code symbol. `find_multi_tag_requires_all` found zero definitions; the only usage is the test method name at `tests/test_access_tags.py:157`. The real invariant is the JSONB containment check above.

## Topics to Explore

- [function] `reasons/pg.py:search` — Confirm whether search applies the `<@` visibility predicate to matched result nodes, not only to neighbors/antecedents.
- [function] `reasons/pg.py:list_nodes` — Verify the list query uses the same visibility clause and returns no metadata for excluded rows.
- [file] `tests/test_access_tags.py` — Add a multi-tag search test that asserts the derived node’s ID/text is absent for a subset caller.
- [function] `reasons/pg.py:_inherit_access_tags` — Confirm persisted inheritance merges all justification antecedent tags identically to the in-memory network layer.
- [general] `jsonb-containment-semantics` — Verify PostgreSQL `<@` direction for JSONB arrays, i.e., node tags must be a subset of caller tags.

## Beliefs

- `derived-node-tags-are-union-of-antecedent-tags` — `_inherit_access_tags` merges explicit tags with all justification antecedent tags.
- `access-filter-requires-node-tags-subset-of-visible-to` — `reasons/pg.py:1202-1205` uses `metadata->'access_tags' <@ %s::jsonb`, so the caller must contain every node tag.
- `list-nodes-excludes-subset-caller` — `test_list_nodes_multi_tag_requires_all` asserts `count == 0` for `visible_to=["finance"]` on a node tagged `["finance", "hr"]`.
- `multi-tag-requires-all-is-test-name-only` — No `multi_tag_requires_all` code symbol was found; only the test method at `tests/test_access_tags.py:157`.
- `search-multi-tag-filtering-is-not-directly-tested` — The observations contain no multi-tag search test and no captured `search` implementation, so the search path needs verification.
