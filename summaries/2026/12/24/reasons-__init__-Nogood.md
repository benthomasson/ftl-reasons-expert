---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Function: Nogood in reasons/__init__.py

# `Nogood` — `reasons/__init__.py`

`Nogood` is a `@dataclass` that records a **contradiction** in a Doyle-style reason maintenance system (RMS). It is a pure data record — no behavior, no logic — representing a set of node IDs that cannot all be believed (IN) at the same time.

## 1. Purpose

In a truth maintenance system, nodes carry `IN`/`OUT` labels and belief propagates through `Justification`s. When label propagation produces a contradiction (e.g., mutually incompatible nodes are simultaneously IN), the system must:

1. **Remember** which combination of beliefs failed, so it doesn't re-derive the same contradiction after belief revision.
2. **Backtrack** — retract an assumption to restore consistency, using the recorded set to identify culprits (dependency-directed backtracking).
3. **Audit** — track when the contradiction was found and how it was resolved.

`Nogood` is the record for all three. Logically, it encodes the constraint `¬(n₁ ∧ n₂ ∧ … ∧ nₖ)` over the listed node IDs — the standard TMS "nogood" from Doyle (1979). Detection, recording, and backtracking logic live *outside* this class (in the engine/store code; see `test_backtracking.py` and `test_nogood_id.py`).

The breadth of tests touching it (export, import, pg, api, cli, mcp_server) indicates `Nogood` is part of the **persisted, user-visible data model**, not a transient internal structure.

## 2. Contract

- **Preconditions:** `id` must be supplied (the only required field). `nodes` *should* contain IDs of existing `Node`s — but this is convention, never enforced.
- **Postconditions:** An instance with four attributes; `nodes` defaults to a fresh empty list per instance.
- **Invariants:** Semantic only — "these nodes cannot all be IN simultaneously" is the *meaning* of the record, not something the class checks. Non-emptiness, duplicate-freedom, referential integrity, and `id`/`nodes` consistency are all the creating code's responsibility.

## 3. Parameters (fields)

| Field | Type | Default | Meaning |
|---|---|---|---|
| `id` | `str` | **required** | Identifier; `test_nogood_id.py` suggests it's derived deterministically (likely from the node set) |
| `nodes` | `list[str]` | fresh `[]` | The node IDs forming the contradiction |
| `discovered` | `str` | `""` | Presumably a timestamp string for when the contradiction was found |
| `resolution` | `str` | `""` | How the contradiction was resolved; empty presumably means "unresolved" |

**Edge cases:**
- `Nogood("x")` is valid — an empty, semantically meaningless contradiction.
- `nodes` is a **list**, so order and duplicates are representable: `["a","b"]` and `["b","a"]` are different values. If `id` is content-derived from a *sorted* set, you can construct two "equal" contradictions that compare unequal.
- Passing an existing list stores it **by reference** — later mutation of that list leaks into the record.
- No runtime type checking: `Nogood(123)` succeeds; annotations are metadata only.

## 4. Return Value

Construction returns the instance; `@dataclass` synthesizes:

- `__init__(self, id, nodes=<factory>, discovered="", resolution="")`
- `__repr__` showing all four fields
- `__eq__` comparing the field tuple `(id, nodes, discovered, resolution)`
- `__hash__ = None` — because defaults are `eq=True, frozen=False`, **instances are unhashable**. Callers cannot put them in sets or use them as dict keys; external collections must be keyed by `id`.

## 5. Algorithm

There is no runtime algorithm. The only "logic" is the decorator's code generation:

1. Collect annotated class attributes as fields in declaration order (non-defaulted `id` correctly precedes defaulted fields, or the decorator would raise `TypeError`).
2. Emit `__init__`; `default_factory=list` calls `list()` **per instantiation**, avoiding the classic shared-mutable-default bug.
3. Emit `__repr__`/`__eq__`; set `__hash__` to `None`.

The lifecycle it participates in (implemented elsewhere): label propagation detects a contradiction → engine traces support and collects culpable node IDs → `Nogood` is created → backtracking retracts an assumption constrained by the nogood → `resolution` is filled in → the nogood is retained to block re-derivation.

## 6. Side Effects

None. No I/O, no globals, no external calls. Two caveats:

- Instances are **mutable** (not `frozen=True`) — necessary for filling in `resolution` post-hoc, but means a stored nogood can be mutated out from under the store.
- Mutating `nodes` after creation can desynchronize it from a content-derived `id`.

## 7. Error Handling

- `TypeError` from the generated `__init__` if `id` is omitted or an unexpected keyword is passed.
- **No validation whatsoever**: no `ValueError`, no type checks, no duplicate checks. All error semantics are the caller's problem.

## 8. Usage Patterns

```python
ng = Nogood(id=make_nogood_id(node_ids), nodes=node_ids, discovered=now_iso())
store.nogoods[ng.id] = ng          # dict keyed by id (instances are unhashable)
...
ng.resolution = f"retracted {culprit_id}"   # mutated later after backtracking
```

Caller obligations:

- Pass real `Node.id` values; normalize order (e.g., sort) before construction if `id` is content-derived.
- Treat `nodes` as a set semantically.
- Deduplicate by `id`, not by `==` (equality includes timestamps/resolution, so the same contradiction re-discovered will compare unequal).
- Serialization (pg, roundtrip, export) must round-trip all four fields; `discovered`/`resolution` are free-form strings.

## 9. Dependencies

- `dataclasses.dataclass` and `dataclasses.field` — standard library only.
- Semantic coupling to `Node` **via string IDs only** — deliberately decoupled from the `Node` class (no import/type reference), keeping the record trivially serializable and avoiding cycles.
- `list[str]` here and `int | None` in sibling `Node` imply **Python ≥ 3.10**.

## Assumptions Not Enforced by the Type System

- `id` is unique and (per tests) a deterministic function of `nodes` — nothing keeps them consistent under mutation.
- `nodes` entries reference existing nodes — no referential integrity.
- `nodes` is semantically a **set** but typed as a **list** — duplicates and ordering are representable states.
- Empty `resolution` means "unresolved" — convention only.
- `discovered` is a timestamp — any string is accepted.

## Topics to Explore

- [file] `tests/test_nogood_id.py` — Reveals how `id` is derived (likely a deterministic hash of the node set) and what invariants it must satisfy
- [file] `tests/test_backtracking.py` — Shows dependency-directed backtracking: how nogoods constrain which assumption gets retracted
- [file] `reasons/__init__.py` — The sibling `Node` and `Justification` classes whose IN/OUT semantics the nogood constrains
- [file] `tests/test_pg.py` — How nogoods are persisted and whether `id` serves as the primary/deduplication key
- [general] `doyle-1979-truth-maintenance` — The original TMS paper: support lists, contradiction handling, and the theory behind nogoods

## Beliefs

- `nogood-requires-only-id` — `id` is the sole field without a default; `Nogood("x")` constructs a valid instance with empty `nodes`, `discovered`, and `resolution`.
- `nogood-is-unhashable` — With default dataclass settings (`eq=True`, `frozen=False`), `__hash__` is set to `None`, so instances cannot be set members or dict keys.
- `nogood-equality-compares-all-fields` — Two instances with identical `nodes` but different `id`, `discovered`, or `resolution` compare unequal.
- `nogood-has-fresh-default-nodes-list` — `field(default_factory=list)` allocates a new list per instance, so defaulted instances never share mutable state.
- `nogood-references-nodes-by-string-id` — `nodes` holds `Node.id` strings, not `Node` objects, decoupling the record from the `Node` class.
