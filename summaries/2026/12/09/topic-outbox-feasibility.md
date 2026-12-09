---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: Assess whether an outbox table plus relay could replace the in-process callbacks for cross-process delivery without breaking `test_no_events_on_exception`

## Assessment

Yes, an outbox table plus relay is a viable design for cross-process delivery, and it can preserve the core invariant enforced by `test_no_events_on_exception` — **if the outbox write is part of the same database transaction as the mutation and the relay only publishes committed rows**. It is **not** a drop-in replacement for the current in-process pubsub test as written, because `tests/test_pubsub.py:334` asserts on in-process `subscribe()` callbacks.

Current behavior:

- `reasons/pubsub.py:38` `subscribe()` registers an in-memory callback.
- `reasons/api.py:139` gates the event path on `pubsub.has_subscribers(db_path)`.
- `reasons/pubsub.py:61` `has_subscribers()` checks only the local `_subscribers` registry.
- `reasons/api.py:158` calls `pubsub.publish(events, db_path)` after the write/save path.
- `reasons/pubsub.py:70` `publish()` dispatches to local callbacks and logs subscriber exceptions without propagating them.
- `tests/test_pubsub.py:334` `test_no_events_on_exception` subscribes a local callback, calls `api.retract_node("nonexistent")`, expects `KeyError`, and asserts `received == []`.

### What an outbox+relay would need to preserve the test invariant

1. **Write the outbox row in the mutation transaction**
   - For SQLite, this means `Storage.save()` in `reasons/storage.py` must insert event rows inside its existing `with self.conn:` transaction.
   - For PostgreSQL, each write method in `reasons/pg.py` (`add_node`, `add_justification`, `retract_node`, etc.) must insert outbox rows before `self.conn.commit()`.
   - If `retract_node("nonexistent")` raises before any outbox insert, no row exists. If an outbox row is inserted and then an exception occurs, rollback removes it.
   - `reasons/pg.py:PgApi.__exit__` already rolls back when the context exits with an exception.

2. **Relay only sees committed rows**
   - A PostgreSQL relay should read committed outbox rows, ideally claim them with `FOR UPDATE SKIP LOCKED`, publish, then mark delivered.
   - SQLite readers under WAL see only committed state, so an uncommitted outbox row from a failed transaction is invisible.
   - This preserves `test_no_events_on_exception`: the failed `retract_node` call produces no committed outbox row, so a relay cannot publish anything.

3. **Do not gate outbox insertion on local `has_subscribers()`**
   - `reasons/api.py:139` currently uses `pubsub.has_subscribers(db_path)`, which only checks in-process callbacks. External relay consumers will not appear there.
   - If you leave that gate in place, cross-process delivery will silently stop working whenever no local subscriber is registered.

4. **Do not clear the outbox in the full-network SQLite save**
   - `Storage.save()` in `reasons/storage.py` clears/rewrites tables such as `propagation_log`.
   - An outbox must be append-only with a published/delivered marker; otherwise a full save could delete undelivered cross-process events.

### Test compatibility caveat

`test_no_events_on_exception` will still pass the **exception-safety invariant** under a transactional outbox: the failed operation commits nothing, so no event is delivered. However, if you remove `subscribe()`/`publish()` entirely, the test itself must be updated or a compatibility layer kept. As written, it imports and uses `reasons.pubsub.subscribe`, `clear`, etc. If those are removed, the test fails at import/collection. If they are kept but no-op, the test becomes vacuous.

A practical path is:

- Keep in-process pubsub for local subscribers, and add outbox+relay for cross-process delivery.
- Or replace pubsub internals with a local relay/drain adapter so `subscribe()` still works.
- Or rewrite `tests/test_pubsub.py` to assert on outbox state / relay behavior instead of local callbacks.

### Main risk

The design breaks the exception invariant if the outbox insert is done in a separate autocommit transaction before validation, if the relay can read uncommitted rows, or if the API raises after commit while the relay publishes the committed event. Insert only after validation, within the same transaction as the mutation, and never raise from post-commit relay notification.

The observations do not include the full `_with_network` implementation in `reasons/api.py`, nor any actual outbox schema/relay implementation. The only `outbox|relay` matches are unrelated TMS “relay node” references in `reasons/import_agent.py:5` and `:533`, so this is a design assessment rather than an existing implementation review.

## Topics to Explore

- [function] `reasons/api.py:_with_network` — Needed to see exactly where before/after snapshots are taken, where `Storage.save()` runs, and where `pubsub.publish()` is invoked.
- [file] `reasons/storage.py` — `Storage.save()` is the SQLite transaction boundary; an outbox insert must fit inside it without clearing undelivered rows.
- [function] `reasons/pg.py:retract_node` — Shows the PostgreSQL validation/commit/rollback boundary where an outbox row would need to be inserted.
- [general] `outbox-relay-delivery-semantics` — Decide at-least-once vs exactly-once, retry behavior, ordering, consumer idempotency, and how subscriber failures are handled.
- [file] `tests/test_pubsub.py` — Other tests such as `test_events_after_save`, `test_subscriber_exception_does_not_break_save`, and `test_no_events_on_exception` constrain compatibility.

## Beliefs

- `pubsub-publish-is-after-save` — `reasons/api.py:158` publishes batched `ChangeEvent`s after the write/save path completes, consistent with `reasons/pubsub.py` documenting publication from `_with_network.__exit__` after save.
- `test-no-events-on-exception-asserts-zero-callbacks` — `tests/test_pubsub.py:334` expects `api.retract_node("nonexistent")` to raise `KeyError` and produce zero in-process subscriber callbacks.
- `has-subscribers-checks-only-in-process-registry` — `reasons/pubsub.py:61` `has_subscribers()` returns true only for callbacks registered in the process-local `_subscribers` dict.
- `outbox-not-implemented` — The current schemas in `reasons/storage.py` and `reasons/pg.py` have no outbox table; `reasons/import_agent.py:5` and `:533` use “relay” only as a TMS node term.
- `pgapi-rolls-back-on-context-exception` — `reasons/pg.py:PgApi.__exit__` rolls back if the context exits with an exception, which would remove any uncommitted outbox row written before the exception.
