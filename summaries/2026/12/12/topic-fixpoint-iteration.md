---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: Why `N+1` is sufficient for a DAG and what happens under cycles; ties into the REASONER's monotonicity assumptions.

## Why `N+1` is sufficient for a DAG

Caveat: the observations do **not** contain a symbol named `Reasoner` (`locate_reasoner_symbol` found 0 definitions), so “REASONER” here appears to mean the reasoning/RMS subsystem rather than a concrete class. The relevant code is the depth logic in `reasons/derive.py` plus the outlist/non-monotonic comments in `reasons/__init__.py` and `reasons/network.py`.

In `reasons/derive.py`, the derive prompt explicitly says:

> “Combine existing conclusions into higher-level claims (depth N+1 from depth N)”  
> — `reasons/derive.py:44`

That is safe for a DAG because depth is a well-founded rank. `_get_depth()` in `reasons/derive.py:114` computes:

- depth `0` for non-derived nodes / premises: `reasons/derive.py:120-121`
- for a derived node, `1 + max(depth(antecedent))`: `reasons/derive.py:134-136`

A DAG has no positive-length cycle, so every derived node has a finite longest antecedent path. Inductively:

- depth `0` nodes are premises;
- depth `1` nodes depend only on depth `0`;
- ...
- depth `N+1` nodes can be justified from existing nodes of depth `≤ N`.

So one “next layer” pass is sufficient: to propose depth `N+1` conclusions, you only need the already-known depth `≤ N` beliefs. You do not need to re-derive `N+1` from itself, because in a DAG there is no legal edge from a node to a node at the same or higher topological rank.

The code uses this rank for prompt construction and display too: `_build_derived_section()` sorts by `-_get_depth(...)` and labels nodes as `depth-{depth}` (`reasons/derive.py:356-367`), and `build_prompt()` uses `max_depth` and depth filters (`reasons/derive.py:466-500`).

## What happens under cycles

`_get_depth()` has an explicit cycle guard:

```python
memo[node_id] = 0  # cycle guard
```

at `reasons/derive.py:123`, and the same pattern appears in the API path at `reasons/api.py:3820`.

That guard prevents infinite recursion, but it **does not compute a valid DAG rank**. For example, if `A` depends on `B` and `B` depends on `A`:

- starting from `A`: mark `A` as in-progress with memo `0`;
- recurse into `B`: mark `B` as in-progress with memo `0`;
- recurse back into `A`: return the guard value `0`;
- `B` becomes depth `1`;
- `A` becomes depth `2`.

Starting from `B` instead can produce different numbers. So cycles make depth traversal-order-dependent and no longer a topological/longest-path rank. The guard is a recursion safety mechanism, not a semantic cycle resolver.

The Merkle cycle test calls this out directly: `tests/test_merkle.py:193-194` says it verifies “doesn't infinite-loop on hypothetical cycle in antecedents,” and lines `200` artificially create a cycle. That is a crash-safety test, not proof that the reasoning result is correct under cycles.

## Why this ties into monotonicity assumptions

Positive support-list reasoning is monotone with respect to antecedents: if an antecedent becomes `IN`, it can only add support. `ANY` mode is implemented as multiple single-antecedent justifications in `tests/test_derive.py::test_apply_proposals_any_mode`, so adding support cannot make an `ANY` conclusion lose support.

But the outlist semantics are explicitly non-monotonic:

- `reasons/__init__.py:15`: “The outlist enables non-monotonic reasoning: ‘believe X unless Y is...’”
- `reasons/network.py:980`: “This enables non-monotonic reasoning: ‘believe X unless Y.’”
- `reasons/derive.py:34-38`: the conclusion is `OUT` while the outlist node is `IN`, and flips `IN` when the outlist node goes `OUT`.

That means adding an outlist blocker can retract a previously `IN` conclusion. It is anti-monotonic in the outlist dependency direction. So the `N+1` induction only works cleanly when the dependency relation is acyclic/stratified. If outlist dependencies form cycles, e.g. “X unless Y” and “Y unless X,” simple layer-by-layer derivation can oscillate or require a non-classical cycle semantics such as well-founded or stable-model semantics.

Important detail: `_get_depth()` only walks `antecedents`, not `outlist`:

```python
for a in j.get("antecedents", []):
```

at `reasons/derive.py:134`. So even if the positive antecedent graph is a DAG, the depth computation is **not** a stratification of non-monotonic outlist dependencies. The code can rank a node cleanly while its outlist relationships are still cyclic or order-sensitive.

Bottom line: `N+1` is sufficient for a DAG because DAG edges give a finite well-founded depth rank. Cycles break that rank. A DFS memo guard avoids infinite recursion, but it does not make cyclic reasoning semantically correct. The monotonic positive support-list layer can tolerate some cycling under a least-fixpoint view; the non-monotonic outlist layer cannot be safely handled by the same `N+1` layering assumption without explicit stratification or cycle semantics.

## Topics to Explore

- [file] `reasons/derive.py` — Contains `_get_depth`, the `depth N+1 from depth N` prompt wording, and depth-based filtering.
- [function] `reasons/derive.py:_get_depth` — The core DAG rank / cycle-guard implementation to inspect for traversal-order behavior.
- [file] `reasons/api.py` — Has a duplicate cycle guard at line 3820 and likely contains the real truth-maintenance propagation path.
- [file] `reasons/network.py` — Outlist/non-monotonic semantics are described around line 980; inspect how outlist truth flips are applied.
- [general] `well-founded-vs-stable-cycle-semantics` — Determine what cycle semantics the system intends when both support-list and outlist dependencies are cyclic.

## Beliefs

- `_get_depth-computes-longest-antecedent-depth` — `reasons/derive.py:_get_depth` returns `0` for non-derived nodes and `1 + max(antecedent depth)` for derived nodes.
- `_get_depth-prevents-infinite-recursion-with-cycle-guard` — `reasons/derive.py:123` and `reasons/api.py:3820` set memoized nodes to `0` before recursing to break cycles.
- `outlist-causes-nonmonotonic-truth-flips` — Outlist semantics in `reasons/__init__.py:15` and `reasons/network.py:980` allow a conclusion to be `OUT` while an outlist node is `IN` and become `IN` when that node goes `OUT`.
- `derive-prompt-uses-depth-n-plus-one-heuristic` — `reasons/derive.py:44` explicitly proposes combining depth-`N` conclusions into depth-`N+1` conclusions.
- `cycle-guard-does-not-implement-cycle-semantics` — `tests/test_merkle.py:193-200` verifies only that antecedent cycles do not infinite-loop, not that truth values under cycles are semantically correct.
