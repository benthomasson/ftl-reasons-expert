---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: Compare broker, DB-notification, outbox, and polling approaches for delivery guarantees and operational cost.

# Delivery Guarantees & Operational Cost: Broker vs DB-Notification vs Outbox vs Polling

## What this codebase actually implements

Despite the name, there is **no broker, no `LISTEN`/`NOTIFY`, no outbox table, and no polling loop** anywhere in the observations. What exists is an **in-process observer pattern**:

- `reasons_lib/pubsub.py:1-2` — backwards-compatibility shim that re-exports `from reasons.pubsub`.
- The behaviour is defined by `tests/test_pubsub.py`, which exercises `ChangeEvent`, `compute_changes`, `subscribe`, `unsubscribe`, `publish`, `has_subscribers`, and `clear`.

The guarantees visible from the tests:

| Property | Evidence |
|---|---|
| Callbacks are in-memory Python callables, optionally scoped by `db_path` | `TestSubscriberRegistry::test_global_subscriber`, `test_db_scoped_subscriber` |
| Events fire **after** the DB write commits | `TestApiIntegration::test_events_after_save` reads `api.show_node` inside the callback and sees the new value |
| If the API call raises, no save and no event | `TestApiIntegration::test_no_events_on_exception` (`retract_node("nonexistent")`) |
| A raising subscriber is isolated (logged) but the write still commits | `TestSubscriberRegistry::test_subscriber_exception_logged`, `TestApiIntegration::test_subscriber_exception_does_not_break_save` |
| Empty event list is a no-op | `TestSubscriberRegistry::test_publish_empty_list_skipped` |
| Diff computation is skipped when nobody is subscribed | `TestApiIntegration::test_no_snapshot_without_subscribers` calling `has_subscribers()` |
| Events are diffed from truth-value snapshots by `compute_changes` | `TestComputeChanges::test_truth_value_change`, `test_new_node`, `test_deleted_node` |

That last point is important: events are derived by diffing before/after truth-value maps, not by instrumenting writes. The consequence is the delivery model is **at-most-once, best-effort, single-process**.

The PostgreSQL backend (`tests/test_pg_dispatch.py`, `reasons_lib/pg.py`) is a **request/response dispatch layer** only. `_pg_dispatch` routes calls like `show_node` or `hash_sources` into `PgApi`, and tests assert method invocation — but nothing asserts `LISTEN`, `NOTIFY`, `pg_notify`, or any cross-process event delivery.

## The four approaches, contrasted

### Broker (Kafka, RabbitMQ, SQS, NATS)
- **Delivery**: at-least-once by default (consumer commits offsets / acks). Exactly-once requires transactional producers plus idempotent consumers (or Kafka transactions).
- **Ordering**: per-partition / per-queue.
- **Durability**: broker persists under its retention window.
- **Operational cost**: high — a stateful cluster to run, replicate, monitor, and upgrade. Worth it when you need fan-out to many services, replay, and independent consumer scaling.
- **Fit here**: none of this is implemented. The current `publish` in `reasons/pubsub.py` has no persistence, no ack, no replay — a broker would be a whole new dependency.

### DB notification (`LISTEN`/`NOTIFY` in Postgres)
- **Delivery**: `NOTIFY` is transactional — fired on commit — but **at-most-once**. Listeners must be connected at commit time or the notification is lost. Payload capped (~8 KB).
- **Cost**: low if you already run Postgres, but correct consumers still need a reconciliation loop (e.g., scan for rows newer than last seen) because reconnects drop messages.
- **Fit here**: the PG backend could host this, but nothing in `tests/test_pg_dispatch.py` or `reasons_lib/pg.py` shows it. `PgApi` is invoked synchronously by `_pg_dispatch`; there is no listening process visible.

