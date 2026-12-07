---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: how the `dependents` set is kept in sync across add/remove/supersede/convert; useful for auditing any new mutation method

# How `dependents` stays in sync

`Node.dependents` is a **reverse index**: a set of node IDs that depend on this node through a justification. It is declared in `reasons/__init__.py:38` as:

```python
dependents: set[str] = field(default_factory=set)  # reverse index
```

The core invariant enforced by the tests is:

> For any parent node `P` and dependent node `D`, `D in P.dependents` iff at least one justification of `D` lists `P` in either `antecedents` or `outlist`.

The integrity tests verify both directions: `antecedents` and `outlist` must register dependents (`test_single_dependency`, `test_outlist_dependency`, `test_both_antecedent_and_outlist` in `tests/test_dependents_integrity.py`), and stale/missing entries are detected by `verify_dependents()`.

## Canonical sync mechanisms

### 1. `_rebuild_dependents()` is the canonical repair path

`reasons/network.py:27` defines `_rebuild_dependents()`:

- It clears every node’s `dependents` set.
- It rebuilds the reverse index by scanning node justifications.
- It is tested by `test_rebuild_clears_stale_entries`, which injects a fake dependent and confirms rebuild removes it.

This is the safest mechanism for bulk or complex mutations.

### 2. `verify_dependents()` is the read-only audit

`tests/test_dependents_integrity.py` shows that `Network.verify_dependents()`:

- Returns `[]` when the index matches the justifications.
- Detects “extra” dependents, e.g. a ghost entry.
- Detects “missing” dependents, e.g. a real dependent removed from the set.
- Does **not** modify state, per `test_does_not_modify_state`.

This is what `assert_clean(net)` uses throughout mutation-path tests.

### 3. Bulk imports explicitly rebuild

`reasons/import_agent.py:31` defines `_fixup_dependents(network)`, which calls `network._rebuild_dependents()`. It is invoked after import paths at `reasons/import_agent.py:316` and `reasons/import_agent.py:481`, and also at line 84. This indicates agent/import code relies on a full rebuild after loading many nodes/justifications rather than trusting every incremental update.

## Mutation-path behavior

The exact bodies of `Network.add_node`, `add_justification`, `remove_justification`, `supersede`, and `convert_to_premise` are not fully visible in the observations, but the required behavior is clear from the tests.

| Mutation | Required `dependents` update | Evidence |
|---|---|---|
| `add_node` with justifications | For each new justification, add the new node ID to every referenced antecedent and outlist parent’s `dependents` set. | `reasons/network.py:71`; `test_after_add_node_with_justification`; `test_single_dependency` |
| `add_justification` | Add the node ID to the dependents sets of all antecedents/outlist nodes in the new justification. Existing links from existing justifications remain. | `reasons/network.py:496`; `test_after_add_justification` |
| `remove_justification` | Remove the node ID from affected parents only when no remaining justification of that node still references those parents. Because `dependents` is a set, removal must be reference-counted against remaining justifications. | `reasons/network.py:704`; `reasons/api.py:1201`; `reasons/pg.py:1440`; covered by the general `TestMutationPathIntegrity` intent, though the exact snippet for this test is beyond the returned lines |
| `supersede` | Must create/update the dependency relationship between old and new. The test explicitly requires `"old" in net.nodes["new"].dependents`, meaning `old` becomes a dependent of `new`. | `reasons/network.py:429`; `test_after_supersede` |
| `convert_to_premise` | Must remove the converted node from the dependents sets of its former parents. The test requires that after converting `b`, `"b" not in net.nodes["a"].dependents`. | `reasons/network.py:660`; `test_after_convert_to_premise` |
| `retract` / `assert_node` | These change truth values, not justification structure, so they should not alter `dependents`. Tests confirm the index remains clean after retract/restore. | `test_after_retract_and_restore` |
| `challenge` / `defend` | These create challenge/defense nodes or justifications, so they must go through the same add-node/add-justification sync paths. | `test_after_challenge`; `test_after_challenge_and_defend` |
| `add_nogood` | Must also leave the reverse index clean. | `reasons/network.py:380`; `test_after_add_nogood` |

