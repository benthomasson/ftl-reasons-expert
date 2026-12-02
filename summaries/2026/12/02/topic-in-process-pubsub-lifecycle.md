---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: Worth exploring for thread-safety, strong-reference retention, duplicate delivery, and callback isolation concerns.

## What this code actually does

`reasons/pubsub.py` is a tiny synchronous in-process pub/sub: a module-global dict `_subscribers` (line 35) maps `db_path | None → list[Subscriber]`. `subscribe` appends (line 47), `unsubscribe` removes and prunes the bucket (lines 50–58), `publish` merges the global bucket with the db-scoped bucket and calls each subscriber (lines 70–86). `api.py:139` uses `has_subscribers(db_path)` as a guard so snapshots/changes are only computed when someone is listening. Tests clear state in an autouse fixture (`tests/test_pubsub.py:18`).

Below is a focused review against the four concerns you flagged.

---

## 1. Thread-safety — **not addressed**

- `pubsub.py` contains **no synchronization primitive**. `grep_threading` confirms the *only* locks/events in the codebase are `reasons/llm.py:57` (`_cost_lock`) and `reasons/mcp_client.py` (`threading.Event`, `threading.Thread`, `asyncio.Event`). `pubsub.py` has zero matches.
- Every mutating/reading operation is unsynchronized:
  - `subscribe` → `_subscribers.setdefault(...).append(...)` (line 47)
  - `unsubscribe` → `get` + `list.remove` + `pop` (lines 52–58)
  - `clear` → `_subscribers.clear()` (line 123)
  - `publish` → two `get` reads (lines 79–80)
- The `list(...)` on line 79 does snapshot the **global** bucket so iteration isn't broken by re-entrant `subscribe`/`unsubscribe`, but this doesn't prevent:
  - **TOCTOU in `unsubscribe`**: `subs = _subscribers.get(db_path, [])` (52) followed by `subs.remove` (54) and then `_subscribers.pop(db_path, None)` (58). If another thread re-creates that bucket between the `remove` and the `pop`, the `pop` will discard a live subscriber list.
  - **Racy subscribe-then-unsubscribe**: line 47 vs. line 58 are not atomic.
- The MCP client (`reasons/mcp_client.py:45,50,101`) runs work on a **background thread** and uses `asyncio.run_coroutine_threadsafe`. If any future write from that thread reaches `publish`, subscribers will be invoked on that worker thread with no memory barrier and no signal to the main thread. There's no thread-affinity contract documented in the module docstring.
- Test impact: `clear()` in an autouse fixture (`tests/test_pubsub.py:18`) is only safe because tests are assumed serial; running under `pytest-xdist` would let one worker wipe another's subscribers.

**Verdict:** safe only under single-threaded, test-isolated use. Add a `threading.RLock` around all registry access operations if any writer path can run off the main thread.

## 2. Strong-reference retention — **callbacks pinned forever**

- `_subscribers` stores raw `Subscriber` objects in a list. `grep_callback_retention` for `WeakSet|WeakValueDictionary|weakref|WeakKeyDictionary` returned **0 matches across the repo** — there is no weak-reference path anywhere.
- Consequences:
  - A **bound method** subscriber (`widget.on_truth_change`) keeps the owner object alive until someone calls `unsubscribe` or `clear()`.
  - A subscriber that's registered but never explicitly removed (e.g. a short-lived CLI session, an HTTP request handler) is leaked for the process lifetime.
- `has_subscribers` (lines 61–67) is a cheap guard, but there's no liveness check or periodic reaping, and no automatic unsubscribe on `db_path` close/delete.
- The existence of `clear()` documented as *"Intended for test teardown"* (line 122) is a strong signal that permanent retention has already been felt as a problem in tests. Production code has no equivalent lifecycle hook visible here.

**Verdict:** every subscribed callback is a strong-ref leak until explicitly removed. Consider `weakref.WeakMethod` support in `subscribe`, or at minimum document that callers **must** unsubscribe.

## 3. Duplicate delivery — **unhandled at two different levels**

Look at `publish` (lines 70–86):

```python
targets = list(_subscribers.get(None, []))
targets.extend(_subscribers.get(db_path, []))
```

There is **no deduplication** between the two buckets:

1. **Same callback registered twice deliberately** (global + db-scoped) receives each event twice. Nothing in the type system or docs prevents this, and tests don't cover it (`test_multiple_subscribers` at line ~130 registers two *different* callbacks).
2. **`db_path=None` silently doubles everything**. The signature declares `db_path: str` on line 70, but `has_subscribers` (line 61) accepts `str | None`, and Python won't enforce the annotation. If a caller passes `db_path=None` to `publish`, then both line 79 and line 80 reference the same `None` bucket → every global subscriber fires twice for the same batch.
3. **`compute_changes` is hack-free** (lines 91–124), so per-event duplicate generation isn't the issue — the source is purely the target merge.

