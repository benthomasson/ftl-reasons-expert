---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: The `detected-contradiction` basis in `propose_update.py` and the implicit `outlist`/nogood handling in `add_justification` both depend on a contradiction detector; understanding it is necessary to reason about whether write-backs keep the network consistent.

# Explanation

## Short version

There are two different “contradiction” mechanisms in this codebase, and the observed code does **not** directly wire them together:

1. **Semantic contradiction detection** lives in `reasons/contradictions.py`: an LLM is asked to find sets of currently-IN beliefs that cannot all be true, and the result is parsed into NOGOOD-like proposals.
2. **TMS consistency** lives in `reasons/network.py`: truth values are recomputed from justifications, including `outlist` defeaters, and explicit nogoods can be recorded via `Network.add_nogood`.

The `detected-contradiction` basis in `propose_update.py` is only a **taxonomy label** in an LLM prompt/response. It is not, by itself, evidence that `detect_contradictions()` was run, nor that a `Nogood` object exists. Likewise, `Network.add_justification` updates structural TMS state but does not call the contradiction detector and does not create or re-check nogoods in the observed body.

So the important consistency question is not “does `add_justification` detect contradictions?” It does not. The question is whether the write-back layer that consumes `propose_update` proposals applies updates in a way that preserves both:

- structural TMS consistency: truth values match justifications/outlists, and
- semantic consistency: recorded/active nogoods are not silently reactivated.

The observations are sufficient to see the separation, but not sufficient to prove the write-back layer is safe.

---

## 1. `detected-contradiction` in `propose_update.py`

`reasons/propose_update.py` defines the allowed basis values in `BASES`:

```python
BASES = {
    "source-divergence",
    "detected-contradiction",
    "prior-knowledge",
}
```

`detected-contradiction` appears at `reasons/propose_update.py:26` and is documented in the prompt at `reasons/propose_update.py:53` as:

> `detected-contradiction: conflicts with another belief (nogood)`

But the prompt is the key thing: this is guidance to the LLM. The LLM is asked to classify why an update or retraction is proposed. `parse_update_proposals` then validates the returned `basis` against `BASES`; if the basis is missing or invalid, it defaults to `prior-knowledge`.

That means `detected-contradiction` is currently an **LLM-supplied label**. It is not derived from `reasons/contradictions.py:detect_contradictions` in the observed `propose_update.py` code. The imports at the top of `propose_update.py` are only `json`, `sys`, and `invoke_model`; there is no import of `contradictions`.

Also, `propose_updates` does not mutate the network. It:

- selects IN beliefs by default,
- formats each belief with justifications, antecedents, outlists, and dependents via `format_belief_for_update`,
- calls the LLM in batches,
- returns proposal dicts.

`format_proposal_markdown` later renders suggested commands like:

- `reasons update <id> "..."`,
- `reasons retract <id> --reason "..."`.

So the actual write-back is deferred to a CLI/API path outside the observed `propose_update.py`. The observations show CLI choices for the basis at `reasons/cli.py:3502`, `3516`, `3534`, and `3545`, and a test expectation at `tests/test_propose_update.py:187`, but they do not show the command handler that applies accepted proposals.

### What the real detector does

The actual contradiction detector is in `reasons/contradictions.py`:

- `detect_contradictions` at `reasons/contradictions.py:122`
- `detect_contradictions_semantic` at `reasons/contradictions.py:183`
- response parsing via `parse_contradiction_response` at `reasons/contradictions.py:70`
- belief formatting via `format_beliefs_for_contradiction_check` at `reasons/contradictions.py:49`

`detect_contradictions` selects IN beliefs by default, shuffles them, batches them, prompts the LLM to find incompatible sets, and parses responses of the form:

```text
### NOGOOD short-kebab-id
- Claims: belief-id-1, belief-id-2
- Analysis: ...
- Severity: High|Medium|Low
```

`parse_contradiction_response` filters claims to `valid_ids` and only keeps results with at least two claims. So the detector produces **candidate nogoods**, not direct network mutations.

There is also an API path around this:

- `reasons/api.py:5185` — `detect_contradictions`
- `reasons/api.py:5266` — `write_contradiction_plan`
- `reasons/api.py:5297` — `parse_contradiction_plan`
- `reasons/api.py:5327` — `apply_contradiction_plan`
- `reasons/cli.py:3115` — `cmd_contradictions`

Those are the places where detector output may become write-backs. The observations show their definitions but not their bodies, so we cannot conclude from the provided data whether applying a contradiction plan re-checks all active nogoods afterward.

---

## 2. `add_justification` and `outlist` semantics

`outlist` is the TMS defeater mechanism. In `reasons/__init__.py`:

- `reasons/__init__.py:12` — “AND ALL outlist nodes are OUT”
- `reasons/__init__.py:15` — explains non-monotonic reasoning: “believe X unless Y is …”
- `reasons/__init__.py:21` — `outlist: list[str] = field(default_factory=list)  # must be OUT`

`Network.add_justification` in `reasons/network.py` does the following:

