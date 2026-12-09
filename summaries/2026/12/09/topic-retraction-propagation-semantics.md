---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: Trace how `_propagate()` in `network.py` and `pg.py:_propagate` decide to flip a node from OUT back to IN, to confirm `retracted_at` alone is a sufficient "lock."

# Tracing the OUT → IN "flip" decision in `_propagate()`

## Short answer

**The observations are insufficient to confirm that `retracted_at` alone is a sufficient lock.** Both `_propagate()` bodies (and their `_compute_truth` helpers) are outside the line ranges that were read:

- `reasons/network.py` has 1002 lines; only lines 1–800 were returned, so `Network._propagate` and `Network._compute_truth` are in the un-read tail.
- `reasons/pg.py` has 3738 lines; only lines 1–800 were returned, so `PgApi._propagate` (and its truth-computation helper) are also un-read.
- `locate_propagate_definitions` and `find_propagate_tests` both returned 0 matches, so no static definition or test confirms the behaviour.

What we *can* say is where the decision **must** live and what signals are in play, which is enough to frame the exact question to verify.

## Evidence from `reasons/network.py`

### Mutation entry points that trigger propagation
- `Network.retract(node_id)` (seen in the first ~180 lines) does, in order:
  1. If the node is already `OUT`: still set `metadata["_retracted"] = True`, `retracted_at = now`, `updated_at = now`, then `return []` **without propagating** (lines ~163–166; `retracted_at` writes at line 164).
  2. Otherwise set `truth_value = "OUT"`, `metadata["_retracted"] = True`, `retracted_at = now`, `updated_at = now`, then `changed.extend(self._propagate(node_id))` (`retracted_at` write at line 170).
- `Network.assert_node(node_id)` (lines ~180–203) sets `truth_value = "IN"`, pops `_retracted`, clears `retracted_at = ""` (line 195), then calls `_propagate(node_id)`.
- Every other mutation (`add_justification`, `challenge`, `supersede`, `remove_justification`, `convert_to_premise`) follows the same pattern: recompute the *source* node with `_compute_truth`, then call `_propagate(source_id)` — see the `_compute_truth` usage in `supersede`, `add_justification`, `challenge`, etc.

### What this tells us about the flip decision
- `_propagate` is always invoked **on the source node**, so the source node is never the target of its own propagation — only its `dependents` are (see `Network._rebuild_dependents`, `_propagate_access_tags` for the pattern of walking `dependents`).
- Therefore the OUT → IN flip during propagation can only happen for a **dependent** node whose justifications become satisfied after some antecedent/outlist change.
- For the "manual retraction lock" to hold, `_propagate` (or the `_compute_truth` it invokes on each dependent) must consult **that dependent's own** `retracted_at` (or `_retracted`) and refuse to flip it to IN.

### Why `retracted_at` alone may not be the whole story
- `retract()` sets **two** fields together — `metadata["_retracted"] = True` **and** `retracted_at = now` — and `assert_node()` clears both. So `retracted_at` is kept in sync with `_retracted` but is not the only signal the code touches.
- `retract()` on an already-OUT node still writes both flags (lines ~163–166) and skips propagation. This is the code path that "locks" an OUT node that was OUT for a non-manual reason (e.g., a derived node whose justifications were unsatisfied). So an OUT node marked manually will have `retracted_at` set, but so might a node that went OUT for structural reasons once `retract()` is called on it.
- Without seeing `_compute_truth`, we cannot tell whether it:
  - checks `node.metadata.get("_retracted")` (in which case `_retracted` is authoritative and `retracted_at` is redundant display data), or
  - checks `node.retracted_at != ""` (in which case `retracted_at` is the lock), or
  - checks neither (in which case nothing is a lock at the truth-computation level and the "lock" only holds because the source node is never re-evaluated by its own propagation).

## Evidence from `reasons/pg.py`

### Mutation entry points
- `PgApi.retract_node` (around lines ~360–400) does a `SELECT ... FOR`-style read, sets `metadata["_retracted"] = True` in Python, then either:
  - updates `retracted_at = %s, updated_at = %s` without touching `truth_value` if the node was already `OUT` (match at line 381), returning `{"changed": [], "went_out": [], "went_in": []}`; or
  - updates `truth_value = 'OUT', metadata = %s, retracted_at = %s, updated_at = %s` (match at line 390), then calls `self._propagate(cur, node_id)`.
- `PgApi.assert_node` (around lines ~400–430) pops `_retracted`, updates `truth_value = 'IN', metadata = %s, retracted_at = NULL, updated_at = %s` (match at line 425), then calls `_propagate`.
- `_propagate` is also called from `add_justification`, `what_if_retract`, and `what_if_assert`.

