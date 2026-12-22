---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: How SQLite auto-checkpoints `-wal` and what a long-lived connection implies for sidecar growth.

# Auto-checkpointing the `-wal` sidecar, and what a long-lived connection implies

**TL;DR:** In WAL mode, SQLite appends every commit as page-image "frames" to `reasons.db-wal` and only folds them back into `reasons.db` during a *checkpoint*. Auto-checkpointing needs no code — it's on by default at 1000 pages (~4 MiB) and runs a *passive* checkpoint in whichever process just committed. A passive checkpoint can only reclaim frames that no active reader still needs, and only rewinds the WAL when no reader is mid-read. So a long-lived connection that ever leaves a transaction (or an un-exhausted cursor) open pins the WAL and it grows **without bound**. Even in the healthy case, the `-wal`/`-shm` files are only deleted when the *last* connection closes cleanly — which a long-lived MCP server never does.

But before applying that to this codebase, there's a problem with the evidence.

## What the zero-match greps actually tell us

All four pattern searches returned zero: no `journal_mode`/`wal_autocheckpoint`, no `checkpoint`, no `PRAGMA` at all, and — tellingly — no `sqlite3.connect`, `create_engine`, or `.connect(` anywhere in the searched corpus. That last one is a red flag, not a finding: CLAUDE.md ~line 26 describes `storage.py` as "SQLite persistence," ~line 53 documents `uv run reasons init # create reasons.db`, and the Design Decisions section (~line 92) says "SQLite (not markdown) for ACID transactions during propagation cascades." A project that demonstrably opens SQLite connections cannot contain zero connection-creation sites.

