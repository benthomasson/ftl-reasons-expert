---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Function: defend in reasons/network.py

# `defend` — Method on `Network` in `reasons/network.py`

## 1. Purpose

`defend` is a **compositional convenience method** in the truth-maintenance system. It allows a caller to neutralize an existing `challenge` node against some target, without the caller having to know that "defending" is implemented as "challenging the challenge."

It exists so that a dialectical workflow reads naturally:
- `challenge(target, reason)` → target goes `OUT`
- `defend(target, challenge, reason)` → target comes back `IN`

Internally, `defend` simply reuses the existing `challenge()` primitive: a defense node `D` is created whose text is the defense reason, and **`D` challenges `C`** (the original challenge). Because `D` is a premise (IN by default), `C` goes `OUT`. Because `C` is in the target's outlist, `C` being `OUT` makes the target's justification valid again, so the target becomes `IN`.

## 2. Contract

**Preconditions**
- `target_id` must be a key in `self.nodes`.
- `challenge_id` must be a key in `self.nodes`.
- If `defense_id` is provided, it must **not** already exist in `self.nodes`.

**Postconditions (on success)**
- A new node with id `defense_id` exists in `self.nodes`, is a premise (IN by default), with text `reason`.
- `defense_id` has been added to the outlists of the challenge node's justifications (or the challenge node was converted to a justified node).
- The challenge node (`challenge_id`) has been recomputed; it should now be `OUT` (assuming it was `IN` beforehand).
- Any dependents of `challenge_id` (including `target_id`, normally) have been recomputed and propagated.
- `self.nodes[defense_id].metadata["defense_target"] == challenge_id`
- `self.nodes[defense_id].metadata["defends"] == target_id`
- `self.nodes[challenge_id].metadata["challenges"]` contains `defense_id` (added by the inner `challenge()` call).
- Entries appended to `self.log`.

**Invariants NOT enforced**
- No check that `challenge_id` actually challenges `target_id`. The caller can pass an unrelated challenge.
- No check that `target_id` is `OUT` or was put `OUT` because of `challenge_id`. If `target_id` is `OUT` for a different reason (e.g. another live challenge), it will remain `OUT` — the method only neutralizes **this** one challenge.
- No check that `defense_id != target_id` or `defense_id != challenge_id`.

## 3. Parameters

| Param | Type | Meaning | Edge cases |
|---|---|---|---|
| `target_id` | `str` | The node currently being defended. Must exist in `self.nodes`. | `KeyError` if missing. Unused if `challenge_id` is invalid — see below. |
| `challenge_id` | `str` | The existing node that acts as a challenge against `target_id`. Must exist. | `KeyError` if missing. Code does **not** verify `self.nodes[challenge_id].metadata.get("challenge_target") == target_id`. |
| `reason` | `str` | Human-readable rationale. Becomes the **text** of the new defense node (passed as `reason` arg to the inner `challenge` call). | No length/format restriction; empty string is legal. |
| `defense_id` | `str \| None` | Optional explicit ID for the defense node. | If `None`, an auto-generated ID `defense-<challenge_id>` is created, suffixing `-2`, `-3`, … on collision. If provided, it must be unique — `ValueError` on collision. |

## 4. Return Value

Returns a `dict`:

```python
{
    "defense_id": str,      # the ID of the newly created defense node
    "challenge_id": str,    # the ID of the challenge that was neutralized
    "target_id": str,       # the ID of the node that was being defended
    "changed": list[str],   # every node whose truth_value changed during the inner challenge
}
```

