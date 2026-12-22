---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: Why `pin_update`'s metadata-only mutation rarely fires pubsub events, and what change-monitoring the subscribers can actually see.

# Why `pin_update` rarely fires pubsub events

**Short version:** the pubsub system is a *truth-value diff engine*, and `pin_update` is a *metadata write*. Events are computed by diffing two `node_id → truth_value` snapshots taken by the `_with_network` transaction hook. `pin_update` refreshes pin hashes (`pinned_sha`, `pinned_lines`, `source_hash`) that aren't in that snapshot, so the diff comes back empty — and `publish()` short-circuits on an empty list without ever invoking a subscriber. The only way `pin_update` produces events is an incidental truth-value change, and even then the event carries no cause, so subscribers can't tell it came from `pin_update` at all.

## 1. Where `pin_update` actually lives

There are two definitions, but only one implementation:

- `reasons/api.py:2980` — `def pin_update(` is a thin API wrapper. Ten lines down (`api.py:2990`) it does a function-local `from .check_stale import pin_update as _update` — a deferred import, almost certainly to break a circular dependency.
- `reasons/check_stale.py:647` — the real implementation. Tests call it directly: `pin_update(net, ["belief-1"], db_dir=git_repo)` (`tests/test_pin_sources.py:195`), and its tested effect is "refreshes lines hash" (`tests/test_check_stale_pinned_lines.py:98`).
- CLI entry: `reasons/cli.py:1312` → `api.pin_update(node_ids=..., db_path=...)`.

Notably, the pattern searches for `publish|emit|notify` and `subscribe|Subscriber|listen` in these files returned **zero matches**: `pin_update` never touches the pubsub API directly. All event emission is delegated to the `_with_network` hook.

## 2. The pubsub pipeline only diffs truth values

From `reasons/pubsub.py`:

1. The `_with_network` write-transaction hook captures **before/after snapshots** and dispatches "after each `_with_network` write transaction completes (after save)" (module docstring).
2. `compute_changes(before, after, db_path)` takes two `dict[str, str]` mappings — node ID → truth value, nothing else. It emits a `node_changed` event only when a truth value differs, a node appears (`old = None`), or a node disappears (`new = None`).
3. `publish()` begins with `if not events: return` — empty diffs never reach subscribers (confirmed by `test_publish_empty_list_skipped`).
4. `ChangeEvent` is frozen with exactly five fields: `type` (always `"node_changed"`), `node_id`, `old_truth_value`, `new_truth_value`, `db_path`. There is no `metadata_changed` event type and no cause/`cascade_root` — both docstrings state this explicitly.

## 3. What `pin_update` mutates instead

Pin metadata lives in the `node_sources` table (`pinned_sha`, `pinned_lines`, `source_hash` columns — `reasons/storage.py` SCHEMA) and in node `metadata_json`. None of those is `truth_value`, and none appears in the snapshot dict. The data *is* durably persisted — `Storage.save()` is a full clear-and-rewrite, so the write isn't lost — it's the **event computation** that's blind to it, not the persistence layer.

The canonical proof is `test_no_event_when_no_change` in `tests/test_pubsub.py`: `api.set_metadata(...)` runs inside `_with_network`, saves, and produces `len(received) == 0`. `pin_update` is the same shape of operation: persist without moving any truth value → empty diff → no dispatch.

## 4. Why "rarely" and not "never"

Events would fire only if `pin_update` incidentally flips a truth value (e.g., a refresh triggering re-propagation). Its tested contract — refresh hashes, handle nonexistent IDs gracefully (`tests/test_pin_sources.py:204`) — doesn't include truth-value changes, so that's the exception. Three caveats:

- **Unattributed even when it fires.** `ChangeEvent` cannot express "this came from `pin_update`" — a subscriber sees a bare IN→OUT flip indistinguishable from `retract_node` or anything else.
- **Possible hook bypass.** `storage.py`'s `save()` explicitly preserves "externally-added tags/sources" because `add_tags()`/`add_source()` "write directly to these tables, bypassing the in-memory Network." If `pin_update` refreshes pins via direct SQL on `node_sources`, it may skip `_with_network` entirely — outside the pubsub pipeline's blast radius altogether. *The body of `check_stale.pin_update` isn't in the observations, so this is unverified.*
- **Net-zero and failed transactions are invisible.** Intermediate cascade states are never emitted (docstring), and exceptions prevent both save and events (`test_no_events_on_exception`).