The two file reads explain it. `reasons_lib/storage.py:1` is literally `from reasons.storage import *  # noqa: F401,F403`, and `reasons_lib/mcp_server.py:1` is `from reasons.mcp_server import *  # noqa: F401,F403`. Both are 3-line backwards-compat shims (CLAUDE.md ~line 33 confirms: "backwards-compat shim — re-exports from reasons/"). The real implementations — `reasons/storage.py` and `reasons/mcp_server.py` — were **never read**; the greps almost certainly ran against the shim package only. (Note also that CLAUDE.md's structure listing omits `reasons/mcp_server.py` entirely, yet its shim proves the module exists — the doc is slightly stale.)

So what we can honestly conclude: the searched scope contains no pragmas and no explicit checkpoint calls. Whether the *real* storage layer configures WAL is unknown, and even a repo-wide zero would be inconclusive — see the regime discussion below.

## How WAL auto-checkpointing works

1. **WAL writes append.** Once `PRAGMA journal_mode=WAL` is set, commits append frames to `reasons.db-wal`; the main file is only modified by checkpoints. A `reasons.db-shm` shared-memory index (tracking each reader's "read mark") exists while any connection is open.
2. **Auto-checkpoint is default-on.** `wal_autocheckpoint` defaults to **1000 pages** (~4 MiB at the default 4 KiB page size). Since the searched code contains no override, this default governs if WAL is on. After any commit that pushes the WAL to ≥ 1000 pages, SQLite runs a checkpoint *inline, in the process that just committed*.
3. **Auto-checkpoints are PASSIVE.** They copy only frames up to the *oldest active reader's snapshot*, and they rewind the WAL to offset 0 (so the next writer overwrites from the start) only if no reader is using it at that moment. They never block, never wait, never truncate the file.
4. **Rewind ≠ shrink.** After a successful checkpoint, `-wal` stays at its high-water size on disk — logically empty, physically unchanged. Only an explicit `PRAGMA wal_checkpoint(TRUNCATE)` or `PRAGMA journal_size_limit` shrinks it.
5. **Deletion happens only at the end.** SQLite checkpoints fully and removes `-wal`/`-shm` when the **last** connection closes cleanly.

| Mode | Trigger | Waits for readers? | Rewinds WAL? | Truncates file? |
|---|---|---|---|---|
| PASSIVE | auto-checkpoint (default) | No | Only if no reader active | No |
| FULL | `PRAGMA wal_checkpoint(FULL)` | Yes | No | No |
| RESTART | `PRAGMA wal_checkpoint(RESTART)` | Yes | Yes | No |
| TRUNCATE | `PRAGMA wal_checkpoint(TRUNCATE)` | Yes | Yes | Yes (0 bytes) |

Mental model: the WAL is a ring buffer. Writers append; the checkpointer rewinds. A pinned reader prevents the rewind, so appends grow the file forever.

## What a long-lived connection implies

The long-lived connection here is the MCP server behind `reasons_lib/mcp_server.py:1` (MCP servers are persistent processes by design; whether it opens one connection per process vs. per request is unverified — the real `reasons/mcp_server.py` wasn't read). The CLI commands (CLAUDE.md ~lines 53–79) are one-shot processes by contrast.

1. **The sidecars never go away.** A `uv run reasons ...` invocation opens and closes; if it's the only connection, clean close deletes `-wal`/`-shm`. A server holding a connection for its lifetime keeps both files on disk indefinitely at high-water size — even with perfectly healthy checkpointing.
2. **The server is its own checkpointer.** Auto-checkpoint runs in the committing process. If the MCP server is the dominant writer, it both appends frames and is the only thing attempting to reclaim them.
3. **A pinned snapshot means unbounded growth.** This is the classic WAL pathology. Python's stdlib `sqlite3` with the default `isolation_level` opens a transaction on every DML statement and holds it until an explicit `.commit()`; an un-exhausted cursor similarly holds a read snapshot. If the server's connection ever parks in that state, passive auto-checkpoints can't copy frames past its read mark and can't rewind — every subsequent commit appends, and `-wal` grows without bound until the transaction ends. (An *idle, transaction-free* connection blocks nothing; it's held transactions that hurt.)
4. **The worst case is self-inflicted.** Combining #2 and #3: a leaked transaction on the server's own connection means it appends frames, crosses the 1000-page threshold, attempts a checkpoint, and is stopped by *its own* read mark — deadlocking its own WAL reclamation.
5. **Growth is amplified by this app's write pattern.** CLAUDE.md ~line 92 (ACID during "propagation cascades") and ~line 95 ("BFS propagation ensures all dependents are recomputed") mean one `retract`, `challenge`, or `nogood` command can dirty many nodes across many pages in a single transaction. The 1000-page threshold gets crossed quickly — benign when reclamation works, catastrophic when it doesn't.
6. **Recovery cost compounds.** Crash with a large WAL and the next opener — including a one-shot CLI call — must replay it before serving reads.

Standard mitigations, for when `reasons/storage.py` is actually read: strict transaction scope (`with conn:` per operation), periodic `wal_checkpoint(TRUNCATE)`, and `journal_size_limit` to cap the high-water mark.

## The competing regime: WAL may not be enabled at all

Stdlib `sqlite3` never enables WAL implicitly. A fresh `reasons.db` defaults to rollback-journal (DELETE) mode, where the `-journal` sidecar exists only mid-transaction and vanishes at commit — **no `-wal` file exists to grow**. In that regime the long-lived connection creates a different problem: a writer excludes readers, so a server mid-write makes concurrent `uv run reasons status` calls block or fail with `SQLITE_BUSY`.

One caveat keeps the greps from settling this: **WAL mode is persistent** — it's recorded in the database file header, not per-connection. If anything ever set `journal_mode=WAL` on `reasons.db` (an older code version, a manual session, a GUI tool), the file stays in WAL mode regardless of what current code says. The code and the DB file can disagree; the file is authoritative.

## What's missing from the observations

- **`reasons/storage.py`** — the actual journal mode, connection factory, `isolation_level`, and commit discipline. Only its 3-line shim was read.
- **`reasons/mcp_server.py`** — connection lifecycle (per-process vs. per-request), threading (`check_same_thread`?), and whether it shares `reasons.db` with the CLI.
- **The runtime DB file** — the empirical answer:
  ```bash
  sqlite3 reasons.db 'PRAGMA journal_mode;'   # "wal" or "delete" — settles the question
  ls -l reasons.db-wal reasons.db-shm          # sidecars, if any
  ```
- **Repo-wide re-run of the greps** — the zero-match results are only meaningful for the scope they covered, which the shim reads strongly suggest was `reasons_lib/` alone.

## Topics to Explore

- [file] `reasons/storage.py` — The real persistence layer behind the shim; this is where journal mode, the connection factory, `isolation_level`, and commit discipline actually live, and it was never read.
- [file] `reasons/mcp_server.py` — The real MCP server; determines whether the "long-lived connection" exists per-process or per-request, and how the connection is shared across threads.
- [general] `python-sqlite3-implicit-transactions` — How the stdlib's default `isolation_level` opens a transaction on DML and holds it until `commit()`, and how un-exhausted cursors hold read snapshots — the two ways a long-lived connection pins a WAL.
- [general] `wal-checkpoint-modes` — PASSIVE vs. FULL/RESTART/TRUNCATE semantics, and why auto-checkpointing alone never shrinks `-wal` on disk.
- [general] `cli-server-db-concurrency` — Whether one-shot CLI processes and the long-lived MCP server share `reasons.db`, and how WAL's one-writer/many-readers model changes that story vs. default DELETE mode.

## Beliefs

- `reasons-lib-contains-re-export-shims` — `reasons_lib/storage.py` and `reasons_lib/mcp_server.py` are 3-line wildcard re-export shims; all real storage and MCP logic lives in the `reasons/` package.
- `sqlite3-default-journal-mode-is-delete` — The stdlib `sqlite3` module never enables WAL implicitly; a fresh `reasons.db` runs in rollback-journal (DELETE) mode with no `-wal` sidecar unless `reasons/storage.py` explicitly sets `journal_mode=WAL`.
- `wal-auto-checkpoint-defaults-to-1000-pages` — In WAL mode, auto-checkpointing requires no code: it fires after a commit takes the WAL to ≥1000 pages (~4 MiB) and runs a PASSIVE checkpoint in the committing process; the codebase sets no `wal_autocheckpoint` override, so this default governs.
- `open-transaction-causes-unbounded-wal-growth` — A long-lived connection holding an open transaction (including Python sqlite3's implicit DML transaction before `commit()`) or an un-exhausted cursor pins the WAL read mark, preventing passive auto-checkpoints from copying frames or rewinding the WAL, so `-wal` grows without bound until the transaction ends.
- `last-connection-close-deletes-wal-sidecars` — SQLite deletes `-wal` and `-shm` only when the last connection closes cleanly; a long-lived MCP server process keeps both files on disk at their high-water size for its entire lifetime, while one-shot CLI invocations do not.
