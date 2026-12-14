---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Topic: The `<@` at `pg.py:1205` on `metadata->'access_tags'` is unindexed; consider whether a `jsonb_ops` expression index (or `jsonb_path_ops` if rewriteable as `@>`) is warranted

## Explanation

`pg.py:1205` is the `visible_to` branch inside `reasons/pg.py:list_nodes`. When `visible_to` is provided, `list_nodes` adds this predicate to the shared `where` clause:

```sql
(n.metadata->'access_tags' IS NULL
 OR n.metadata->'access_tags' = 'null'::jsonb
 OR jsonb_array_length(n.metadata->'access_tags') = 0
 OR n.metadata->'access_tags' <@ %s::jsonb)
```

The parameter is `json.dumps(visible_to)`, so the final operator means:

> the node’s `access_tags` JSONB array is a subset of the caller’s `visible_to` array.

That matches the documented API semantics at `reasons/api.py:39-42`: a node is visible if all of its `access_tags` are contained in `visible_to`; untagged nodes are always visible. The tests in `tests/test_access_tags.py` also encode this, especially `test_list_nodes_multi_tag_requires_all`, where a node tagged `["finance", "hr"]` is not visible to `["finance"]`.

### Why the predicate is unindexed

No index in the observed schema covers `metadata->'access_tags'`. The indexes at `reasons/pg.py:79-86` cover:

- `rms_nodes(domain_id)`
- `rms_nodes(domain_id, truth_value)`
- `rms_justifications(node_id, domain_id)`
- FTS on `text`
- GIN on `rms_justifications.antecedents`
- GIN on `rms_justifications.outlist`

None of those can satisfy `n.metadata->'access_tags' <@ ...`. PostgreSQL would need an expression index whose indexed expression exactly matches `metadata->'access_tags'`, e.g.:

```sql
CREATE INDEX idx_rms_nodes_access_tags
ON rms_nodes USING gin ((metadata->'access_tags'));
```

But there is a more important issue: the standard JSONB GIN opclasses do not directly support the `<@` operator used here.

- `jsonb_ops` supports operators such as `@>`, `?`, `?&`, and `?|`; it does not support `<@`.
- `jsonb_path_ops` is narrower and is mainly useful for `@>`; it also does not support `<@`.

So simply adding a JSONB GIN expression index with `jsonb_ops` or `jsonb_path_ops` would not make the exact `metadata->'access_tags' <@ visible_to` predicate indexable.

The “rewrite as `@>`” suggestion is also not a drop-in fix. The logically equivalent form is:

```sql
%s::jsonb @> n.metadata->'access_tags'
```

That is equivalent to the original subset check, but the indexed expression is now on the right side of `@>`. GIN indexes on `metadata->'access_tags'` are designed to use `@>` with the indexed expression on the left side, e.g.:

```sql
n.metadata->'access_tags' @> %s::jsonb
```

That reverses the semantics: it asks whether the node has all requested tags, not whether all node tags are in the caller’s visible set. Changing the predicate just to make an index usable would change access-control behavior, which would be incorrect.

### Is an index warranted?

Not with the current predicate and standard JSONB GIN opclasses. The current predicate is likely to require a sequential scan or rely only on `domain_id`/status filters. If `rms_nodes` is large and `visible_to` filtering is hot, an index could be worthwhile, but the better options are likely:

1. Normalize `access_tags` into a form whose containment operator is GIN-indexable. For example, a `text[]` column or side table with array GIN indexing, because PostgreSQL array GIN opclasses support `<@`.
2. Rewrite the visibility expression into a single indexable expression, carefully preserving missing-key, JSON-null, and empty-array behavior. The current `OR` also makes index use harder because `IS NULL`, `= 'null'::jsonb`, `jsonb_array_length(...) = 0`, and `<@ ...` are separate branches.
3. If a JSONB `@>`-based predicate can be used for a different part of the query, consider `jsonb_ops` or `jsonb_path_ops` then, but do not change the subset check into a superset check.

Before adding an index, run `EXPLAIN (ANALYZE, BUFFERS)` on `list_nodes(visible_to=[...])` against a representative database. The observations do not include table size, query frequency, or the actual query plan, so the performance need is not proven from the code alone. The schema extraction also returned no `CREATE TABLE` definitions, so the exact PostgreSQL column definition for `metadata` is not shown, though the operators used (`->`, `<@`, `'null'::jsonb`) imply it is `jsonb`.

## Topics to Explore

- [function] `reasons/pg.py:list_nodes` — Contains the `visible_to` predicate and reuses the same `where` clause for both `COUNT(*)` and the row-select query.
- [file] `reasons/api.py` — Documents and enforces the access-tag visibility semantics; check every `visible_to` call site to estimate how hot this filter is.
- [general] `postgres-jsonb-gin-opclasses` — Verify supported operators for `jsonb_ops` and `jsonb_path_ops` on the target PostgreSQL version, and test any rewrite with `EXPLAIN`.
- [file] `tests/test_access_tags.py` — Encodes the required subset semantics, especially multi-tag visibility and inheritance behavior.
- [general] `access-tags-normalization` — Evaluate a `text[]` generated/maintained column or side table with array GIN, since array opclasses support `<@`.

## Beliefs

- `visible-to-filter-uses-jsonb-subset` — The `list_nodes` visibility predicate requires every node `access_tags` element to be contained in `visible_to`, not the reverse.
- `jsonb-gin-does-not-index-less-than-contained` — Standard JSONB GIN opclasses do not support the `<@` operator used at `reasons/pg.py:1205`.
- `existing-rms-indexes-do-not-cover-metadata-access-tags` — The indexes at `reasons/pg.py:79-86` cover domain, status, FTS, antecedents, and outlist, but not `metadata->'access_tags'`.
- `list-nodes-uses-same-predicate-for-count-and-select` — The `where` string built in `list_nodes` is reused for both the `COUNT(*)` query and the row-select query.
- `access-tags-tests-require-subset-semantics` — `tests/test_access_tags.py` asserts that multi-tag nodes require all tags in `visible_to`; any rewrite must preserve that behavior.