### Outbox
- **Delivery**: business write + outbox row are committed in **one transaction**; a relay reads outbox rows and forwards them downstream with retry. Typically at-least-once (effectively-once with consumer-side dedup).
- **Cost**: the cheapest way to *add* durability without giving up atomicity; requires an outbox table, a relay process, and monitoring of relay lag.
- **Fit here**: the current code already exhibits the atomicity precondition inside a single process — `test_no_events_on_exception` proves the write and event are coupled upstream of `publish`. But that coupling only holds within one process. An outbox table would be the natural upgrade for the *cross-process* case (two writers on the same PG domain), and today no outbox table appears in observations.

### Polling
- **Delivery**: consumer queries rows with `updated_at > cursor` repeatedly; at-least-once if the cursor is only advanced after processing. Duplicates on re-run must be tolerated.
- **Cost**: zero extra infra, but latency floor = poll interval, and load grows with frequency × consumers. Needs an index on the cursor column.
- **Fit here**: nothing in the observations shows a poll loop or a cursor/monotonic timestamp. `compute_changes` in `TestComputeChanges` is diff-based in-memory, not cursor-based.

## Where the current code sits

- **Delivery**: at-most-once, in-process. Guarantees compounds (retract cascades, asserts) emit one `ChangeEvent` per node whose truth value changed (`TestApiIntegration::test_retract_cascade_emits_events`), but only while subscribers are registered in the same interpreter.
- **Operational cost**: essentially zero — no external process, no table, no relay, no poll interval tuning.
- **Price paid**: no durability, no replay, no cross-process delivery, no retry. `test_subscriber_exception_logged` shows the event is dropped for that subscriber; it is never re-delivered.
- **Optimization**: `test_no_snapshot_without_subscribers` → `compute_changes` is skipped entirely when `has_subscribers()` is false, which is the only reason the diff-based design is cheap.

## What's missing from the observations

A full comparison against broker / notify / outbox / polling would need:

1. The actual source of `reasons/pubsub.py` (we only have the shim and tests) to confirm whether `publish` is synchronous and whether the "before" snapshot is captured pre- or post-`save`.
2. Any `LISTEN`/`NOTIFY` code path in `reasons/pg.py` — not visible in `tests/test_pg_dispatch.py`.
3. Any outbox table definition or migration.
4. Any background/relay/poller entrypoint.
5. Retry / backoff / dead-letter logic — the tests only show exceptions being swallowed.

Without those, claims about this codebase's position on the four axes should be read as "what the tests assert", not "what the implementation does internally."

## Topics to Explore

- [file] `reasons/pubsub.py` — Read the real `publish`/`subscribe`/`compute_changes` bodies; the tests here only show the contract
- [function] `reasons/pubsub.py:publish` — Verify whether subscriber exceptions are logged-and-swallowed and whether events are dispatched synchronously
- [function] `reasons/pubsub.py:compute_changes` — Understand how the "before" snapshot is captured relative to the DB save, since `test_events_after_save` asserts callbacks see committed state
- [general] `postgres-notify-absence` — Confirm whether `PgApi` emits any `LISTEN`/`NOTIFY` events at all, or only synchronous request/response
- [general] `outbox-feasibility` — Assess whether an outbox table plus relay could replace the in-process callbacks for cross-process delivery without breaking `test_no_events_on_exception`

## Beliefs

- `pubsub-is-in-process` — `reasons/pubsub.py` dispatches events to in-memory Python callbacks; no broker, `LISTEN`/`NOTIFY`, or outbox is involved.
- `events-emitted-after-save` — Change events are published after the DB write commits, so callbacks in `test_events_after_save` observe the updated node via `api.show_node`.
- `subscriber-failures-are-isolated` — A raising subscriber is logged and does not prevent other subscribers from running or roll back the committed write.
- `no-event-on-write-failure` — If the underlying API call raises (e.g., `retract_node` on a missing node), neither the save nor the publish occurs.
- `snapshot-skipped-without-subscribers` — `has_subscribers()` gates `compute_changes`, so no diff is computed when no callback is registered.
- `pubsub-delivery-is-at-most-once` — In-process delivery has no persistence or retry, so events are lost on subscriber exception or process crash.