**Verdict:** if callers can be scoped both globally and per-db, add an identity-based dedup (`if id(cb) in seen`) before iterating. Also tighten `publish`'s `db_path` type or reject `None`.

## 4. Callback isolation — **exception-isolated, everything else shared**

- **Exception isolation: yes.** Each call is wrapped in `try/except Exception` with `logger.exception(...)` (lines 82–86). `test_subscriber_exception_logged` (~line 150) confirms a bad subscriber doesn't prevent later ones from running, and doesn't abort the write transaction.
- **Shared mutable batch: no isolation.** Every subscriber in one `publish` call receives the **same `list[ChangeEvent]` object**, not a copy:
  ```python
  subscriber(events)   # line 84 — same `events` reference for all targets
  ```
  `ChangeEvent` is `@dataclass(frozen=True)` (line 22) so individual events are immutable, but the list wrapper is not. A subscriber that calls `events.clear()` or `events.reverse()` will corrupt what every subsequent subscriber sees, and any subscriber that retains the list keeps a live handle onto it.
- **Synchronous + no timeout.** `publish` is called from the write-transaction `__exit__` (per the module docstring), so a subscriber that blocks (HTTP call to `mind_service.py`, DB write, etc.) blocks the entire write path. A subscriber that re-enters `api.*` will recurse into `publish` — there is no re-entrancy guard, so a "write inside a subscriber" pattern can produce unbounded delivery or double-delivery per level.
- **Silent failure.** `logger.exception` is the only signal. The caller of `publish` (and the surrounding transaction) has no way to know a subscriber failed — the write still succeeds. Whether that's intended isn't stated; the docstring only says *"Exceptions in subscribers are logged but do not propagate"* (lines 73–74).

**Verdict:** exceptions are isolated; state and time are not. Consider passing a tuple/copy per subscriber (`tuple(events)` or `list(events)` per callback) and documenting that subscribers must not write.

---

### What's missing from the observations

- The **call site** in `reasons/api.py` around line 139 (inside `_with_network` / `__exit__`) is referenced but not shown. Without it we can't confirm ordering, whether `publish` runs post-save/post-commit, or whether subscriber exceptions can corrupt the transaction.
- Whether **any non-test code subscribes** — `find_pubsub_usage` only shows tests and `api.py`'s `has_subscribers` guard. If production never subscribes, most of the above is latent.
- Whether the **MCP client background thread** ever touches the write path (`api.add_node` etc.). If it does, the thread-safety concern is live rather than theoretical.
- Whether `Node` / `Justification` or `db_path` identity are stable — relevant to whether `db_path` as a dict key could collide across logically separate stores.

## Topics to Explore

- [file] `reasons/api.py` — Locate the `_with_network.__exit__` block referenced by the pubsub docstring and the `has_subscribers(db_path)` guard at line 139; confirm publish runs after save and what happens if it raises.
- [function] `reasons/api.py:_with_network` — The hook that captures `before`/`after` snapshots; establishes whether events are ever emitted for intermediate cascade states and whether a subscriber write can recurse.
- [general] `pubsub-lifecycle` — Whether any production path (server, CLI) calls `subscribe`/`unsubscribe`, and whether anything prunes dead subscribers; the current `clear()` is documented only for test teardown.
- [file] `reasons/mcp_client.py` — The background thread at lines 45–50 and `run_coroutine_threadsafe` at 101; determine whether writes from that thread can reach `publish` (making the missing lock a real bug).
- [function] `reasons/pubsub.py:publish` — The two-bucket merge at lines 79–80; add a target asserting no double-delivery when a callback is registered both globally and per-db, and when `db_path=None`.

## Beliefs

- `pubsub-registry-is-unsynchronized` — `reasons/pubsub.py` performs every read and mutation of `_subscribers` without a lock, and the repo contains no threading primitives in that module.
- `subscriber-callbacks-are-strongly-retained` — `_subscribers` stores callbacks in plain `list[Subscriber]` buckets, and `grep` for `weakref`/`WeakSet`/`WeakValueDictionary` across the repo returns zero matches.
- `publish-deduplicates-nothing` — `publish` concatenates the `None` bucket and the `db_path` bucket (lines 79–80) without identity checks, so a callback in both buckets receives each event twice.
- `publish-shares-one-events-list` — Every subscriber in a single `publish` call receives the identical `list[ChangeEvent]` object; `ChangeEvent` is frozen but the list wrapper is not.
- `subscriber-failures-are-swallowed` — `publish` catches every `Exception` from a subscriber via `logger.exception` (lines 82–86), so the calling write transaction cannot observe subscriber failure.
- `unsubscribe-has-a-pop-race` — `unsubscribe` reads the bucket, mutates it, and then `pop`s it by key (lines 52–58) without atomicity, so a concurrent `subscribe` can have its bucket discarded.