Important nuance: **`changed` is exactly `result["changed"]` from the inner `challenge(challenge_id, …)` call.** Consequently:
- It typically contains `challenge_id` (which went `IN → OUT`) plus `target_id` and any other dependents that flipped as a side effect — **but only if they actually flipped**.
- It does **not** contain `defense_id` (the new node is created as a premise and never changes truth value during this call).
- If the challenge node was already `OUT` (or otherwise didn't change), `changed` may be `[]` — a no-op defense.

The caller must handle:
- The `KeyError` / `ValueError` cases.
- The possibility that `changed` is empty (`target_id` may not have been restored).

## 5. Algorithm

1. **Validate node existence**
   ```python
   if target_id not in self.nodes: raise KeyError(...)
   if challenge_id not in self.nodes: raise KeyError(...)
   ```
   The `target_id` check is purely defensive — this method never touches `target_id` directly (it delegates with `challenge_id` as the target).

2. **Resolve `defense_id`**
   - If `None`, generate `f"defense-{challenge_id}"`; increment suffix while it collides in `self.nodes`.
   - If caller-supplied, verify uniqueness — else `ValueError`.

3. **Delegate to `self.challenge`**
   ```python
   result = self.challenge(challenge_id, reason, challenge_id=defense_id)
   ```
   `challenge(target=challenge_id, reason, challenge_id=defense_id)`:
   - Creates a new node with id `defense_id` whose text is `reason`, as a premise (IN).
   - Appends `defense_id` to **every** justification of the challenge node's outlist.
     - If the challenge node was a premise (it usually is), it is first converted to an SL justification with `outlist=[defense_id]`.
   - Registers `defense_id.dependents.add(challenge_id)`.
   - Appends `defense_id` to `challenge_id.metadata["challenges"]`.
   - Recomputes `challenge_id`'s truth value. With `defense_id` in its outlist and `defense_id == "IN"`, `_justification_valid` fails → challenge node becomes `OUT`.
   - Calls `_propagate(challenge_id)`, which walks `challenge_id.dependents`. Since `target_id` was registered as a dependent of `challenge_id` when the original challenge was created, the target is recomputed. With the challenge now `OUT`, the target's justification (which had the challenge in its outlist) becomes valid → target returns to `IN` if it had no other blocking constraints.

4. **Stamp metadata on the defense node**
   ```python
   self.nodes[defense_id].metadata["defense_target"] = challenge_id
   self.nodes[defense_id].metadata["defends"] = target_id
   ```
   (Note: `defense_target` means "the node this defense attacks" = the challenge, not the defended target.)

5. **Return** the structured result described above.

## 6. Side Effects

**State mutations**
- `self.nodes[defense_id]` is created (usually a premise with empty justifications).
- The challenge node's justifications are mutated:
  - If it was a premise, a new `Justification(type="SL", antecedents=[], outlist=[defense_id])` is appended.
  - Otherwise, `defense_id` is appended to each existing justification's `outlist`.
- `self.nodes[defense_id].dependents` gets `challenge_id` added.
- `self.nodes[challenge_id].metadata["challenges"]` gains `defense_id`.
- `self.nodes[challenge_id].truth_value` is recomputed (typically `IN → OUT`).
- Cascading recomputation through `self.nodes[challenge_id].dependents` (which typically restores `target_id`).
- `self.nodes[defense_id].metadata["defense_target" / "defends"]` set.
- Multiple entries appended to `self.log` (`"add"`, `"challenge"`, `"propagate"`, and possibly `"warn"` for dangling dependents).

**Not done**
- The defended `target_id`'s metadata (`challenges`, etc.) is *not* updated to point at the defense. If you inspect the target, you see `challenges: [challenge_id]` but nothing about the defense; you must look at `challenge_id.metadata["challenges"]` to find `defense_id`.
- No `_log` entry specifically labelled `"defend"` — the audit trail shows the inner `"challenge"` events.

## 7. Error Handling

| Condition | Raised |
|---|---|
| `target_id` not in `self.nodes` | `KeyError("Node '<target_id>' not found")` |
| `challenge_id` not in `self.nodes` | `KeyError("Challenge '<challenge_id>' not found")` |
| Caller-supplied `defense_id` already exists | `ValueError("Defense node '<defense_id>' already exists")` |

All other failures are silent from `defend`'s perspective:
- If the challenge wasn't actually attacking the target, no error — the method does exactly what was asked and returns whatever `changed` is.
- A dangling `dep_id` inside `_propagate` is logged as `"warn"` but does not raise.
- Auto-generation of `defense_id` cannot collide because of the while-loop; the subsequent `ValueError` only guards caller-supplied IDs.

## 8. Usage Patterns

Typical:
```python
net.challenge("claim-42", "Source is anonymous")
net.defend("claim-42", "challenge-claim-42", "Source later authenticated")
```

- `defend` is meant to be called **after** a `challenge`; it is not idempotent. Calling it twice with default `defense_id` creates `defense-challenge-X` and `defense-challenge-X-2`, layering defenses.
- Callers should generally verify that `target_id` was actually `OUT` before calling, and that its `OUT` state is attributable to `challenge_id` — otherwise the method may still create a defense node without restoring the target.
- Explicit `defense_id` is useful when generating deterministic IDs from an external persistence layer (e.g. snapshot IDs) but the caller must ensure uniqueness.

## 9. Dependencies

- `Network.challenge` (`reasons/network.py`) — the entire logic is delegated to it.
- `Network._compute_truth`, `Network._propagate`, `Network._justification_valid`, `Network._log` — used indirectly through `challenge`.
- `Node` and `Justification` classes from `reasons/__init__.py` — constructed inside `challenge` when converting a premise challenge node to a justified one.
- `datetime` / `timezone` — used indirectly by `challenge` for `updated_at`.

## Topics to Explore

- [function] `reasons/network.py:challenge` — The primitive that `defend` composes; understanding it is required to see why `defend` works and where it fails.
- [function] `reasons/network.py:_justification_valid` — Defines the SL/CP semantics that let an outlist entry suppress a justification; central to the dialectical restore behavior.
- [function] `reasons/network.py:_propagate` — The BFS that carries `OUT` from the defense's target (the challenge) to the defended node.
- [file] `tests/test_dialectical.py` — Exercise the challenge/defend round-trip, including the (un)enforced `challenge_target` relationship.
- [general] `dialectical-metadata-linking` — How metadata (`challenge_target`, `challenges`, `defends`, `defense_target`) ties nodes together; `defend` only writes defense→challenge/target, not target→defense.

## Beliefs

- `defend-requires-challenge-node-exists` — `defend` raises `KeyError` unless both `target_id` and `challenge_id` are already registered in `Network.nodes`.
- `defend-delegates-to-challenge` — `defend` performs no propagation logic of its own; it calls `Network.challenge(challenge_id, reason, challenge_id=defense_id)` and re-uses its return dict.
- `defend-produces-changed-list-from-challenge` — The `changed` value returned by `defend` is exactly the `changed` list from the inner `challenge` call and therefore excludes the newly created `defense_id`.
- `defend-does-not-validate-challenge-target-link` — `defend` never checks that `challenge_id` was created against `target_id`; any existing node ID is accepted as a "challenge."
- `defend-restores-target-by-cascading-out-the-challenge` — Restoration of the defended node happens because the defense forces the challenge node `OUT`, which makes the target's outlist-empty justification valid again; it is *not* a direct truth-value assignment on the target.
