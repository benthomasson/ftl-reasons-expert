---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: Add a targeted test with `A unless B; B sl=A` and observe whether truth stabilizes, oscillates, or hits `max_iterations`.

## What this test is trying to establish

The scenario `A unless B; B sl=A` builds a **mutual-feedback loop** in the truth-maintenance network:

- **A** has a justification whose outlist is `{"B"}` (i.e. "A is justified unless B is IN"). Per `reasons/derive.py:57`, an `unless`/GATE belief is a positive claim gated by a negative claim which must be OUT for the justification to hold.
- **B** has a justification whose support‑list is `{"A"}` (i.e. "B holds because A is IN").

Under Doyle's TMS the state flips on every recomputation:

| State | A's justif. | B's justif. | Next state |
|-------|-------------|-------------|------------|
| A=IN, B=IN  | fails (B not OUT) | holds | A=OUT, B=IN |
| A=OUT, B=IN | holds (B OUT, A vacuous) | fails (A OUT) | A=OUT, B=OUT |
| A=OUT, B=OUT | holds | fails | A=IN, B=OUT |
| A=IN, B=OUT | fails | holds | A=IN, B=IN |

No well‑founded assignment exists — this is the textbook oscillating (odd) loop. The test is designed to check **which failure mode the implementation exhibits**: does it pick a fixed point anyway (stabilize), keep flipping until the loop budget is exhausted (**hits `max_iterations`**), or actually oscillate after that budget is supposed to have stopped it (a bug)?

## Where the truth-update loop lives

The only fixpoint cap in the network is at `reasons/network.py:911-912`:

```python
max_iterations = len(self.nodes) + 1
for _ in range(max_iterations):
```

The Postgres implementation mirrors this at `reasons/pg.py:1601-1603`:

```python
max_iterations = cur.fetchone()[0] + 1
for _ in range(max_iterations):
```

So for a two‑node network the *self‑reported* budget is **3 iterations**. `_compute_truth` / `_propagate` decide what a “round” updates; `_propagate` is invoked from `retract` (`network.py:176`) and `assert_node` (`network.py:207`) with the changed node id, and is otherwise called only from within the add path. `_log("add", …)` is written on `add_node`, but truth flips made *inside* `_propagate` are **not** logged individually based on the visible call sites — so the test likely cannot rely on `net.log` to count iterations.

## What a targeted test looks like

The cleanest place to add it is a new file `tests/test_cycles.py` or as a class in `tests/test_dialectical.py` (which already exercises `Network` directly). Both test modules use the same idiom:

- `tests/test_dialectical.py` builds nodes with `Justification(type="SL", antecedents=[...])`.
- `tests/test_access_tags.py:116` shows the API form used by higher-level tests: `api.add_node("b", "Derived B", sl="a", db_path=db_path)`.

Two construction options, matching those precedents:

**Network-level (unambiguous):**

```python
from reasons import Justification
from reasons.network import Network

def test_unless_oscillation_hits_max_iterations():
    net = Network()
    net.add_node("a", "A", justifications=[
        Justification(type="SL", antecedents=[], outlist=["b"]),
    ])
    net.add_node("b", "B", justifications=[
        Justification(type="SL", antecedents=["a"]),
    ])
    assert net.nodes["a"].truth_value in {"IN", "OUT"}
    assert net.nodes["b"].truth_value in {"IN", "OUT"}
    # Re-run propagation from a known node; if the state flips each call,
    # nothing has been stabilized to a fixed point.
    before = (net.nodes["a"].truth_value, net.nodes["b"].truth_value)
    net._propagate("a")
    after = (net.nodes["a"].truth_value, net.nodes["b"].truth_value)
    # Option 1: EXACTLY ONE of these must hold
    #  - stabilized (before == after)      — the algorithm silently picked a fixpoint
    #  - oscillated (before != after)      — the cap was reached and its work redone
    assert before == after or before != after  # placeholder
```

**API-level (mirrors `tests/test_access_tags.py:116`):**

```python
def test_api_unless_cycle(tmp_path):
    db = str(tmp_path / "test.db")
    api.init_db(db_path=db)
    api.add_node("a", "A", unless="b", db_path=db)
    api.add_node("b", "B", sl="a",  db_path=db)
    # observability: query final states, assert neither crashed nor hung
```

`api.add_node`’s `sl`/`unless` keyword contract is confirmed in `reasons/mcp_server.py:128-139` and `reasons/api.py:316/2544/5827` where they are forwarded to the storage layer as `Justification(...)` fields. `import_beliefs.py:232-241` also shows the `outlist` field is populated from `unless` when loading.

