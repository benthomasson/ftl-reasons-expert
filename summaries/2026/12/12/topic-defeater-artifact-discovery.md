---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: Determine whether existing defeaters are found via `outlist`, `defeats_node`, `defeats_justification`, or `for_defeater` metadata queries.

## Explanation

Based on the observed matches, existing defeaters are found primarily through **`outlist`**, with one additional metadata check using **`defeats_node`** during Markdown export. There is **no observed use** of `defeats_justification` or `for_defeater`.

| Mechanism | Observed? | Evidence / role |
|---|---:|---|
| `outlist` | Yes, heavily used | `reasons/__init__.py:12-21` defines OUT-based non-monotonic semantics and `Justification.outlist`; `reasons/derive.py:364-371,476` reads/renders outlists; `reasons/import_agent.py:62,114-116,149,223-232` reads/writes outlists for imported-agent gating |
| `defeats_node` | Yes, one direct metadata query | `reasons/export_markdown.py:84-86` iterates `j.outlist` and checks `o_node.metadata.get("defeats_node") == node.id` |
| `defeats_justification` | No | No matches in the observations |
| `for_defeater` | No | No matches in the observations |

The main structure is the `outlist` field on a justification. The comments in `reasons/__init__.py:12-21` state that all `outlist` nodes must be OUT and that this enables non-monotonic reasoning: “believe X unless Y is …”. So the outlist is the stored set of potential defeaters/gates for a belief.

The only direct metadata-based defeater lookup appears in `reasons/export_markdown.py:84-86`:

```python
for o in j.outlist:
    ...
    if o_node and o_node.metadata.get("defeats_node") == node.id:
```

That means during export, for each node in an `outlist`, the code checks whether that node’s metadata says it defeats the current `node.id`. This is the closest observed match to a `defeats_node` metadata query.

Other code treats `outlist` as the canonical defeater/gating mechanism:
- `reasons/derive.py:364` reads `justs[0].get("outlist", [])`.
- `reasons/derive.py:370-371` renders an “Unless: …” line when an outlist exists.
- `reasons/derive.py:476` adds outlist entries to the set of referenced nodes.
- `reasons/import_agent.py:114-116` maps imported “unless” entries into `outlist`.
- `reasons/import_agent.py:223-232` adds an `inactive_id` to imported justifications’ outlists.
- `reasons/import_agent.py:535` notes that retracting an inactive agent cascades through outlists.

Two caveats:
1. The `locate_*` symbol searches return zero for `outlist`, `defeats_node`, etc. That is not strong evidence of absence because `outlist` is a dataclass field and `defeats_node` is a metadata dictionary key, not a function/class symbol definition.
2. The observation that `find_defeater_mentions_in_metadata` returned zero conflicts with `reasons/export_markdown.py:86`, which clearly calls `metadata.get("defeats_node")`. That likely means the metadata/storage searches were scoped differently than the code pattern search. A full-repo search is needed to conclusively rule out `defeats_justification` and `for_defeater`.

## Topics to Explore

- [file] `reasons/export_markdown.py` — Contains the only observed `defeats_node` metadata lookup; inspect how outlist entries are mapped to rendered defeaters.
- [file] `reasons/__init__.py` — Defines `Justification.outlist` and documents the OUT-gating semantics.
- [file] `reasons/derive.py` — Shows how outlists are parsed, rendered as “Unless” clauses, and collected as referenced nodes.
- [file] `reasons/import_agent.py` — Demonstrates how imported-agent activation/inactivation is implemented through outlists.
- [general] `defeater-metadata-search` — Re-run focused searches for `defeats_node`, `defeats_justification`, and `for_defeater` across code, metadata, and storage to resolve the zero-count ambiguity.

## Beliefs

- `outlist-defines-nonmonotonic-gating` — `Justification.outlist` stores node IDs that must be OUT for the justification to hold.
- `defeats-node-metadata-used-in-export` — `reasons/export_markdown.py` checks `o_node.metadata.get("defeats_node") == node.id` for each outlist entry.
- `defeats-justification-not-observed` — No observed code match uses `defeats_justification`.
- `for-defeater-not-observed` — No observed code match uses `for_defeater`.
- `outlist-used-by-import-and-derive` — `reasons/derive.py` and `reasons/import_agent.py` both read or write `outlist` for gating and imported-agent retraction.