## Auditing a new mutation method

Use this checklist when adding a new mutation:

1. **Does the method create, delete, or modify justifications?**
   - If no, it probably should not touch `dependents`.
   - If yes, it must update the reverse index.

2. **For every added or changed justification:**
   - For each `antecedent` ID `P`, add the dependent node ID `D` to `P.dependents`.
   - For each `outlist` ID `P`, add `D` to `P.dependents`.

3. **For every removed or changed justification:**
   - Remove `D` from `P.dependents` only if no other justification of `D` still references `P`.
   - Because `dependents` is a `set`, duplicate references collapse; removal must consider all remaining justifications.

4. **For composite mutations like `supersede` or `convert_to_premise`:**
   - Prefer either a shared helper that updates affected parents or call `_rebuild_dependents()` at the end.
   - `convert_to_premise` must unregister the converted node from its former parents.
   - `supersede` must register the old node as a dependent of the new node, as required by `test_after_supersede`.

5. **For bulk/import/external construction:**
   - Follow `reasons/import_agent.py:31` and call `network._rebuild_dependents()` after all nodes and justifications are loaded.

6. **Add an integrity test:**
   - After the mutation, call `net.verify_dependents()` and assert it returns `[]`.
   - Extend `tests/test_dependents_integrity.py` for the new mutation path.

7. **Do not rely on the dangling-dependent guard as a sync strategy.**
   - `tests/test_dangling_dependents.py` shows `_propagate` warns and skips dangling references instead of crashing, but that is runtime resilience, not index correctness. Integrity tests still expect no dangling/stale entries after normal mutations.

## What is missing from these observations

The exact incremental update code inside `Network.add_node`, `add_justification`, `remove_justification`, `supersede`, and `convert_to_premise` is not shown. Also, `verify_dependents()` itself is only referenced by tests, not shown in full. To audit line-by-line, inspect `reasons/network.py` directly around the listed line numbers, especially:

- `reasons/network.py:71` `add_node`
- `reasons/network.py:496` `add_justification`
- `reasons/network.py:704` `remove_justification`
- `reasons/network.py:429` `supersede`
- `reasons/network.py:660` `convert_to_premise`
- `reasons/network.py:27` `_rebuild_dependents`

## Topics to Explore

- [file] `reasons/network.py` — Inspect exact bodies of `add_node`, `add_justification`, `remove_justification`, `supersede`, and `convert_to_premise` to see whether they update `dependents` incrementally or call `_rebuild_dependents()`.
- [function] `reasons/network.py:_rebuild_dependents` — Canonical rebuild implementation; compare it against any incremental helper used by mutation methods.
- [function] `reasons/network.py:verify_dependents` — Read-only audit used by tests; understand how it computes expected dependents and what error strings it emits.
- [file] `tests/test_dependents_integrity.py` — Mutation-path coverage; use it as the template for testing any new mutation method.
- [file] `tests/test_dangling_dependents.py` — Shows the runtime dangling-reference guard in `_propagate`, which prevents crashes but does not repair the reverse index.

## Beliefs

- `dependents-is-reverse-index` — `Node.dependents` is a set of node IDs that reference the node through justification `antecedents` or `outlist` entries (`reasons/__init__.py:38`).
- `rebuild-dependents-resets-and-recomputes` — `Network._rebuild_dependents()` clears every node’s `dependents` set before rebuilding from justifications (`reasons/network.py:27`).
- `verify-dependents-is-read-only` — `Network.verify_dependents()` detects extra and missing dependents without modifying state (`tests/test_dependents_integrity.py`).
- `import-agent-requires-rebuild` — Agent import paths call `_fixup_dependents(network)`, which invokes `network._rebuild_dependents()`, after loading (`reasons/import_agent.py:31`, `reasons/import_agent.py:316`, `reasons/import_agent.py:481`).
- `convert-to-premise-unregisters-former-parents` — `convert_to_premise` must remove the converted node from its former parents’ `dependents` sets (`test_after_convert_to_premise`).
