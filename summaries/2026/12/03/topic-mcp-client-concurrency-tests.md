---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Topic: Missing tests that would validate multiple threads submitting overlapping tool calls.

# Missing Tests: Concurrent Threads Submitting Overlapping Tool Calls

## What the code exposes

The MCP layer has two threads of interest:

**Server side — `reasons/mcp_server.py`**
- Every tool entry point (`search` line 60, `add` line 161, `retract` line 174, `assert_belief` line 184, `what_if` line 194, etc.) resolves its database via `_get_db()`.
- `_get_db()` (lines 44–49) lazily caches a **module-level `_db`** with no lock:
  ```python
  def _get_db() -> str:
      global _db
      if _db is None:
          _db = _find_db()
      return _db
  ```
- `_find_db()` (lines 36–42) walks the filesystem / reads `REASONS_DB` — cheap but not idempotent across threads if `REASONS_DB` or cwd ever differ mid-call.

**Client side — `reasons/mcp_client.py`**
- A persistent event loop runs in a background thread (`_thread`, `_ready` Event, lines 32–53).
- `call_tool` (line 100) is the concurrency-facing API. Every caller — however many threads — funnels through `asyncio.run_coroutine_threadsafe(self._call_tool_async(...), self._loop)`.
- `_call_tool_async` (line 106) awaits `self._session.call_tool(name, arguments)` on that single loop, so overlapping calls **are serialized by asyncio on the loop**, not the caller's thread.

**Existing tests — `tests/test_mcp_server.py` and `tests/test_mind_service.py`**
- All tests are single-threaded. There is no use of `threading`, `ThreadPoolExecutor`, or `threading.Lock` anywhere in the test files shown (grep for `thread|concurrent|Lock` returns 0 matches in `tests/`).
- The `db` fixture (lines 12–21) directly mutates the module global:
  ```python
  mcp_server._db = db_path
  yield db_path
  mcp_server._db = None
  ```
  This test itself is only safe because pytest runs tests sequentially in-process.
- `TestGetDb.test_lazy_discovery` (lines 47–52) exercises the lazy path, but with a single caller. No test asserts what happens when 8 threads race the first call.

## Where overlapping tool calls create risk

1. **Lazy `_db` initialization race.** Two threads hitting `search` before the fixture-equivalent runs can both see `_db is None` and both call `_find_db()`. That happens to be benign *only because* the discovery is deterministic. But there is no test pinning that invariant, and no lock, so a future change to `_find_db()` (e.g., caching, per-thread resolution, env-var watch) would introduce a silent data-location split.
2. **`what_if` vs. mutation.** `what_if` tools (line 194) take a read-only snapshot via `api.what_if_retract` while other threads may call `retract` or `assert_belief`. There is no test asserting the simulation reads a coherent snapshot rather than a half-applied cascade.
3. **Overlapping `add` on the same `node_id`.** Two threads can concurrently call `mcp_server.add("x", ...)` and then read `api.show_node("x", ...)`. One will win the unique constraint; the loser returns `{"error": ...}` from the `except (ValueError, KeyError)` block at line 165. No test asserts that the SURVIVING node has coherent text/justifications, nor that the loser's error handling doesn't corrupt the DB.
4. **Retract/assert interleaving.** `retract` cascades OUT to dependents (line 174); `assert_belief` cascades IN (line 184). Nothing in the observations shows that `api.retract_node` / `api.assert_node` are transactional. Without a test, an interleaved retract+assert could leave a node with a truth value that disagrees with its justification chain.
5. **Client-side fan-in.** `call_tool` (line 100) is documented as safe to call from any thread ("event loop thread, so ask.py can dispatch tool calls to any MCP server", lines 4–5). There is no test spawning multiple threads against one `MCPClient` to confirm results aren't dropped or reordered across the `run_coroutine_threadsafe` boundary.

## Concrete tests that are missing

**A. `TestGetDb.test_concurrent_first_call`** (test file `tests/test_mcp_server.py`)
Spawn 8+ threads, each calls `mcp_server._get_db()` with `_db = None` and `os.getcwd`/`REASONS_DB` patched. Assert: (a) all results are identical strings, (b) `mcp_server._db` is set exactly once (use a `_find_db` spy), (c) no exceptions escape.

**B. `TestAddTool.test_concurrent_add_distinct_nodes`**
Use `ThreadPoolExecutor(max_workers=8)` to call `mcp_server.add(f"node-{i}", f"text-{i}")` for `i in range(32)` against a single `db`. Assert all 32 nodes exist as `IN` and none report `{"error": ...}`. Validates SQLite transaction serialization for the add path.

**C. `TestAddTool.test_concurrent_add_same_node`**
Two threads simultaneously call `mcp_server.add("dup", "text")`. Assert exactly one returns `{"node_id": "dup", "truth_value": "IN"}`, the other returns `{"error": ...}`, and `api.show_node("dup")` is intact (no half-written justification).

