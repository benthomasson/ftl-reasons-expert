---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Line 982 in reasons/network.py

# `_justification_valid` (containing line 982)

**Line 982** is the type gate inside `Network._justification_valid`:

```python
if j.type in ("SL", "CP"):
```

It restricts validity evaluation to the two supported justification kinds ("SL" = support-list, "CP" = conditional proof). Anything else is treated as invalid. This one line is the *reason* the rest of the method's logic only needs to reason about antecedents and outlists.

---

## 1. Purpose

`_justification_valid` answers a single question for the TMS (Truth Maintenance System): **"Is this justification currently satisfied by the network's truth values?"** It exists as a small, side-effect-free predicate so it can be reused by:

- `_compute_truth` — to decide if *any* justification makes a node IN
- `explain` — to describe *which* justifications failed and why
- `_compute_truth` inside `_propagate`, `challenge`, `supersede`, `remove_justification`, etc.

Line 982 makes the deliberate choice that only SL and CP justifications are *evaluable*. A hypothetical `"AND"`, `"OR"`, or `"DEFAULT"` type would silently be reported as invalid — that's the escape hatch for future extension, but it's also a hidden assumption (see §9).

## 2. Contract

- **Precondition**: `j` is a `Justification` instance with a `type: str`, `antecedents: list[str]`, and `outlist: list[str]`. The IDs inside `antecedents`/`outlist` **need not exist** in `self.nodes` — the method handles dangling references.
- **Postcondition**: Returns a `bool` reflecting the *current* truth values in `self.nodes`. No mutation.
- **Invariant**: The evaluation is monotone in the "IN-ness" of antecedents (adding/subtracting antecedents only makes it stricter) but *anti-monotone* in the "IN-ness" of outlist entries (more outlist nodes IN → less likely valid). This is the non-monotonic defeater semantics.
- **Invariant**: The function never raises for missing node IDs, never raises for unknown justification types, and never touches disk/log.

## 3. Parameters

| Name | Type | Meaning | Edge cases |
|---|---|---|---|
| `j` | `Justification` | The justification to evaluate | `j.type` could be `"SL"`, `"CP"`, or an arbitrary string. `j.antecedents` and `j.outlist` could be empty or contain IDs of nodes not in `self.nodes`. |

Notably, `j.type` is **not an enum** — it's a raw string in the dataclass. That's why line 982 has to do a tuple membership test rather than dispatch on an enum.

## 4. Return Value

- `True` — `type` is `"SL"` or `"CP"` **and** every antecedent is present and `"IN"` **and** every outlist entry is either absent or `"OUT"`.
- `False` — unknown type, **or** any antecedent missing/OUT, **or** any outlist entry present and `"IN"`.

The caller receives a plain bool and is responsible for interpreting it (e.g., `_compute_truth` returns `"IN"` on any valid, `"OUT"` if none valid).

## 5. Algorithm

1. **Type gate (line 982)** — If `j.type` isn't in `("SL", "CP")`, return `False` immediately. This encodes the assumption that all other types are semantically unrecognised.
2. **`inlist_ok`** — For every `a` in `j.antecedents`:
   - `a` must be a key in `self.nodes` **and** `self.nodes[a].truth_value == "IN"`.
   - Missing antecedent → falsy → whole conjunction false. `all([]) == True`, so an empty antecedent list is *vacuously* satisfied.
