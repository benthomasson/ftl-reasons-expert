---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: Decide whether PG tags should be queried from `metadata JSONB` or a dedicated table, and how filters/access checks map to SQL.

## Short answer

In the PostgreSQL backend, access tags are **queried from `rms_nodes.metadata JSONB`**, not from a dedicated table. The PG schema in `reasons/pg.py` defines `rms_nodes.metadata JSONB DEFAULT '{}'` and does **not** define an `rms_node_tags` or `access_tags` table. `add_node` in `reasons/pg.py` builds `metadata["access_tags"] = sorted(access_tags)` and `_add_node_raw` writes `json.dumps(meta)` into `rms_nodes.metadata`.

So for the current implementation, the decision is:

> Keep PG tag reads/writes in `metadata JSONB` for now.  
> If tag filtering becomes a performance hotspot, add a dedicated tag table as a derived/indexed projection, but do not change the public API contract that returns `metadata["access_tags"]`.

## Evidence from the code

- `reasons/pg.py` `SCHEMA` defines `rms_nodes.metadata JSONB DEFAULT '{}'`. There is no dedicated tag table in the schema.
- `reasons/pg.py:add_node` creates:
  ```python
  metadata = {}
  if access_tags:
      metadata["access_tags"] = sorted(access_tags)
  ```
  and passes that metadata into `_add_node_raw`.
- `reasons/pg.py:_add_node_raw` inserts `json.dumps(meta)` into `rms_nodes.metadata`.
- `reasons/pg.py:add_node` and `add_justification` call `_inherit_access_tags(...)`, so derived nodes receive inherited tags in their own metadata.
- The in-memory implementation shows the same model: `reasons/network.py:204-216` `_inherit_access_tags` merges antecedent `metadata.get("access_tags", [])` into `node.metadata["access_tags"]`.
- PG tests assert the same storage contract:
  - `tests/test_pg.py::TestAddNode::test_add_with_access_tags` expects `show_node("a")["metadata"]["access_tags"] == ["aws", "billing"]`.
  - `tests/test_pg.py::TestAddNode::test_access_tag_inheritance` expects derived node metadata to contain the union of antecedent tags.
- Access semantics are defined by `tests/test_access_tags.py`, especially:
  - `test_list_nodes_untagged_always_visible`
  - `test_list_nodes_visible_to_none_shows_all`
  - `test_list_nodes_multi_tag_requires_all`
  - `test_show_node_raises_on_forbidden`
  - `test_explain_inherits_restriction_from_antecedent`
  - `test_export_network_filters_nogoods`

## How `visible_to` maps to SQL

The access rule is:

> A node is visible to a caller if every tag on the node is present in the caller’s `visible_to` set.  
> Untagged nodes are always visible.  
> If `visible_to` is omitted/`None`, no access filter is applied.

With JSONB, the natural predicate is:

```sql
COALESCE(n.metadata->'access_tags', '[]'::jsonb) <@ %s::jsonb
```

where `%s` is the JSON array form of `visible_to`, e.g. `["finance", "hr"]`.  
`<@` means “left JSONB is contained in right JSONB,” so this checks that all node tags are contained in the caller’s tags.

Examples:

- node tags `[]`, `visible_to = ["finance"]` → `[] <@ ["finance"]` → visible.
- node tags `["finance"]`, `visible_to = ["finance", "hr"]` → visible.
- node tags `["finance", "hr"]`, `visible_to = ["finance"]` → not visible.
- `visible_to = None` → skip the predicate entirely.

For `show_node`, `explain_node`, and `trace_assumptions`, the implementation must distinguish “node not found” from “node exists but is forbidden.” The tests require `PermissionError` for forbidden nodes, e.g. `tests/test_pg.py::TestShowNode::test_show_access_denied` and `tests/test_access_tags.py::TestVisibleTo::test_show_node_raises_on_forbidden`.

So the check should be equivalent to:

```sql
SELECT ...
FROM rms_nodes n
WHERE n.id = %s
  AND n.domain_id = %s
  AND COALESCE(n.metadata->'access_tags', '[]'::jsonb) <@ %s::jsonb
```

If no row is returned, the code needs a second lookup or a separate check to decide `KeyError` vs `PermissionError`.

