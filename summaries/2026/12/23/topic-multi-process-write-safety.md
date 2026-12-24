---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Determine whether multiple CLI/API processes are expected to write the same SQLite DB concurrently; that decides whether SQLite’s own locking is sufficient or an app-level file lock is needed.

# Concurrency & Locking in `reasons`: What the Evidence Actually Shows

## The short answer

**Nothing in the captured evidence suggests concurrent multi-process writing is designed for — but the observations cannot rule it out, because the real implementation was never examined.** Every file-level observation about storage and the API landed on the backwards-compat shims (`reasons_lib/storage.py:1` and `reasons_lib/api.py:1`), which are single-line re-exports (`from reasons.storage import *`). The actual code — `reasons/storage.py` ("SQLite persistence") and `reasons/api.py` ("Functional Python API") per CLAUDE.md's Project Structure, ~lines 22–27 — was not captured.

What we *can* conclude: the architecture is **CLI-first, no server, one process per command**, and SQLite's own locking appears to be the only concurrency mechanism — no app-level lock code was found, no WAL/`busy_timeout`/`PRAGMA` configuration was observed, no docs mention concurrency, and no concurrency tests exist. Whether that posture is *sufficient* hinges on settings inside `reasons/storage.py` that we cannot see.

## What the observations establish

### 1. The pattern searches provably missed the real code — treat all "zero matches" as unverified

The `sqlite_connection_settings` search included `sqlite3\.connect` and returned **0 matches**. But `reasons/storage.py` is documented as "SQLite persistence" (CLAUDE.md ~line 27) and `tests/test_storage.py` covers "SQLite round-trips" (~line 37) — the code *must* call `sqlite3.connect` somewhere. Likewise, `docs_concurrency_notes` searched for `SQLite|sqlite` and found nothing, yet CLAUDE.md ~line 90 literally says "SQLite."

**Conclusion: the searches never reached `reasons/storage.py` or CLAUDE.md.** So the zero matches for `flock|fcntl|filelock|threading.Lock` (existing_lock_mechanisms) and for `journal_mode|busy_timeout|PRAGMA` must be read as "unverified absence," not "proven absence." The one document we can read in full — CLAUDE.md, 98 of 99 lines — genuinely contains no discussion of concurrency, locking, or multi-process access.

### 2. There is no API *process* — one classic scenario is off the table

CLAUDE.md (~line 26) describes `reasons/api.py` as a "Functional Python API (returns dicts, for CLI + LangGraph)" — a library, not a service. Consistent with that, the `server_deployment_model` search for `uvicorn|gunicorn|Flask|FastAPI|ThreadingHTTP|multiprocessing` returned **0 matches**. So the question's premise of "CLI/API processes" needs adjusting: the only realistic concurrency vectors are:

- **Simultaneous CLI invocations** — each `uv run reasons <cmd>` (CLAUDE.md Commands, ~lines 53–78) is a separate OS process opening the same `reasons.db`, and roughly half the commands are writers (`add`, `retract`, `assert`, `challenge`, `defend`, `nogood`, `propagate`, imports, `backfill-hashes`).
- **LangGraph fan-out** — if an agent graph invokes reasons tools from parallel branches. That graph definition isn't in these observations.

### 3. Design intent is atomicity, not concurrency

CLAUDE.md's Design Decisions (~lines 88–95) state the rationale: *"SQLite (not markdown) for ACID transactions during propagation cascades"* and *"BFS propagation ensures all dependents are recomputed when a node changes."* That is a **crash-safety rationale** — long cascades must commit or roll back as a unit. Nothing addresses two processes racing. The 211-test suite (~line 86) is round-trip/functional per the test file list — no concurrency, thread, or lock tests.

## The decision: SQLite's own locking vs. an app-level file lock