1. Verifies the target node exists.
2. Records the node as a dependent of every antecedent and every outlist node.
3. Appends the new `Justification`.
4. Computes the justification content hash if needed.
5. Inherits and propagates access tags.
6. Recomputes the node truth value with `_compute_truth`.
7. If the truth value changed, sets it and calls `_propagate(node_id)`.
8. Logs `add-justification` and returns old/new truth values plus the changed set.

The key tests in `tests/test_add_justification.py` confirm the intended behavior:

- Adding a valid alternative justification can restore an OUT node to IN.
- The restoration cascades to dependents.
- Adding a justification with an outlist does not force the node IN if the outlist node is IN. The test at `tests/test_add_justification.py:83` adds `outlist=["enemy"]`; because `enemy` is IN, the justification is invalid and the node remains OUT. After `enemy` is retracted, the node becomes IN.
- `add_justification` registers both antecedent and outlist nodes as dependents.

So `add_justification` maintains **structural** TMS consistency: the node’s truth value is recomputed from its justifications, and outlist nodes count as negative dependencies. It does **not** detect semantic contradictions and does **not** create a `Nogood` object.

---

## 3. Nogood handling is separate from `add_justification`

`Network.add_nogood` in `reasons/network.py` is the explicit nogood path:

- verifies all member nodes exist,
- creates a `Nogood` with an id like `nogood-<sorted-ids>`,
- appends it to `self.nogoods`,
- checks whether the contradiction is currently active, i.e. all member nodes are IN,
- if not active, returns `[]`,
- if active, calls `find_culprits(node_ids)`,
- retracts the least-entrenched culprit premise, or falls back to retracting the member with the fewest dependents.

That is dependency-directed backtracking. But `add_justification` does not call `add_nogood`, and the observed `add_justification` body does not iterate `self.nogoods`. It only recomputes the target node and propagates truth changes through dependents.

This matters because a write-back can restore a node that participates in a previously recorded nogood. If `add_justification` makes all members of an existing nogood IN again, the observed `add_justification` body does not visibly re-run `add_nogood` or check `self.nogoods`. It is possible that `_compute_truth` or `_propagate` contains such a check, but those bodies are not included in the observations. Based on the shown `add_justification` implementation, there is no explicit nogood re-check.

Similarly, `propose_update.py` only returns proposals. Accepting a `detected-contradiction` proposal by running `reasons update` or `reasons retract` may change the network, but the observed code does not show that path re-running `detect_contradictions` or `add_nogood`.

---

## 4. Consistency implications

A useful way to reason about write-backs:

- **Structural consistency** is handled by `Network.add_justification`, `retract`, `assert_node`, and `_propagate`: truth values follow justification validity and outlist state.
- **Explicit nogood consistency** is handled by `Network.add_nogood`: when a contradiction is recorded and active, it retracts a culprit.
- **Semantic contradiction detection** is handled by `reasons/contradictions.py` and the API/CLI plan-application path. It is an LLM-based audit, not an invariant enforced on every mutation.

Therefore, a proposal whose basis is `detected-contradiction` should be treated as an LLM assertion unless the write-back path separately verifies it against `detect_contradictions` or an existing `Nogood`. Accepting such a proposal may keep structural truth propagation consistent while still leaving semantic consistency unverified.

The observations are missing the exact bodies of:

- `reasons/network.py:_compute_truth`
- `reasons/network.py:_justification_valid`
- `reasons/network.py:_propagate`
- `reasons/api.py:add_justification` at `reasons/api.py:406`
- `reasons/api.py:apply_contradiction_plan` at `reasons/api.py:5327`
- the CLI write-back command that consumes `propose_update` proposals

Those are needed to prove whether write-backs are fully consistency-preserving.

## Topics to Explore

- [function] `reasons/network.py:_compute_truth` — Confirms whether outlist validity and/or active nogood checks are enforced during truth recomputation.
- [function] `reasons/network.py:add_nogood` — Shows dependency-directed backtracking and how recorded nogoods are resolved when activated.
- [function] `reasons/api.py:apply_contradiction_plan` — Explains how detector output is translated into actual network mutations.
- [function] `reasons/cli.py:cmd_contradictions` — Shows the CLI integration between contradiction detection and write-back.
- [general] `propose-update-writeback-path` — Locate the command/API that consumes `propose_update` proposals and determine whether it re-runs contradiction detection after updates/retractions.

## Beliefs

- `detected-contradiction-basis-is-not-detector-call` — In `reasons/propose_update.py`, `detected-contradiction` is a validated basis taxonomy value, not a call to `detect_contradictions`.
- `invalid-proposal-basis-defaults-to-prior-knowledge` — `parse_update_proposals` replaces missing or invalid `basis` values with `prior-knowledge`.
- `add-justification-does-not-create-or-check-nogoods` — The observed `Network.add_justification` body appends a justification and propagates truth values but does not call `add_nogood` or iterate `self.nogoods`.
- `outlist-nodes-must-be-out-for-justification-validity` — A justification’s outlist is satisfied only when all outlist nodes are OUT, and `add_justification` registers those nodes as dependents so their truth changes cascade.
- `add-nogood-retracts-culprit-premise` — `Network.add_nogood` records a `Nogood` and, if all member nodes are IN, retracts a culprit premise selected by `find_culprits`, falling back to the member with the fewest dependents.
