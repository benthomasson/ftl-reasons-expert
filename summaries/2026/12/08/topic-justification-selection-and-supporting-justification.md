---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Topic: Important because display uses `justifications[0]` while depth may use `supporting_justification`.

# Why `justifications[0]` vs `supporting_justification` Matters

## The data model

A node carries two related-but-distinct concepts:

- **`justifications`**: a *list* of `Justification` objects. `Justification` is defined at `reasons/__init__.py:7`. A node may accumulate multiple justifications over its lifetime (alternate derivations, historical reasons, etc.).
- **`supporting_justification`**: an `int | None` — explicitly documented at `reasons/__init__.py:37` as an *"index into justifications list"*. This is the **chosen** / active justification for the node. `None` means no justification is currently designated (e.g., a premise).

These are not the same thing. `justifications[0]` is "whatever was appended first"; `justifications[supporting_justification]` is "the reason the system is currently standing on."

## Depth uses `supporting_justification`

Three depth functions all read the index rather than assuming position 0:

- `_node_depth` at `reasons/api.py:3810` — line `3821` does `si = node.supporting_justification`
- `_node_depth` at `reasons/export_card.py:7` — line `17` does `si = node.supporting_justification`
- `_get_depth` at `reasons/derive.py:114` — line `126` does `si = node_data.get("supporting_justification")`

After reading `si`, each of these walks *the antecedents of `justifications[si]`* to compute hop distance, or treats the node as a depth-0 premise when `si is None`. The same pattern shows up in hashing: `reasons/merkle.py:28-31`:

```python
if not node.justifications or node.supporting_justification is None:
    ...
j = node.justifications[node.supporting_justification]
```

So both depth computation and the Merkle hash commit to the *supporting* justification, not to slot 0.

## Display uses `justifications[0]`

The user-facing surfaces pick index 0 unconditionally:

- `reasons/api.py:353` — `j = justifications[0]` (node serialization / detail)
- `reasons/api.py:394` — `jtype = justifications[0].type if justifications else "premise"`
- `reasons/build_wiki.py:244` — `outlist = justifications[0].get("outlist", [])`

None of these consult `supporting_justification` before indexing. The displayed `type`, antecedents, and outlist therefore come from `[0]` even when the engine has chosen `[1]`, `[2]`, or `None`.

Notably, `reasons/build_wiki.py` is internally inconsistent: `220` reads `si = node_detail.get("supporting_justification")` and `318` reads `si = detail.get("supporting_justification")`, but `244` uses `justifications[0]`. Different wiki sections can therefore describe the node using different justifications.

## Why the divergence is a real bug class

1. **Display/depth mismatch when `si != 0`.** If `supporting_justification = 2`, a user sees the type and antecedents of `justifications[0]`, but `_get_depth` / `_node_depth` recurses through `justifications[2]`. The "reason chain" shown is not the chain the system uses to decide premise expansion or depth.

2. **`None` vs non-empty list.** If `supporting_justification is None` but `justifications` is non-empty, display still prints `justifications[0]` while depth functions treat the node as a premise (depth 0). The UI shows a derivation; the engine reports "no reason."

3. **Hash/display decoupling.** `reasons/merkle.py:31` hashes `justifications[si]`. Two clients showing `[0]` cannot verify from the display alone that the hash matches — the hash was committed to a different element.

4. **Tests mask it.** Every `justifications[0]` assertion in tests (`tests/test_storage.py:58-60`, `tests/test_import_beliefs.py:163-164`, `tests/test_roundtrip.py:194,221`, etc.) likely exercises single-justification nodes, where `si == 0` by construction, so the discrepancy is invisible. `tests/test_build_wiki.py:566` is the one fixture that explicitly sets `"supporting_justification": 1` — that is the test designed to catch the bug.

5. **Lifecycle of `supporting_justification`.** In `reasons/network.py`: `971` sets it (`node.supporting_justification = i`), `973` and `685` clear it to `None`. Re-adding or removing justifications (`tests/test_remove_justification.py:25`) can rotate which index is "supporting" without reordering the list — so `[0]` and `[si]` drift apart over time.

## What's missing from the observations

The bodies of the display functions aren't shown, so the exact fallback behavior (e.g., does `api.py:353` ever check `si` first?) is inferred. To confirm the divergence concretely, read:

- `reasons/api.py` lines ~340–400 (function containing line 353)
- `reasons/api.py` lines 3805–3850 (`_node_depth`)
- `reasons/derive.py` lines 114–160 (`_get_depth`)
- `reasons/export_card.py` lines 1–30 (`_node_depth`)
- `reasons/build_wiki.py` lines 200–330 (mixed usage)

## Topics to Explore

- [function] `reasons/api.py:_node_depth` — Confirms that depth walks `justifications[si]`, not `[0]`; the canonical reference for the "depth uses supporting_justification" side.
- [file] `reasons/__init__.py` — Defines `Justification` and the `supporting_justification` field; establishes that the field is an *index*, so it can silently drift out of sync with list ordering.
- [file] `reasons/merkle.py` — Shows a third consumer (hashing) that hashes `justifications[si]`; demonstrates how the `[0]` display choice disconnects what's shown from what's cryptographically committed.
- [file] `reasons/build_wiki.py` — Mixed usage of `si` (lines 220, 318) and `justifications[0]` (line 244) inside one module; pinpoints sections where wiki output can self-contradict.
- [general] `multi-justification-handling` — Whether tests ever construct nodes with `si != 0` and multiple justifications (only `tests/test_build_wiki.py:566` appears to), and how `reasons/network.py:685,971,973` reassigns `si` on re-justification.

## Beliefs

- `supporting-justification-is-an-index` — `supporting_justification` is an integer index into `node.justifications` (or `None`), not a reference or a copy, so it can point at any element of the list.
- `depth-traversal-requires-supporting-justification` — Depth functions at `reasons/api.py:3810`, `reasons/export_card.py:7`, and `reasons/derive.py:114` all look up `supporting_justification` (lines 3821, 17, 126) to choose which antecedents to recurse into.
- `display-ignores-supporting-justification` — Display paths at `reasons/api.py:353`, `reasons/api.py:394`, and `reasons/build_wiki.py:244` always index `justifications[0]`, never consulting `supporting_justification`.
- `merkle-hashing-uses-supporting-justification` — Node hashing in `reasons/merkle.py:28-31` selects `justifications[node.supporting_justification]`, so hash and `[0]`-based display can disagree when `si != 0`.
- `build-wiki-mixes-both-fields` — `reasons/build_wiki.py` reads `supporting_justification` at lines 220 and 318 but falls back to `justifications[0]` at line 244, so wiki sections can describe different justifications for the same node.