**D. `TestRetractAssertTool.test_interleaved_retract_assert`**
One thread loops calling `mcp_server.retract("premise-a")`, another loops calling `mcp_server.assert_belief("premise-a")` for N iterations. After joining, assert `premise-a` is either `IN` or `OUT`, `derived-c`'s truth value is consistent with its antecedents, and no thread raised. This is the closest thing to "overlapping tool calls" the codebase actually encourages.

**E. `TestWhatIfTool.test_what_if_reading_during_retract`**
Thread A retracts `premise-a`; thread B calls `mcp_server.what_if("derived-c", action="retract")` repeatedly. Assert every `what_if` response reflects the same `derived-c` antecedent set as `api.show_node("derived-c")` would have at that moment — i.e., no torn read where `what_if` reports a cascade against a half-updated chain.

**F. `MCPClient` test — concurrent `call_tool` fan-in** (in `tests/test_mcp_client.py`, which does not appear in the observations)
With a `MagicMock` session whose `call_tool` is an `async def` that records invocation order, spin up 10 threads each issuing `client.call_tool("show", {"node_id": f"n-{i}"})`. Assert all 10 futures resolve, results match the mock payloads, and the event loop thread did not raise. This validates the `run_coroutine_threadsafe` contract at `mcp_client.py:100–107`.

**G. `tests/test_mcp_server.py` xdist safety check**
The `db` fixture mutates the module global (`mcp_server._db = db_path`). Add a regression test that monkeypatches `_db` inside the fixture (or asserts the fixture runs when `pytest-xdist -n 2` distributes tests). Not a concurrency test per se, but it's the fixture pattern that will bite the next person to add `threading` to the test suite.

## What the observations do NOT show (gaps)

- **`reasons/api.py` internals** — the observations never expose `add_node`, `retract_node`, `assert_node`, or their transaction handling. Without knowing whether they hold a write lock per call, tests B–E will either pass trivially (SQLite serializes) or fail at the `sqlite3.OperationalError: database is locked` boundary.
- **Full `reasons/mcp_client.py`** — only grep lines are shown (lines 4–121). Missing whether `_session.call_tool` is itself sync inside the async wrapper, and whether `_ready` (line 45) guarantees the loop is fully started before `call_tool` is invoked.
- **SQLite journal mode / busy timeout** — `reasons/pg.py:4` mentions "concurrent writers" but that is the Postgres backend. Nothing shows whether the SQLite path uses WAL (`PRAGMA journal_mode=WAL`) or a `busy_timeout`. Both determine whether tests B–E will flake or pass.
- **Remaining ~440 lines of `mcp_server.py` and ~440 lines of `tests/test_mcp_server.py`** — tools like `add_justification` (referenced at test line 197) and possibly `why_out`, `orphans`, etc. may have additional concurrency surfaces.
- **Any `tests/test_concurrency.py`** — none is referenced in the grep output, suggesting zero coverage of multi-threaded tool submission today.

## Topics to Explore

- [file] `reasons/mcp_client.py` — Full client; the `_ready` gate and `_call_tool_async` are the fan-in point for any client-side overlap test
- [file] `reasons/api.py` — Transaction/lock semantics of `add_node`, `retract_node`, `assert_node`; determines whether tests B–E will pass or flake
- [function] `reasons/mcp_server.py:_get_db` — The unsynchronized lazy global; candidate for either a lock or an explicit "single-threaded init only" contract
- [general] `sqlite-wal-and-busy-timeout` — Whether the SQLite backend uses WAL + busy_timeout to tolerate concurrent MCP tool calls
- [file] `tests/test_mcp_server.py` — The `db` fixture mutates a module global; check xdist / thread-local safety before adding concurrency tests

## Beliefs

- `mcp-server-tool-functions-share-global-db` — Every `@mcp.tool()` in `reasons/mcp_server.py` resolves its DB through the module-level `_db` cached in `_get_db()`.
- `mcp-server-get-db-is-unsynchronized` — `_get_db()` (lines 44–49 of `reasons/mcp_server.py`) performs lazy initialization without a `threading.Lock`, so first-call races are possible.
- `mcp-client-serializes-overlapping-calls-on-one-loop` — `MCPClient.call_tool` (line 100) submits every caller onto a single event loop via `asyncio.run_coroutine_threadsafe`, so overlapping tool calls are serialized per-client.
- `test-mcp-server-fixture-mutates-module-global` — The `db` fixture in `tests/test_mcp_server.py` writes `mcp_server._db` directly and resets it in teardown, making the suite non-reentrant across threads.
- `no-concurrency-tests-exist` — Neither `tests/test_mcp_server.py` nor `tests/test_mind_service.py` uses `threading`, `ThreadPoolExecutor`, or `Lock`, so overlapping tool calls are untested today.
- `llm-cost-tracking-is-lock-protected` — `reasons/llm.py` guards cost accounting with `_cost_lock = threading.Lock()` (line 57) across five call sites, demonstrating the codebase's established pattern for shared-state safety.
- `what-if-tools-are-read-only-simulations` — `mcp_server.what_if` (line 194) routes to `api.what_if_retract` / `what_if_assert` / `what_if_supersede`, which do not modify the database per their docstrings, so they are the cleanest target for a "reads coherently during mutation" test.