For list/search/status/export-style methods, the same predicate should be added to the base node query and to any joined neighbor rows. The test `tests/test_access_tags.py::TestVisibleTo::test_search_neighbors_filtered` specifically requires that restricted neighbors are filtered out, not just restricted top-level results.

For nogoods, `tests/test_access_tags.py::TestVisibleTo::test_export_network_filters_nogoods` implies a nogood should only be returned if all of its member nodes are visible. In SQL, that is an `NOT EXISTS` check over the nogood’s node list joined to `rms_nodes`, testing whether any member fails the tag predicate.

## JSONB vs dedicated table

For the current code, JSONB is the correct place to read tags because:

- It is already the source of truth in `reasons/pg.py`.
- The PG API returns tags inside `metadata`, matching the SQLite/in-memory API.
- Inheritance already writes inherited tags into each node’s metadata, so access checks for `explain`/`trace` can be node-local rather than recursively traversing antecedents.
- There is no existing tag table to query.

However, JSONB has a cost: the `INDEXES` block in `reasons/pg.py` has no GIN index on `metadata->'access_tags'`. Tag filters will likely scan more than a dedicated indexed table would.

If you need to optimize this later, the better long-term shape is a dedicated table such as:

```sql
CREATE TABLE rms_node_tags (
    node_id TEXT NOT NULL,
    domain_id UUID NOT NULL,
    tag TEXT NOT NULL,
    PRIMARY KEY (node_id, domain_id, tag),
    FOREIGN KEY (node_id, domain_id)
        REFERENCES rms_nodes(id, domain_id)
        ON DELETE CASCADE
);

CREATE INDEX idx_rms_node_tags_domain_tag
ON rms_node_tags(domain_id, tag);
```

Then the visibility predicate becomes:

```sql
NOT EXISTS (
    SELECT 1
    FROM rms_node_tags t
    WHERE t.node_id = n.id
      AND t.domain_id = n.domain_id
      AND NOT (t.tag = ANY(%s))
)
```

or equivalently:

```sql
NOT EXISTS (
    SELECT 1
    FROM rms_node_tags t
    WHERE t.node_id = n.id
      AND t.domain_id = n.domain_id
      AND t.tag <> ALL(%s)
)
```

That table should be treated as a derived index/projection, not a replacement for `metadata["access_tags"]`, unless you also migrate the API and export format.

## What is missing from the observations

The exact SQL for `show_node`, `list_nodes`, `get_status`, `search`, `export_network`, and `_inherit_access_tags` is not present in the first 400 lines of `reasons/pg.py` returned by the observation. The SQL above is the direct mapping implied by the schema and the access-tag tests, but the literal implementation should be verified in those functions.

## Topics to Explore

- [function] `reasons/pg.py:_inherit_access_tags` — Shows exactly how PG computes and writes inherited `access_tags` into `metadata JSONB`.
- [function] `reasons/pg.py:show_node` — Contains the real forbidden-vs-not-found access check for a single node.
- [function] `reasons/pg.py:list_nodes` — Likely holds the reusable `visible_to` predicate used by other read methods.
- [file] `tests/test_access_tags.py` — Defines the intended visibility semantics: subset match, untagged visibility, `None` bypass, and explain/trace restrictions.
- [general] `pg-access-tag-indexing` — Whether to add a GIN index on `(metadata->'access_tags')` or introduce a derived `rms_node_tags` table.

## Beliefs

- `pg-tags-stored-in-metadata-jsonb` — PostgreSQL access tags live in `rms_nodes.metadata` JSONB; the schema has no dedicated tag table.
- `access-check-is-node-tags-subset-of-visible-to` — A tagged node is visible only when every tag in `metadata.access_tags` is present in `visible_to`.
- `untagged-nodes-are-always-visible` — Nodes with no `access_tags` remain visible even when `visible_to` is supplied.
- `visible-to-none-disables-filter` — Omitting `visible_to` or passing `None` skips access filtering and shows all nodes.
- `inheritance-writes-derived-access-tags-into-metadata` — Derived nodes receive the union of antecedent access tags in their own metadata, so node-level checks are sufficient for explain/trace permission denial.
