---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: Search the full repo for `subscribe`, `unsubscribe`, and `publish` to determine whether any multi-threaded code relies on registry safety.

## What the search shows

The repo has two unrelated meanings of “publish”:

- **Event pub/sub** in `reasons/pubsub.py`: `subscribe` at line 38, `unsubscribe` at line 50, `publish` at line 70, and `clear` at line 122.
- **HuggingFace / CLI publish** in `reasons/hf.py`, `reasons/api.py:2422`, `reasons/cli.py:3670`, and `tests/test_hf_default_org.py`. These are not the event registry.

The event registry is a module-level dictionary:

- `reasons/pubsub.py`: `_subscribers: dict[str | None, list[Subscriber]] = {}`
- `subscribe()` mutates it with `_subscribers.setdefault(db_path, []).append(callback)` at line 47.
- `unsubscribe()` mutates it with `subs.remove(callback)` around line 54 and `_subscribers.pop(db_path, None)` around line 57.
- `publish()` reads it, copies the global and db-scoped lists into `targets`, then invokes callbacks around lines 70–88.
- `clear()` calls `_subscribers.clear()` and is documented as test teardown.

There is **no lock** around `_subscribers` in `reasons/pubsub.py`. `publish()` snapshots subscriber lists before dispatch, so a subscriber list won’t be mutated during the callback loop by the same operation, but registry reads/writes are still unsynchronized.

The only production call site for event publishing in the visible matches is:

- `reasons/api.py:158`: `pubsub.publish(events, db_path)`

`subscribe` and `unsubscribe` are defined in `reasons/pubsub.py` and called in `tests/test_pubsub.py`; no production call sites for registration are visible in the provided matches. `reasons_lib/pubsub.py` is only a backward-compatibility shim that re-exports `reasons.pubsub`, so it shares the same global registry.

## Does any multi-threaded code rely on registry safety?

Based on the visible matches, **there is no direct evidence that the threaded code relies on pubsub registry safety**:

- Threading/executor usage appears in:
  - `reasons/build_wiki.py:297,303` — `ThreadPoolExecutor`
  - `reasons/llm.py:18,57` — `threading` and `_cost_lock`
  - `reasons/mcp_client.py:11,45,50` — `threading.Event` and `threading.Thread`
  - `reasons/repair_premises.py:10,151` — `ThreadPoolExecutor`
  - `reasons/review_justifications.py:152,153` — `ThreadPoolExecutor`
  - `reasons/review_premises.py:171,172` — `ThreadPoolExecutor`
- None of those files appear in the `subscribe` / `unsubscribe` / `publish` matches.
- `tests/test_pubsub.py` exercises the registry and API integration, but the tests are sequential; there is no concurrency test for subscribe/unsubscribe/publish.

So the code does **not implement registry safety**, and the observed threaded modules do not directly use the pubsub registry. If threaded code indirectly calls `reasons/api.py` write paths that call `pubsub.publish`, that would need call-graph confirmation; it is not demonstrated by these observations.

Important limitation: the search reports `total_count: 49` for pubsub terms, while the provided matches list is smaller. A complete result set is needed to conclusively rule out production `subscribe`/`unsubscribe` calls or indirect threaded calls to API write paths.

## Bottom line

The pubsub registry is a plain global dict with no synchronization. The visible threaded code does not touch it directly. Therefore, from the provided observations, no multi-threaded code clearly relies on pubsub registry safety. However, the registry itself would be unsafe if concurrent `subscribe`, `unsubscribe`, or `publish` calls occur, especially if API writes are executed from multiple threads. The key missing evidence is the full call graph around `reasons/api.py:158` and whether any `ThreadPoolExecutor` task invokes API write functions.

## Topics to Explore

- [function] `reasons/api.py:_with_network` — Confirm where `pubsub.publish(events, db_path)` is called and whether write transactions can run concurrently.
- [file] `reasons/api.py` — Inspect the write path around line 158 for locking, transaction boundaries, and thread ownership.
- [repo] `pubsub-call-graph` — Run a full call-graph/search for production `subscribe`, `unsubscribe`, and `pubsub.publish` callers, not just text matches.
- [file] `tests/test_pubsub.py` — Verify that current tests do not exercise concurrent registration or publication.
- [file] `reasons/llm.py` — Review how `_cost_lock` is used to distinguish unrelated thread safety from pubsub registry safety.

## Beliefs

- `pubsub-registry-is-unlocked-global-dict` — `reasons/pubsub.py` stores subscribers in a module-level `_subscribers` dict and performs all registry reads/writes without a lock.
- `api-write-path-publishes-events` — `reasons/api.py:158` calls `pubsub.publish(events, db_path)` as part of the write path.
- `visible-production-registration-calls-are-absent` — In the provided matches, `subscribe` and `unsubscribe` are called only from `tests/test_pubsub.py`, not from production modules.
- `threaded-modules-do-not-reference-pubsub` — The visible `threading`/`ThreadPoolExecutor` modules do not contain matched `subscribe`, `unsubscribe`, or event-pubsub `publish` calls.
- `pubsub-publish-copies-target-lists-before-dispatch` — `reasons/pubsub.py:publish` builds a local `targets` list from global and db-scoped subscriber lists before invoking callbacks.
