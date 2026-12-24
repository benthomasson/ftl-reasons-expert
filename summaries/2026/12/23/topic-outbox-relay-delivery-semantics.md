---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Decide at-least-once vs exactly-once, retry behavior, ordering, consumer idempotency, and how subscriber failures are handled.

# Delivery Semantics of the TMS Pub/Sub Layer

**Bottom line up front:** this is not a message broker, and nobody in this codebase ever made the at-least-once vs. exactly-once decision explicitly. Repo-wide greps for `at.?least.?once`, `exactly.?once`, and `idempoten` return **zero matches**, as do greps for `retry|backoff|redeliver|requeue|dead.?letter`. The semantics fall out of 124 lines of synchronous, in-process dispatch code in `reasons/pubsub.py`. What you actually get is: **exactly-once invocation per registration per batch, at-most-once processing per subscriber, and zero durability.** If a consumer needs more, it has to build it.

## Delivery semantics: at-least-once vs. exactly-once

`publish` (`reasons/pubsub.py:70-86`) is a plain for-loop over registered callbacks:

```python
targets = list(_subscribers.get(None, []))     # :79 global subscribers
targets.extend(_subscribers.get(db_path, []))  # :80 db-scoped subscribers
for subscriber in targets:                     # :82
    try:
        subscriber(events)                     # :84
    except Exception:
        logger.exception(...)                  # :86
```

Because dispatch is a direct synchronous call:

- **Per registration, per batch: exactly one invocation.** There's no async boundary, so the classic delivery ambiguity doesn't arise *at the invocation level*.
- **But there is no durability, so no at-least-once across process lifetime.** Events exist only in memory for the duration of the call. Nothing is persisted, nothing can be replayed. A subscriber registered after events fire never sees them; a crash between commit and dispatch loses the batch permanently.
- **Duplicates are possible at the registration level.** `subscribe` (`:47`) does a bare `append` with no dedup, and `publish` concatenates the global (`None`-keyed) and db-scoped lists (`:79-80`) with no overlap check. Register the same callback twice — or once globally *and* once with `db_path="x.db"` — and it receives the same batch twice. Note `unsubscribe` (`:50-58`) uses `list.remove`, which strips only the *first* occurrence, so a doubly-registered callback survives one unsubscribe.

So the answer to both classic questions is "yes, bad things can happen": a subscriber **can** miss events (crash, its own exception, late subscription) and **can** see the same event twice (duplicate registration). That's effectively *at-most-once per registration, with possible duplicates* — neither classic guarantee. The practical decision this forces on consumers: **be idempotent or don't subscribe.**

Two supporting facts: `reasons/api.py:139` (`if write and pubsub.has_subscribers(db_path):`) gates the snapshot/diff work, so event computation only happens when someone is listening. And in the observed usage data, every `subscribe(...)` registration is in `tests/test_pubsub.py` — `reasons/api.py` only calls `has_subscribers`. As shipped, this contract exists for *external* consumers of the library; there are no in-repo production subscribers.

## Retry behavior: none, by construction

Zero retry machinery exists — that's grep-verified, not just inferred. The only failure handling is the per-subscriber try/except at `:83-86`: log with traceback, continue to the next subscriber, never retry, never redeliver, never propagate. Consequences:

- A subscriber that raises has **permanently missed that batch**. If it mirrors TMS state into another system, the resulting drift is silent — visible only in the `logger.exception` record.
- The `except` clause catches `Exception`, not `BaseException`. A `KeyboardInterrupt`/`SystemExit` raised inside a subscriber escapes the loop, skips the remaining subscribers, and propagates into the caller — which, per the docstring at `:73`, is `_with_network.__exit__`. An exception escaping `__exit__` can mask an exception already in flight from the `with` body. Whether the exit path guards against this isn't visible in these observations.

## Ordering

- **Per transaction, only final state.** The module docstring (`:3-5`) promises events are never emitted for intermediate cascade states. `test_retract_cascade_emits_events` confirms: retracting `a` in an a→b→c chain yields *one* batch with all three nodes IN→OUT. No thrash, no intermediate transitions.
- **Within a batch:** `compute_changes` (`:89-118`) iterates `after` first (changes/additions, `:97-106`), then `before` (deletions, `:108-116`) — so deletions always sort last. But order within each group is snapshot dict insertion order, not causal order. The docstrings explicitly disclaim causality (`:7-9`): events carry *what* changed, not *why* — no `cause`, no `cascade_root`. Do not read "a before b" as "a's change caused b's."
- **Batch to batch (single-threaded):** publish fires from `_with_network.__exit__` after save (`:73`), so batches arrive in transaction-completion order.
- **Dispatch order across subscribers:** global subscribers first, then db-scoped (`:79-80`), registration order within each list. This is only observable if subscribers' side effects interact — and they can, see the reentrancy hazard below.
- **Cross-thread:** unspecified. Nothing locks `_subscribers` or serializes `publish` calls. The `list(...)` snapshot at `:79` at least prevents a crash if the registry mutates mid-dispatch, but a callback subscribed during a dispatch won't see the in-flight batch.

