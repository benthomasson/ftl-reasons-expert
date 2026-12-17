---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: The expected shape, inheritance rules, and intended meaning of `metadata["access_tags"]`.

## Shape

`metadata["access_tags"]` is per-node metadata, not the network/export-level `meta` built by `reasons/metadata.py:build_meta` (which contains fields like `schema_version`, `project_name`, `created_at`, etc. and does not mention access tags).

Expected shape:

- API input accepts `access_tags: list[str] | None = None` — `reasons/api.py:288`.
- If provided and non-empty, it is stored as a sorted, de-duplicated list of strings:
  - `metadata["access_tags"] = sorted(set(access_tags))` — `reasons/api.py:377-378`.
- If absent/empty/`None`, the key is omitted rather than stored as `[]` or `None`. Tests assert `"access_tags" not in node.metadata` for untagged nodes — `tests/test_access_tags.py:42-46`, `72-78`.
- Inheritance also normalizes to a sorted list:
  - `node.metadata["access_tags"] = sorted(inherited)` — `reasons/network.py:215-216`.
- Therefore, the effective stored value is either:
  - absent, or
  - a `list[str]` containing unique, sorted tags such as `["finance", "hr"]`.

The code uses `metadata.get("access_tags", [])` everywhere it reads tags, so callers should treat missing as “no access tags.”

## Inheritance Rules

Access tags are inherited through justifications and stored as effective/merged tags on the node.

`Network._inherit_access_tags` — `reasons/network.py:204-216`:

1. Start with the node’s current tags:
   - `inherited = set(node.metadata.get("access_tags", []))` — `reasons/network.py:208`.
2. Union in every justification antecedent’s tags:
   - `self.nodes[ant_id].metadata.get("access_tags", [])` — `reasons/network.py:213`.
3. If the resulting set is non-empty, store it sorted:
   - `node.metadata["access_tags"] = sorted(inherited)` — `reasons/network.py:216`.

Consequences:

- A derived node inherits the union of all parent/antecedent tags:
  - single parent: `["finance"]` — `tests/test_access_tags.py:17-23`.
  - multiple parents: `["finance", "hr"]` — `tests/test_access_tags.py:25-32`.
- Explicit tags and inherited tags merge:
  - derived node with inherited `["finance"]` and explicit `["ops"]` becomes `["finance", "ops"]` — `tests/test_access_tags.py:34-40`.
- A premise with no justification does not inherit anything — `tests/test_access_tags.py:42-46`.
- Inheritance is transitive through chains and diamonds — `tests/test_access_tags.py:48-70`.
- If no tags exist anywhere, no `access_tags` key is added — `tests/test_access_tags.py:72-78`.
- When a justification is added, `_inherit_access_tags` is called and then `_propagate_access_tags` pushes changes to dependents — `reasons/network.py:520-521`; test confirms `a -> b -> c` propagation — `tests/test_access_tags.py:104-120`.

`trace_access_tags` returns the union of all access tags in the dependency subgraph, not just premises — `reasons/network.py:236-253`; tests verify chain and diamond union behavior — `tests/test_access_tags.py:305-327`.

One caveat: the visible implementation initializes `inherited` from the node’s *existing* tags and only unions in antecedent tags. It does not visibly subtract tags. So from these snippets, inheritance appears monotonic/sticky; removal/retraction semantics are not fully visible.

## Intended Meaning

`access_tags` is for data source provenance filtering and RBAC/access control:

- Changelog: “Access tags (`access_tags`) for data source provenance filtering (RBAC)” — `CHANGELOG.md:10`.
- API parameter docs: “Data source provenance tags for access control” — `reasons/api.py:307`.

A node’s `access_tags` represent the set of access scopes required to see that node. Visibility is subset-based:

- “A node is visible if its access_tags are all contained in visible_to.” — `reasons/api.py:39`.
- “Nodes with no access_tags are always visible.” — `reasons/api.py:40`.
- Implementation reads `tags = node.metadata.get("access_tags", [])` — `reasons/api.py:42`.

So:

- `visible_to=None` means no filter; all nodes are shown — `tests/test_access_tags.py:147-151`, `186-190`.
- Untagged nodes remain visible even when `visible_to` is provided — `tests/test_access_tags.py:153-158`.
- A single-tag node is visible if the caller’s `visible_to` contains that tag — `tests/test_access_tags.py:160-165`.
- A multi-tag node requires *all* its tags to be present:
  - `["finance", "hr"]` is hidden from `visible_to=["finance"]`.
  - It is visible only with `visible_to=["finance", "hr"]` — `tests/test_access_tags.py:167-175`.
- Forbidden access raises `PermissionError` in APIs such as `show_node`, `explain_node`, and `trace_assumptions` — `reasons/api.py:947`, `1109`, `1131`; tests at `tests/test_access_tags.py:177-184`, `220-247`.

The security intent is that derived beliefs cannot be less restricted than their antecedents. This prevents leaking restricted source data through derived nodes, explanations, or assumption traces. The test comment states this directly:

> “Tag inheritance prevents explain from leaking restricted antecedents. A derived node inherits its parent's tags, so a caller without access to the parent also can't explain the derived node.” — `tests/test_access_tags.py:223-226`.

The PostgreSQL implementation mirrors this concept with `_inherit_access_tags` around `reasons/pg.py:3698`, merging existing and inherited tags — `reasons/pg.py:3711-3731`.

## Topics to Explore

- [file] `reasons/network.py` — Inspect full `_propagate_access_tags` and retraction paths to confirm whether inherited tags are ever removed or whether inheritance is strictly monotonic.
- [function] `reasons/network.py:_inherit_access_tags` — See exact merge order and how explicit tags are treated as part of the effective set.
- [file] `reasons/api.py` — Review all `visible_to` enforcement points and how `PermissionError` is raised across list/show/explain/trace/export APIs.
- [file] `reasons/pg.py` — Compare PostgreSQL inheritance and persistence behavior with the in-memory `Network` implementation.
- [file] `tests/test_access_tags.py` — Use as the executable specification for inheritance, visibility, propagation, and persistence semantics.

## Beliefs

- `access-tags-are-sorted-unique-string-lists` — When stored, `node.metadata["access_tags"]` is a sorted, de-duplicated `list[str]`, and the key is omitted when there are no tags.
- `derived-nodes-inherit-union-of-antecedent-tags` — A node with justifications receives the union of its own explicit tags and all antecedent `access_tags`.
- `access-tags-enforce-subset-visibility` — A node is visible only when every tag in its `access_tags` is present in `visible_to`; untagged nodes are always visible.
- `access-tag-inheritance-prevents-restricted-antecedent-leakage` — Derived nodes inherit parent tags so explain/trace APIs cannot bypass antecedent restrictions.
- `access-tags-are-node-metadata-not-export-meta` — `access_tags` lives in each node’s `metadata`; `reasons/metadata.py:build_meta` builds network-level export metadata and does not include access tags.
