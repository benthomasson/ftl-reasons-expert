---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Function: Node in reasons/__init__.py

## Purpose

`Node` is the core data record for a node in the reason-maintenance dependency network. It stores:

- The node's identity and human-readable claim (`id`, `text`).
- Its current truth state (`truth_value`).
- The reasons that may justify it (`justifications`).
- Which justification currently supports it (`supporting_justification`).
- A reverse dependency index (`dependents`).
- Provenance, hashing, metadata, and lifecycle timestamps.

The class is intentionally almost entirely passive: it describes the shape of a network node but does not implement truth propagation, justification validation, or reverse-index maintenance. Those behaviors are implemented elsewhere in the reason-maintenance system.

The docstring states the intended semantic model from Doyle-style reason maintenance:

- A node is `IN` if any justification is valid.
- A premise has no justifications and is `IN` by default.

However, `Node` itself does not enforce or compute those rules.

## Contract

### Preconditions

Callers should provide:

- `id`: a stable string identifier, ideally unique within the network.
- `text`: the proposition or content represented by the node.

For semantically correct network behavior, callers should also ensure:

- `truth_value` is one of `"IN"` or `"OUT"`.
- `justifications` contains `Justification` instances.
- `supporting_justification`, when not `None`, is a valid index into `justifications`.
- `dependents` accurately lists node IDs that reference this node through justifications.
- Node IDs referenced inside justifications exist in the network.
- Timestamps and hashes use whatever formats the surrounding system expects.

None of these are enforced by `Node`.

### Postconditions

After construction:

- Every annotated field exists on the instance.
- Required fields `id` and `text` have been supplied.
- Mutable defaults are fresh per instance because they use `field(default_factory=...)`.
- No validation, normalization, graph linking, or truth computation has occurred.

### Intended invariants

The code implies, but does not enforce, these invariants:

- `id` is unique across the dependency network.
- `truth_value` is either `"IN"` or `"OUT"`.
- If the node has no justifications, it is treated as a premise and should be `IN`.
- If any justification is valid, the node should be `IN`.
- If `supporting_justification` is not `None`, it should point to the justification that currently makes the node `IN`.
- `dependents` should be the reverse index of justifications referencing this node.
- `supporting_justification` remains synchronized with `justifications`.
- `retracted_at` and other lifecycle timestamps follow an expected format and ordering.

The type system does not enforce any of these invariants.

## Parameters

`Node` is a dataclass, so its generated constructor accepts these fields in order:

| Parameter | Type | Default | Meaning / edge cases |
|---|---:|---:|---|
| `id` | `str` | required | Node identifier. Assumed unique. Duplicate IDs are not detected. |
| `text` | `str` | required | Human-readable proposition or content. Not validated. |
| `truth_value` | `str` | `"IN"` | Expected values are `"IN"` or `"OUT"`, but any string is accepted. Important: the default is `"IN"` for every new node, including non-premises. |
| `justifications` | `list[Justification]` | new empty list | Reasons that may justify the node. Empty list is intended to mean a premise, but this is not enforced. If a mutable list is passed in, the `Node` stores it by reference. |
| `supporting_justification` | `int \| None` | `None` | Intended to be an index into `justifications`. No bounds checking, no negative-index guard, and no automatic update when the list changes. |
| `dependents` | `set[str]` | new empty set | Reverse index of node IDs that depend on this node. Must be maintained by callers. Not automatically updated when justifications or edges change. |
| `source` | `str` | `""` | Optional provenance label or source description. |
| `source_url` | `str` | `""` | Optional source URL. Not validated as a URL. |
| `source_hash` | `str` | `""` | Optional hash of the source. No hash algorithm or format is enforced. |
| `text_hash` | `str` | `""` | Optional hash of the node text. No validation or automatic computation. |
| `date` | `str` | `""` | Optional source or content date. Stored as a raw string. |
| `metadata` | `dict` | new empty dict | Arbitrary metadata. Schema is not enforced. If a mutable dict is passed in, it is stored by reference. |
| `created_at` | `str` | `""` | Creation timestamp as a raw string. Not auto-populated. |
| `updated_at` | `str` | `""` | Last update timestamp as a raw string. Not auto-updated. |
| `reviewed_at` | `str` | `""` | Review timestamp as a raw string. |
| `verified_at` | `str` | `""` | Verification timestamp as a raw string. |
| `retracted_at` | `str` | `""` | Retraction timestamp as a raw string. Non-empty may indicate retraction, but no behavior is attached. |

Because `@dataclass` is used with default `eq=True` and `frozen=False`, `Node` is mutable and unhashable by default. It gets generated `__init__`, `__repr__`, and field-wise `__eq__`.

## Return Value

Calling `Node(...)` returns a new `Node` instance.

The generated dataclass `__init__` itself returns `None`, as normal Python constructors do. The class has no custom methods, so there are no methods that compute truth, add justifications, update dependents, or validate state.

The generated `__eq__` returns `True` when all fields compare equal. Since fields include lists, sets, dicts, and nested `Justification` objects, equality is structural and may be relatively expensive.

## Algorithm

There is very little runtime algorithm inside `Node`; the dataclass machinery handles construction.

At class definition time:

