---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: reasons/api.py (ac425147)

## Step 1: Relevance Check

The diff is **still relevant**. The current file shows `_is_visible` at lines 36–46 (used by the new selection logic), and the test callers in `tests/test_embeddings.py` (lines 362, 367, 374, etc.) invoke `api.embed_nodes(..., status="IN", visible_to=[])`, `status="OUT"`, and `status="STALE"` — confirming the `status`/`visible_to` parameters and `_embedding_texts` helper introduced by this diff remain in the codebase. The `embed_nodes` definition still lives near line 3397 in the current file.

## Step 2: Extract Beliefs

The commit adds filtering to the embed pipeline. The most significant, non-obvious design decision is in how pruning interacts with filtering: the diff replaces `prune_vectors(db_path, model, set(texts))` with `prune_vectors(db_path, model, all_ids)` where `all_ids = set(net.nodes)`. That is deliberate — when a caller embeds only a subset (e.g. `status="IN"`), stale vectors for non-selected OUT nodes must not be deleted just because they weren't part of this run. Selection constrains *what gets embedded/updated*, not *what is considered still valid to keep*.

The `_embedding_texts` helper centralizes selection and validates `status` eagerly (raising `ValueError` for anything other than all/IN/OUT), and both `embed_nodes` and `embed_check` route through it so the fidelity sampler honors the same filters. `_is_visible` establishes the subset semantics: a node is visible only if *all* of its `access_tags` appear in the caller's `visible_to`, with tag-less nodes always visible.

## Beliefs

- `embed-nodes-filtering-preserves-unselected-vectors` — `embed_nodes` prunes against `set(net.nodes)` (not the filtered selection), so embedding with `status`/`visible_to` never deletes stored vectors of nodes outside the selection.
- `embedding-texts-selection-validates-status` — `_embedding_texts` raises `ValueError` for any `status` other than `"all"`, `"IN"`, or `"OUT"` before any embedding or fidelity work runs.
- `embed-nodes-and-embed-check-share-selection` — Both `embed_nodes` and `embed_check` obtain their node set from `_embedding_texts`, guaranteeing identical `status`/`visible_to` filtering for embedding and fidelity sampling.
- `visible-to-is-an-access-tag-subset-filter` — A node is selected only when all its `access_tags` are contained in `visible_to`; nodes with no `access_tags` are always visible (via `_is_visible`).
- `embed-check-falls-back-to-samples-when-filtered` — If the filtered selection yields fewer than 2 texts, `embed_check` substitutes built-in `SAMPLE_TEXTS` and reports `source == "samples"`.

## Belief Maintenance Signals

No existing beliefs were found via search (`existing_embed_beliefs` returned "No results found."). However, any prior belief asserting that **`embed_nodes` embeds/prunes every node in the network, or that its returned `total` always equals the node count**, would now be outdated — `total` reflects only the selected subset, and pruning is decoupled from selection. A belief like `embed-nodes-embeds-all-nodes` should be revised to note the optional `status`/`visible_to` scoping.
