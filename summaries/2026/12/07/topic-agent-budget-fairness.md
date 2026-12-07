---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: Whether unused quota should preserve per-agent representation or maximize total coverage

Based on the observed budget logic, the intended behavior is to **maximize total coverage, with minimum representation floors**, not to preserve unused quota as empty per-agent slots.

In `reasons/derive.py:_build_beliefs_section`, the budget is split into proportional agent targets. The tests in `tests/test_derive_budget.py` show that the running `count` is incremented by the number of agent beliefs **actually selected**, not by the nominal per-agent quota. Then local beliefs get:

```python
remaining = max(5, max_beliefs - count)
```

So if an agent has fewer beliefs than its nominal share, the unused slots are not held open for that agent; they become available to local beliefs. The only representation guarantee is a floor: agent budgets use `max(5, ...)`, and local beliefs also get `max(5, ...)`.

Evidence from the tests:

- `tests/test_derive_budget.py:TestMultiAgent.test_two_agents_accumulate_correctly` uses two agents with 4 beliefs each and 30 local beliefs, with `max_beliefs=20`. Each agent’s proportional floor is 5, but only 4 exist. The expected local count is `max(5, 20 - 8) = 12`, not `max(5, 20 - 10) = 10`. That means unused agent quota is not reserved.
- `tests/test_derive_budget.py:TestMultiAgent.test_three_agents_budget_sums` uses 3 agents with 3 beliefs each and 30 locals, with `max_beliefs=30`. The expected local count is `max(5, 30 - 9) = 21`. If per-agent quota of 5 each were preserved, locals would only get 15. So actual coverage wins.
- `tests/test_derive_budget.py:TestBudgetFloor.test_floor_of_five_when_agents_exceed_budget` shows the local floor still applies: 50 agent beliefs and 10 locals with `max_beliefs=20` gives `agent_budget=18` and `remaining=5`. So the code does not absolutely maximize agent coverage; it preserves a minimum local representation.
- `tests/test_derive_budget.py` documents the prior bug: `count += len(belief_ids)` was inside the per-belief loop, inflating `count` to N² instead of N. That starved local beliefs. The fix reinforces that `remaining` must be based on actual selected beliefs, not inflated allocation.
- Searches for `unused` and `per[_-]?agent|agent.*quota|quota.*agent` return 0 matches, so there is no explicit “unused quota” abstraction. The `quota` search mostly hits quotation-checking code in `reasons/check_quotes.py` and `reasons/api.py`, unrelated to derive budgeting.

Caveat: the provided `reasons/derive.py` excerpt only covers lines 1–250 and ends inside the cluster branch. The exact non-cluster per-agent loop is not fully visible, so we cannot confirm whether unused quota from one agent can be reallocated to another agent before local beliefs. The tests only prove that actual selected agent count reduces the local remainder. Also, in the cluster/intra-cluster branch, `selected_ids` is chosen by clustering across all `in_nodes` before grouping by agent, so per-agent quota may not be enforced there at all.

## Topics to Explore

- [file] `reasons/derive.py` — Read past line 250 to inspect the non-cluster per-agent loop and confirm whether unused agent quota can flow to other agents.
- [function] `reasons/derive.py:_build_beliefs_section` — Trace `agent_budget`, `count`, and `remaining` across cluster and non-cluster paths.
- [file] `tests/test_derive_budget.py` — The tests encode the intended quota semantics; add a case with one undersubscribed agent and one oversubscribed agent.
- [general] `derive-cluster-budget-semantics` — Clustering selects IDs globally before grouping by agent, so per-agent quotas may not apply in that path.
- [general] `prompt-budget-vs-representation` — Decide whether `max_beliefs` is a coverage budget or a minimum representation guarantee.

## Beliefs

- `derive-budget-uses-actual-agent-selections` — The remaining local budget is based on the number of agent beliefs actually selected, not the nominal per-agent quota.
- `derive-unused-agent-quota-goes-to-local-beliefs` — When an agent has fewer beliefs than its proportional target, the unused slots are available to local beliefs.
- `derive-local-belief-floor-is-five` — Local beliefs receive at least 5 slots even when agents already meet or exceed the nominal `max_beliefs`.
- `derive-agent-budget-floor-is-five` — Per-agent budget is at least 5 before capping at the agent’s available belief count.
- `derive-budget-count-bug-was-quadratic` — The historical bug inflated the agent `count` to N², which starved local beliefs by making `remaining` too small.
