---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: Distinguish Git tags from the application-level `access_tags` metadata tested in `tests/test_access_tags.py`.

# Distinguishing Git Tags from `access_tags` Metadata

The word **"tag"** is heavily overloaded, and the codebase you're looking at uses it in only *one* of the two possible senses. Here's the breakdown.

## 1. What "Git tag" usually means — and what's actually in this repo

A Git tag is a **version-control reference** (`v1.2.3`, `release-2024-05`) pointing at a commit. The grep for `git tag|git_tag|Git tag|GitTag|VERSION` returned **no actual Git-tag machinery**. What it *did* find is a different kind of "version":

- `reasons/metadata.py:11` — `SCHEMA_VERSION = "1.0"` is a **data-format version constant**, stamped into exported/stored metadata via `build_meta()` (`reasons/metadata.py:49`). It describes the serialization schema, not a Git ref.
- `reasons/metadata.py:_get_generator` — reads the *installed package* version via `importlib.metadata.version("ftl-reasons")` and embeds it in the string `"ftl-reasons/{v}"`. This is PyPI package metadata, not a Git tag either.

So: **this repository does not test, expose, or manipulate Git tags.** Any "tag" terminology in the tests below refers exclusively to node metadata.

## 2. What `access_tags` actually is

`access_tags` is **not a symbol** — the `find_access_tags_symbol` result is `count: 0` and `definitions: []`. It is a **string key inside `Node.metadata`**, whose value is a `list[str]` of provenance/security labels like `["finance"]` or `["hr"]`. It is a **data attribute**, not a code object.

The feature has three responsibilities, each implemented in a distinct place:

### a) Inheritance on insert — `reasons/network.py:_inherit_access_tags` (line 204)
When a node is added, `Network.add_node` (line 136) calls `_inherit_access_tags`, which unions the `access_tags` of every one of the node's justification antecedents (`reasons/network.py:208-216`). This is what `TestInheritance` in `tests/test_access_tags.py` exercises — single-parent, union-of-parents, explicit+inherited merge, and chain/diamond cases.

### b) Forward propagation — `reasons/network.py:_propagate_access_tags` (line 218)
When a justification is added to an existing node (`Network.add_justification`, line 520 calls both `_inherit_access_tags` and `_propagate_access_tags`), tags are pushed to any downstream derived nodes whose visible-tag set changed (`reasons/network.py:229-231`). Tested by `test_add_justification_propagates_tags_to_dependents`.

### c) Subgraph trace — `reasons/network.py:trace_access_tags` (line 236)
Returns the union of `access_tags` across the entire dependency subgraph, so an API caller can ask "what tags does this node transitively depend on?" Tested by the entire `TestTraceAccessTags` class, plus the API wrapper `api.trace_access_tags`.

## 3. Where the access-control policy lives

The actual **authorization decision** is a single predicate in `reasons/api.py:39-42`:

> A node is visible if its `access_tags` are all contained in `visible_to`. Nodes with no `access_tags` are always visible.

This is a **subset match** — the caller's `visible_to` list must be a superset of the node's `access_tags`. That's why `test_list_nodes_multi_tag_requires_all` requires both `finance` and `hr` to see a node tagged `["finance","hr"]`, and why `test_list_nodes_subset_match` allows a caller with extra scopes.

The API surface:
- **Write side:** `api.add_node(..., access_tags=[...])` — see signature at `reasons/api.py:288`, docstring at `:307` ("Data source provenance tags for access control"), and normalization (dedupe + sort) at `:377-378`.
- **Read side:** every listing/query/export function accepts `visible_to=[...]` and filters through the same predicate. Documented in docstrings at `reasons/api.py:947`, `:1109`, `:1131`.
- **Error contract:** `show_node`, `explain_node`, `trace_assumptions`, `trace_access_tags` raise `PermissionError` when the subset check fails (e.g. `test_show_node_raises_on_forbidden`, `test_explain_inherits_restriction_from_antecedent`).

## 4. Why inheritance matters for the tests

The `TestInheritance` and `TestVisibleTo` cases are tightly linked: because a derived node *inherits* its antecedents' tags, a caller who can't see the premise also can't see (or `explain` / `trace`) the derived conclusion. This is the security invariant checked by `test_explain_inherits_restriction_from_antecedent` — a derived node tagged `["finance"]` blocks `visible_to=["public"]` from reaching a `finance` antecedent, preventing information leakage through proof trees.

So "inheritance" is not a convenience feature — it's the mechanism that makes access control **transitive**.

## 5. The key distinction, summarized

| Aspect | Git tag | `access_tags` |
|---|---|---|
| What it is | VCS ref to a commit | `list[str]` in `Node.metadata` |
| Where it lives | Not in this repo | `reasons/network.py`, `reasons/api.py` |
| Role | Versioning history | Provenance-based RBAC |
| Persistence | `.git/refs/tags` | SQLite/Postgres node metadata (`test_tags_persist_through_storage`) |
| Version-like cousin | — | `SCHEMA_VERSION` in `reasons/metadata.py:11` |
| Test file | (none) | `tests/test_access_tags.py` |

When you read `tests/test_access_tags.py`, the word **"tag" never means a Git ref**. It always means "a string label in the node's `access_tags` metadata list." The only places where a *versioning* concept enters the codebase are `SCHEMA_VERSION` and `_get_generator`, and neither is a Git tag.

## Topics to Explore
- [function] `reasons/network.py:_inherit_access_tags` — The union-merge rule that makes tags transitive across justifications
- [function] `reasons/network.py:_propagate_access_tags` — How a late-added justification retroactively tags existing downstream nodes
- [function] `reasons/api.py:_node_visible` — The single subset-match predicate all `visible_to=` filters share
- [file] `reasons/metadata.py` — Where the only "version"-like identifiers (`SCHEMA_VERSION`, generator string) live, so you can confirm they are *not* Git tags
- [general] `subset-vs-intersection-access-semantics` — Why the tests require a node's tags to be a subset of the caller's scopes rather than merely intersect

## Beliefs
- `access-tags-is-a-metadata-key` — `access_tags` is never a class, function, or module symbol; it is a string key inside `Node.metadata` with a `list[str]` value.
- `access-tags-requires-justification-inheritance` — A node's `access_tags` depend on its antecedents' tags, so `Network.add_node` / `add_justification` must invoke `_inherit_access_tags` before the node is visible.
- `visible-to-is-a-subset-check` — Visibility is granted only when the node's `access_tags` are a subset of `visible_to`; partial overlap is rejected (`test_list_nodes_multi_tag_requires_all`).
- `untagged-nodes-are-always-visible` — A node with no `access_tags` key passes every visibility filter, including `visible_to` lists that overlap nothing.
- `git-tags-are-absent-from-codebase` — No Git-tag handling exists in the observed code; version-like identifiers are limited to `SCHEMA_VERSION` and `_get_generator` in `reasons/metadata.py`.
