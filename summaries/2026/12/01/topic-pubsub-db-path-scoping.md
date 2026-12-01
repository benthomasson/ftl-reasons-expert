---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: Explores the exact-match `db_path` keying model and how `None` differs from database-specific subscriptions.

## Exact-match `db_path` keying model

The pub/sub registry in `reasons/pubsub.py` is a plain dictionary:

```python
_subscribers: dict[str | None, list[Subscriber]] = {}
```

That single design choice drives everything: subscriptions are keyed by the **exact value** passed as `db_path`, with `None` used as a special global key. There is no path canonicalization, prefix matching, wildcard matching, or database identity resolution inside `pubsub.py`.

`subscribe()` at `reasons/pubsub.py:38` does:

```python
_subscribers.setdefault(db_path, []).append(callback)
```

So:

- `subscribe(cb, db_path="my.db")` stores `cb` under the exact string key `"my.db"`.
- `subscribe(cb, db_path="/tmp/my.db")` stores it under the exact string key `"/tmp/my.db"`.
- Those two keys are unrelated even if they happen to refer to the same file on disk.
- `subscribe(cb)` uses the default `db_path=None`, which is a global subscription.

`publish()` at `reasons/pubsub.py:70` performs the dispatch:

```python
targets = list(_subscribers.get(None, []))
targets.extend(_subscribers.get(db_path, []))
```

So every publish to a concrete `db_path` targets exactly two buckets:

1. the global `None` bucket
2. the exact `db_path` bucket for the publish argument

No other database-specific subscription bucket is considered. This is implemented and tested directly: `tests/test_pubsub.py:100-109` subscribes to `"my.db"`, publishes to `"other.db"` and gets nothing, then publishes to `"my.db"` and receives the event. Global behavior is covered around `tests/test_pubsub.py:92-96`.

`reasons/api.py:158` calls:

```python
pubsub.publish(events, db_path)
```

so the API layer passes its `db_path` value straight into the pub/sub layer. The pub/sub layer itself does not normalize or compare resolved paths. If callers can use relative and absolute aliases for the same database, those are distinct pub/sub keys unless some upstream code normalizes before calling `publish()`.

### How `None` differs from database-specific subscriptions

`None` is not a database path. It is the sentinel for “all databases”:

- `subscribe(cb)` or `subscribe(cb, db_path=None)` registers a global subscriber.
- `publish(events, "anything.db")` always includes the `None` bucket, so global subscribers receive events from every database.
- A database-specific subscriber is only called when `publish()` receives a `db_path` string exactly equal to its subscription key.
- `ChangeEvent.db_path` is typed as `str`, and `compute_changes(..., db_path)` stamps each event with that string. So global subscribers can inspect `event.db_path` if they want to filter per event, but scoped subscribers have already been filtered by `publish()`.

Filtering is batch-level, not per-event: `publish(events, db_path)` selects subscribers using its `db_path` argument, not by inspecting each event’s `db_path` field. The code assumes a published batch belongs to one database.

There are a few exact-key edge cases worth knowing:

- `unsubscribe()` at `reasons/pubsub.py:50` removes from the same key. `unsubscribe(cb)` removes a global subscription only; it does not remove the same callback from database-specific buckets. To remove a scoped subscription, pass the same `db_path`.
- If the same callback is subscribed globally and also under a specific `db_path`, it can be called twice for that database because `publish()` concatenates the global and scoped lists without deduplication.
- `has_subscribers()` has subtle behavior: with no argument, it checks only the global `None` bucket. To ask about a database, pass the exact path: `has_subscribers("my.db")` returns true if there is a global subscriber or a subscriber under exactly `"my.db"`.
- `publish()` returns immediately for an empty event list, so subscribers are not called at all.
- Subscriber exceptions are logged and contained; one bad subscriber does not stop later subscribers or break the save, as tested around `tests/test_pubsub.py:145-154`.
- `publish()` is annotated as accepting `db_path: str`. If a caller violated that and passed `None`, the global list would be included twice and global subscribers could be called twice. Normal callers should treat `None` as valid only for subscription registration, not publishing.

The observations do not show the full `api.py` implementation around line 158, so it is not possible to confirm from these snippets whether the API normalizes paths before calling `pubsub.publish()`. Within `pubsub.py`, the model is strictly exact-match string keying.

## Topics to Explore

- [file] `reasons/api.py` — See how `db_path` flows into `pubsub.publish()` at line 158 and whether any path normalization happens before the pub/sub boundary.
- [function] `reasons/pubsub.py:has_subscribers` — Understand why the no-argument call checks only the global bucket and how callers use it to decide whether to snapshot.
- [function] `reasons/pubsub.py:publish` — Trace the global-plus-exact-bucket dispatch logic and the duplicate-callback edge case.
- [file] `tests/test_pubsub.py` — Read the scoped subscriber, global subscriber, and mixed global/scoped tests to lock down the intended contract.
- [general] `db-path-normalization` — Determine whether callers can pass relative and absolute aliases for the same file, which exact-match keying would treat as different databases.

## Beliefs

- `subscriber-registry-maps-exact-db-path-or-none-to-callback-list` — `_subscribers` uses exact `str` keys or the `None` key, with no canonicalization or wildcard matching in `pubsub.py`.
- `none-subscription-is-global` — A subscription with `db_path=None` is included in every `publish()` call regardless of the concrete database path.
- `db-specific-subscription-requires-exact-publish-key` — `subscribe(cb, db_path="my.db")` is invoked only when `publish(events, "my.db")` receives an equal string key.
- `publish-fans-out-to-global-and-exact-bucket` — `publish()` builds its target list from `_subscribers.get(None)` plus `_subscribers.get(db_path)` and does not dispatch to other scoped buckets.
- `unsubscribe-is-scoped-to-same-registry-key` — `unsubscribe(cb)` defaults to removing from the global bucket and does not remove the callback from database-specific buckets.
