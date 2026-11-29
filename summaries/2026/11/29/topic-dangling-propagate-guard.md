---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: How `_propagate` distinguishes a dangling dependents entry (warn + skip) from a valid one, per `tests/test_dangling_dependents.py`.

## Short answer

`Network._propagate` distinguishes a dangling dependent from a valid one by checking whether the dependent ID is present in the network’s authoritative node map, `self.nodes`.

- If the ID **is not** in `self.nodes`, it is dangling: log a warning and `continue`/skip it.
- If the ID **is** in `self.nodes`, it is valid: process it normally as part of propagation.

The dangling-specific log call is visible at `reasons/network.py:942`:

```python
self._log("warn", dep_id, f"dangling dependent of {current_id}")
```

That line is inside `Network._propagate`, defined at `reasons/network.py:927`. The exact guard condition is not included in the observations, but the tests and this log line make the behavior clear.

## Where the distinction is made

`Node.dependents` is just a reverse-index set of string IDs, declared in `reasons/__init__.py:38`:

```python
dependents: set[str] = field(default_factory=set)  # reverse index
```

A dependent can therefore become stale/dangling if the ID remains in `dependents` but no corresponding node exists in `Network.nodes`. The tests create this condition manually, for example:

```python
net.add_node("a", "premise A")
net.nodes["a"].dependents.add("nonexistent")
net.retract("a")
```

`_propagate` must not assume every ID in `dependents` resolves via `self.nodes[dep_id]`. The guard is effectively:

```python
for dep_id in current.dependents:
    if dep_id not in self.nodes:
        self._log("warn", dep_id, f"dangling dependent of {current_id}")
        continue

    # valid dependent: process normally
```

This is inferred from `reasons/network.py:942` plus the test contract. The exact source around `reasons/network.py:927` should be read to confirm the precise loop and bookkeeping.

## What the tests require

### Dangling entry: warn and skip

From `tests/test_dangling_dependents.py`:

- `test_retract_with_single_dangling_dependent` and `test_assert_with_single_dangling_dependent` assert that a missing dependent ID does **not** crash with `KeyError`.
- `test_single_warning_logged` asserts exactly one `"warn"` log entry, with:
  - `target == "ghost"`
  - `"dangling"` in the warning message
- `test_warning_includes_parent_node_id` asserts the warning identifies the parent/current node, e.g. `"a"` appears in the message.
- `test_multiple_dangling_produce_multiple_warnings` asserts multiple dangling IDs produce multiple warnings, so the implementation must `continue` per entry rather than `break` or `return`.
- `test_dangling_not_in_changed_list` asserts the dangling ID is not added to the returned `changed` list.
- The later test at `tests/test_dangling_dependents.py:209`, `test_dangling_does_not_enter_visited`, establishes that a dangling ID should not poison the traversal’s visited set.

The warning structure matches the visible call at `reasons/network.py:942`:

```python
self._log("warn", dep_id, f"dangling dependent of {current_id}")
```

The `_log` helper is what adds the timestamp asserted by `test_warning_has_timestamp`.

### Valid entry: process normally

A valid dependent is simply an ID that exists in `Network.nodes`. Tests such as:

- `test_dangling_ref_alongside_valid_dependent`
- `test_valid_dependent_still_retracted`
- `test_valid_dependent_still_restored`
- `test_chain_with_dangling_in_middle`
- `test_diamond_with_dangling`

verify that valid dependents are still retracted/restored and cascaded even when a dangling reference is present on the same node or elsewhere. For example, in `test_valid_dependent_still_retracted`, node `"b"` is present in `net.nodes` and has a justification depending on `"a"`; after adding a dangling `"ghost"` to `a.dependents`, retracting `"a"` still puts `"b"` `OUT` and includes `"b"` in `changed`.

That means `_propagate` distinguishes by presence in `self.nodes`, then:

- logs and skips when absent;
- recurses/updates and records in `changed` when present.

## Important caveat

The observation set does **not** include the actual body of `Network._propagate`; `locate_propagate_function` returned no definitions, even though usages show `reasons/network.py:927` as the definition. Only the dangling warning line at `reasons/network.py:942` was directly observed.

So the exact conditional around that line is inferred from the warning call and the behavioral contract in `tests/test_dangling_dependents.py`. To confirm the implementation precisely, inspect `reasons/network.py` around lines 927–950.

## Topics to Explore

- [function] `reasons/network.py:_propagate` — Read the full loop to confirm the `dep_id not in self.nodes` guard, visited-set handling, recursion, and `changed` list updates.
- [function] `reasons/network.py:_log` — Verify how warning entries are shaped, including `action`, `target`, `value`, and `timestamp`.
- [file] `tests/test_dangling_dependents.py` — The behavioral contract for dangling dependents across retract, assert, challenge, add_justification, chains, and diamonds.
- [function] `reasons/network.py:_rebuild_dependents` — Shows how the reverse index is normally rebuilt from justifications and why dangling entries are an inconsistency guard.
- [file] `reasons/__init__.py` — Confirms `Node.dependents` is a `set[str]` reverse index separate from justifications.

## Beliefs

- `dangling-dependent-is-absent-from-network-nodes` — A dependent ID is dangling when it appears in a node’s `dependents` set but is not a key in `Network.nodes`.
- `propagate-logs-warning-for-dangling-dependent` — `_propagate` emits a `warn` log with `target` equal to the dangling ID and a message containing the parent/current node ID.
- `dangling-dependent-prevented-from-entering-changed` — Dangling IDs are skipped and do not appear in `_propagate`’s returned `changed` list.
- `valid-dependent-requires-presence-in-network-nodes` — A dependent is processed as valid only when its ID exists in `Network.nodes`.
- `dangling-dependent-does-not-enter-visited` — A dangling ID is not added to traversal bookkeeping such as the visited set, so it cannot suppress later processing if the node is added.
