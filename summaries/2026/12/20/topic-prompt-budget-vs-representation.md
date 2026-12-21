---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Decide whether `max_beliefs` is a coverage budget or a minimum representation guarantee.

# `max_beliefs` is a coverage budget — with a small, hard-coded representation floor grafted on

**Verdict:** `max_beliefs` is a **coverage budget**: a (soft) ceiling on how many beliefs get included, spent in ways that maximize coverage — proportional allocation across agents, cluster-stratified sampling. It is **not** a minimum representation guarantee. The one wrinkle is that the implementation embeds a limited representation floor — every agent section and the local-beliefs section get at least 5 slots via `max(5, ...)` — and when floor and budget conflict, **the floor wins**, so output can legitimately exceed `max_beliefs`.

## 1. The code consistently names it a budget

- The docstring says so explicitly: `max_beliefs: Maximum number of beliefs to include (budget)` (`reasons/derive.py:192`).
- The caller passes a variable literally named `budget`: `nodes, derived, agents, max_beliefs=budget` (`reasons/derive.py:531`).
- Both downstream consumers take it as a `budget` parameter with cap semantics: `cluster_beliefs(beliefs, budget, ...)` documented as `budget: max beliefs to select` (`reasons/cluster.py:90, 96`), and `cluster_beliefs_intra(beliefs, budget, ...)` (`reasons/cluster.py:150`).
- The test file is `tests/test_derive_budget.py` and its header frames the whole contract as "budget calculation (issue #23)".
- The grep for `min_beliefs|budget|coverage|representative|guarantee` surfaced zero `min_beliefs` matches — there is no minimum-counterpart parameter anywhere.

## 2. The arithmetic is budget arithmetic

Every operation on `max_beliefs` is allocation/spend logic, not guarantee logic:

- **Proportional split:** `agent_budget = max(5, int(max_beliefs * len(agent_beliefs) / total_all))` (`reasons/derive.py:283`) — each agent gets its share of the pot.
- **Remainder to locals:** `remaining = max(5, max_beliefs - count)` (`reasons/derive.py:303`) — locals get what's left after agents spend.
- **Spend-and-stop:** `if count >= max_beliefs:` (`reasons/derive.py:339, 343`) — iteration halts once the budget is consumed; beliefs after that point are simply dropped.
- **Sample down to the cap:** `_sample_beliefs(all_items, max_beliefs, rng)` (`reasons/derive.py:325`).
- **Cluster-stratified spend:** `base_per = budget // k; remainder = budget % k` (`reasons/cluster.py:132–133`), per-cluster caps via `min(...)`, and in intra-round mode `alloc = min(budget, len(members))` (`reasons/cluster.py:193`). The budget even constrains cluster count: `max_k=min(budget // 3, 20)` (`reasons/cluster.py:120, 176`).

## 3. Under-budget behavior proves it's a ceiling, not a quota

`cluster_beliefs` and `cluster_beliefs_intra` both short-circuit: `if len(beliefs) <= budget: return list(beliefs.keys())` (`reasons/cluster.py:108, 163`). When there's nothing to trim, everything is included — no forced reduction, no enforced per-group minimums. Topical coverage is pursued *statistically* (cross-cluster sampling in `cluster_beliefs`; per-round cluster rotation via `round_num % k` in `cluster_beliefs_intra`) — best-effort coverage over rounds, not a per-call guarantee. A representation-guarantee design would instead assert things like "every agent appears at least once regardless of size"; no such contract exists.

## 4. The wrinkle: hard-coded floors of 5

The two `max(5, ...)` clauses are the *only* representation guarantee in the system:

- Per-agent floor: `agent_budget = max(5, ...)` (`reasons/derive.py:283`)
- Locals floor: `remaining = max(5, max_beliefs - count)` (`reasons/derive.py:303`)

`TestBudgetFloor` codifies this: "Even when agents consume the entire budget, locals get at least 5" (`test_floor_of_five_when_agents_exceed_budget`), and `test_floor_applies_with_large_agent_set` asserts exactly 5 locals shown with 200 agent beliefs at budget 20 (agent_budget = 19, remaining = 5).

