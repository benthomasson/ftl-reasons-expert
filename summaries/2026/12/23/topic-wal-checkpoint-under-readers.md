---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: The upstream SQLite semantics (`sqlite3_wal_checkpoint_v2`) for `PASSIVE`/`RESTART`/`TRUNCATE`, especially the "oldest reader snapshot" rule and the `busy`/`log`/`checkpointed` return triple.

# `sqlite3_wal_checkpoint_v2`: PASSIVE / RESTART / TRUNCATE, the Oldest-Reader Rule, and the `busy`/`log`/`checkpointed` Triple

## First, what the observations actually establish

Before the semantics: **none of this topic is implemented or referenced anywhere in the reasons codebase.** Every probe aimed at it came back empty:

- `wal_checkpoint` → 0 matches
- `PASSIVE|RESTART|TRUNCATE` → 0 matches
- `checkpointed` → 0 matches
- `snapshot|Snapshot` → 0 matches
- symbol `checkpoint` → 0 definitions, 0 doc mentions

The three `oldest` hits are false positives from the search pattern — they are **search-result sort ordering**, not WAL read marks:

- `reasons/cli.py:3929` — `--sort` choices `["relevance", "newest", "oldest"]`
- `reasons/api.py:3265` — docstring for that same `sort` parameter
- `reasons/api.py:3333` — `if sort in ("newest", "oldest"):` ordering branch

`CLAUDE.md` confirms `reasons/storage.py` is the SQLite layer (chosen "for ACID transactions during propagation cascades") but says nothing about journal mode. Nothing here indicates `journal_mode=WAL` is ever set — and since Python's `sqlite3` leaves SQLite at its default rollback journal, it is entirely possible checkpointing is moot for `reasons.db`. So what follows is **upstream SQLite documentation, not repo behavior**; I close with exactly what we'd need to observe to tie it back.

## The WAL model in three sentences

In WAL mode, writers append page images ("frames") to a sidecar `-wal` file; the main database file is only ever modified by a **checkpoint**, which copies ("backfills") committed frames into the main file. A reader starts a read transaction at a specific frame boundary — the last commit frame (`mxFrame`) at that instant — and publishes that value as its **read mark** in the shared-memory WAL-index (mark 0 is special: "the db file alone suffices," available once everything is backfilled). Checkpointing is the act of moving frames from the WAL into the db file **without breaking any live snapshot** — that constraint produces every rule below.

## The "oldest reader snapshot" rule

A reader with mark `k` reads a page from the WAL if its latest visible change is in frames ≤ `k`; otherwise it reads the page from the **database file**. Corollary: if a checkpoint backfilled any frame `f > k` into the db file, a reader at mark `k` would fetch a page from the db file and see a version *newer than its own snapshot* — silent corruption. So backfill may only advance to:

```
mxSafeFrame = min(WAL's mxFrame, every active reader's read mark)

frame:    1 .............. k .................. N  (= "log")
                           ↑                   ↑
             oldest reader's mark           writers append here
             |←── backfillable ──→|←──── pinned ────→|
                 ("checkpointed" ≤ k)   (log − checkpointed)
```

