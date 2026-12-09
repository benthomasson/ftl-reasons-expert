---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: Whether `add_nogood` with an outlist-gated derived node in the nogood still resolves to premises correctly (uncovered by current tests).

Based on the observations, the answer is **not determinable**: the code path that would answer it is not included, and the current tests do not exercise this combination.

### What is known

- `add_nogood` has an API entry point at `reasons/api.py:1831`.
- The API path calls either PostgreSQL dispatch at `reasons/api.py:1838` or the in-memory network method at `reasons/api.py:1850`: `changed = net.add_nogood(node_ids)`.
- The network-level implementation starts at `reasons/network.py:380`: `def add_nogood(self, node_ids: list[str]) -> list[str]:`
- Tests already cover that `add_nogood` is supposed to backtrack to **premises**, not arbitrary derived nodes:
  - `tests/test_backtracking.py:144` says: “add_nogood uses backtracking to retract a premise, not an arbitrary node.”
  - `tests/test_backtracking.py:102-116` and `tests/test_backtracking.py:299-300` assert that culprits resolve to premise IDs such as `a` and `b`.
- Outlist semantics are well tested in `tests/test_outlist.py`, including:
  - outlist-gated nodes going `OUT` when an outlist node goes `IN`
  - cascading through dependent derived nodes
  - persistence of `Justification.outlist`
- However, `tests/test_outlist.py` does **not** call `add_nogood` at all.
- `tests/test_nogood_id.py` covers only nogood ID generation and persistence, not premise resolution through outlist-gated justifications.
- Outlist-gated derived conclusions are described in `reasons/derive.py:34-35` and `reasons/derive.py:80`: they are justified by antecedents unless certain outlist nodes are `IN`.

### Why the question remains open

The key unresolved question is how `reasons/network.py:add_nogood` resolves a contradictory derived node back to retractable premises. In particular, we would need to know:

1. Does the resolver traverse only `Justification.antecedents`?
2. Does it ever inspect `Justification.outlist` during premise resolution?
3. What happens for an outlist-gated derived node whose justification has antecedents, e.g. `X from A unless Y`?
4. What happens for an outlist-only node with no antecedents, e.g. the kind created at `reasons/api.py` when `unless` is supplied without `sl`:
   ```python
   Justification(type="SL", antecedents=[], outlist=outlist, label=label)
   ```
   or the agent-inactive pattern at `reasons/import_agent.py:62` / `reasons/import_agent.py:232`.

The typical case is probably safe **if** the resolver walks the supporting justification’s antecedents: for `X from A unless Y`, when `X` is `IN`, `Y` must be `OUT`, so `A` is the positive premise chain to retract. But that is an inference from outlist semantics, not something confirmed by the provided source.

The edge case is an outlist-only node with no antecedents. Such a node has no positive premise chain to resolve to, so premise-resolution behavior is unclear from the observations.

### Missing evidence

The observations do not include the body of:

- `reasons/network.py:380` `add_nogood`
- the premise-resolution helper around `reasons/network.py:334`, whose docstring is “Find premises that could be retracted to resolve a contradiction”
- `reasons/api.py:1831-1850` beyond the dispatch/call lines

Without those, we cannot confirm whether `add_nogood` correctly resolves an outlist-gated derived node in a nogood to premises.

**Bottom line:** the scenario is plausible and may work if the resolver follows `antecedents`, but it is **uncovered by current tests** and **not provable from the provided observations**. This should be verified directly in `Network.add_nogood` and its premise-resolution traversal, then covered by a new test using a node like `X from A unless Y`.

## Topics to Explore

- [function] `reasons/network.py:add_nogood` — Inspect the full backtracking resolver and whether it traverses `Justification.antecedents`, `outlist`, or both.
- [file] `reasons/network.py` — The premise-resolution logic around line 334 is central to whether outlist-gated derived nodes backtrack to retractable premises.
- [file] `tests/test_backtracking.py` — Existing `add_nogood` tests show expected premise resolution but do not include outlist-gated nodes.
- [file] `tests/test_outlist.py` — Covers outlist cascading and persistence, but has no `add_nogood` coverage; this is the obvious place to add the missing combination test.
- [general] `outlist-only-justification-resolution` — Explore what happens when a node has `antecedents=[]` and only an `outlist`, since there may be no premise to retract.

## Beliefs

- `add-nogood-delegates-to-network` — `api.add_nogood` calls `net.add_nogood(node_ids)` for the SQLite backend at `reasons/api.py:1850`.
- `add-nogood-tests-expect-premise-retraction` — `tests/test_backtracking.py` asserts that `add_nogood` culprits are premise IDs, e.g. around lines 102-116 and 299-300.
- `outlist-tests-do-not-call-add-nogood` — `tests/test_outlist.py` covers outlist semantics but contains no `add_nogood` usage.
- `outlist-only-justifications-have-empty-antecedents` — The `unless`-without-`sl` path in `add_node` creates `Justification(type="SL", antecedents=[], outlist=outlist)`.
- `outlist-gated-premise-resolution-is-unverified` — The provided observations do not include the body of `Network.add_nogood` or its premise resolver, so correct resolution for outlist-gated derived nodes cannot be confirmed.
