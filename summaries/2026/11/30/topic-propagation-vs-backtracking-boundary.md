---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Topic: Where the retraction cascade ends and dependency-directed backtracking begins; the key conceptual seam to nail down when reading `storage.py` + `contradictions.py`.

# The seam: detection → backtracking → cascade → persistence

The single most useful framing when reading these files: **`contradictions.py` never retracts anything, and `storage.py` never decides anything.** Both live on either side of the *actual* algorithms, which live in `Network` (not shown in your observations, but exercised heavily in `tests/test_backtracking.py`).

## The three phases and where the seam lands

### 1. Detection — `contradictions.py` (produces *candidate* nogoods, no mutation)

Everything in this module is pure generation:

- `format_beliefs_for_contradiction_check` (`contradictions.py:49`) formats IN beliefs for an LLM prompt.
- `parse_contradiction_response` (`contradictions.py:70`) turns the LLM's `### NOGOOD …` blocks into dicts of `{id, claims, analysis, severity}`, discarding anything with fewer than two valid IDs.
- `detect_contradictions` (`contradictions.py:~124`) batches, calls the LLM, and returns that list.
- `detect_contradictions_semantic` (`contradictions.py:~204`) does the same over semantic clusters.

**Hard signal this is the seam:** the module's only imports are `random`, `re`, `sys`, and `llm.invoke_model` (`contradictions_imports`). It cannot import `Network`, `Storage`, or `api`. It literally has no way to mutate a belief. Its entire output is a *proposal* that something is inconsistent — a list of claims that presumably cannot all be IN.

### 2. Backtracking — backward through justifications to pick a victim

The boundary is `add_nogood`. From `tests/test_backtracking.py`:

- `trace_assumptions` walks *backward* from a node through `Justification.antecedents` to premises (`TestTraceAssumptions`, `test_backtracking.py`).
- `find_culprits` collects the premises behind the conflicting nodes and sorts them so the one with **fewest dependents** comes first (`test_sorted_by_dependents`), minimizing downstream disruption.
- `_entrenchment` scores premises vs. derived, sourced vs. unsourced, OBSERVATION vs. DERIVED (`TestEntrenchment`), so evidence survives and speculation dies.
- `add_nogood` records a `"backtrack"` log entry containing the `"culprit"` (`test_backtracking_logs_culprit`) and returns `backtracked_to` via the API (`test_nogood_reports_backtrack`).
- Crucially, if any node in the nogood is **already OUT**, `add_nogood` returns `[]` and logs no backtrack (`test_inactive_nogood_no_backtracking`). **Dependency-directed backtracking only begins when every claim in the nogood is currently IN.**

**This is the seam:** backtracking is the *decision* — which premise to give up — and it happens entirely before any truth value changes.

### 3. Cascade — forward through the `dependents` reverse index

Once `add_nogood` picks a victim, it calls `retract(victim)`. `retract` walks *forward* through the reverse index (`node.dependents`), flipping dependent nodes to OUT.

Evidence from tests:

- `test_cascade_from_retracted_premise`: A → B → C, with unrelated D. `nogood([C, D])` retracts **D** (D has 0 dependents, A has 1), so C and B stay IN. Backtracking chose D; the cascade therefore has nothing to do.
- `test_shared_premise_resolves_both`: A → B and A → C. `nogood([B, C])` retracts **A** — the only premise — and the cascade carries B and C to OUT.
- `test_retracts_premise_not_derived`: A → C, unrelated B. `nogood([B, C])` retracts B (cheaper), C stays IN because A still supports it.

So the **cascade ends** when the forward `dependents` walk reaches nodes that are either already OUT or no longer have a *supported* justification — i.e., a fixpoint where no IN node has all its antecedents OUT. The cascade does **not** contain any notion of a conflict; it just propagates the truth value.

### 4. Persistence — `storage.py` is the *record* of the outcome, not part of the algorithm

The docstring states the intent directly (`storage.py:1–3`): *"ACID transactions ensure propagation cascades are atomic."* But read the schema:

- The `nodes` table stores `truth_value`, `supporting_justification`, `retracted_at` — fields already finalized by `retract`.
- There is **no `dependents` table**. The reverse index is derived data.
- `load()` calls `network._rebuild_dependents()` (`storage.py`, in `load`, ~line 330) with the comment "canonical method" to reconstruct `dependents` from `justifications` rows.

