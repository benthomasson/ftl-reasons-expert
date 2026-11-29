---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: The tests cover forward propagation on `add_justification` but not tag removal on `retract`; inspect whether `Network.retract` recomputes `access_tags` or leaves stale tags.

## Assessment

The tests cover the **additive** side of `access_tags`, not removal. In `tests/test_access_tags.py`, `test_add_justification_updates_tags` verifies that adding a justification merges new antecedent tags, and `test_add_justification_propagates_tags_to_dependents` verifies forward propagation to downstream nodes. There is no corresponding test in that file that retracts a justification and asserts that a tag disappears.

`tests/test_add_justification.py` does call `net.retract(...)` in tests such as `test_added_justification_keeps_node_in_after_retract`, `test_add_justification_restores_out_node`, and `test_add_justification_cascades`, but those assertions are about truth values (`IN`/`OUT`), not `access_tags`. Also, the observation `find_retract_tests` reports zero matches for `retract`, which conflicts with the provided test content; that search result is therefore unreliable/incomplete.

On the implementation side, `reasons/network.py` shows the core tag logic:

- `_inherit_access_tags` at `reasons/network.py:204` begins with `set(node.metadata.get("access_tags", []))` at line 208, unions in each antecedent’s tags at lines 213–215, and writes back `node.metadata["access_tags"] = sorted(inherited)` at line 216.
- This is a **monotonic union**. It only adds tags; it cannot remove a tag that was inherited earlier.
- `_propagate_access_tags` at `reasons/network.py:218` re-runs inheritance on dependents and recurses when tags change, using `old_tags`/`new_tags` around lines 229–231. This is forward propagation, not retraction cleanup.
- The only observed call pair to both helpers is at `reasons/network.py:520-521`, which aligns with the `add_justification` path. `add_node` calls `_inherit_access_tags` at line 136. No `Network.retract` definition or retract-to-tag-helper call is present in the observations.

So the direct inspection of `Network.retract` is **inconclusive because its body is not included** (`locate_network_retract` reports count 0). However, the visible design strongly supports the concern: retraction is not shown to recompute `access_tags`, and even if `retract` called the existing helpers, `_inherit_access_tags` would still not remove stale inherited tags because it only unions with the current metadata. Unless `Network.retract` contains separate logic to clear and rebuild inherited tags while preserving explicit tags, tags will remain stale after retraction. Stale metadata would also affect `trace_access_tags`, which unions stored `access_tags` from visited nodes at `reasons/network.py:236-253`.

## Topics to Explore

- [function] `reasons/network.py:Network.retract` — Inspect the actual body to confirm whether it clears/recomputes `access_tags` or only updates truth values.
- [function] `reasons/network.py:Network._inherit_access_tags` — Review whether explicit and inherited tags are distinguishable; the current union logic cannot subtract inherited tags.
- [function] `reasons/network.py:Network._propagate_access_tags` — Understand the forward-only propagation path and whether retraction needs a separate recomputation strategy.
- [file] `tests/test_access_tags.py` — Add retract-focused tests for tag removal, multiple justifications, and dependent propagation.
- [function] `reasons/network.py:Network.trace_access_tags` — Check how stale stored metadata flows into access-tag tracing.

## Beliefs

- `retract-definition-missing-from-observations` — The observations contain no definition or body for `Network.retract`, so its exact tag-handling cannot be directly confirmed.
- `inherit-access-tags-is-additive-union` — `_inherit_access_tags` unions current `access_tags` with antecedent tags and writes the union back to `node.metadata`, so it never removes tags.
- `access-tag-propagation-is-forward-only` — `_propagate_access_tags` pushes changed tags forward to dependents but has no observed mechanism for tag removal.
- `retract-tests-do-not-assert-access-tags` — Existing `net.retract(...)` tests assert truth-value behavior only, not `access_tags` cleanup.
- `trace-access-tags-depends-on-stored-metadata` — `trace_access_tags` unions stored `access_tags` from visited nodes, so stale metadata would also make tracing stale.