1. `@dataclass` reads the annotations.
2. It notices `id` and `text` have no defaults, so they become required constructor arguments.
3. It notices other fields have defaults or `field(default_factory=...)`.
4. It generates `__init__`, `__repr__`, and `__eq__`.

At instantiation time:

1. Python creates an empty `Node` instance.
2. The generated `__init__` assigns `id` and `text`.
3. For `truth_value`, it uses the provided value or `"IN"`.
4. For `justifications`, if omitted, it calls `list()` to create a fresh empty list.
5. For `supporting_justification`, it uses the provided value or `None`.
6. For `dependents`, if omitted, it calls `set()` to create a fresh empty set.
7. For string fields, it uses the provided value or `""`.
8. For `metadata`, if omitted, it calls `dict()` to create a fresh empty dict.
9. It assigns any remaining timestamp fields.
10. It performs no validation or graph maintenance.

The semantic reason-maintenance algorithm is external. A typical external algorithm would inspect each `Justification`:

- For an `SL` justification: valid if all `antecedents` are `IN` and all `outlist` nodes are `OUT`.
- For a `CP` justification: valid if the assumptions are consistent.
- If any justification is valid, set `truth_value = "IN"` and record the winning justification index.
- Otherwise set `truth_value = "OUT"` and clear or update `supporting_justification`.

But that logic is not present in `Node`.

## Side Effects

- Construction allocates fresh mutable containers for omitted `justifications`, `dependents`, and `metadata`.
- If the caller passes mutable objects for `justifications`, `dependents`, or `metadata`, the `Node` stores references to those exact objects rather than copying them.
- Mutating `node.justifications`, `node.dependents`, or `node.metadata` mutates the `Node` instance, and may mutate shared data if the same object was passed to multiple nodes.
- No I/O, network calls, file access, logging, or global state mutation occur.
- No automatic reverse-index maintenance occurs.

## Error Handling

The class performs no validation. Expected exceptions are ordinary Python/dataclass exceptions:

- Missing `id` or `text` raises `TypeError`.
- Unexpected constructor keyword arguments raise `TypeError`.
- Too many positional arguments raise `TypeError`.
- Passing an invalid `truth_value` like `"MAYBE"` does not raise at construction time.
- Passing an out-of-range `supporting_justification` does not raise at construction time. It only fails later if external code indexes `justifications` with it.
- Passing `None` for a field annotated as a list does not raise during construction, but may fail later when external code calls list-like methods on it.
- There are no custom `ValueError` or domain-specific exceptions.

This means `Node` is a permissive data holder, not a validating domain object.

## Usage Patterns

Typical usage is direct construction, often with keyword arguments:

```python
premise = Node(id="rain", text="It is raining")

derived = Node(
    id="wet-ground",
    text="The ground is wet",
    truth_value="OUT",
    justifications=[
        Justification(
            type="SL",
            antecedents=["rain"],
        )
    ],
    supporting_justification=None,
)
```

Callers are expected to:

- Keep node IDs unique.
- Maintain `dependents` when justifications are added or removed.
- Recompute `truth_value` after changes to justifications or dependencies.
- Keep `supporting_justification` synchronized with `justifications`.
- Treat timestamp and hash fields as opaque strings unless surrounding code defines formats.
- Avoid relying on `Node` to validate graph integrity.

A common pattern is:

1. Create premise nodes with no justifications and `truth_value="IN"`.
2. Create derived nodes with one or more `Justification` objects.
3. Run network propagation logic that updates `truth_value` and `supporting_justification`.
4. Maintain reverse indexes in `dependents` as justifications are added, removed, or defeated.

## Dependencies

`Node` depends only on:

- Python standard library `dataclasses.dataclass`.
- Python standard library `dataclasses.field`.
- The `Justification` class defined earlier in `reasons/__init__.py`.

The annotations use modern Python syntax such as `list[Justification]` and `int | None`, which implies Python 3.10+ for the union syntax and Python 3.9+ for built-in generics.

## Topics to Explore

- [file] `reasons/__init__.py` — Review the full data model containing `Justification`, `Node`, and `Nogood`.
- [function] `reasons/__init__.py:Justification` — Understand `SL` and `CP` justification semantics and the non-monotonic `outlist`.
- [file] `tests/test_any_mode.py` — See how “IN if any justification is valid” is tested at the system level.
- [file] `tests/test_dangling_dependents.py` — Explore how reverse-index consistency and dangling dependents are handled.
- [general] `reason-maintenance-algorithm` — Learn how truth propagation updates `truth_value` and `supporting_justification` across the network.

## Beliefs

- `node-is-a-dataclass` — `@dataclass` generates `Node.__init__`, `Node.__repr__`, and field-wise `Node.__eq__`.
- `node-does-not-validate-fields` — `Node` construction performs no validation of `truth_value`, `supporting_justification`, IDs, hashes, timestamps, or graph references.
- `dependents-is-maintained-outside-node` — The `dependents` set is a caller-maintained reverse index; `Node` never updates it automatically.
- `supporting-justification-is-a-list-index` — `supporting_justification` is an optional integer index into `justifications` and can become stale if that list mutates.
- `node-truth-semantics-are-external` — The rule “IN iff any justification is valid” is documented but not implemented inside `Node`; external reason-maintenance code must compute it.