**Reentrancy hazard worth knowing:** nothing stops a subscriber from writing back to the TMS. If subscriber A (dispatched first) calls `api.add_node` inside its callback, that opens a *new* write transaction whose exit publishes a nested batch — re-invoking A (recursion risk) and delivering the nested batch to subscriber B *before* B receives the outer batch it logically follows. Synchronous dispatch means subscriber side effects can reorder delivery for everyone downstream in the loop.

## Consumer idempotency

Nothing enforces or documents it (grep: zero hits). Two properties push the burden onto the consumer:

1. The duplicate-delivery vectors above.
2. `ChangeEvent` (`:19-30`) has **no event ID, no sequence number, no transaction ID** — just `(type, node_id, old_truth_value, new_truth_value, db_path)`. Content-based dedup is possible (it's a frozen dataclass, hence hashable with value equality), but ambiguous: if node `x` goes IN→OUT in txn 1, OUT→IN in txn 2, and IN→OUT again in txn 3, the txn-1 and txn-3 events are indistinguishable. A consumer cannot tell "same event delivered twice" from "the same transition genuinely happened twice."

The saving grace is the payload shape: events are **state diffs** (old→new per node), not operation deltas. Upsert-style handlers ("set node a's status to OUT") are naturally idempotent; increment/decrement handlers are not. The payload *enables* idempotent consumption, but nothing requires it.

## Subscriber failure handling

- **Isolation contract:** one bad subscriber doesn't block others. `test_subscriber_exception_logged` pins this — `bad_sub` raises, `good_sub` still receives the events.
- **Fire-and-forget:** no dead-letter queue, no error callback, no feedback channel. Callers of `api.add_node` et al. complete normally with no idea a subscriber failed; the log line is the only trace.
- **Post-commit dispatch** (`:73`): the protection is strictly one-directional. The write path is protected *from* subscribers — a failing subscriber cannot roll back or perturb a committed write — but subscribers get no protection: no retry, no replay, no catch-up. This is the core design tradeoff: the TMS treats subscribers as best-effort observers of committed state.
- **Empty batches short-circuit** (`:76-77`, pinned by `test_publish_empty_list_skipped`), so no-op transactions never dispatch.

## Gaps in these observations

- `reasons/api.py` around line 139 — the `_with_network` body: how before/after snapshots are captured, and whether `publish` is itself wrapped in a guard inside `__exit__` (relevant to the `BaseException` escape path).
- `tests/test_pubsub.py` lines 200-347 are unseen; there may be more integration coverage.
- The host application's threading model — determines whether the cross-thread ordering caveat is live.
- The usage grep was truncated (68 total matches, ~36 shown), so other production registrations could exist outside what was displayed.

## Topics to Explore

- [function] `reasons/api.py:_with_network` — The actual call site of `publish`: where before/after snapshots are taken relative to save, and whether the `__exit__` path guards against exceptions escaping `publish` (the `BaseException` hole).
- [file] `tests/test_pubsub.py` — The unseen final ~147 lines may pin down additional delivery, ordering, or integration behavior beyond the three `TestApiIntegration` cases shown.
- [general] `outbox-pattern` — How to layer real at-least-once delivery on top of this fire-and-forget hook, e.g., an event outbox table in the same SQLite database that a poller drains with retries.
- [general] `subscriber-reentrancy` — What happens when a subscriber writes back to the TMS during dispatch: recursion into itself and reordering of delivery for later subscribers in the same loop.
- [function] `reasons/pubsub.py:compute_changes` — Whether the dict-iteration-order dependence of within-batch event order is load-bearing for any consumer, and what it would take to add event identity (sequence/transaction ID) for dedup.

## Beliefs

- `publish-dispatches-post-commit` — `publish` is invoked by `_with_network.__exit__` after the SQLite save completes (documented at `reasons/pubsub.py:73`), so no subscriber failure can ever roll back or block a committed write.
- `publish-is-fire-and-forget` — A subscriber exception is logged and dropped with no retry, redelivery, or dead-letter path anywhere in the repo, so the failing subscriber permanently loses that batch.
- `publish-catches-exception-not-baseexception` — The handler at `reasons/pubsub.py:85` catches `Exception` only; `BaseException` subclasses like `KeyboardInterrupt` escape the dispatch loop and propagate to the caller.
- `duplicate-registration-causes-duplicate-delivery` — `subscribe` appends without dedup (`:47`) and `publish` concatenates global and db-scoped lists (`:79-80`), so a callback registered twice receives the same batch twice.
- `changeevent-omits-event-identity` — `ChangeEvent` (`:26-30`) carries no event ID, sequence number, or transaction ID, so consumers cannot distinguish redelivery from two genuinely identical transitions.
