---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Topic: Reconstruct the exact `agent_budget` formula from the examples `int(20*50/53)` and `int(20*200/210)` to confirm whether it is `int(max_beliefs * agent_count / (agent_count + local_count))` or something else.

## Reconstructing `agent_budget`

The exact source line is:

```python
agent_budget = max(5, int(max_beliefs * len(agent_beliefs) / total_all))
```

at `reasons/derive.py:283`. So the formula is **not** just:

```python
int(max_beliefs * agent_count / (agent_count + local_count))
```

It is that proportional split **wrapped in a floor of 5**:

```python
agent_budget = max(
    5,
    int(max_beliefs * len(agent_beliefs) / total_all)
)
```

There is also a fallback at `reasons/derive.py:285`:

```python
agent_budget = max_beliefs
```

which is used when there are no agent beliefs to allocate proportionally.

### What `len(agent_beliefs)` means

The examples confirm that `len(agent_beliefs)` is the **total number of agent belief IDs**, not the number of agents. For example:

- `int(20*50/53)` corresponds to 50 agent beliefs and 3 local beliefs: `50 + 3 = 53`.
- `int(20*200/210)` corresponds to 200 agent beliefs and 10 local beliefs: `200 + 10 = 210`.

So the formula is effectively:

```python
agent_budget = max(5, int(max_beliefs * A / (A + L)))
```

where:

- `A = len(agent_beliefs)` = total agent belief count
- `L = local belief count`
- `A + L = total_all` in the examples

The arithmetic matches:

```python
int(20 * 50 / 53)  # 18
int(20 * 200 / 210) # 19
```

with the `max(5, ...)` floor applied afterward.

### Important caveat

The provided observations do **not** include the assignment to `total_all` itself. The examples strongly imply:

```python
total_all = len(agent_beliefs) + len(local_beliefs)
```

or some equivalent total candidate belief count. To be 100% certain, inspect the few lines immediately above `reasons/derive.py:283`.

Also, the test comment at `tests/test_derive_budget.py:139` says:

```text
50 agent beliefs, 3 locals, budget=20.
agent_budget=max(5, int(20*50/53))=18
```

but the actual test code below that comment uses 10 local beliefs:

```python
local_beliefs=[f"local-{i}" for i in range(10)]
```

That would produce a denominator of `60`, not `53`, giving `int(20*50/60) = 16`. The test still passes because the local budget floor is `5`, but the comment appears stale or inconsistent with the current fixture. The `200/210` example is internally consistent.

### Local budget formula

After `agent_budget` is used and `count` accumulates the actual shown agent beliefs, the local budget is computed at `reasons/derive.py:303` as:

```python
remaining = max(5, max_beliefs - count)
```

So there are two separate floors:

1. `agent_budget` is floored at 5.
2. `remaining` local budget is floored at 5.

## Topics to Explore

- [file] `reasons/derive.py` — Inspect lines around 270–305 to see exactly how `agent_beliefs`, `local_beliefs`, and `total_all` are constructed.
- [function] `reasons/derive.py:_build_beliefs_section` — Read the full budgeting, sampling, and truncation flow for agent and local beliefs.
- [file] `tests/test_derive_budget.py` — Reconcile the `50/53` comment with the actual `range(10)` local-belief fixture.
- [general] `budget-floor-interaction` — Understand how the `agent_budget` floor and the `remaining` local-budget floor interact when agents exceed the total budget.
- [function] `reasons/derive.py:_sample_beliefs` — See how the chosen budget is applied during sampling versus truncation.

## Beliefs

- `agent-budget-formula-location` — `agent_budget` is assigned at `reasons/derive.py:283` as `max(5, int(max_beliefs * len(agent_beliefs) / total_all))`.
- `agent-budget-uses-agent-belief-count` — `len(agent_beliefs)` is the total count of agent belief IDs, not the number of agent names.
- `agent-budget-has-floor-of-five` — The proportional calculation is wrapped in `max(5, ...)`.
- `agent-budget-falls-back-to-max-beliefs` — The `else` branch at `reasons/derive.py:285` sets `agent_budget = max_beliefs`.
- `local-budget-is-remaining-after-agent-count` — The local budget is `max(5, max_beliefs - count)` at `reasons/derive.py:303`.