**The decisive detail:** the floors are hard; the budget is soft. In `test_floor_applies_with_large_agent_set`, total shown = 19 + 5 = **24 > 20**. So `_build_beliefs_section` can emit more beliefs than `max_beliefs`, and the tests treat that as correct. If `max_beliefs` were a guarantee-style bound, this would be a bug. (Historical note from the test header: the issue #23 bug made `count` quadratic, which starved locals *to the floor* — the floor's existence is why the bug manifested as "locals stuck at 5" rather than "locals absent".)

## 5. Resolution rule

- Budget vs. available beliefs → **budget wins**: excess beliefs are dropped or sampled away.
- Budget vs. the 5-item floors → **floors win**: total output can exceed `max_beliefs`.

Primary semantic: coverage budget. Subordinate exception: per-section minimum of 5.

## What the observations don't show

- The full body of `_build_beliefs_section` — we have individual lines, not control flow. Whether the floor at line 283 applies *per agent* (in which case many small agents could collectively blow far past the budget; no test covers >3 agents) is inferred, not verified.
- `_sample_beliefs`' implementation, and how `sample=True` (line 325) interacts with the early exits at lines 339/343.
- The caller at `reasons/derive.py:531`: where `budget` originates (CLI flag? config? the default of 300 at line 184?) and whether it interacts with the *separate* token budget in `reasons/compact.py` (`budget: int = 500`).
- Test docstrings drift slightly from fixtures (e.g., `test_floor_of_five_when_agents_exceed_budget` says "3 locals" but builds 10; its quoted `agent_budget=18` doesn't match the fixture's arithmetic, which gives 16). Read the assertions, not the prose, as spec.

## Topics to Explore

- [function] `reasons/derive.py:_build_beliefs_section` — Read the full body (~lines 184–350) to see how `count` accumulates per agent post-fix, and how the `sample=True` path (line 325) interacts with the `count >= max_beliefs` early exits (lines 339, 343).
- [general] `budget-origination` — Trace where the `budget` value passed at `reasons/derive.py:531` comes from (CLI flag, config, or the 300 default), and whether the beliefs budget coexists with or feeds into the token budget in `reasons/compact.py`.
- [function] `reasons/cluster.py:cluster_beliefs_intra` — The round-robin cluster focus (`round_num % k`) shows coverage being pursued across rounds rather than guaranteed per call; contrast with `cluster_beliefs`' per-call stratified spend.
- [file] `tests/test_derive_budget.py` — Encodes the exact budget contract in assertions (`local_shown == max(5, budget - agent_total)`); useful both as spec and as an example of docstring/fixture drift.
- [general] `issue-23-regression` — The history of the quadratic-count bug that starved locals to the floor of 5; understanding it explains why the floor exists and why it masked the bug's severity.

## Beliefs

- `agent-allocation-has-floor-of-five` — Each agent's belief allocation is `max(5, int(max_beliefs * len(agent_beliefs) / total_all))` (`reasons/derive.py:283`), so every agent section is budgeted at least 5 slots.
- `local-allocation-has-floor-of-five` — Local beliefs receive `max(5, max_beliefs - count)` (`reasons/derive.py:303`), guaranteeing at least 5 local slots even when agents consume the full budget.
- `representation-floors-cause-budget-overflow` — When the 5-item floors bind, `_build_beliefs_section` emits more beliefs than `max_beliefs` (e.g., 19 agent + 5 local = 24 at budget 20), making `max_beliefs` a soft ceiling rather than a hard cap.
- `cluster-beliefs-returns-all-under-budget` — `cluster_beliefs` returns every belief unchanged when `len(beliefs) <= budget` (`reasons/cluster.py:108`), confirming the budget is a selection cap, not a quota or per-group guarantee.
- `max-beliefs-lacks-minimum-counterpart` — No `min_beliefs` parameter exists in the codebase; the only minimum-representation mechanism is the hard-coded `max(5, ...)` floors inside `_build_beliefs_section`.
