---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: How `supporting_justification` is set, invalidated, and whether it is always current for `IN` nodes.

## How `supporting_justification` is set, invalidated, and whether it is current for `IN` nodes

### Data model
`supporting_justification` is an optional integer index into a node’s `justifications` list:

- `reasons/__init__.py:37` defines it as `int | None = None`.
- `reasons/merkle.py:31` uses it directly as a list index: `node.justifications[node.supporting_justification]`.

So it is not a justification object; it is a pointer into the justification list.

### Where it is set
The clearest observed assignment is in `reasons/network.py`:

- `reasons/network.py:971` sets `node.supporting_justification = i`
- `reasons/network.py:973` sets `node.supporting_justification = None`

Those two lines strongly suggest a selection/recalculation path: either a valid supporting justification index `i` is chosen, or the field is cleared. However, the enclosing function body was not included in the observations, so the exact trigger is not confirmed.

It is also set through persistence/API import paths:

- `reasons/storage.py:252-260` inserts `node.supporting_justification` into the DB.
- `reasons/storage.py:374-434` reads it back and assigns `supporting_justification=supporting_j`.
- `reasons/api.py:4128-4130` and `reasons/api.py:4194-4196` assign an imported `supporting_justification` directly onto existing/new nodes.
- `reasons/api.py:965`, `reasons/api.py:1920`, and `reasons/api.py:3963` expose it in API responses.

Consumers that read it include:

- `reasons/derive.py:126`
- `reasons/build_wiki.py:109` and `reasons/build_wiki.py:200`
- `reasons/export_card.py:17`
- `reasons/network.py:853`
- `reasons/api.py:3549`

### Where it is invalidated
There is explicit invalidation via `None`:

- `reasons/network.py:685`: `node.supporting_justification = None`
- `reasons/network.py:973`: `node.supporting_justification = None`

The exact mutation/function around line 685 is not shown, but it is clearly an intentional invalidation path. The field is also stored with a SQL default of `NULL`:

- `reasons/storage.py:29`: `supporting_justification INTEGER DEFAULT NULL`
- `reasons/storage.py:155-156` adds the column in a migration path if missing.

Because the field is an index, any operation that removes or reorders justifications could make it stale unless it is reset or recomputed. The observed `add_justification` tests append justifications, which would not shift existing indices, but the tests do not assert anything about `supporting_justification`.

### Is it always current for `IN` nodes?
The observations do **not** prove that invariant.

What the code suggests:

- For a derived `IN` node with justifications, the intended meaning is that `supporting_justification` indexes the justification currently supporting `IN` status.
- `reasons/merkle.py:28-31` treats it as required for Merkle processing when justifications exist:
  ```python
  if not node.justifications or node.supporting_justification is None:
      ...
  j = node.justifications[node.supporting_justification]
  ```
- `reasons/network.py:685` and `reasons/network.py:971-973` show both invalidation and assignment paths.

What is missing:

- No observed tests mention `supporting_justification` at all. The grep result for tests has `total_count: 0`.
- The `add_justification` tests verify `IN`/`OUT` truth-value transitions, but never assert that `supporting_justification` points to the active justification.
- Storage and API import paths appear to preserve/assign the raw value without observed validation or recomputation.
- The grep for justification/invalidation function names returned no matches, so the higher-level recalculation functions are not identified in the observations.
- `reasons/merkle.py` checks for `None`, but the observed snippet does not show bounds checking or verification that the indexed justification is currently valid.

So the safest conclusion is: `supporting_justification` is intended to be the active justification index for nodes that have justifications, and the network code sets/invalidates it. But the observations are insufficient to claim it is always current for every `IN` node. In particular, premises or nodes without justifications can be `IN` with `supporting_justification = None`, and imported/stored values may be trusted without recomputation.

## Topics to Explore

- [file] `reasons/network.py` — Inspect around lines 685, 853, and 971-973 to identify the exact mutation/recalculation path that sets and clears `supporting_justification`.
- [file] `reasons/merkle.py` — Confirm how a `None` or stale `supporting_justification` is handled during Merkle construction and whether invalid indices can fail.
- [file] `reasons/api.py` — Review import/export and `show_node` paths around lines 965, 1920, 3549, 4128, and 4194 for validation or overwrite behavior.
- [file] `tests/test_add_justification.py` — Add or seek assertions for `supporting_justification` across `IN`/`OUT` transitions; current observed tests do not cover it.
- [general] `supporting-justification-invariant` — Define and property-test the invariant that every `IN` node with justifications has a valid, current supporting index.

## Beliefs

- `supporting-justification-is-index` — `supporting_justification` is typed as `int | None` and is used as an index into `Node.justifications`, not as a justification object itself.
- `supporting-justification-defaults-to-null` — Both the Python model and SQL schema default the field to `None`/`NULL` (`reasons/__init__.py:37`, `reasons/storage.py:29`).
- `network-mutations-can-null-supporting-justification` — Network code explicitly assigns `None` at `reasons/network.py:685` and `reasons/network.py:973`, so invalidation is an intentional state.
- `storage-persists-supporting-justification-verbatim` — Storage inserts and reads `supporting_justification` without observed recomputation or validation (`reasons/storage.py:252-260`, `reasons/storage.py:374-434`).
- `add-justification-tests-do-not-assert-supporting-justification` — The observed `add_justification` tests exercise `IN`/`OUT` transitions but contain no assertions about `supporting_justification`.