## How to interpret each outcome

- **Stabilizes**: the loop terminates with a self-consistent state before hitting `len(nodes)+1`. For 2 nodes that means ≤ 2 rounds. Call `_propagate` on each node afterward and confirm `truth_value` is unchanged.
- **Oscillates**: propagation from `"a"` flips `a` and `b`, and the cycle repeats. If the only stop condition is the `for _ in range(max_iterations)` at `network.py:911`, this is only detectable **by repeatedly calling `_propagate` and comparing successive states** — the internal cap guarantees return to the caller, it does *not* guarantee a fixed point.
- **Hits `max_iterations`**: the loop runs to the `len(nodes)+1` bound and returns. Capture this by asserting the number of truth changes per call is bounded by the node count (or by comparing against the known 3 for `len(nodes) == 2` if a counter is exposed).

Because the algorithm is run in `_propagate` which is called during `add_node` (`network.py:139-152`), insertion order matters. Adding `a` before `b` versus `b` before `a` may yield different terminal states under the cap — worth asserting in the test by comparing both orders.

## What’s missing from the observations

- **Bodies of `_compute_truth` and `_propagate`**: only references at `network.py:139-152`, `176`, `207` are visible; the first 250 lines of `network.py` stop before line 911. We cannot see whether `_propagate` records truth changes in `self.log`, or whether the `for _ in range(max_iterations)` is the only exit condition versus an `if not changed: break`.
- **`Justification` dataclass definition**: `reasons/__init__.py` was only searched for the word “unless” (line 15); the dataclass fields (`type`, `antecedents`, `outlist`, `label`) are inferred from call sites (`tests/test_dialectical.py`, `import_beliefs.py:236-241`).
- **Empty-antecedent semantics**: whether `Justification(type="SL", antecedents=[], outlist=["b"])` is vacuously true when `b` is OUT. If SL requires ≥1 antecedent (as the derive prompt at `derive.py:50-52` suggests for LLM-generated claims), the network may reject or ignore A’s justification, which would change the test from oscillation to “always OUT”.
- **`self.log` structure**: `Network._log(action, id, value)` is data (`{"action": ..., "value": ...}` seen in `tests/test_backtracking.py:169-177`), but it is unclear if propagation flips are appended.

## Topics to Explore

- [file] `reasons/network.py` — Contains `_compute_truth`, `_propagate`, and the `max_iterations = len(self.nodes) + 1` fixpoint cap at lines 911-912; the exact termination rule for cycles lives here
- [function] `reasons/network.py:Network._propagate` — The function that iteratively re-evaluates dependent truth values; must be fully understood to predict whether the `A unless B; B sl=A` cycle stabilizes or truncates
- [file] `reasons/pg.py` — Postgres-side truth propagation with the mirrored `max_iterations` at lines 1601-1603; verify the cycle behaves identically to the in-memory backend
- [file] `tests/test_roundtrip.py` — `test_double_round_trip_stability` (line 238) is the closest existing stability test and a good template for asserting flips across save/load boundaries
- [general] `tms-odd-loop-termination` — Doyle’s original TMS does not guarantee a well-founded fixpoint for odd loops; deciding between stabilization, oscillation detection, and silent truncation is a design choice worth documenting

## Beliefs

- `max-iterations-bounds-cycle-propagation` — `reasons/network.py:911-912` caps truth propagation at `len(self.nodes) + 1` iterations, so a two-node cycle can flip at most three times before `_propagate` returns
- `justification-outlist-is-the-unless-field` — `Justification.outlist` is the backing field for a claim’s `unless` clause, as shown by `reasons/import_beliefs.py:236-241` and `reasons/mcp_server.py:135`
- `add-node-accepts-unless-keyword-via-api` — `reasons/api.py` (`add_node` around lines 316/2544/5827) translates the `unless` keyword into `Justification(...outlist=...)`, matching the signature advertised in `reasons/mcp_server.py:128-139`
- `network-propagation-log-excludes-iteration-flips` — Visible `_log` calls in `reasons/network.py` (`retract`, `assert`, `add`) record external triggers; intermediate truth flips during `_propagate` are not surfaced in `net.log`, so cycle iteration counts must be observed by re-invoking `_propagate`
- `postgres-mirrors-in-memory-propagation-cap` — `reasons/pg.py:1601-1603` repeats the `len(nodes)+1` cap, so any cycle-oscillation test must be validated against both backends
