---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Topic: Search and inspect resolver/evaluator paths to confirm whether dangling antecedent IDs are rejected, ignored, or treated as inactive.

# Dangling Antecedent IDs in Resolver/Evaluator Paths

## What the observations actually confirm

The observations distinguish two different kinds of "dangling" edges, and we only have strong evidence for one of them.

### 1. Dangling **dependents** (reverse-index pointers to missing nodes)

This is the case with clear, tested behavior. In `reasons/network.py:942` there is a warning emitted:

```python
self._log("warn", dep_id, f"dangling dependent of {current_id}")
```

The full `tests/test_dangling_dependents.py` (223 lines, shown in full) confirms the semantics:

- **Not rejected** — the whole point of issue #22's guard (per the file docstring at lines 1–4) is to *skip* dangling dependents instead of crashing with `KeyError`.
- **Ignored, with a warning** — `test_single_warning_logged` (lines 47–57) and `test_multiple_dangling_produce_multiple_warnings` (lines 67–74) assert exactly one warning per dangling ID with `dangling` in the message. `test_warning_has_timestamp` (lines 88–95) confirms it is a normal log entry, not a raised exception.
- **Propagation continues** — `test_valid_dependent_still_retracted` (lines 99–107), `test_chain_with_dangling_in_middle` (lines 127–141), and `test_diamond_with_dangling` (lines 143–160) all prove that valid dependents still cascade correctly around the ghost.
- **Not treated as "inactive"** — the ghost ID never appears in the `changed` list (`test_dangling_not_in_changed_list`, lines 179–184) and never enters the `visited` set (`test_dangling_does_not_enter_visited`, lines 209–221), so if that ID later becomes a real node, it is evaluated normally.
- **Guard covers every mutation path** — `challenge()` (lines 187–195) and `add_justification()` (lines 197–207) also hit `_propagate` and both trigger the warning.

So for the **reverse-index** direction, the answer is unambiguous: **dangling dependent IDs are ignored (with a warning), never rejected, never coerced to inactive.**

### 2. Dangling **antecedent** IDs (forward references inside a `Justification`)

This is the case the prompt is really asking about, and the observations are insufficient to answer it directly. Specifically:

- `tests/test_dependents_integrity.py:313` defines `def test_dangling_antecedent_reference(self)`, which is clearly the targeted test — **but only the first 300 of 377 lines were returned**, so its body is cut off and we cannot see whether it asserts that the antecedent is dropped, the justification is invalid, or the node evaluates to `OUT`/`UNDECIDED`.
- `find_resolver_evaluator_symbols` returns only unrelated resolvers (`resolve_source_path`, `resolve_repo_id`, `resolve_model_cmd`, `_resolve_config`, `_resolve_namespace`). **The core SL/outlist evaluator function body was never surfaced** — we have no view of the code that iterates a `Justification.antecedents` list and looks each node up in `self.nodes`.
- `find_antecedent_references` (768 matches) is dominated by `build_wiki.py` / `compact.py` / `derive.py` — display and prompt-construction code, not the evaluator.

### 3. Partial clue about "active" vs "inactive"

`reasons/build_wiki.py:112–138` does contain a notion of "active" antecedents:

```python
label = "**Depends on (active):**" if other_antecedents else "**Depends on:**"
```

But this is **scoping** — it compares against a `designated` set of nodes considered in-scope for the wiki, not against node *existence* in the network. It does **not** establish that the evaluator treats a missing antecedent ID as inactive. Similarly, `reasons/import_agent.py` is entirely about the `agent:inactive` kill-switch premise, which is a real node, not a dangling reference.

## Working conclusion from the available evidence

| Direction | Behavior | Evidence |
|---|---|---|
| Dependent points to missing node | **Ignored**, warning logged, not in `changed`, not in `visited` | `network.py:942`, `tests/test_dangling_dependents.py` (full) |
| Antecedent points to missing node | **Unknown from observations** — the dedicated test exists at `tests/test_dependents_integrity.py:313` but its body is truncated; the evaluator body is not in the dataset | — |

A reasonable (but unverified) inference: since the codebase made a deliberate design choice to *tolerate* dangling edges in the reverse index rather than raise, it is plausible the forward evaluator does the same — i.e., a missing antecedent would be treated as not-`IN` (which is functionally "inactive"/`OUT`) rather than rejected. But this is **exactly what `tests/test_dependents_integrity.py:313` is set up to pin down**, and the reader should verify it directly.

## What is missing

To answer definitively, the reader needs:

1. **The body of `tests/test_dependents_integrity.py:313`, `test_dangling_antecedent_reference`** — it will state the intended contract in one assertion.
2. **The `_propagate` method and the SL/outlist evaluator in `reasons/network.py`** (around line 942 and wherever the justification loop lives) — to see the actual lookup of each antecedent ID in `self.nodes`.
3. **`Justification` definition in `reasons/__init__.py`** (lines 11, 20 are visible, but the surrounding validation logic is not) — to check whether antecedent IDs are validated at construction time.

## Topics to Explore

- [function] `reasons/network.py:_propagate` — The single choke point through which all dangling handling flows; read the full body to see the antecedent-ID lookup and the line 942 guard in context.
- [file] `tests/test_dependents_integrity.py` — The truncated region around line 313 (`test_dangling_antecedent_reference`) likely specifies the exact contract for missing antecedents; re-read lines 300–377.
- [function] `reasons/network.py:verify_dependents` — Confirms the reverse index is the invariant being enforced; useful for distinguishing "dependents" from "antecedents" as two separate contracts.
- [general] `forward-vs-reverse-edge-semantics` — Whether the toleration policy for dangling dependents is mirrored for dangling antecedents, and whether that symmetry is intentional or emergent.
- [file] `reasons/build_wiki.py` — Lines 112–138 show the only "active vs inactive" labeling in the dataset; confirm it is a display-scope concept, not an evaluator behavior.

## Beliefs

- `dangling-dependents-are-ignored-with-warning` — A dependent ID present in `Node.dependents` but absent from `Network.nodes` is skipped and logged via `self._log("warn", ...)` at `reasons/network.py:942`, never raised as an exception.
- `dangling-dependents-do-not-propagate-state` — Ghost dependent IDs never appear in the `changed` list returned from `retract`/`assert_node` and never enter the `visited` set (tested in `tests/test_dangling_dependents.py:179` and `:209`).
- `propagation-tolerates-dangling-alongside-valid-dependents` — Valid dependents still transition `IN`↔`OUT` even when the same parent node carries one or more dangling references (`tests/test_dangling_dependents.py:99`, `:127`, `:143`).
- `every-mutation-path-passes-through-propagate` — `retract`, `assert_node`, `challenge`, and `add_justification` all reach the dangling guard, as demonstrated by the test classes in `tests/test_dangling_dependents.py`.
- `dangling-antecedent-contract-is-unverified` — The dedicated test `tests/test_dependents_integrity.py:313` (`test_dangling_antecedent_reference`) exists but its body and the core SL/outlist evaluator body are not present in the observations, so the antecedent-side behavior (reject vs. ignore vs. inactive) cannot be confirmed from the data provided.
