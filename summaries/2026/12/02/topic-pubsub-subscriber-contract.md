---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: How subscribers are registered via `subscribe(callback, db_path=...)` and why subscriber exceptions are swallowed.

## How subscribers are registered via `subscribe(callback, db_path=...)`

`subscribe` is a simple in-process registry append. The registry is the module-level dict:

```python
_subscribers: dict[str | None, list[Subscriber]] = {}
```

defined in `reasons/pubsub.py` around line 35. The key is either:

- `None` — a global subscriber that receives events for every database
- a specific `db_path` string — a scoped subscriber that receives events only for that exact database path

Registration happens at `reasons/pubsub.py:38-47`:

```python
def subscribe(callback: Subscriber, db_path: str | None = None) -> None:
    ...
    _subscribers.setdefault(db_path, []).append(callback)
```

So `subscribe(cb)` registers `cb` under the `None` key, while `subscribe(cb, db_path="my.db")` registers it under `"my.db"`. There is no validation, deduplication, normalization, or return handle. If the same callback is registered twice, it is stored twice. If it is registered once globally and once for a DB path, it can be invoked twice for that DB because `publish` separately collects global and scoped subscribers.

`unsubscribe` at `reasons/pubsub.py:50-58` removes the first matching callback from the specified key and removes the key entirely if its list becomes empty. Therefore callers must pass the same callable object and the same `db_path` key used at registration.

## How publishing dispatches to subscribers

`publish(events, db_path)` is responsible for routing a batch of `ChangeEvent` objects to the relevant subscribers. From the observed code, it:

1. Returns immediately if `events` is empty.
2. Copies global subscribers from `_subscribers.get(None, [])`.
3. Extends that target list with subscribers registered for the exact `db_path`.
4. Calls each subscriber with the full event list.

Relevant lines are `reasons/pubsub.py:79-84`:

```python
targets = list(_subscribers.get(None, []))
targets.extend(_subscribers.get(db_path, []))

for subscriber in targets:
    subscriber(events)
```

This means global subscribers receive every event batch, and DB-scoped subscribers receive only batches whose `publish(..., db_path=...)` matches their registered key exactly. The code does not resolve relative vs absolute paths or normalize names, so registration and publish keys must match exactly.

The tests confirm both scoping modes: `tests/test_pubsub.py:92-100` covers global vs DB-scoped subscriber behavior, and `tests/test_pubsub.py:298-299` registers both a global and a scoped subscriber for an integration test.

## Why subscriber exceptions are swallowed

Exceptions from subscribers are caught per subscriber and logged, then dispatch continues to the next subscriber. The key code is in `publish` at `reasons/pubsub.py:82-86`:

```python
for subscriber in targets:
    try:
        subscriber(events)
    except Exception:
        logger.exception("pubsub subscriber raised an exception")
```

The docstring for `publish` explicitly states the contract at `reasons/pubsub.py:74`: exceptions in subscribers are logged but do not propagate. This is not accidental silent swallowing: `logger.exception` records the traceback, but the exception does not escape `publish`.

This behavior is intentional because pub/sub events are observers of committed state, not part of the write transaction. The module docstring says subscribers receive events after each `_with_network` write transaction completes, after save. Therefore a failing subscriber must not roll back or break an already-successful write. The tests encode this expectation:

- `tests/test_pubsub.py:145-146` registers a bad subscriber before a good subscriber; the test asserts the good subscriber still receives the event.
- `tests/test_pubsub.py:251` registers a bad subscriber and performs `api.add_node`; the integration test verifies the node is still visible with truth value `"IN"` afterward.

The exact `_with_network.__exit__` implementation is not included in the observations, but the module docs and integration tests establish that publishing happens after save and that subscriber failures must not affect the saved transaction.

## Topics to Explore

- [file] `reasons/pubsub.py` — Full subscriber registry, dispatch logic, and `ChangeEvent` data model
- [function] `reasons/pubsub.py:publish` — Shows how global and DB-scoped subscribers are combined and isolated per callback
- [function] `reasons/pubsub.py:compute_changes` — Defines how before/after truth-value snapshots become event batches
- [file] `tests/test_pubsub.py` — Demonstrates scoped routing, duplicate/global registration behavior, and exception isolation
- [general] `_with_network-transaction-hook` — The docs say `publish` is called there after save; inspect it to confirm exact transaction boundaries

## Beliefs

- `subscribe-stores-subscribers-by-db-path-key` — `subscribe` appends callbacks into `_subscribers[db_path]`, using `None` as the global key.
- `publish-dispatches-to-global-and-matching-scoped-subscribers` — `publish(events, db_path)` invokes subscribers registered under `None` plus subscribers registered under the exact event database path.
- `subscriber-exceptions-do-not-propagate` — Each subscriber call is wrapped in `try/except Exception` and failures are logged, allowing later subscribers to run.
- `subscriber-failure-cannot-break-saved-write` — Events are emitted after save completes, and tests verify that a failing subscriber does not prevent the write from being visible.
- `same-callback-can-be-invoked-multiple-times` — Registration does not deduplicate callbacks, so a callback registered under both `None` and a specific path can be called twice for one publish.
