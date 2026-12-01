---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: Whether the `pubsub.compute_changes` call inside `_with_network` produces events for metadata-only mutations (a pin is expected not to fire events, but the mechanism is worth confirming because it filters by truth_value only).

## Answer

No — under the observed implementation, a metadata-only mutation should not produce a `ChangeEvent`.

The relevant path is:

- `_with_network` is defined at `reasons/api.py:116`.
- It calls `pubsub.compute_changes(...)` at `reasons/api.py:155`.
- `compute_changes` is defined at `reasons/pubsub.py:89`.

`compute_changes` is explicitly a **truth-value snapshot diff**:

```python
def compute_changes(
    before: dict[str, str],
    after: dict[str, str],
    db_path: str,
) -> list[ChangeEvent]:
    """Diff two truth-value snapshots and produce ChangeEvents."""
```

It compares only the values in those dictionaries:

- For every node in `after`, it does `old_tv = before.get(nid)` and emits only if `old_tv != new_tv`.
- It also emits if a node was present in `before` but absent from `after`, i.e. removed from the truth-value snapshot.
- `ChangeEvent` contains only `type`, `node_id`, `old_truth_value`, `new_truth_value`, and `db_path` — no metadata fields.

So a pin operation that mutates metadata such as `pinned_sha`, `verified_at`, or source hash, but leaves `truth_value` unchanged, produces identical `before`/`after` truth-value maps. `compute_changes` returns `[]`, and `publish([])` returns immediately because `publish` has an early `if not events: return`.

The API integration test also confirms this behavior at the public API level: `tests/test_pubsub.py::TestApiIntegration::test_no_event_when_no_change` calls `api.set_metadata(...)` and asserts that no events are received.

One caveat: the observations do not include the full body of `_with_network` around `reasons/api.py:116-160`, so the exact snapshot-building code is not shown. The function signature, `ChangeEvent` shape, docstrings, and tests all indicate that the snapshot is `{node_id: truth_value}` only. If `_with_network` ever started putting metadata into the `before`/`after` dictionaries, `compute_changes` would treat those metadata strings as “truth values” and emit misleading `node_changed` events. There is no observed evidence of that.

In short: metadata-only mutations are invisible to `compute_changes` because it diffs truth-value strings only. That is why a pin, which changes node metadata but not `truth_value`, should not fire pubsub events.

## Topics to Explore

- [file] `reasons/api.py` — Inspect the full `_with_network` implementation around lines 116-160 to confirm the snapshot construction and publish timing.
- [function] `reasons/api.py:_with_network` — Understand the transaction boundary: when the `before` snapshot is taken, when `save` happens, and when `publish` is called.
- [function] `reasons/check_stale.py:pin_sources` — See exactly which node fields/metadata are mutated during source pinning.
- [file] `tests/test_pubsub.py` — Review the integration tests, especially `test_no_event_when_no_change` and `test_events_after_save`.
- [general] `metadata-event-policy` — Decide whether future metadata mutations should ever emit events, and if so, whether they need a different event type than `node_changed`.

## Beliefs

- `compute-changes-diffs-truth-value-snapshots` — `compute_changes` emits events only when a node’s truth value differs between snapshots or a node is added/removed from the snapshot.
- `change-event-has-no-metadata-fields` — `ChangeEvent` carries only `type`, `node_id`, `old_truth_value`, `new_truth_value`, and `db_path`.
- `pin-sources-mutates-node-metadata` — `pin_sources` updates metadata such as `pinned_sha`, `verified_at`, and source hashes on existing nodes.
- `metadata-only-api-mutation-produces-no-events` — The API test `test_no_event_when_no_change` asserts that `api.set_metadata` produces zero pubsub events.
- `pubsub-publish-skips-empty-event-lists` — `publish([])` returns immediately and does not call subscribers.
