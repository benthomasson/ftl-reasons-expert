---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: Explore how callers use `subscribe(callback, db_path)` and whether they rely on `None` for global subscriptions.

At a high level, callers use `subscribe` in two patterns: **global subscriptions** by omitting `db_path`, and **database-scoped subscriptions** by passing `db_path="..."`. The global case relies on the default value `None`; no observed caller passes `None` explicitly.

## How `subscribe` is defined and used internally

- `subscribe` is defined at `reasons/pubsub.py:38` as:
  `def subscribe(callback: Subscriber, db_path: str | None = None) -> None:`
- It stores callbacks in `_subscribers`, keyed by `db_path`:
  - `_subscribers: dict[str | None, list[Subscriber]] = {}` at `reasons/pubsub.py:35`
  - `_subscribers.setdefault(db_path, []).append(callback)` at `reasons/pubsub.py:47`
- The `None` key is the global subscription bucket. `publish` explicitly dispatches to both:
  - `targets = list(_subscribers.get(None, []))` at `reasons/pubsub.py:79`
  - `targets.extend(_subscribers.get(db_path, []))` at `reasons/pubsub.py:80`
- `has_subscribers` also treats `None` as global:
  - It checks `_subscribers.get(None)` first at `reasons/pubsub.py:63`
  - Then checks the specific `db_path` when not `None` at `reasons/pubsub.py:65`
- The API write path uses that predicate at `reasons/api.py:139`:
  `if write and pubsub.has_subscribers(db_path):`

So the implementation’s contract is: `db_path=None` means “receive events for every database.”

## How callers use it

### 1. Global subscriptions by omitting `db_path`

Many tests call `subscribe` without a second argument, relying on the default `None`:

- `tests/test_pubsub.py:80` — `subscribe(lambda events: None)`
- `tests/test_pubsub.py:85` — `subscribe(cb)`
- `tests/test_pubsub.py:92` — `subscribe(lambda events: received.extend(events))`
- `tests/test_pubsub.py:114` — `subscribe(lambda events: None)`
- `tests/test_pubsub.py:122-123` — two global subscribers
- `tests/test_pubsub.py:145-146` — `subscribe(bad_sub)` and `subscribe(good_sub)`
- Additional grep matches at `tests/test_pubsub.py:159, 173, 191, 208, 222, 235, 251, 266, 274, 288, 298, 312, 327, 339` also omit `db_path`.

These callers are relying on `None` for global subscriptions, but indirectly: they rely on the default argument rather than writing `db_path=None`.

### 2. Database-scoped subscriptions by passing `db_path`

The observed scoped calls are:

- `tests/test_pubsub.py:100` — `subscribe(lambda events: received.extend(events), db_path="my.db")`
- `tests/test_pubsub.py:115` — `subscribe(lambda events: None, db_path="x.db")`
- `tests/test_pubsub.py:299` — `subscribe(lambda events: scoped_received.extend(events), db_path=db)`

`test_db_scoped_subscriber` at `tests/test_pubsub.py:99-111` confirms that a subscriber registered for `"my.db"` does not receive events for `"other.db"` and does receive events for `"my.db"`.

### 3. No explicit `None` call sites observed

The grep for `subscribe\([^\n]*None` found only the function definitions:

- `reasons/pubsub.py:38` — `def subscribe(..., db_path: str | None = None)`
- `reasons/pubsub.py:50` — `def unsubscribe(..., db_path: str | None = None)`

It found no call site like `subscribe(callback, None)` or `subscribe(callback, db_path=None)`. Therefore, the observed code relies on the **default value** `None` for global subscriptions, not on explicit `None` arguments.

One observation is inconsistent: `grep_subscribe_calls_in_tests` reports zero matches, while `grep_all_subscribe_calls` and `read_pubsub_tests` clearly show many test calls. I treat the detailed `grep_all_subscribe_calls` and the file read as authoritative. The full test bodies beyond line 200 were not returned, but grep still confirms the call shapes.

## Conclusion

Yes, callers rely on `None` for global subscriptions, but they do so by **omitting `db_path`** rather than passing `None` explicitly. The implementation uses `None` as a sentinel key in `_subscribers` for global subscribers, and `publish` combines global subscribers with the event’s database-specific subscribers. Changing the default behavior of `db_path=None` would affect both the tests and the API’s subscriber-presence checks.

## Topics to Explore

- [function] `reasons/pubsub.py:publish` — Shows exactly how global and DB-scoped subscribers are combined during event dispatch.
- [function] `reasons/pubsub.py:has_subscribers` — Defines the global-vs-scoped predicate used by the write path in `reasons/api.py`.
- [file] `reasons/api.py` — Examine the context around line 139 to see how subscriber presence affects write behavior.
- [file] `tests/test_pubsub.py` — Full test bodies beyond line 200 contain additional global/scoped subscription cases.
- [general] `explicit-none-vs-default-db-path` — Decide whether callers should continue omitting `db_path` or pass `None` explicitly for readability.

## Beliefs

- `global-subscriptions-use-none-key` — `subscribe` stores callbacks with omitted or `None` `db_path` under the `None` key in `_subscribers`.
- `publish-delivers-global-and-db-scoped-events` — `publish` invokes global subscribers from `_subscribers[None]` plus subscribers matching the event’s `db_path`.
- `has-subscribers-checks-global-first` — `has_subscribers(db_path)` returns `True` if a global subscriber exists, even when no subscriber exists for that specific `db_path`.
- `no-explicit-none-subscribe-calls-observed` — The observed call sites do not pass `None` explicitly; global subscription is done by omitting `db_path`.
- `write-path-uses-has-subscribers` — `reasons/api.py:139` gates on `pubsub.has_subscribers(db_path)` when `write` is true.