3. **`outlist_ok`** — For every `o` in `j.outlist`:
   - `o` must be either **absent** from `self.nodes` **or** have `truth_value == "OUT"`.
   - Note the asymmetry with antecedents: a *missing* outlist node is treated as satisfied (it can't defeat you).
   - `all([]) == True`, so an empty outlist is vacuous.
4. **Conjunction** — return `inlist_ok and outlist_ok`.

The key semantic asymmetry: **antecedents fail-closed** (must exist and be IN), **outlist fails-open** (absence is fine). This makes outlist entries pure defeaters — they only affect you when they actively exist and are IN.

## 6. Side Effects

None. The function:
- Reads `self.nodes` (dict lookups).
- Does not set `supporting_justification` (that's `_compute_truth`'s job).
- Does not append to `self.log`.
- Does not raise.

It's a pure predicate over `(j, self.nodes)`. That makes it safe to call inside `explain`, inside `_propagate` loops, and inside `recompute_all` fixpoint iterations without worrying about double-logging.

## 7. Error Handling

- **No explicit raises.** This function intentionally avoids raising for:
  - Unknown justification type → `False`
  - Missing antecedent ID → treated as OUT (via `a in self.nodes` short-circuit) → `False`
  - Missing outlist ID → treated as OUT → contributes `True`
- **Implicit exception risk**: if `j.antecedents` or `j.outlist` are `None` instead of lists, the `for` loops raise `TypeError`. The type system doesn't enforce "these are always iterables", so that's a caller-supplied invariant, not a guarded one.
- **Another implicit risk**: `self.nodes[a].truth_value` could be something other than `"IN"`/`"OUT"` (e.g., a custom state). The strict `==` comparisons mean any *third* value behaves as "not IN" and "not OUT" — which quietly fails both branches. There's no `assert` preventing that.

## 8. Usage Patterns

Direct/indirect callers:

- `_compute_truth(node)` — iterates justifications newest-first, returns `"IN"` on first valid one and sets `supporting_justification = i`.
- `explain(node_id)` — when a node is IN, re-verifies the designated `supporting_justification` still passes; when OUT, it enumerates *which* antecedents failed and which outlist nodes were violated. Both paths lean on this function.
- `_propagate` — calls `_compute_truth` on each dependent; cascading invalidation ultimately bottoms out in `_justification_valid` returning `False`.
- `challenge`, `defend`, `supersede`, `add_justification`, `remove_justification`, `convert_to_premise`, `recompute_all` — all rely on `_compute_truth` which calls this.

Caller obligations:
- If you add a new justification type (e.g., `"AND-OR"`, `"DEFAULT"`), **you must extend line 982's tuple** — otherwise the type is silently inert.
- If you add a new truth value beyond `"IN"`/`"OUT"`, you must decide whether it should be treated as satisfying antecedents or outlist entries.

## 9. Dependencies

- `Justification` (imported from `reasons/__init__.py`) — provides `.type`, `.antecedents`, `.outlist`.
- `self.nodes: dict[str, Node]` — the only state read.
- `Node.truth_value: str` — assumed to be the two-valued ladder `"IN"`/`"OUT"`.

**Assumptions not enforced by the type system:**

1. `Justification.type` is one of `"SL"` / `"CP"` — plain string, no `Literal`.
2. `Justification.antecedents` / `.outlist` are always iterables (not `None`).
3. Node IDs referenced in a justification may or may not exist — the method tolerates *both*, but with **opposite** semantics (missing antecedent ⇒ invalid; missing outlist ⇒ satisfied). If you ever pass a typo'd antecedent ID, the derived node will silently go OUT with no error — that's the deliberate design, but it's a footgun.
4. `Node.truth_value` is always exactly `"IN"` or `"OUT"`. Any other string falls through the strict `==` checks.

---

## Topics to Explore

- [file] `reasons/__init__.py` — Defines `Justification` and `Node` dataclasses whose fields (`type`, `antecedents`, `outlist`, `truth_value`) this predicate reads; also documents whether `CP` is semantically distinct from `SL`.
- [function] `reasons/network.py:_compute_truth` — The immediate consumer of validity results; shows how the newest-valid justification is preferred and how `supporting_justification` is set.
- [function] `reasons/network.py:_propagate` — BFS cascade that repeatedly invokes `_compute_truth` on dependents; worst-case behaviour depends on `_justification_valid` being pure and cheap.
- [general] `non-monotonic-outlist-semantics` — How the "believe X unless Y" defeater pattern maps onto `outlist` and interacts with `supersede` and `challenge` for reversibility.
- [general] `justification-type-extension-pathway` — What would need to change in line 982 and in `explain` to add a new justification type without silently invalidating it.

## Beliefs

- `justification-validity-requires-all-antecedents-in` — A justification is valid only if every antecedent exists in `self.nodes` and has `truth_value == "IN"`.
- `justification-validity-treats-missing-outlist-as-out` — A non-existent outlist node is treated as satisfying the outlist condition; only present-and-IN outlist nodes invalidate the justification.
- `justification-validity-only-supports-sl-and-cp-types` — The type gate on line 982 returns `False` for any `j.type` other than `"SL"` or `"CP"`.
- `justification-validity-is-pure` — `_justification_valid` neither mutates network state nor emits log entries; it only reads `self.nodes`.
- `missing-antecedent-causes-justification-invalidation` — Because of the `a in self.nodes and ...` conjunction, a dangling antecedent ID behaves exactly like an OUT antecedent, silently invalidating the justification with no error.
