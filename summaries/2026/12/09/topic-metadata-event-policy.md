---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: Decide whether future metadata mutations should ever emit events, and if so, whether they need a different event type than `node_changed`.

## Decision

Do **not** emit `node_changed` for metadata mutations. The current pubsub layer is explicitly a TMS **truth-value change** channel, and metadata changes are a different concern.

If a future consumer genuinely needs metadata-change notifications, add a separate event type such as `metadata_changed` and provide separate or type-filtered delivery. Do **not** overload `node_changed`.

## Why

The current contract is truth-value-only:

- `reasons/pubsub.py` describes the module as “In-process publish/subscribe for TMS truth-value change events” and says events are emitted only after write transactions complete.
- `ChangeEvent` contains `type`, `node_id`, `old_truth_value`, `new_truth_value`, and `db_path`; it has no metadata key/value/scope fields.
- `compute_changes` in `reasons/pubsub.py` only diffs `dict[str, str]` truth-value snapshots and hardcodes `type="node_changed"` at lines 101 and 111.
- The API hook publishes events from the `_with_network` write path at `reasons/api.py:139` and `reasons/api.py:158`.
- Existing tests assert `node_changed` for truth-value operations, e.g. `tests/test_pubsub.py:38`, `:228`, and `:279`.
- Most importantly, `tests/test_pubsub.py:TestApiIntegration.test_no_event_when_no_change` calls `api.set_metadata(...)` and asserts that **no events are received**. That is the current intended behavior.

So emitting `node_changed` for metadata would be semantically wrong:

1. `node_changed` means the TMS truth value changed.
2. A metadata-only change may leave `old_truth_value` and `new_truth_value` identical or absent.
3. Subscribers that react to `node_changed` likely expect truth-value semantics and would receive misleading events.
4. `publish` currently dispatches every event to all matching subscribers without filtering by `event.type`, so adding metadata events to the same stream would also affect existing subscribers.

If metadata events become necessary, the safer design is:

- a separate `MetadataChangeEvent` or `metadata_changed` type,
- fields such as `scope` (`network` vs `node`), `node_id`, `key`, `old_value`, `new_value`, and `db_path`,
- a separate `compute_metadata_changes` diff function,
- either a separate subscription channel or event-type filtering in `subscribe`/`publish`.

## Topics to Explore

- [file] `reasons/pubsub.py` — Confirms the event model, `ChangeEvent` shape, and lack of event-type filtering in `publish`.
- [function] `reasons/api.py:_with_network` — Shows where before/after snapshots are taken and where `pubsub.publish` is called after writes.
- [function] `reasons/api.py:set_metadata` — Explains why the existing `set_metadata` test produces no pubsub events.
- [file] `tests/test_pubsub.py` — Captures the current behavioral contract, including the no-event metadata test and truth-value event assertions.
- [general] `event-type-filtering` — Determines whether future metadata events should use the same subscriber registry or a separate opt-in channel.

## Beliefs

- `node-changed-is-truth-value-event` — `compute_changes` emits `node_changed` only for differences in before/after truth-value snapshots.
- `metadata-mutation-is-silent` — `api.set_metadata` produces zero pubsub events in `tests/test_pubsub.py:TestApiIntegration.test_no_event_when_no_change`.
- `change-event-lacks-metadata-fields` — `ChangeEvent` has no fields for metadata key, old value, new value, or metadata scope.
- `publish-has-no-event-type-filter` — `publish` sends every event in the list to all global and db-scoped subscribers without checking `event.type`.
- `metadata-build-is-export-concern` — `reasons/metadata.py:build_meta` constructs export/storage metadata and has no pubsub integration.
