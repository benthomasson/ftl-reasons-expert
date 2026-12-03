---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Topic: How `verify_dependents()` / `_rebuild_dependents()` detect and repair the drift that produces dangling references in the first place.

## Summary

The observations contain the **test suite** for `verify_dependents()` and `_rebuild_dependents()` (in `tests/test_dependents_integrity.py`), plus the dangling-reference tests (in `tests/test_dangling_dependents.py`). **The implementation source itself is not present** — `locate_verify_dependents`, `locate_rebuild_dependents`, and `find_dependents_in_verify_impl` all returned zero definitions/matches. So the exact algorithm and error-message format below are inferred from what the tests assert, not read from `reasons/network.py`.

That caveat matters for one thing especially: the tests describe *behavior* (what errors are strings, what the rebuild result looks like) but not the *mechanics* (which containers are walked, in what order, whether `verify` recomputes a full expected map or does a per-node check). I flag the uncertain bits explicitly.

## How `verify_dependents()` detects the drift

The method is **read-only** — `TestVerifyDependents.test_does_not_modify_state` asserts that after calling it, a manually-injected `"ghost"` entry is still present. It returns a `list[str]` of error descriptions, where an empty list means "index is consistent". The `assert_clean()` helper at the top of `tests/test_dependents_integrity.py` is just:

```python
errors = net.verify_dependents()
assert errors == []
```

From the failure cases it is tested against, the detection logic is a **ground-truth comparison** — the "truth" being the `justifications` attached to each node, not the `dependents` sets themselves (which are the reverse index that can drift):

