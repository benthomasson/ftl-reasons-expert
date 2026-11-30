---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Topic: Useful comparison for why persistent nogoods alone do not make this an ATMS.

## Persistent nogoods ≠ ATMS: the useful comparison

The very first observation is a red herring: `CHANGELOG.md:129` calls this an **"Initial TMS implementation: nodes, justifications, truth value propagation"** — *TMS*, not ATMS. The list of 705 nogood mentions (`reasons/__init__.py:53` for the `class Nogood`, the `nogoods` table in `reasons/storage.py`, the content-based IDs in `tests/test_nogood_id.py`) makes it *look* like an ATMS because de Kleer's ATMS is famous for its nogood/properness machinery. But an ATMS is defined by **how contradictions interact with inference**, not by whether nogoods exist.

### What an ATMS actually is

An Assumption-Based TMS (de Kleer 1986) replaces a scalar truth value with a **label** per node: a set of *environments*, where each environment is a set of assumptions. A node is believed "in" an environment iff it is derivable there, and a contradiction prunes any environment that contains a nogood. Crucially:

- **No node is ever retracted.** Contradictions are handled by removing environments from labels, not by flipping truth values.
- **No backtracking is needed.** Every consistent context is kept simultaneously and chosen only at query time.
- **Nogoods constrain label computation** — they are inputs to the label algorithm.

### Where this codebase diverges

| Dimension | This codebase | Classic ATMS |
|---|---|---|
| Belief state | One scalar `truth_value` (`IN`/`OUT`) per node — `nodes` table in `reasons/storage.py` | Set of environments per node |
| Context | Single global context | All consistent contexts |
| Contradiction response | `add_nogood` retracts a culprit premise | Nogood prunes environments from labels |
| Backtracking | Explicitly performed | Never needed |
| Nogood role | **Trigger** for retraction | **Constraint** on labels |

Concretely:

1. **Scalar truth value is the smoking gun.** The `SCHEMA` in `reasons/storage.py` declares `truth_value TEXT NOT NULL DEFAULT 'IN'` on `nodes`. There is no `environments`, `labels`, or `assumptions` table. A single-context truth value is a JTMS/Doyle invariant, not an ATMS one.

2. **`add_nogood` performs dependency-directed backtracking.** `tests/test_backtracking.py` is essentially a specification of *the opposite of ATMS behavior*:
   - `TestBacktrackingInNogood::test_retracts_premise_not_derived` — `add_nogood(["b","c"])` retracts a premise, leaving `c` IN.
   - `test_cascade_from_retracted_premise` — retracting a premise cascades downstream nodes OUT.
   - `test_shared_premise_resolves_both` — a single premise becomes the sole culprit.
   - `test_inactive_nogood_no_backtracking` — the only case where no retraction occurs is when the nogood is already satisfied.

   In an ATMS none of these tests could exist, because the response to a nogood is label pruning, not retraction.

3. **`trace_assumptions` / `find_culprits` exist precisely because there is no label machinery.** `TestTraceAssumptions` walks SL antecedents back to premises (`test_chain_traces_to_root`, `test_diamond_traces_to_root`), and `TestFindCulprits` scores premises by dependents to pick a victim. An ATMS does not need this graph search — the label of each node already encodes which assumptions support it. So the existence of a culprit-search module is evidence *against* ATMS.

4. **Nogoods here are triggers, not constraints.** `reasons/contradictions.py` (`CONTRADICTION_PROMPT`, `detect_contradictions`) generates nogood *proposals* for LLM-detected incompatibilities; those become entries in the `nogoods` table and then feed `add_nogood`, which retracts. In an ATMS the same nogood would be consumed by the label algorithm to prune supersets of the nogood from every node's label — no node flips to `OUT`.

5. **The justification model is JTMS-style.** `DERIVE_PROMPT` in `reasons/derive.py` describes "support-list (SL)" justifications, outlist gates, ALL/ANY modes, and says explicitly: *"When a base premise is retracted, all derived conclusions that depend on it cascade OUT automatically."* `reasons/review_justifications.py` refines ALL vs ANY antecendents. Propagation of an ALL/ANY SL justification to a single truth value is textbook TMS, not ATMS label computation.

### Why "persistent" changes nothing

Persistence is orthogonal. `reasons/storage.py` puts nogoods into a `nogoods` table alongside `nodes` and `justifications`, and `tests/test_nogood_id.py` tests that content-derived IDs (`nogood-a-b`, `nogood-a-b-2`) survive save/load. That just means the JTMS state (single truth values + the nogood list that triggered past backtracks) is durable. A durable log of *triggers* is not the same as a data structure of *environments per node*. You could persist an ATMS too, but you would need to persist per-node labels; there is no such column here.

So the useful comparison is: **"Does the system carry around a nogood list (JTMS with persistent backtracks), or does it compute labels from nogoods and assumptions (ATMS)?"** This codebase is squarely the former. The `Nogood` class, the SQLite table, and the content-based IDs are all necessary-but-not-sufficient pieces; the missing piece is the label/environment algebra — and its absence is confirmed, not merely unobserved, by the scalar `truth_value` column, the backtracking tests, and the very existence of `trace_assumptions` / `find_culprits`.

### What the observations don't show

To close the argument completely you would want to see:
- The actual `Network.add_nogood`, `Network.trace_assumptions`, `Network.find_culprits`, and `Network.propagate` implementations (`reasons/network.py`) — only tests are visible.
- The `Justification` class definition (imported in `reasons/storage.py` from `reasons`) and whether it carries any environment/label field at all.
- Whether any module contains the words "environment" or "label" in the ATMS sense (the docs search only matched `CHANGELOG.md:129`).

Given the storage schema, the tests, and the prompts, though, the conclusion is robust: this is a JTMS (single truth value, dependency-directed backtracking, ALL/ANY SL justifications) with a persistent nogood *store*, not an ATMS.

## Topics to Explore

- [function] `reasons/network.py:Network.add_nogood` — The implementation behind `TestBacktrackingInNogood`; verify that it actually retracts a culprit rather than pruning labels.
- [function] `reasons/network.py:Network.trace_assumptions` — Graph traversal over SL antecedents — proof that no label structure is available.
- [file] `reasons/__init__.py` — `Node` and `Justification` class definitions, especially whether any label/environment field exists.
- [general] `atms-vs-jtms-comparison` — Read de Kleer's ATMS paper alongside Doyle/McAllester JTMS to see the label/environment algebra in concrete terms.
- [general] `outlist-gate-semantics` — `DERIVE_PROMPT` in `reasons/derive.py` describes outlist-gated justifications; understanding whether outlists are ever used for anything beyond single-context IN/OUT.

## Beliefs

- `network-has-single-truth-value` — Every node in `reasons/storage.py`'s schema carries one `truth_value` (`IN`/`OUT`) string column, i.e. a single-context belief state, not a label.
- `add-nogood-requires-backtracking` — `Network.add_nogood` retracts a culprit premise, as specified by `tests/test_backtracking.py::TestBacktrackingInNogood::test_cascade_from_retracted_premise`.
- `nogoods-persist-as-node-lists-not-labels` — The `nogoods` table stores node IDs and discovery metadata, not environment/label data, so persistence adds durability, not ATMS semantics.
- `contradiction-detection-produces-nogoods` — `reasons/contradictions.py:detect_contradictions` emits nogood proposals that flow into `add_nogood` as retraction triggers.
- `trace-assumptions-enables-culprit-selection` — `trace_assumptions` and `find_culprits` walk justifications to pick a retraction target, which an ATMS label would make unnecessary.