## 5. What subscribers can actually see

| Visible | Not visible |
|---|---|
| Final truth-value transitions per transaction (`None` for create/delete) | Cause, operation name, `cascade_root` |
| Batched events — one callback per transaction, final stable state only | Intermediate cascade states |
| Post-save state — the DB is already persisted at callback time (`test_events_after_save`) | Pin metadata: `pinned_sha`, `pinned_lines`, `source_hash` |
| `db_path` on every event, plus subscribe-time scoping (global vs per-db) | Text/merkle hashes, tags, timestamps |
| Exception isolation — a raising subscriber is logged and skipped; save unaffected | Writes that bypass `_with_network` (direct SQL) |

## 6. Where pin changes *are* monitored

- **The `node_sources` table itself** — pin hashes are queryable post-hoc.
- **The `check_stale` machinery** — the module's entire purpose is diffing pinned hashes against repo state; `pin_update` is the "accept the new state" half of that loop. It's effectively the *only* active watcher of pin drift.
- **Not the merkle layer.** `compute_merkle_hash` hashes `node.text_hash` plus antecedent merkle hashes (`reasons/merkle.py:62`), so a pin refresh that doesn't alter node text is invisible to `verify_all` (`api.py:2903`) too. Pin drift escapes both the push channel (pubsub) and the content-integrity channel (merkle).

## 7. Evidence gaps

The observations don't include the bodies of either `pin_update` definition, nor `_with_network` itself. We therefore can't confirm: (a) whether the mutation flows through the in-memory Network or writes `node_sources` directly; (b) whether snapshotting is gated on `has_subscribers()` (the test name `test_no_snapshot_without_subscribers` strongly suggests it is); (c) whether `pin_update` appends to `network.log` (persisted as `propagation_log`), which would be another audit surface.

---

## Topics to Explore

- [function] `reasons/check_stale.py:pin_update` — The real implementation (line 647); determines whether pin refreshes mutate the in-memory Network (and thus pass through the `_with_network` hook) or write `node_sources` directly, bypassing pubsub entirely.
- [function] `reasons/api.py:_with_network` — The transaction hook where before/after truth-value snapshots are captured and `publish` is invoked; confirms the `has_subscribers()` gating implied by `test_no_snapshot_without_subscribers`.
- [file] `reasons/check_stale.py` — The staleness-detection machinery that `pin_update` belongs to; the only component that actively monitors pin drift against repo state.
- [file] `reasons/merkle.py` — The content-integrity channel; verify that `compute_merkle_hash` (line 62) covers only `text_hash` and antecedent hashes, leaving source pins unmonitored there too.
- [general] `direct-table-write-path` — `storage.py`'s `save()` preserves externally-added tags/sources because some writers bypass the Network; map which mutation paths skip `_with_network` and therefore the pubsub hook.

## Beliefs

- `pubsub-detects-truth-values-only` — `compute_changes` in `reasons/pubsub.py` diffs only `node_id → truth_value` snapshots, so any write that leaves truth values and node membership unchanged emits zero ChangeEvents.
- `pin-update-refreshes-pin-hashes-not-truth-values` — `pin_update`'s tested effect is refreshing pinned-source hashes (`tests/test_check_stale_pinned_lines.py:98`), stored in `node_sources.pinned_sha`/`pinned_lines`/`source_hash`, which the pubsub snapshot never captures.
- `changeevent-omits-cause-and-cascade-root` — `ChangeEvent` carries only type, node_id, old/new truth value, and db_path, so a subscriber cannot attribute any event to `pin_update` or any other specific operation.
- `publish-skips-empty-event-batches` — `publish()` returns before dispatching when the event list is empty, so truth-value-neutral transactions never invoke subscribers.
- `api-pin-update-delegates-to-check-stale` — `api.pin_update` (`reasons/api.py:2980`) wraps `check_stale.pin_update` via a function-local import (`api.py:2990`), placing all mutation logic in `reasons/check_stale.py:647`.