- **`test_detects_extra_dependent`** — after `net.nodes["a"].dependents.add("ghost")`, the returned errors contain a string with `"extra"` and `"ghost"`. A "ghost" is any entry in a node's `dependents` that has no corresponding justification anywhere pointing back at that node. A dangling reference is exactly this: an ID that either doesn't exist as a node, or exists but does not cite this node as an antecedent/outlist member.
- **`test_detects_missing_dependent`** — after `net.nodes["a"].dependents.discard("b")` (while `b`'s justification still names `a` as an antecedent), errors contain `"missing"` and `"b"`. So verify also catches the *other* direction: an expected entry that was dropped.

The implied algorithm: walk every node, look at every `Justification` on it, and for each `antecedent` and each `outlist` entry, the referenced node's `dependents` set *should* contain this node. Compare that expected map against the actual `dependents` sets. Report:

| A node's `dependents` contains… | Truth says | Error kind |
|---|---|---|
| `X` | `X` cites not-this-node | `extra` (dangling if `X` doesn't even exist) |
| nothing for `Y` | `Y` cites this node | `missing` |

Both eventualities are seeded by `_rebuild_dependents()`'s sibling tests in `TestRebuildDependents` — e.g. `test_single_dependency` establishes `net.nodes["a"].dependents == {"b"}` and `test_outlist_dependency` establishes that `outlist` members are also reverse-indexed. That confirms the expected map is built from **both** `antecedents` and `outlist`.

## How `_rebuild_dependents()` repairs it

This is the **mutating** counterpart. It does not try to surgically remove the bad entry — it **recomputes the reverse index from scratch**:

1. **Clear** every node's `dependents` set. `TestRebuildDependents.test_rebuild_clears_stale_entries` proves the clear step is real: after `net.nodes["a"].dependents.add("phantom")`, `verify_dependents()` reports the error, and after `_rebuild_dependents()` `"phantom"` is gone and `assert_clean(net)` passes.
2. **Walk** every node's `justifications` and, for each `antecedent` `x` and each `y` in `outlist`, insert the current node ID into `nodes[x].dependents` / `nodes[y].dependents`.
3. The result is **idempotent** (`test_rebuild_idempotent` snapshots all `dependents` sets, rebuilds twice, and asserts the two snapshots match).

Because the rebuild is derived purely from `justifications`, it fixes **both** drift directions in one pass:
- An "extra"/dangling entry like `"ghost"` simply never gets re-added (no justification produces it).
- A "missing" entry like `"b"` on `"a"` gets re-added because `b`'s justification names `a`.

This is stronger than "remove dangling refs" — if the `dependents` sets have drifted some other way (stale entries left by a partially-failed mutation, or entries lost across a storage round-trip), the rebuild corrects them because it treats `justifications` as the source of truth for the dependency graph.

## How dangling references specifically fit in

A dangling reference is a **subset of "extra"** — an entry in `dependents` whose target doesn't exist as a node (or exists but shouldn't be there). Two layers of test coverage show this:

- **`tests/test_dangling_dependents.py`** — these tests inject `net.nodes["a"].dependents.add("ghost")` and then exercise `retract`, `assert_node`, `challenge`, and `add_justification`. The expected behavior (verified by the warning-log assertions) is that population code (`_propagate`, which is not directly shown but is the shared engine — see `test_warning_on_assert_path`'s docstring) **skips** dangling entries with a `warn` log entry whose `target` is the ghost ID, whose `value` contains `"dangling"` and the parent node ID, and which has a `timestamp`. The cascade continues normally for valid dependents (`test_valid_dependent_still_retracted`, `test_chain_with_dangling_in_middle`), and the ghost does **not** appear in `changed` or `visited` (`test_dangling_not_in_changed_list`, `test_dangling_does_not_enter_visited`).
- **`tests/test_dependents_integrity.py`** — a manually-injected ghost shows up as an `extra` error from `verify_dependents()` and is removed by `_rebuild_dependents()`.

So the workflow implied is: **propagation is defensive** (warn-and-skip dangling refs so a single bad entry never crashes the cascade), while **`verify_dependents()` is the diagnostic** that surfaces the drift, and **`_rebuild_dependents()` is the fix** that removes it and restores the invariant.

## Where the drift comes from in the first place

`tests/test_dependents_integrity.py`'s `TestMutationPathIntegrity` enumerates the mutation paths that are supposed to maintain the invariant, each ending in `assert_clean(net)`:

- `add_node` (with `justifications`)
- `retract` / `assert_node`
- `add_justification`
- `supersede` (adds `"old"` to `"new".dependents`)
- `challenge` (adds `"target"` to the challenge node's `dependents`)
- `defend`
- `convert_to_premise` (removes `"b"` from `"a".dependents` because conversion strips `b`'s justifications)
- `add_nogood`
- `summarize` (adds `"summary"` to each `over` node's `dependents`)

Drift in practice therefore comes from any path that **adds/removes a `dependents` entry without a corresponding change to the `justifications`** — direct set mutation like the tests do (`net.nodes["a"].dependents.add("ghost")`), a mutation method that forgets a cleanup, or a storage round-trip that persisted `dependents` separately from justifications. `TestStorageRoundTripDependents` shows the expected invariant: `save → load == assert_clean` and `loaded.nodes["a"].dependents == {"b", "c"}` etc.

## What is missing from the observations

- The actual source of `verify_dependents()`, `_rebuild_dependents()`, and the shared `_propagate()` engine — the three `locate_*`/`find_dependents_in_verify_impl` searches all returned zero. So the **exact error-string format** (`"extra dependent 'ghost' on node 'a'"`?) and the exact **traversal/ordering** are inferred, not observed.
- Whether `verify_dependents()` compares an expected-map built in one pass, or checks per-node (order of error entries is not asserted by tests).
- Whether `_rebuild_dependents()` is called anywhere automatically (e.g. on `Storage.load()`) or only manually.
- Lines 220–377 of `tests/test_dependents_integrity.py` were not returned (`total_lines: 377`, `lines_returned: 300`), so the storage-round-trip tail and any other assertions past line 300 are unseen.

## Topics to Explore

- [function] `reasons/network.py:verify_dependents` — The missing implementation; want to see how the expected dependents map is constructed and the exact error-string format.
- [function] `reasons/network.py:_rebuild_dependents` — Whether the clear is done in place or via a fresh dict; whether it also prunes `visited`/warn state.
- [function] `reasons/network.py:_propagate` — The warn-and-skip logic that prevents a single dangling ref from aborting the cascade; source of the `warn` log schema (`target`, `value`, `timestamp`).
- [file] `tests/test_dependents_integrity.py` — Lines 300–377 (unreturned) likely contain the remaining storage round-trip cases and may exercise rebuild-after-load.
- [general] `dependents-invariant` — Whether `Storage.save` persists `dependents` directly or recomputes them on load via `_rebuild_dependents()`; that decision determines whether drift can survive a save/load cycle.

## Beliefs

- `verify-dependents-is-read-only` — `verify_dependents()` returns a list of error strings and does not mutate `dependents`; `test_does_not_modify_state` asserts the injected `"ghost"` entry persists after the call.
- `verify-dependents-detects-two-error-kinds` — It reports both `extra` (dependents entry with no matching justification, including dangling refs to nonexistent nodes) and `missing` (justification names an antecedent/outlist member that was dropped from `dependents`).
- `rebuild-dependents-recomputes-from-justifications` — `_rebuild_dependents()` clears every `dependents` set and repopulates from `Justification.antecedents` and `Justification.outlist`, making it idempotent and able to fix both extra and missing drift in one pass.
- `dangling-refs-are-a-subset-of-extra-drift` — A dangling `dependents` entry is an "extra" entry whose target is not a valid referenced node; propagation skips it with a `warn` log (target = ghost ID, value contains `"dangling"` and parent node ID) rather than raising, and `rebuild_dependents` removes it.
- `dependents-drift-requires-repair-after-direct-mutation` — Directly mutating `net.nodes[...].dependents` (as the tests do) bypasses the `Network` mutation-path invariant and creates drift that `verify_dependents()` will flag and `_rebuild_dependents()` will repair.
