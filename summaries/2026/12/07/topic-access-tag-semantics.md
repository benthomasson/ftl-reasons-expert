---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: Clarify whether access tags are provenance/security labels and whether `outlist` dependencies should ever contribute tags.

## Are access tags provenance or security labels?

In this codebase, `access_tags` are **access-control/security labels**, not general-purpose provenance metadata. They are enforced by `visible_to` filters and can raise `PermissionError`:

- `tests/test_access_tags.py` shows `api.list_nodes(..., visible_to=[...])`, `api.show_node(... visible_to=...)`, `api.explain_node`, `api.trace_assumptions`, and search/lookup all filter or reject based on `access_tags`.
- A node is visible only when its tags are a subset of the caller’s `visible_to` tags. `test_list_nodes_multi_tag_requires_all` shows `access_tags=["finance","hr"]` is hidden from `visible_to=["finance"]`.
- Untagged nodes are always visible.
- The security intent is explicit in `test_explain_inherits_restriction_from_antecedent`: a derived node inherits its parent’s tags so a caller without access to the parent cannot explain the derived node.

They are **provenance-like in propagation** because they flow along support edges: `_inherit_access_tags` in `reasons/network.py:204-216` merges `access_tags` from all justification antecedents, and `_propagate_access_tags` at `reasons/network.py:218-231` pushes changes forward to dependents. But that propagation exists to preserve the access restriction, not to record arbitrary provenance/audit history.

Also note: `access_tags` are unrelated to `Justification.label` (`reasons/__init__.py:22`), which is a free-form rationale string.

## Do `outlist` dependencies contribute tags?

Under the current implementation and tests, **no: `outlist` dependencies do not contribute inherited access tags**.

Evidence:

- `_inherit_access_tags` is documented as “Merge access_tags from all justification antecedents into this node” (`reasons/network.py:204-205`) and reads only `justification.antecedents` (`reasons/network.py:213`).
- `_propagate_access_tags` pushes tags to dependents that derive from a changed node (`reasons/network.py:219`).
- `outlist` is a separate negative condition: `outlist: list[str]` means “must be OUT” (`reasons/__init__.py:21`). `tests/test_outlist.py` shows outlist nodes are counter-evidence/defeaters, not support antecedents.
- The outlist tests do not assert any tag inheritance from outlist nodes, and the inheritance tests consistently construct justifications with `outlist=[]`.

The design rationale is that an outlist node is **not a source of the conclusion’s content**. It is a condition that can defeat the conclusion. For provenance-style taint, an outlist node should not contribute tags to the derived node’s inherited label set.

There is one caveat: `trace_access_tags` says it returns “the union of all access_tags in the dependency subgraph” and “access_tags from every node visited (not just premises)” (`reasons/network.py:236-240`). The observation does not show whether that traversal follows `outlist` edges. If it does, then trace/explain output might include outlist tags even though inherited node metadata does not. That would be a reporting/traversal question, not justification inheritance.

From a stricter security/inference perspective, one could argue that an outlist node’s sensitivity matters because the derived node’s truth value encodes whether the outlist node is IN or OUT. But the current code does not implement that inference-control policy. It only inherits tags from positive antecedents.

## Topics to Explore

- [file] `reasons/network.py` — Inspect the full implementations of `_inherit_access_tags`, `_propagate_access_tags`, and `trace_access_tags` to confirm traversal edges and whether `outlist` is ever followed.
- [function] `reasons/network.py:trace_access_tags` — Determine whether trace reporting includes tags from outlist nodes even though inherited metadata does not.
- [file] `tests/test_access_tags.py` — Review the access-control contract for visibility, inheritance, explain, and trace behavior.
- [general] `outlist-tag-inference-leak` — Consider whether a derived node’s truth value can leak information about a restricted outlist/defeater node.
- [function] `reasons/pg.py:trace_access_tags` — Compare the PostgreSQL trace traversal with the in-memory `Network` implementation.

## Beliefs

- `access-tags-are-security-labels` — `access_tags` are enforced by `visible_to` filtering and `PermissionError` in `tests/test_access_tags.py`.
- `access-tag-inheritance-uses-antecedents-only` — `_inherit_access_tags` merges tags from justification antecedents, not from `outlist` (`reasons/network.py:204-216`).
- `access-tag-inheritance-is-monotonic-union` — Derived nodes union inherited tags with explicit tags, and multi-tag nodes require all tags for visibility (`tests/test_access_tags.py`).
- `outlist-is-negative-condition-not-provenance` — `outlist` nodes must be OUT for a justification and are not read by `_inherit_access_tags` (`reasons/__init__.py:12-21`, `tests/test_outlist.py`).
- `trace-access-tags-doc-includes-all-visited-nodes` — `trace_access_tags` documents unioning tags from every visited node, so its traversal must be checked separately from inheritance (`reasons/network.py:236-253`).