So `storage.py` *cannot* perform cascade or backtracking — it deliberately does not even store the graph topology. `save()` wraps the entire snapshot/rewrite in a single `with self.conn:` block (near `storage.py:144`). That transaction guarantees *if the Network has finished* resolving a contradiction, its whole post-cascade state lands atomically; on crash, `load` sees the pre-cascade state. It's an atomicity boundary, not a logical boundary.

## The seam, in one sentence

> `contradictions.py` **produces** a nogood; `Network.add_nogood` **backtracks** (backward through `Justification.antecedents` via `find_culprits`/`_entrenchment`) to select a victim; `Network.retract` **cascades** (forward through `node.dependents`) to propagate OUT; `Storage.save` merely **records** the resulting `truth_value`/`retracted_at` in one transaction.

The seam is exactly the call boundary `add_nogood → retract`: **before it, search backwards and pick a premise; after it, propagate forwards and stop at a fixpoint.** Any moment you find yourself unsure whether a piece of code is "backtracking" or "cascading," ask: *does it read `justifications.antecedents` (backtracking) or write `dependents` (cascading)?*

## What the observations do NOT cover

You should flag these as gaps before drawing conclusions about the exact algorithm:

- `reasons/network.py` source is **not** in the observations. The methods `retract`, `add_nogood`, `trace_assumptions`, `find_culprits`, `_entrenchment`, `_rebuild_dependents` are only inferred from tests.
- The precise **termination condition** of the cascade (worklist vs. DFS vs. topological re-propagation) is not visible.
- Whether the system **re-checks other active nogoods** after a cascade reveals a new contradiction — classic TMS behavior — is not demonstrated by any test. Only one nogood is applied at a time in these tests.
- `reasons/api.py` (`api.detect_contradictions`, `api.add_nogood`, `api.apply_contradiction_plan`) is only exercised, never shown — that's where the `contradictions.py → add_nogood` bridge actually lives (per `test_auto_apply_calls_add_nogood` and `test_apply_contradiction_plan`).
- Behavior of a derived node with **multiple justifications** (only one support failing) is not covered — the `supporting_justification` column hints it exists, but no test pins it down.

## Topics to Explore

- [file] `reasons/network.py` — Contains the real implementations of `retract`, `add_nogood`, `trace_assumptions`, `find_culprits`, `_entrenchment`, and `_rebuild_dependents`; the seam lives here, not in `storage.py` or `contradictions.py`.
- [function] `reasons/network.py:add_nogood` — The pivotal function: calls `find_culprits`, selects a victim via entrenchment, then invokes `retract` so the cascade can run.
- [function] `reasons/network.py:retract` — How the forward `dependents` walk terminates, and whether it re-triggers active nogood checks.
- [function] `reasons/api.py:add_nogood` — The bridge that `contradictions.py` proposals cross to reach `Network.add_nogood` (see `test_nogood_reports_backtrack`, `test_auto_apply_calls_add_nogood`).
- [general] `tms-multi-justification-semantics` — Whether a derived node with multiple justifications survives when only one support is retracted (hinted at by `supporting_justification`, untested in the observations).

## Beliefs

- `contradictions-py-produces-nogood-proposals` — `detect_contradictions` returns `{id, claims, analysis, severity}` dicts and never mutates a network; its only imports are `random`, `re`, `sys`, and `llm.invoke_model`.
- `contradictions-py-cannot-retract-beliefs` — The module has no `Network`, `Storage`, or `api` import, so it is architecturally incapable of triggering a cascade or backtracking.
- `add-nogood-requires-find-culprits` — `add_nogood` invokes backward-tracing (`trace_assumptions` / `find_culprits`) to choose a premise *before* any truth value flips.
- `inactive-nogood-prevents-backtracking` — If any node in a nogood is already OUT, `add_nogood` returns `[]` and logs no `"backtrack"` action (`test_backtracking.py:test_inactive_nogood_no_backtracking`).
- `storage-does-not-store-dependents` — `load()` reconstructs the reverse index via `network._rebuild_dependents()` from `justifications`; no `dependents` table exists in the schema.
- `save-wraps-all-writes-in-single-transaction` — `Storage.save` executes every insert/delete inside one `with self.conn:` block, so a cascade's post-state is committed all-or-nothing.
- `retract-cascades-through-dependents-index` — `test_shared_premise_resolves_both` shows retracting a shared premise A cascades B and C to OUT through the `dependents` reverse index.