The **oldest live reader snapshot caps the checkpoint**. Readers never block writers (that's the point of WAL), but readers *do* block checkpoints. Note that SQLite's automatic checkpoint — triggered on commit once the WAL exceeds `wal_autocheckpoint` pages (default 1000) — runs in **PASSIVE** mode, so one long-lived read transaction makes auto-checkpoint silently stall and the WAL grow without bound.

## The modes (`eMode`)

The modes nest strictly: PASSIVE ⊆ FULL ⊆ RESTART ⊆ TRUNCATE — each does everything the previous does, plus more waiting or more effect. (`sqlite3_wal_checkpoint()` v1 ≡ v2 with PASSIVE and NULL out-params. FULL is included here only because RESTART is defined relative to it.)

| Mode | Value | Waits for writers (busy handler)? | Waits for readers (busy handler)? | Extra effect on success |
|---|---|---|---|---|
| PASSIVE | 0 | no | no | none — best effort; busy handler is **never invoked** |
| FULL | 1 | yes | no | db synced if fully backfilled (still reader-capped) |
| RESTART | 2 | yes | **yes** — blocks until all readers are done with the log | next write *restarts* the WAL at frame 1 (file not resized) |
| TRUNCATE | 3 | yes | **yes** | RESTART **plus** `-wal` truncated to 0 bytes |

RESTART's wait is what makes it safe to overwrite the WAL from the beginning: no reader may still need any frame. Only TRUNCATE actually reclaims disk space.

## The `busy` / `log` / `checkpointed` triple

```c
int sqlite3_wal_checkpoint_v2(sqlite3 *db, const char *zDb,
                              int eMode, int *pnLog, int *pnCkpt);
/*   rc       — SQLITE_OK / SQLITE_BUSY / error
     *pnLog   — total frames in the WAL
     *pnCkpt  — frames successfully copied into the db file  */
```

Python's stdlib `sqlite3` does **not** bind this function — the only reachable surface is the PRAGMA, which flattens the triple into one result row with literally these column names:

```
sqlite> PRAGMA wal_checkpoint(TRUNCATE);
busy        log         checkpointed
----------  ----------  ----------
0           5230        5230
```

- **busy** — `0` iff the equivalent v2 call returned `SQLITE_OK`; `1` iff it returned `SQLITE_BUSY`.
- **log** — frames in the WAL (v2's `*pnLog`).
- **checkpointed** — frames of the log now in the db file (v2's `*pnCkpt`) — a cumulative backfill watermark, so `log − checkpointed` is the pinned frame count.

| Triple | Interpretation |
|---|---|
| `0, N, N` | Fully drained. TRUNCATE also zeroed the file; RESTART guarantees the next writer restarts the log. |
| `0, N, M` (M<N) | "Successful" partial checkpoint — the classic PASSIVE outcome. N−M frames pinned, almost always by the oldest reader snapshot. |
| `1, N, N` | Backfill completed, but the restart/truncate phase gave up (busy handler exhausted waiting for readers). File size unchanged. |
| `1, N, M` | Blocked partway — **busy=1 does not mean zero progress**; M frames did move. |
| `1, -1, -1` | Never ran: another checkpoint held the CHECKPOINTER lock. |
| `0, 0, 0` | WAL empty; nothing to do. |

Practical gotchas for this stack: don't use `busy` as a completeness signal — compare `log` vs `checkpointed`; TRUNCATE only truncates on `busy=0`; and in Python the blocking waits in FULL/RESTART/TRUNCATE are bounded by `sqlite3.connect(timeout=...)` (default 5.0s), which is the busy-timeout.

## What's missing from the observations

1. **Journal mode**: no search covered `journal_mode`, `PRAGMA`, or the connection setup in `reasons/storage.py`. If the DB isn't in WAL mode, everything above is moot.
2. **The binding**: stdlib `sqlite3` vs. a wrapper — determines whether the reachable surface is the PRAGMA row or a direct v2 call (stdlib: PRAGMA only).
3. **Transaction lifetimes**: whether `reasons propagate` (BFS cascade, per CLAUDE.md) or import/export holds long read transactions — the exact pattern the oldest-reader rule punishes.
4. **Checkpoint triggers**: nothing in the repo calls `wal_checkpoint` or tunes `wal_autocheckpoint`; if WAL is on, the default auto-checkpoint is the only thing draining the log.
5. Confirmation that the `oldest` matches (`reasons/cli.py:3929`, `reasons/api.py:3265`, `reasons/api.py:3333`) are purely sorting — worth eyeballing `reasons/api.py:3333` to rule out DB snapshot logic nearby.

## Topics to Explore

- [file] `reasons/storage.py` — The only place that could set `journal_mode=WAL`, configure `busy_timeout`, or issue `PRAGMA wal_checkpoint`; none of the current searches probed it, so checkpoint applicability is unverified.
- [general] `wal-mode-usage-in-reasons` — Whether `reasons.db` runs in WAL at all: search storage and `tests/test_storage.py` for `journal_mode`, `PRAGMA`, and `connect(` — if it's the default rollback journal, the entire checkpoint topic is dead code by omission.
- [general] `propagate-transaction-scope` — How `uv run reasons propagate` scopes read/write transactions across BFS retraction cascades; long-lived read snapshots are precisely what the oldest-reader rule pins.
- [repo] `sqlite/sqlite` — Upstream reference implementation: `src/wal.c` (`sqlite3WalCheckpoint`, `walCheckpoint`, `walRestartLog`) is where `mxSafeFrame = min(read marks)` is computed and the triple's values originate.
- [general] `pragma-wal-checkpoint-vs-v2` — The exact mapping between the C API's `(rc, pnLog, pnCkpt)` and the PRAGMA's `(busy, log, checkpointed)` row, and why Python stdlib `sqlite3` only exposes the latter.

## Beliefs

- `reasons-repo-lacks-checkpoint-calls` — No file in the reasons repo invokes or wraps WAL checkpointing: searches for `wal_checkpoint`, `PASSIVE|RESTART|TRUNCATE`, `checkpointed`, and `snapshot` all returned zero matches.
- `oldest-matches-are-sort-options` — The three "oldest" occurrences (`reasons/cli.py:3929`, `reasons/api.py:3265`, `reasons/api.py:3333`) implement search-result ordering and are unrelated to SQLite's oldest-reader snapshot rule.
- `oldest-reader-limits-backfill` — In upstream SQLite, a checkpoint can backfill WAL frames only up to the smallest active reader read-mark, so `log − checkpointed` in the return triple equals the frames pinned by readers.
- `passive-checkpoint-never-invokes-busy-handler` — PASSIVE mode never blocks and never calls the busy handler; it can report success (`busy=0`) with `checkpointed < log` when readers cap it.
- `truncate-extends-restart` — TRUNCATE performs all of RESTART's work and additionally truncates the `-wal` file to zero bytes, but only on successful completion (`busy=0`); RESTART itself never resizes the file.
