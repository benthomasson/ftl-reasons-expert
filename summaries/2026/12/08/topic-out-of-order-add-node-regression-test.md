---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Topic: A focused probe should add `b` before `a`, call `verify_dependents()`, then call `_rebuild_dependents()` and re-verify.

A focused probe is a minimal, targeted `Network` test that isolates the dependents reverse-index behavior. The proposed probe inverts the insertion order used by most existing tests: add `b` before `a`, verify the index, repair it, then verify again.

The implied probe is something like:

```python
net = Network()
# Assuming b depends on a, and Network.add_node permits an unresolved antecedent.
net.add_node("b", "Derived B",
             justifications=[Justification(type="SL", antecedents=["a"])])
net.add_node("a", "Premise A")

errors_before = net.verify_dependents()
net._rebuild_dependents()
errors_after = net.verify_dependents()
assert errors_after == []
```

This should be understood in four steps:

1. **Add `b` before `a`**  
   Existing dependents-integrity tests typically add `a` first and then `b`, e.g. `TestVerifyDependents.test_clean_network_returns_empty` and `TestRebuildDependents.test_single_dependency`. Reversing the order checks whether the reverse index depends on antecedent-first insertion order.

2. **Call `verify_dependents()` before rebuilding**  
   `verify_dependents()` is declared at `reasons/network.py:44` and is diagnostic only. The test `test_does_not_modify_state` at `tests/test_dependents_integrity.py:125` confirms it does not mutate state. Calling it before `_rebuild_dependents()` captures whether the probe created an inconsistency, such as a missing dependent. Existing tests expect clean networks to return `[]` (`tests/test_dependents_integrity.py:102`) and corrupt networks to return error strings containing `"extra"` or `"missing"` (`tests/test_dependents_integrity.py:108`, `:117`).

3. **Call `_rebuild_dependents()`**  
   `_rebuild_dependents()` is declared at `reasons/network.py:27` and is the canonical repair path. Tests show it clears stale entries in `test_rebuild_clears_stale_entries` around `tests/test_dependents_integrity.py:79-90`, and repairs extra/missing corruption in `TestCorruptionAndRepair` around `tests/test_dependents_integrity.py:219-239`. It is also called after import/load at `reasons/import_agent.py:37`, `reasons/import_agent.py:84`, and `reasons/storage.py:467`.

4. **Re-verify after rebuild**  
   The helper `assert_clean(net)` at `tests/test_dependents_integrity.py:19-24` calls `net.verify_dependents()` and asserts `[]`. The corruption-repair tests use exactly this pattern: verify has errors, rebuild, then `assert_clean` passes (`tests/test_dependents_integrity.py:227-229`, `:237-239`). `test_rebuild_idempotent` also confirms repeated rebuilds produce stable dependents snapshots around `tests/test_dependents_integrity.py:244-250`.

The key reason to verify before rebuilding is to avoid hiding the bug. If the probe only called `_rebuild_dependents()` and then verified, it would prove repair works but not whether adding `b` before `a` produced a bad index in the first place.

One important limitation: the provided observations do not include the implementations of `Network.add_node`, `verify_dependents`, or `_rebuild_dependents`; only their definition lines are visible at `reasons/network.py:44` and `reasons/network.py:27`. The observations also do not show any existing test that adds `b` before `a`. So the exact expected `verify_dependents()` result for this reversed-order probe cannot be proven from the supplied snippets. It may be `[]` if insertion order is handled correctly, or it may contain a missing-dependent error if `add_node("b")` cannot update `a.dependents` because `a` does not yet exist.

## Topics to Explore

- [file] `reasons/network.py` — Inspect the implementations of `_rebuild_dependents` and `verify_dependents` at lines 27 and 44, plus `add_node` behavior for unresolved antecedents.
- [function] `reasons/network.py:add_node` — Determine whether adding `b` before its antecedent `a` is allowed and whether it updates the reverse index immediately.
- [file] `tests/test_dependents_integrity.py` — Review corruption-detection and repair tests around lines 219-250 to mirror their verify/rebuild/re-verify pattern.
- [general] `insertion-order-dependents-probe` — Add a targeted regression test that adds a dependent before its antecedent and asserts the index is either already clean or repairable by `_rebuild_dependents`.
- [file] `reasons/storage.py` — See how `_rebuild_dependents()` is used at line 467 after loading, which is relevant to repairing order-dependent index state.

## Beliefs

- `verify-dependents-is-read-only` — `verify_dependents()` does not modify the dependents sets; `test_does_not_modify_state` leaves the injected `"ghost"` entry in place.
- `rebuild-dependents-repairs-index-corruption` — `_rebuild_dependents()` followed by `assert_clean()` repairs injected extra and missing dependent entries in `TestCorruptionAndRepair`.
- `verify-dependents-produces-error-list` — `verify_dependents()` returns `[]` for a clean network and non-empty error strings for extra/missing inconsistencies.
- `dependents-index-includes-antecedents-and-outlist` — Tests such as `test_outlist_dependency` and `test_both_antecedent_and_outlist` show `dependents` is populated from both `Justification.antecedents` and `outlist`.
- `current-dependents-tests-use-antecedent-first-order` — The observed tests generally add `a` before `b`; reversing that order is not covered in the provided test snippets.
