---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: Understand how the `agent_budget` floor and the `remaining` local-budget floor interact when agents exceed the total budget.

# How the `agent_budget` floor and the `remaining` floor interact

Both floors live in `_build_beliefs_section` in `reasons/derive.py` (`reasons_lib/derive.py` is a pure re-export via `from reasons.derive import *`, so all behavior lives in one place). The function allocates a soft belief budget across a prompt section in **two sequential phases**:

**Phase 1 — per-agent allocation (lines 283–292):**

```python
agent_budget = max(5, int(max_beliefs * len(agent_beliefs) / total_all))   # line 283
# fallback branch:
agent_budget = max_beliefs                                                 # line 285
belief_ids = _sample_beliefs(belief_ids, agent_budget, rng)                # line 289
belief_ids = belief_ids[:agent_budget]                                     # line 292
```

Each agent receives a share of `max_beliefs` proportional to its belief count over `total_all` (all agent + local beliefs), **floored at 5**. Line 285 is the degenerate branch (no proportional split possible — e.g., nothing to share with), where the agent gets the entire budget.

**Phase 2 — local allocation (lines 303–309):**

```python
remaining = max(5, max_beliefs - count)                     # line 303
local_ids = _sample_beliefs(local_ids, remaining, rng)      # line 306
local_ids = local_ids[:remaining]                           # line 309
```

Locals get "whatever the agents left," **floored at 5**.

## The key mechanical detail: `count` accumulates what was *shown*, not what was *budgeted*

`count` sums the beliefs actually rendered per agent — i.e., `min(len(agent_beliefs), agent_budget)` — after truncation. `test_two_agents_accumulate_correctly` pins this down: two agents with 4 beliefs each get a budget of 5 but show only 4, and locals receive `max(5, 20 − 8) = 12`, not `20 − 10 = 10`. This matters because an agent holding fewer beliefs than its budget "returns" the surplus to locals.

## The three regimes, worked from the tests

| Test (line) | agent / local beliefs | budget | per-agent budget | count | remaining | local shown | total |
|---|---|---|---|---|---|---|---|
| `test_six_beliefs_one_agent` (:68) | 6 / 20 | 20 | 5 *(agent floor: prop was 4)* | 5 | 15 | 15 | **20** |
| `test_two_agents_accumulate_correctly` | 4+4 / 30 | 20 | 5 each *(floor: prop was 2)* | 8 | 12 | 12 | **20** |
| `test_floor_of_five_when_agents_exceed_budget` (:139) | 50 / 10 | 20 | 16 | 16 | 5 *(local floor)* | 5 | **21** |
| `test_floor_applies_with_large_agent_set` (:154) | 200 / 10 | 20 | 19 | 19 | 5 *(local floor)* | 5 | **24** |

This exposes the interaction precisely:

1. **Agent floor binds alone → still within budget.** In the first two rows, proportional shares (4 and 2) were below 5, so the agent floor inflated them. But `remaining = max_beliefs − count` *absorbs* the inflation, and the total lands exactly on `max_beliefs`. `remaining` is the **only mechanism that reconciles agent floors with the global budget**.

2. **Local floor binds → the budget is exceeded.** Once `count > max_beliefs − 5`, the arithmetic `max_beliefs − count` drops to ≤ 5 (or negative), the floor takes over, and locals get **exactly 5**. Nothing compensates: `test_floor_applies_with_large_agent_set` produces 19 agent beliefs + 5 local beliefs = **24 shown against a budget of 20**. The overshoot is `count + 5 − max_beliefs`.

So `max_beliefs` is a **soft target, not a cap**. The two floors are independent, local guarantees — each agent ≥ 5 slots, locals ≥ 5 slots — and neither consults the global total. When the guarantees conflict with the cap, **minimum representation wins**: the local floor would rather break the budget than let locals starve. The floors never "negotiate"; `remaining` is computed blindly after the fact from `count`.

## Why the floors exist: issue #23

