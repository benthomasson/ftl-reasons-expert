---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: Learn how truth propagation updates `truth_value` and `supporting_justification` across the network.

# Truth Propagation Update Mechanics

This codebase implements a Doyle-style Truth Maintenance System (TMS). Truth propagation is the mechanism by which changing one node's `truth_value` ripples through the dependency graph, recomputing every downstream node that could be affected. `supporting_justification` is the bookkeeping field that records *which* justification — among potentially many — was the reason a node last came IN.

## 1. The data model

Two fields on `Node` drive everything (`reasons/__init__.py`):

```python
truth_value: str = "IN"                      # line 35 — only two states: IN / OUT
supporting_justification: int | None = None  # line 37 — index into .justifications
```

- `truth_value` is a two-state flag. There are no other truth states.
- `supporting_justification` is not a justification object — it's an **integer index** into `node.justifications`. When `None`, no justification currently supports the node (it is OUT with no live reason, or it's a retracted premise).

The reverse dependency index (`dependents`) is what makes propagation cheap:

- `_rebuild_dependents` (`reasons/network.py:24`) rebuilds the map by scanning every justification's `antecedents` **and** `outlist`. Both fields are edges — `antecedents` are positive support, `outlist` nodes are negative gating.
- `verify_dependents` (`reasons/network.py:34`) is the invariant check: `dependents[n]` must equal the set of justifications that mention `n` in either list. This is the core architectural invariant.

## 2. Initial computation: `add_node`

In `Network.add_node` (`reasons/network.py:87`):

1. All `antecedents` and `outlist` ids referenced by the new node's justifications get the new node registered as a dependent (lines ~132–137).
2. Then the initial truth is computed (lines ~140–145):

```python
if node.justifications:
    node.truth_value = self._compute_truth(node)   # line 140
else:
    node.truth_value = "IN"                         # line 143 — premise
self._log("add", id, node.truth_value)              # line 145
```

So a premise (no justifications) defaults `IN`. A derived node is scored by `_compute_truth`, which scans justifications for the first one whose antecedents are all IN and whose outlist nodes are all OUT, records that index into `supporting_justification`, or clears it to `None` if nothing holds.

## 3. `_compute_truth` and `supporting_justification` lifecycle

The full body of `_compute_truth` isn't in the observation window, but the side-effects are visible from the callers:

- `reasons/network.py:971` — `node.supporting_justification = i` — a justification at index `i` satisfies the node; the loop records it and (typically) returns `"IN"`.
- `reasons/network.py:973` — `node.supporting_justification = None` — no justification satisfied the node; the function returns `"OUT"`.
- `reasons/network.py:685` — explicitly clears `supporting_justification = None` (likely `recompute_all` / cleanup path).

Net effect: `supporting_justification` is always in sync with `truth_value`:

| truth_value | supporting_justification |
|---|---|
| `"IN"` (derived) | index of the winning justification |
| `"IN"` (premise) | `None` (no justification exists) |
| `"OUT"` | `None` (nothing supports it) |

The *first* satisfying justification wins. Which one is "first" matters because `merkle.py:28–31` hashes the node's content using `node.justifications[node.supporting_justification]` — so the hash of a derived node depends on which justification is currently supporting it. That's how Merkle-based diffing detects "the node is still IN but its proof changed".

`derive.py:126` uses the same field: when computing reasoning depth, it narrows the justification list down to `[justifications[si]]` if `si` is set. So depth tracks the *live* proof chain, not all possible chains.

## 4. Retraction and restoration cascades

Two entry points drive propagation:

**`retract(node_id, reason="")`** (`reasons/network.py:149`):

```python
if node.truth_value == "OUT":
    node.metadata["_retracted"] = True  # pin it
    ...
    return []
node.truth_value = "OUT"
node.metadata["_retracted"] = True
node.retracted_at = now
changed = [node_id]
self._log("retract", node_id, reason or "OUT")
changed.extend(self._propagate(node_id))
```

The two branches matter. Retracting an already-OUT node is treated as a *pin*: it sets `_retracted=True` (line ~160) so a later `assert_node` on an ancestor cannot resurrect it. The test `test_retract_already_out_pins_retracted` (`tests/test_network.py`) verifies that `recompute_all()` respects the pin.

**`assert_node(node_id)`** (`reasons/network.py:182`): the mirror — flips to `IN`, clears the `_retracted` pin and `retracted_at`, then propagates.

Both functions return a `list[str]` of all node ids whose truth value changed, which the API layer surfaces as `changed` / `propagated` counts (`import_agent.py:317`, `489`).

## 5. `_propagate`: BFS through the dependents index

`reasons/network.py:927` is the heart:

```python
def _propagate(self, changed_id: str) -> list[str]:
    """BFS propagation of truth value changes through dependents."""
```

- Starts from `changed_id`, enqueues `dependents[changed_id]`.
- For each dependent `dep_id` still in the queue, recompute `_compute_truth(dep_state)` and compare to the old value.
- If the value actually changed, update `node.truth_value` and `node.supporting_justification` (both are recomputed in the same step — this is why `_compute_truth` is called, not a boolean check), then `self._log("propagate", dep_id, new_value)` (line 954) and enqueue that dependent's dependents.
- If the value did **not** change, the BFS stops at that node — no downstream work.

