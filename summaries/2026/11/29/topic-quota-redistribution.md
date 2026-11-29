---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: Decide whether unused per-agent quota should be redistributed to other agents to fill `budget`.

## Current behavior

The derive budget path is in `reasons/derive.py:_build_beliefs_section`. `build_prompt(..., budget=300, ...)` passes `budget` as `max_beliefs`, and the docstring describes it as the “Maximum number of beliefs to include.”

In the `if agents:` branch:

1. Each agent gets a proportional quota:
   ```python
   agent_budget = max(5, int(max_beliefs * len(agent_beliefs) / total_all))
   ```
2. That agent is truncated/sampled to its own `agent_budget`.
3. A running total is updated with the **actual shown count**:
   ```python
   count += len(belief_ids)
   ```
4. After the agent loop, local/non-agent beliefs get:
   ```python
   remaining = max(5, max_beliefs - count)
   ```

So unused per-agent quota is **not explicitly redistributed to other agents**. There is no `unused`, `quota`, or `redistribut*` helper in the codebase; the grep for `quota|redistribut|unused` returned zero matches.

The only reclamation today is indirect: because `count` uses the actual shown count, unused agent quota can flow to the local-beliefs section through `remaining = max(5, max_beliefs - count)`. It does not flow to later agents.

There is also no hard cap in the agent loop. Because each agent gets `max(5, ...)`, a network with many small agents can show more than `max_beliefs` total agent beliefs. For example, if many agents each get the `5` floor, the loop never checks `count >= max_beliefs`. The non-agent branch does have a cap via `if count >= max_beliefs: break`, but the agent branch does not. The `reasons/compact.py:76-77` `_over_budget` guard shows the kind of hard-cap semantics that is missing here.

## Decision

I would implement redistribution of unused per-agent quota, but only as part of a hard-cap rewrite of the agent allocation loop.

Reason: `max_beliefs` is intended to be a maximum, and the derive path is trying to build a compact but useful beliefs section. If a small agent receives the `max(5, ...)` floor but has fewer than five beliefs, that reserved quota is not returned to larger agents. With no local beliefs, that budget is simply lost. With local beliefs, it is only reclaimed by the local section, not by other agents that still have beliefs to show.

However, redistribution should not be bolted on blindly. The current code can already over-allocate because of the `max(5, ...)` floor. A safe design would be two-phase:

1. Compute initial proportional quotas, capped by each agent’s available beliefs and remaining budget.
2. Track unused quota after truncation and redistribute it to agents that still have remaining beliefs, then to local beliefs, while enforcing `total_shown <= max_beliefs`.
3. Preserve the local-belief floor only when local beliefs exist and the budget allows it.

The existing tests constrain the behavior:

- `tests/test_derive_budget.py:TestMultiAgent` asserts `local_shown == max(5, budget - agent_total)` for two and three agents.
- `tests/test_derive_budget.py:TestBudgetFloor` asserts locals still get at least five when agents consume most of the budget.
- There is no test for redistributing unused agent quota among agents, and no test for the agent-only over-allocation case.

So the current code does not redistribute across agents, and I would add that behavior only together with a hard-cap and new tests. As a codebase pattern, `reasons/cluster.py:132-133` already does explicit remainder distribution with `base_per = budget // k` and `remainder = budget % k`; the agent quota logic does not use an equivalent mechanism.

## Topics to Explore

- [function] `reasons/derive.py:_build_beliefs_section` — The agent quota loop, `count` accumulation, and local `remaining` logic that would need redistribution support
- [file] `tests/test_derive_budget.py` — Existing budget tests that constrain local floor and multi-agent accumulation
- [function] `reasons/cluster.py:cluster_beliefs` — Shows explicit remainder distribution via `base_per` and `remainder` at lines 132-133
- [file] `reasons/compact.py` — Token-budgeted summary with `_over_budget` guard at lines 76-77, useful for hard-cap semantics
- [general] `agent-budget-fairness` — Whether unused quota should preserve per-agent representation or maximize total coverage

## Beliefs

- `derive-budget-is-max-beliefs` — `reasons/derive.py:_build_beliefs_section` treats `max_beliefs` as the maximum number of IN beliefs to include and receives it from `build_prompt`’s `budget`.
- `agent-quota-not-redistributed` — The agent loop computes `agent_budget` per agent but never reassigns `agent_budget - len(belief_ids)` to another agent.
- `local-remaining-absorbs-agent-leftover` — Unused agent quota indirectly benefits local beliefs through `remaining = max(5, max_beliefs - count)`.
- `agent-floor-can-overrun-budget` — The `max(5, ...)` per-agent floor can make total agent beliefs exceed `max_beliefs` because the agent loop has no `count >= max_beliefs` guard.
- `tests-cover-local-remainder-not-cross-agent-redistribution` — `tests/test_derive_budget.py` asserts local remainder and floor behavior but does not test redistribution among agents.