The test module docstring explains the history: the original bug had `count += len(belief_ids)` **inside the per-belief loop**, inflating `count` to N². Even a modest agent set blew the budget, so `remaining` was floored on nearly every call — locals were "starved to floor" (line 70: with the bug, `count = 25`, `remaining = max(5, 20−25) = 5`). The fix made `count` linear, so the local floor now binds only under *genuine* budget pressure. It was a starvation guard that used to do all the work; now it's a last-resort guarantee.

## The asymmetry worth noticing

The agent floor applies **per agent**; the local floor is a **single global 5**. With *k* agents each holding ≥ 5 beliefs and small proportional shares, `count` reaches at least 5*k* regardless of `max_beliefs` — agent representation is protected multiplicatively, local representation only additively. No current test exercises this multi-agent overshoot (the multi-agent tests use small agents that show all their beliefs, so `count` stays small).

## One stale docstring

`test_floor_of_five_when_agents_exceed_budget` says "50 agent beliefs, **3** locals" and computes `agent_budget = max(5, int(20*50/53)) = 18`, but the test body creates **10** locals (`range(10)`). The real arithmetic is `max(5, int(20*50/60)) = 16`, `remaining = max(5, 20−16) = 5` — the floor still kicks in and the weak `>= 5` assertion passes, but the docstring describes a different scenario than the code runs. Its sister test has consistent numbers and asserts `== 5` exactly.

## What I'm inferring vs. confirmed

The test arithmetic pins down the allocation formula exactly, but the grep only captured individual lines — I have **not** seen the full function body. Inferred (not confirmed): the loop structure, the exact `count +=` placement (post-fix), the definition of `total_all`, and the branch condition guarding line 285. The sample-vs-slice branches (289/292, 306/309) suggest random sampling when downsizing and a harmless slice otherwise. The test helper's docstring also notes the function attributes nodes to agents by **`startswith` matching on node IDs** (`agent:belief`), which is how the agent/local split is derived.

## Topics to Explore

- [function] `reasons/derive.py:_build_beliefs_section` — Read the full function body (the grep only captured lines 283–309) to confirm the loop structure, the post-fix placement of `count +=`, and the branch condition guarding the `agent_budget = max_beliefs` fallback at line 285.
- [function] `reasons/derive.py:_sample_beliefs` — The truncation primitive shared by both floors; confirm whether it samples uniformly without replacement and how `rng` seeding affects prompt reproducibility.
- [file] `tests/test_derive_budget.py` — Only the first 200 of 282 lines were read; the remaining tests (lines 200–282) likely cover additional floor and edge-case behavior.
- [general] `multi-agent-floor-overshoot` — No test exercises many agents each hitting the per-agent 5-floor, where `count = 5k` can exceed `max_beliefs` outright; worth probing whether that unbounded agent-side growth is intended.
- [general] `issue-23-regression-history` — The fix history for the quadratic `count` bug; reviewing the diff shows exactly what moved out of the per-belief loop and why the local floor used to bind on nearly every call.

## Beliefs

- `agent-budget-has-min-five-floor` — Each agent is allocated at least 5 belief slots via `agent_budget = max(5, int(max_beliefs * len(agent_beliefs) / total_all))` at `reasons/derive.py:283`.
- `remaining-has-min-five-floor` — The local-beliefs budget is `remaining = max(5, max_beliefs - count)` at `reasons/derive.py:303`, so locals always receive at least 5 slots when that many local beliefs exist.
- `count-accumulates-shown-not-budgeted` — `count` sums the beliefs actually rendered per agent (`min(holdings, budget)`), not the per-agent budgets; `test_two_agents_accumulate_correctly` expects 12 locals (20−8), not 10 (20−10).
- `local-floor-causes-budget-overshoot` — When agents show more than `max_beliefs − 5` beliefs, the local floor pushes total shown past `max_beliefs` (19 agent + 5 local = 24 against a budget of 20 in `test_floor_applies_with_large_agent_set`), making `max_beliefs` a soft target rather than a cap.
- `agent-floor-scales-with-agent-count` — The agent floor applies per agent (≥5 each) while the local floor is a single global 5, so with *k* agents holding ≥5 beliefs each, `count` grows to at least 5*k* independent of `max_beliefs`.
