---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Diff: reasons/api.py (ef34ec54)

## Step 1: Relevance Check

The diff **is still relevant**. The current `reasons/api.py` shown above contains the exact `check_quotes` signature with the `visible_to: list[str] | None = None` parameter, the three-branch `node_ids` computation (`node_id` → `[node_id]` + PermissionError check; `elif visible_to is not None` → filtered comprehension; `else` → `None`), and the `_is_visible` helper used for that filtering. The tests in `tests/test_check_quotes.py` (lines 300–305) also exercise `visible_to=[...]`, including the `PermissionError` path — so the change is live and its effects are observable.

## Step 2: Extract Beliefs

What the diff reveals:

- The commit adds per-caller access scoping to the `check-quotes` operation. The docstring-supplied motivation is that callers should only be able to check quotations they're allowed to see, using the same `access_tags` metadata that gates visibility elsewhere (`_is_visible`).
- There is an asymmetry between the two modes: **single-node mode fails closed** (`PermissionError`) while **batch mode filters silently** (only visible nodes are checked). This is an API contract decision — asking for a specific restricted node should be treated as an access violation, while a bulk scan just returns the allowed subset.
- The visibility computation is done on the loaded `Network` (`net.nodes`) *before* `node_sources` is queried and before the inner `_check` runs, so filtering happens at the API boundary rather than inside the checker; the inner `reasons/check_quotes.py::check_quotes` only receives an already-narrowed `node_ids` list.
- Backwards compatibility is preserved: when `visible_to is None`, `node_ids` stays `None`, delegating all truth-value and inclusion filtering to the inner check exactly as before.
- In batch mode the visibility filter is combined with the existing `include_out or truth_value == "IN"` predicate, so the passed `include_out` interacts with visibility rather than being applied twice.
- `_is_visible` treats untagged nodes as always visible, so `access_tags`-less nodes are never suppressed by `visible_to`.

## Beliefs

- `check-quotes-visible-to-enforces-access-tag-subset` — `check_quotes(visible_to=…)` only checks nodes whose `metadata["access_tags"]` are all contained in `visible_to`; nodes with no `access_tags` are always included.
- `check-quotes-single-node-denial-raises-permission-error` — When `node_id` is given and its tags are not a subset of `visible_to`, `check_quotes` raises `PermissionError`; batch mode instead silently drops invisible nodes.
- `check-quotes-visible-to-precedes-source-loading` — Visibility filtering of `node_ids` happens inside the `_with_network` block before `node_sources` is read and before delegating to `reasons.check_quotes.check_quotes`, so the inner checker only sees an allowed node list.
- `check-quotes-visible-to-batch-applies-truth-value-filter` — In batch mode with `visible_to`, the node list is built with `(include_out or node.truth_value == "IN") and _is_visible(node, visible_to)`, combining visibility with the IN/OUT predicate.
- `check-quotes-visible-to-none-delegates-filtering` — Passing `visible_to=None` leaves `node_ids=None`, so all default filtering (truth value, inclusion) is still performed by the inner `check_quotes` implementation, preserving prior behavior.
- `check-quotes-node-id-overrides-truth-value` — When `node_id` is supplied, `node_ids=[node_id]` regardless of `include_out` or the node's truth value, matching the docstring's "check only this node (whatever its truth value)".

## Belief Maintenance Signals

- Any belief stating that `check_quotes` performs "no access control" or "checks all nodes unconditionally" is now outdated — behavior is conditional on `visible_to`.
- A belief describing `check_quotes` as a pure DB read with no error paths beyond `KeyError`/`NotImplementedError` must be updated to include `PermissionError` for restricted single-node queries.
- A belief about the `check-quotes` CLI/API contract that enumerates only `node_id`, `include_out`, `min_length`, `repos` parameters should be amended with `visible_to`; correspondingly, `cmd_check_quotes` in `reasons/cli.py` is a caller that likely needs the new argument plumbed through.
