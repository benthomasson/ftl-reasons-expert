---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: Determine whether nogood enforcement is minimal, chronological, priority-based, or otherwise.

# Nogood Enforcement Strategy

## Short Answer

Nogood enforcement in this codebase is **"otherwise"** — specifically, a **backtracking-driven, entrenchment-weighted, least-disruption heuristic** applied when a nogood becomes fully IN. It is **not** a minimal hitting-set solver, **not** chronological (oldest-first), and **not** driven by user-defined priority tags.

Key evidence: `enforce_nogoods` does not exist as a symbol. The mechanism fires through `add_nogood(...)` in `reasons/network.py`, and is only observable in `tests/test_backtracking.py`.

## What the observations actually show

### 1. The trigger is `add_nogood`, not a continuous propagator

`tests/test_backtracking.py`:

- `TestBacktrackingInNogood.test_retracts_premise_not_derived` — calling `net.add_nogood(["b", "c"])` immediately mutates truth values.
- `test_inactive_nogood_no_backtracking` — if any nogood node is already OUT, `add_nogood` returns `[]` and no `"backtrack"` log entry is written.

So enforcement is **event-driven** (on nogood addition), **not** a background consistency loop. That already rules out "chronological retraction over time."

### 2. It is premise-rooted backtracking, not arbitrary retraction

- `test_derived_traces_to_premise` and `test_chain_traces_to_root` (`TestTraceAssumptions`) — `trace_assumptions` walks the justification graph back to root premises.
- `test_retracts_premise_not_derived` — for a nogood `(b, c)` where `c` is derived from `a`, the system retracts a **premise** (`b`), leaving the derived node `c` IN.
- `test_shared_premise_resolves_both` — retracting a shared premise `a` cascades so both `b` and `c` go OUT.

This is **conflict-driven backtracking** typical of a JTMS/ATMS, not the minimal-hitting-set selection that "minimal" would imply.

### 3. Victim selection is heuristic — two ranked criteria

**Criterion A — fewest dependents first (least disruption):**

From `TestFindCulprits.test_sorted_by_dependents`:
```
# B has fewer dependents, should be first
assert culprits[0]["premise"] == "b"
```
And from `test_retracts_premise_not_derived`:
```
# B has fewer dependents than A, so B is the victim
assert net.nodes["b"].truth_value == "OUT"
```
And from `test_cascade_from_retracted_premise`:
```
# D has 0 dependents, A has 1 (b). D should be retracted.
```

Also matching the grep hit in `reasons/network.py:385`:
```
"premise with the fewest dependents (minimal disruption)."
```

**Criterion B — lower entrenchment is preferred as the victim:**

`TestEntrenchment` establishes the scoring order used by `_entrenchment()`:
- `test_evidence_premise_more_entrenched_than_derived` — premise > derived
- `test_sourced_premise_over_unsourced` — has `source=` > no source
- `test_beliefs_type_affects_entrenchment` — `OBSERVATION` > `DERIVED`
- `test_more_dependents_more_entrenched` — more dependents > fewer (note: this composes with criterion A, they're the same signal but expressed as entrenchment)
- `test_nogood_retracts_speculation_not_evidence` — the headline "physics-speculation bug": a sourced evidence premise survives while speculation is retracted.

So the ranking is roughly: `score = f(source presence, beliefs_type, dependent count, is_derived)` and the **lowest-scoring root premise is retracted**.

### 4. What "priority" grep hits mean

All `priority` hits in `grep_enforcement_terms` are unrelated to enforcement:
- `reasons/compact.py:26, 79` — "highest priority" = section **rendering order** in the compact output (nogoods listed first so they don't get dropped by token budget).
- `reasons/cli.py`, `reasons/api.py` `--priority` filter — user-facing **tag filter**, not used by `add_nogood`.
- `reasons/storage.py:447` — persisted counter for IDs, unrelated.

So **there is no user-facing priority that influences which premise is retracted**. Only the computed `_entrenchment` score does.

### 5. It is *not* true minimal

The tests never assert minimal hitting-set behavior — no test creates a scenario where a single two-premise retraction is compared against two singletons. The implementation is a **greedy single-victim choice per nogood**, which is exactly what "minimal disruption" in `network.py:385` is a *heuristic for*, not "minimal retraction count."

## What is missing

To be fully definitive I would need the actual implementations, not just the tests:

- `reasons/network.py:add_nogood` — the retraction loop and tie-breakers.
- `reasons/network.py:find_culprits` — the exact sort key (is it `(len(dependents), entrenchment)` or `entrenchment` first?).
- `reasons/network.py:_entrenchment` — the exact weights on source presence, `beliefs_type`, and dependents.
- `reasons/network.py:trace_assumptions` — whether it deduplicates or handles outlist justifications.

The tests strongly imply the strategy but not the tie-break precedence.

## Summary Table

| Hypothesis | Verdict | Evidence |
|---|---|---|
| **Minimal (hitting set / min-retract)** | ❌ | Greedy single-victim per nogood (`test_retracts_premise_not_derived`); no test contrasts competing minimal sets. |
| **Chronological (oldest/first-added)** | ❌ | No timestamp field in nogood enforcement; `test_sorted_by_dependents` sorts by dependents, not order. |
| **Priority-based (user-tagged)** | ❌ | `--priority` grep hits are display/filter only; `add_nogood` doesn't consult tags. |
| **Otherwise — entrenchment + least-disruption backtracking** | ✅ | `_entrenchment` (4 tests), `find_culprits` sorted by dependents, premise-rooted via `trace_assumptions`, event-driven on `add_nogood`. |

## Topics to Explore

- [function] `reasons/network.py:add_nogood` — The enforcement entry point; the tests only cover its observable behavior, not the internal retraction loop.
- [function] `reasons/network.py:_entrenchment` — Numeric weighting of source / beliefs_type / dependents that decides which premise loses.
- [function] `reasons/network.py:find_culprits` — Sort key and tie-break precedence among multiple equally-entrenched culprits.
- [file] `reasons/compact.py` — Distinguish "priority" as *rendering order* from "priority" as *enforcement order*, so future readers don't confuse the two.
- [general] `nogood-victim-selection-consistency` — Whether `add_nogood` with an outlist-gated derived node in the nogood still resolves to premises correctly (uncovered by current tests).

## Beliefs

- `add_nogood-triggers-backtracking` — Calling `Network.add_nogood` on a fully-IN nogood retracts a premise and appends a `backtrack` entry to `net.log`.
- `nogood-enforcement-is-not-minimal-hitting-set` — Victim selection is a greedy per-nogood choice, not a global minimum-retraction solve.
- `entrenchment-orders-culprits` — Root premises with lower `_entrenchment` scores are preferred as victims over higher-scoring ones.
- `fewer-dependents-preferred-as-victim` — `find_culprits` sorts by dependent count so the least-disruptive premise appears first.
- `priority-tag-does-not-affect-nogood-enforcement` — `--priority` CLI/API filters operate on node metadata, not on victim selection during `add_nogood`.