### The `what_if_*` behaviour is a behavioural clue
`PgApi.what_if_retract` and `what_if_assert` in the read range deliberately:
- only toggle `truth_value` (`UPDATE rms_nodes SET truth_value = 'OUT'` / `'IN'`) — they do **not** set `metadata["_retracted"]` and do **not** set `retracted_at` — and
- call `_propagate` inside a transaction that is always rolled back (`finally: self.conn.rollback()`).

This is important for the "lock" question: a what-if retraction of node X is meant to simulate a real retraction. If `_propagate`/`_compute_truth` were to consult `retracted_at`/`_retracted` on the **source**, the what-if would diverge from real behaviour because the source's flags are never written. Since the code uses the same `_propagate` for both, that strongly suggests the flip decision at propagation time is a **pure function of the current `truth_value`s of antecedents/outlists and the dependent's own `retracted_at`/`_retracted`** — but the observations do not show the body of `_propagate` in `pg.py`, so we cannot confirm which of the two signals (or both) it checks.

## What would actually confirm "`retracted_at` alone is a sufficient lock"

The following are missing from the observations and should be read next:

1. `Network._propagate` and `Network._compute_truth` in `reasons/network.py` (lines ~800–1002). Look for a check like `if node.retracted_at: continue` or `if node.metadata.get("_retracted"): return "OUT"`.
2. `PgApi._propagate` and its truth helper in `reasons/pg.py`. Grep for `_retracted` and `retracted_at` inside `pg.py` beyond line 800 — the current `retracted_at` match list shows no hits between line 1377 and 2359 (line 2359 is in a timestamp-formatting loop), so the propagation code either does not reference `retracted_at` at all, or reads it indirectly via the DB row.
3. Any test covering "retracted node stays OUT when its justifications become satisfied again."
4. The `retract()` → `assert_node()` round-trip on the *same* node to verify `retracted_at` is set then cleared, and that the node is only flipped by the explicit call.

Until those are read, the safest statement is: **`retracted_at` is set/cleared in lock-step with `metadata["_retracted"]`, but nothing in the observed lines shows that propagation consults either field; the observed call sites always propagate only to dependents of the mutated source, so the source's retracted status is never tested by its own propagation.** That is consistent with — but not proof of — `retracted_at` being a sufficient lock at the dependent recomputation step.

## Topics to Explore

- [function] `reasons/network.py:_propagate` — The actual OUT → IN flip decision for dependents; must be read to see which signal (if any) `_propagate` consults before flipping a node.
- [function] `reasons/network.py:_compute_truth` — The truth-value recomputation for a single node; if any lock exists, it is almost certainly enforced here.
- [function] `reasons/pg.py:_propagate` — The PostgreSQL analogue; compare its use of `retracted_at`/`_retracted` against the in-memory version to check they are consistent.
- [general] `_retracted-vs-retracted_at-consistency` — Search `reasons/*.py` for writes to `metadata["_retracted"]` and `retracted_at` to enumerate every point where the two could drift out of sync.
- [general] `what-if-vs-real-propagation` — Compare `PgApi.what_if_retract` (lines ~440–480) against `PgApi.retract_node` to see whether the simulation's omission of `retracted_at`/`_retracted` writes produces the same cascade as a real retraction.

## Beliefs

- `retract-writes-two-lock-signals` — `Network.retract` (reasons/network.py:~160–170) and `PgApi.retract_node` (reasons/pg.py:~380–390) set both `metadata["_retracted"] = True` and `retracted_at`, so `retracted_at` is not the only lock-related field they touch.
- `assert-clears-two-lock-signals` — `Network.assert_node` (reasons/network.py:~195) and `PgApi.assert_node` (reasons/pg.py:~425) clear both `_retracted` and `retracted_at` before invoking `_propagate`.
- `retract-locks-already-out-nodes` — `Network.retract` (reasons/network.py:~163–166) sets `_retracted` and `retracted_at` even when the node is already `OUT`, then returns without propagating.
- `propagation-targets-dependents-not-source` — both `retract`/`assert` call `_propagate(source_id)` on the mutated node, so the OUT → IN flip during cascade can only affect dependents, never the source node itself.
- `what-if-does-not-write-lock-fields` — `PgApi.what_if_retract` / `what_if_assert` (reasons/pg.py, read range) toggle only `truth_value` and call `_propagate` inside a rollback transaction, without writing `retracted_at` or `_retracted` — so their fidelity depends on what `_propagate` consults.
