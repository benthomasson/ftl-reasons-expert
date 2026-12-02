---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: Explains the expected shape of the `cascades` mapping and how retracted/restored dependents are calculated.

## Expected shape of the `cascades` mapping

`cascades` is a mapping keyed by **proposal ID / belief ID**, not by dependent ID. The API builds it by iterating proposals and storing one cascade result per proposal:

- `reasons/api.py:4949` initializes `cascades = {}`
- `reasons/api.py:4954` stores `cascades[p["id"]] = what_if_retract(p["id"], db_path=db_path)`
- `reasons/api.py:4961` returns it as `"cascades": cascades`

The expected value shape is effectively:

```python
cascades = {
    "<proposal-or-node-id>": {
        "retracted": [
            {"id": "<dependent-id>", "text": "<belief text>", ...},
            ...
        ],
        "restored": [
            {"id": "<dependent-id>", "text": "<belief text>", ...},
            ...
        ],
        "total_affected": 2,
    },
    ...
}
```

This is confirmed by the consumer side:

- `reasons/propose_update.py:268` defines `format_proposals_file(proposals, nodes=None, cascades=None)`.
- `reasons/propose_update.py:282` looks up the cascade for each proposal with `cascades.get(nid)`.
- `reasons/propose_update.py:format_proposal_markdown` reads:
  - `cascade.get("retracted", [])`
  - `cascade.get("restored", [])`
  - `cascade.get("total_affected", 0)`

Each item in `retracted` / `restored` is expected to be a dict containing at least `id` and usually `text`. The renderer directly uses `item['id']` and slices `item.get("text", "")[:80]` in `format_proposal_markdown`. So a malformed item missing `id` will fail, and `text` should be a string if present.

`total_affected` is trusted separately by the renderer. It is not recomputed from `len(retracted) + len(restored)` in the rendering code. If `total_affected` is `0`, the formatter prints no affected dependents even if the lists were populated. So the producer of the cascade result is responsible for keeping `total_affected` consistent with the lists.

The CLI also retrieves and forwards the mapping unchanged:

- `reasons/cli.py:2963` reads `cascades = result.get("cascades", {})`
- `reasons/cli.py:2983` passes it into `format_proposals_file`
- `reasons/cli.py:2993` copies it into JSON output, so values should be JSON-serializable.

## How retracted/restored dependents are calculated

The calculation itself is delegated to `what_if_retract`:

- `reasons/api.py:4954` calls `what_if_retract(p["id"], db_path=db_path)` for each proposal.

However, the observations do **not** include the body of `what_if_retract`, so the exact traversal and recomputation algorithm cannot be verified from the provided snippets alone. What we can infer from surrounding code and documentation is:

- Dependents are maintained as a reverse index. `reasons/__init__.py:38` defines `dependents: set[str]` as a reverse index, and `reasons/network.py:_rebuild_dependents` at `reasons/network.py:27-34` rebuilds that index from justifications.
- Retraction cascades by recomputing dependents: `reasons/network.py:6` says “when a node goes OUT, dependents are recomputed.”
- Restoration similarly recomputes dependents: `reasons/network.py:7` says “when a node comes back IN, dependents are recomputed.”
- Derived conclusions cascade OUT when a base premise is retracted: `reasons/derive.py:37`.
- Tests confirm the behavior: `tests/test_add_justification.py:62-63` tests that adding a justification that restores a node cascades to dependents, and `tests/test_any_mode.py:214` notes that retracting `a` cascades `b` OUT.

The renderer distinguishes the two directions:

- For a `RETRACT` proposal, entries in `retracted` are rendered as “will go OUT”, and entries in `restored` as “will go IN”.
- For an `UPDATE` proposal, entries in both lists are rendered as needing re-review.

That means `retracted` and `restored` are best understood as **truth-value flips in the hypothetical recomputation**: nodes that would become OUT and nodes that would become IN. A retraction can theoretically produce both lists because retracting a blocker can also allow an `unless`/outlist-dependent node to be restored. The renderer explicitly supports both directions in its `RETRACT` branch.

## What is missing from the observations

To fully explain the calculation algorithm, we would need:

- The implementation of `what_if_retract`, referenced at `reasons/api.py:4954`.
- The propagation/recompute implementation in `reasons/network.py`, especially around dependents and outlist handling.
- Any tests that assert the exact contents of `what_if_retract` results, rather than only behavior like “retracting `a` cascades `b` OUT.”

## Topics to Explore

- [function] `reasons/api.py:what_if_retract` — The missing producer of the cascade result; it determines exactly how `retracted`, `restored`, and `total_affected` are computed.
- [function] `reasons/network.py:_rebuild_dependents` — Shows how the reverse dependent index is rebuilt from justifications, which is the basis for cascade traversal.
- [function] `reasons/propose_update.py:format_proposal_markdown` — Defines the consumer-side contract for `retracted`, `restored`, and `total_affected`.
- [file] `reasons/network.py` — Contains the retraction/restoration recomputation semantics and dependent tracking.
- [general] `truth-maintenance-outlist-semantics` — Explains why a retraction can produce both OUT and IN flips via `unless`/outlist dependencies.

## Beliefs

- `cascades-mapping-keyed-by-proposal-id` — `cascades` maps each proposal ID to a cascade result, and `format_proposals_file` looks up each proposal via `cascades.get(nid)`.
- `cascade-result-contains-retracted-restored-total-affected` — A cascade result exposes `retracted`, `restored`, and `total_affected` to the proposal renderer.
- `cascade-items-require-id-and-text` — Each item in `retracted` and `restored` must include `id`, and the renderer expects `text` to be sliceable as a string.
- `cascade-total-affected-is-trusted-by-renderer` — The renderer uses `total_affected` directly and does not derive it from the lengths of `retracted` and `restored`.
- `dependents-are-derived-from-justifications` — The network reverse index `dependents` is rebuilt from justifications by `_rebuild_dependents`.
