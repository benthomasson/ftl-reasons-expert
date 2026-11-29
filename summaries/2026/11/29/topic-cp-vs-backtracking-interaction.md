---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: Whether `Network.add_nogood` / `find_culprits` (`tests/test_backtracking.py`) can retract an assumption behind a CP and thereby flip the CP node OUT; this is the one place where CP might diverge from SL at runtime.

## Explanation

Short answer: **The provided observations do not prove either way.** The tests show that `add_nogood` can retract a premise and cascade retraction to dependent nodes, but **none of the tests exercise a `CP` justification**. All observed `Justification` instances in `tests/test_backtracking.py` use `type="SL"`.

If `Network.find_culprits` / `Network.trace_assumptions` treat `CP` antecedents the same way they treat `SL` antecedents, then yes: a CP node whose assumption is represented as an antecedent premise could have that premise selected as a culprit, retracted by `add_nogood`, and cascaded `OUT`. If the network code special-cases `CP` and does not trace into CP assumptions, then no.

### What the tests actually establish

- `TestFindCulprits.test_derived_nodes_trace_to_premise` and `test_would_resolve_field` show that `find_culprits` walks from derived nodes back to premises and reports what would be resolved.
- `TestBacktrackingInNogood.test_retracts_premise_not_derived` shows `add_nogood` is expected to retract a premise, not the derived node itself.
- `TestBacktrackingInNogood.test_shared_premise_resolves_both` is the key cascade behavior: if `A -> B` and `A -> C`, retracting `A` flips both `B` and `C` `OUT`. That is exactly the mechanism by which retracting a CP assumption could flip a CP node `OUT`.
- `TestEntrenchment.test_nogood_retracts_speculation_not_evidence` shows culprit selection is entrenchment-driven and can retract a supporting premise behind a derived node.

So the mechanism is plausible: if a CP node depends on an assumption premise in the same justification graph, `find_culprits` could return that assumption, and `add_nogood` could retract it.

### Why the observations are still insufficient

- There is **no `Justification(type="CP", ...)` in the observed tests**. The tests only prove behavior for `type="SL"`.
- There is **no test asserting that CP assumptions are excluded** from `trace_assumptions` or `find_culprits`.
- The only observed definitions for `add_nogood` and `find_culprits` are in `reasons/api.py`:
  - `reasons/api.py:1831` — `def add_nogood(...)`
  - `reasons/api.py:1173` — `def find_culprits(...)`
- The tests call `net.add_nogood(...)` and `net.find_culprits(...)` on `Network` from `reasons.network`, but the provided grep reports **zero matches** for `add_nogood|find_culprits|nogood|culprit` in the network module. That grep is suspicious because another provided grep reports zero matches for `add_nogood`/`SL` in the tests even though both appear in the test content. So those grep results are internally inconsistent and should not be used to conclude the methods are absent.
- The actual implementation of `Network.trace_assumptions`, `Network.find_culprits`, and `Network.add_nogood` is not included in the observations.

### Conditional conclusion

The divergence risk exists **only if** the network’s backward tracing does not treat `CP` as a boundary. Concretely:

- If `trace_assumptions(cp_node)` follows a `Justification(type="CP", antecedents=[assumption])` back to the assumption’s premise, then `find_culprits` can return that premise.
- If that premise is selected by entrenchment/dependent-count logic, `add_nogood` can retract it.
- If the CP node depends on that premise, normal cascade propagation will flip the CP node `OUT`.

That would be the CP-vs-SL runtime divergence. But it is **not demonstrated by the observed tests**; the tests only cover `SL` justifications. To answer definitively, inspect `reasons/network.py` for `Network.trace_assumptions`, `Network.find_culprits`, and `Network.add_nogood`, especially how they branch on `Justification.type`.

## Topics to Explore

- [function] `reasons/network.py:Network.add_nogood` — Check whether it exists on `Network` and how it delegates to `find_culprits` and retraction/cascade logic.
- [function] `reasons/network.py:Network.find_culprits` — Verify whether it traces through `CP` justifications or treats them differently from `SL`.
- [function] `reasons/network.py:Network.trace_assumptions` — Inspect the backward traversal and whether it stops at CP boundaries or follows all antecedents.
- [file] `reasons/api.py` — Compare the API wrappers at `reasons/api.py:1173` and `reasons/api.py:1831` with the `Network` methods used by the tests.
- [general] `CP-vs-SL-justification-semantics` — Look for a spec or tests defining whether CP assumptions are local/opaque or ordinary antecedents for retraction.

## Beliefs

- `add-nogood-retracts-premise-and-cascades` — `tests/test_backtracking.py` expects `add_nogood` to retract a premise and cascade retraction to dependent nodes, as shown by `test_shared_premise_resolves_both`.
- `find-culprits-traces-derived-nodes-to-premises` — `find_culprits` tests expect derived nodes to resolve back to their premises and report a `would_resolve` field.
- `backtracking-tests-use-only-sl-justifications` — Every observed `Justification` instantiation in `tests/test_backtracking.py` uses `type="SL"`; no `type="CP"` appears.
- `api-has-add-nogood-and-find-culprits` — The only observed definitions are `reasons/api.py:1831` for `add_nogood` and `reasons/api.py:1173` for `find_culprits`.
- `grep-results-contradict-test-content` — The provided grep reports zero matches for `add_nogood`/`SL` in tests despite both appearing in the test content, so absence conclusions from those greps are unreliable.
