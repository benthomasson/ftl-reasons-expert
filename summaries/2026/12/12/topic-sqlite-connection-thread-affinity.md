---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: Check whether `Storage`’s `sqlite3.connect(...)` connection is ever used outside its creating thread, because an `RLock` would not fix SQLite thread-affinity errors.

# Checking `Storage` for cross-thread use of `sqlite3.connect`

## What the observations confirm

**`Storage` creates a single long-lived connection with Python's default thread-affinity enforcement.**

`reasons/storage.py:146–153`:

```python
class Storage:
    def __init__(self, db_path: str | Path, project_name: str = ""):
        self.db_path = Path(db_path)
        self._is_new = not self.db_path.exists()
        self._project_name = project_name
        self.conn = sqlite3.connect(str(self.db_path))   # line 153
        self.conn.execute("PRAGMA journal_mode=WAL")
        self.conn.execute("PRAGMA foreign_keys=ON")
        self._init_schema()
```

The call at `reasons/storage.py:153` does **not** pass `check_same_thread=False`, so `self.conn` inherits Python's default `check_same_thread=True`. That has two consequences:

- `self.conn` may only be used from the thread that called `Storage.__init__`.
- Any call to `self.conn.execute / .executescript / .commit / with self.conn:` from another thread raises `sqlite3.ProgrammingError: SQLite objects created in a thread can only be used in that same thread` **before any user-level lock is consulted**.

**There is no lock in `Storage` to relax that constraint.** The `find_sqlite_thread_options` scan over `reasons/` finds exactly one `Lock()` — `_cost_lock = threading.Lock()` at `reasons/llm.py:57` (LLM cost accounting). There is no `RLock`, no `Lock()`, and no `check_same_thread=False` anywhere in `reasons/storage.py`, so between line 146 (class definition) and line 153 (the `connect`) there is nothing a lock could guard. The reader's premise holds: adding an `RLock` inside `Storage` would not fix a `ProgrammingError` — the check happens in pysqlite at the C level, not in user code.

Note also that `save()` at `reasons/storage.py:176` uses `with self.conn:` — that is a **transaction** context manager (commit on success, rollback on exception), **not a mutex**. It does not serialize access across threads; it just closes the transaction. So even the most-used write path offers no cross-thread protection.

## What the observations do NOT confirm

The scan gives us the shape of `Storage`, but it does **not** show whether any thread other than the constructor's ever touches `self.conn`. The gaps:

- **ThreadPoolExecutor call sites have no worker bodies shown.**
  - `reasons/repair_premises.py:151` — `with ThreadPoolExecutor(max_workers=parallel) as executor:`
  - `reasons/review_justifications.py:153` — same pattern
  - `reasons/review_premises.py:172` — same pattern
  - `reasons/build_wiki.py:595` — same pattern (import deferred to line 589)

  We cannot tell from the observations whether the worker closures capture a `Storage` instance (e.g., call `store.save(network)`, `store.add_source(...)`, `store.load(...)`) or whether they only touch in-memory networks and the LLM.

- **The `threading.Thread(...)` at `reasons/mcp_client.py:50` has no body shown.** It could be an MCP transport loop that never touches Storage — but that is not established by the observations.

- **`Storage` instances are created in two production locations, and both are in `reasons/api.py`** (`self.store = Storage(db_path)` at `reasons/api.py:134`, and `store = Storage(db_path, project_name=project_name)` at `reasons/api.py:211`). The observations show where they are created, not whether the object that holds `self.store` is itself handed to a worker thread. In particular, `reasons/api.py:134` is a long-lived service object; if any of its methods that call `self.store.save(...)` are dispatched to a threadpool, the error surfaces there.

- **Live test evidence is absent.** The threaded-path tests (`tests/test_import_agent.py`, `tests/test_api.py`, `tests/test_ask.py`, etc.) exercise `Storage` directly on the test thread. If the concurrent code paths in `repair_premises.py`, `review_justifications.py`, `review_premises.py`, or `build_wiki.py` were ever exercised with a shared `Storage`, the tests would fail with `ProgrammingError`. We do not have that result.

## How to confirm definitively

To close this out, read four things:

1. Each `with ThreadPoolExecutor(...)` block in `reasons/repair_premises.py`, `reasons/review_justifications.py`, `reasons/review_premises.py`, `reasons/build_wiki.py` — specifically, what closures/functions are submitted and whether they reference a `Storage` (directly or via `nonlocal`/`self`).
2. The body of the `threading.Thread(...)` in `reasons/mcp_client.py:50`.
3. The call sites of `self.store` in `reasons/api.py` — do any of them run inside a `run_in_executor` / `to_thread` / threadpool dispatch?
4. Whether `run_in_threadpool` (Starlette) is used anywhere that ends up calling `Storage` methods on the same instance.

If all four come back clean, the answer is: **the connection is not used cross-thread, and no `RLock` is needed**. If any one of them does capture a `Storage` instance, the correct fix is **not** an `RLock`; it is either:
- open a per-thread connection (`threading.local()` or a `contextmanager` that opens a short-lived connection per call, the pattern already used at `reasons/api.py:51, 884, 984, …`), **or**
- pass `check_same_thread=False` **and** guard every connection access with a lock — but the observations show neither is present today, so the first fix (per-thread connection) is the one consistent with the rest of the codebase.

## Topics to Explore

- [file] `reasons/repair_premises.py` — Read the `ThreadPoolExecutor` block around line 151; confirm whether any submitted task closure captures a `Storage` instance.
- [file] `reasons/review_justifications.py` — Same check at line 153; this is one of four parallel-executor sites.
- [file] `reasons/build_wiki.py` — Largest executor site (import at line 589, `with ThreadPoolExecutor(...)` at line 595); likely the hardest case to reason about, so read it fully.
- [file] `reasons/mcp_client.py` — The raw `threading.Thread(...)` spawned at line 50; verify whether its run loop can reach a `Storage`.
- [file] `reasons/api.py` — Lines 134 and 211 create every production `Storage`; trace whether the holder object is ever dispatched to a worker thread.

## Beliefs

- `storage-connection-uses-default-check-same-thread` — The `sqlite3.connect(str(self.db_path))` call at `reasons/storage.py:153` does not pass `check_same_thread=False`, so pysqlite enforces the default single-thread affinity.
- `storage-connection-is-bound-to-constructor-thread` — Because of that default, `self.conn` may only be used on the thread that invoked `Storage.__init__`.
- `storage-has-no-connection-level-lock` — There is no `RLock`/`Lock` wrapping `self.conn` anywhere in `reasons/storage.py` (the only lock in `reasons/` is `_cost_lock` at `reasons/llm.py:57`, unrelated to SQLite).
- `storage-save-uses-a-transaction-context-not-a-lock` — The `with self.conn:` at `reasons/storage.py:176` opens a transaction (commit/rollback), not a cross-thread mutex.
- `storage-cross-thread-use-raises-sqlite-programmingerror` — Any use of `Storage.conn` from a non-constructor thread raises `sqlite3.ProgrammingError` regardless of any lock, so a user-level `RLock` would not fix it.