| Scenario | Verdict |
|---|---|
| Single user, one command at a time; rare overlap | SQLite's own locking suffices — **provided** a busy timeout is set so overlap waits rather than erroring |
| Routine concurrent writers (automation, parallel agent calls) | SQLite is still *correct* (no torn writes, ever), but expect `database is locked` errors under default settings; choose WAL + `BEGIN IMMEDIATE` vs. an app-level lock |
| Long propagation transaction + concurrent reader (`reasons status` during `reasons propagate`) | Default rollback-journal mode blocks readers; WAL fixes this |

Three practical notes:

1. **SQLite's locks are always active, app lock or not.** An `flock` would be *in addition to* SQLite's locking, never a replacement. The real question is whether you serialize writers deterministically at the app layer or rely on SQLite's lock + busy-wait.
2. **If `reasons/storage.py` uses Python's `sqlite3` defaults**, connections get a 5-second busy timeout (`connect(timeout=5.0)`), rollback-journal mode, and deferred implicit transactions. A long cascade in process A will make process B fail with `OperationalError: database is locked` after 5s — and read-then-write patterns in deferred transactions can hit the SHARED→RESERVED upgrade path where the busy handler isn't honored at all. This is why the unobserved `connect()` call and transaction scoping are the deciding evidence.
3. **Semantics favor a coarse lock if concurrency is ever real.** Propagation is a *global* recompute (BFS over the whole dependency graph) — two interleaved cascades aren't meaningfully concurrent; the second just redoes the first's work. Wrapping mutating commands in an exclusive file lock would be semantically clean and cheap for this write-rare workload.

**My read:** the repo assumes serialized access; SQLite's locking is implicitly the only mechanism, with nothing configured to make contention graceful. That's fine for the single-user CLI case and fragile the moment an agent and a human (or two agents) share a `reasons.db`.

## What's missing to decide definitively

- **`reasons/storage.py` content** — the `connect()` call (timeout, PRAGMAs, `check_same_thread`) and whether cascades run inside explicit transactions (`with conn:` / `BEGIN IMMEDIATE`) or implicit autocommit.
- **`reasons/api.py` / `reasons/cli.py` content** — whether each command opens/closes its own connection, and where transactions begin/commit relative to propagation.
- **`reasons/network.py` propagation code** — whether a cascade is one transaction or many; that determines which interleavings are possible.
- **The LangGraph integration** — whether tools are invoked from parallel branches, and with threads or processes.
- **Deployment model** — is `reasons.db` per-user on a workstation, or shared across agents/automation?

## Topics to Explore

- [file] `reasons/storage.py` — The real SQLite persistence layer; inspect `connect()` for timeout/PRAGMAs and how transactions are scoped. This single file decides the locking question.
- [file] `reasons/api.py` — The functional API shared by CLI and LangGraph; check connection lifecycle per call and whether any serialization happens here.
- [function] `reasons/network.py:propagate` — How the BFS recompute interacts with storage; whether a cascade is one atomic transaction or many small ones.
- [general] `langgraph-integration` — How agents invoke reasons tools; parallel graph branches are the most plausible source of concurrent writers.
- [general] `sqlite-locking-defaults` — WAL vs. rollback journal, busy_timeout, and the BEGIN IMMEDIATE upgrade-deadlock path — the background needed to judge storage.py's settings.

## Beliefs

- `reasons-lib-shims-re-export-reasons-package` — `reasons_lib/storage.py` and `reasons_lib/api.py` are single-line `import *` shims; the real implementations live in `reasons/storage.py` and `reasons/api.py`.
- `pattern-searches-missed-reasons-package` — The zero-match on `sqlite3\.connect` proves the pattern searches never reached `reasons/storage.py`, so all "no locks / no PRAGMAs found" results are unverified absences.
- `reasons-api-is-in-process-not-http` — `reasons/api.py` returns dicts for the CLI and LangGraph; no HTTP server (uvicorn/Flask/FastAPI) exists in the repo.
- `sqlite-rationale-is-acid-not-concurrency` — CLAUDE.md justifies SQLite solely by ACID transactions during propagation cascades; no documentation addresses concurrent writers.
- `propagation-recomputes-all-dependents` — BFS propagation recomputes every dependent's truth value on any node change, making each mutating command a global read-modify-write cycle.