This yields the classic TMS property demonstrated by `test_retract_does_not_cascade_with_alternate_justification`: if B has `SL(A)` and `SL(C)`, retracting A leaves B IN via C, so `changed` doesn't include B and B's dependents are never visited. The `dependents` index and `_compute_truth` re-evaluation together provide this automatically.

**Fixpoint guarantees.** Because the graph can contain diamonds and cycles in the dependents index, one BFS pass can leave nodes stale if they're visited before all their ancestors settle. `recompute_all` (`reasons/network.py:~907`) addresses this: *"Iterates to a fixpoint so cascading changes propagate regardless of [traversal order]"*. It's called from bulk operations (`import_agent.py:317, 489`) and manually from tests.

## 6. Where `supporting_justification` and `truth_value` are consumed

Downstream readers treat the two fields as a unit:

- **Merkle hashing** (`reasons/merkle.py:28–31`): picks the single supporting justification to hash. As noted above, this makes the hash sensitive to *which* proof is current, not just to *whether* the node is IN.
- **Explain traces** (`reasons/network.py:853`): `si = node.supporting_justification` selects the justification to walk backward along in `explain()`.
- **Rendering** (`build_wiki.py:57, 109`; `export_markdown.py:53`; `export_card.py:17`; `api.py:965, 1920, 3549`): status and live justification are printed side-by-side.
- **Filtering** (`derive.py:208, 613`; `contradictions.py:141–212`; `check_stale.py:87`): gates everything from "what counts as a live belief" to "is there a contradiction worth detecting" on `truth_value == "IN"`.
- **Persistence** (`storage.py:29, 155, 252, 379`): the DB stores `supporting_justification` as a nullable integer and backfills the column via `ALTER TABLE nodes ADD COLUMN` (line 156). On import (`api.py:4128–4130, 4194–4196`), the stored index is copied onto the live node.

## 7. What isn't visible in the observations

- The **body of `_compute_truth`** is not excerpted — only the two writes at lines 971 and 973 are visible. The "ALL/ANY" mode distinction (`derive.py` prompt) and the exact outlist semantics are inferred rather than read.
- The **body of `_propagate` after the `def` line** (line 928+) isn't shown; the description above is inferred from call sites (`add`, `retract`, `assert`, `supersede`, `add_justification`, `remove_justification`) and from the `_log("propagate", dep_id, …)` line at 954.
- **`add_justification`'s effect on `supporting_justification`** — since the new justification could become the winner, `_compute_truth` must re-run, but the exact update site isn't visible (likely reuses `_compute_truth` inside `_propagate`).
- **Cycle handling in `_propagate`** — needs confirmation whether the BFS uses a `visited` set (it does in `_propagate_access_tags` at line 218) or relies on the fixpoint loop.

## Topics to Explore

- [function] `reasons/network.py:_compute_truth` — The exact rule for choosing a supporting justification (first match? confidence-weighted?), for reading `outlist`/`antecedents`, and for the ALL-vs-ANY distinction.
- [function] `reasons/network.py:_propagate` — Full BFS body: visited set behavior, whether `supporting_justification` is cleared before recomputation, and what `_log("propagate", …)` records.
- [function] `reasons/network.py:recompute_all` — The fixpoint loop and how it coordinates with `_retracted` pins and `_propagate` to converge on a stable assignment.
- [file] `reasons/merkle.py` — How `supporting_justification` feeds the content hash, so that changing *which* proof supports a node is itself a diff.
- [file] `reasons/import_agent.py` — Real-world callers (`lines 312–331, 414–495`) showing how external agent imports drive retracts, pins, and `recompute_all` propagation counts.

## Beliefs

- `truth-value-is-two-state` — `Node.truth_value` is a str enum with exactly `"IN"` and `"OUT"`; no third state exists (see `reasons/__init__.py:35`).
- `supporting-justification-maps-to-justifications-index` — `Node.supporting_justification` is an integer index into `node.justifications`, not a justification instance (`reasons/__init__.py:37`, `merkle.py:31`).
- `retract-is-a-pin-on-already-out-nodes` — Retracting a node that is already `OUT` still sets `metadata["_retracted"] = True` and returns `[]`, preventing later resurrection (`network.py:149–160`, test `test_retract_already_out_pins_retracted`).
- `alternate-justifications-prevent-cascades` — If a node has a second justification whose antecedents remain IN, retracting the first antecedent does not change the node's truth value and propagation halts at that node (test `test_retract_does_not_cascade_with_alternate_justification`).
- `propagation-requires-dependents-index` — `_propagate` walks the reverse `dependents` index built from both `justifications[*].antecedents` and `justifications[*].outlist` (`network.py:24–45`, `927+`).
- `recompute-all-iterates-to-fixpoint` — `recompute_all` explicitly iterates to a fixpoint because a single BFS pass cannot settle ordering-sensitive diamond graphs (`network.py:~907`).
- `merkle-hash-depends-on-supporting-justification` — The content hash of a derived node incorporates `justifications[supporting_justification]`, so swapping which justification supports a node changes its hash even if `truth_value` is unchanged (`merkle.py:28–31`).
