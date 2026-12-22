---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# File: .git/logs/refs/heads/main

# `.git/logs/refs/heads/main` — The Reflog for the Local `main` Branch

Before anything else, a flag for you: **this is not source code, and nothing in the Python project imports it.** It lives under `.git/` — Git's private state directory — and the "Imported By" list in this dossier is an artifact of a static-analysis tool that crawled past the project root. The tests listed (`tests/test_cli.py`, `tests/test_ask.py`, etc.) import the `reasons` / `reasons_lib` packages, not a path inside `.git/`. Treat that section as noise.

That said, the file is genuinely worth reading: it's an **append-only audit log of every update to this clone's local `main` branch pointer**, and it tells you precisely how this machine has been used.

## Purpose

Git maintains three layers:

1. **Immutable objects** (commits, trees, blobs) in `.git/objects`
2. **Mutable refs** (`.git/refs/heads/main` holds the current tip SHA)
3. **Reflogs** — this file — recording every movement of a ref

This file answers: *where has `main` pointed, who moved it, when, and why?* It serves three concrete roles:

- Powers `git reflog show main` and selector syntax like `main@{3}` or `main@{2026-11-25}`
- Acts as the **safety net**: commits "removed" by resets/rewrites stay recorded here, keeping them reachable so `git gc` won't prune them
- Provides a forensic record of workflow: this clone was created from `github.com:benthomasson/ftl-reasons.git` (line 1), manually reset once ~81 minutes later (line 2), and has since been advanced **exclusively by fast-forward `git pull`s** on a near-daily cadence (lines 3–16). No `commit:`, `merge:`, or `rebase:` entries exist — this is a **read-only consumer checkout**, never a contributor.

## Key Components

Each of the 16 lines follows one grammar:

```
<old-oid> <new-oid> <name> <<email>> <unix-time> <tz>\t<message>\n
```

Dissecting line 1:

| Field | Value | Meaning |
|---|---|---|
| old-oid | `0000...0000` | 40-hex sentinel: the ref did not exist yet (birth event) |
| new-oid | `0cc147af...` | First value `main` took in this clone |
| ident | `Ben Thomasson <bthomass@redhat.com>` | Committer-style identity of whoever ran the command |
| time | `1795028608 +0000` | Unix epoch, UTC (Nov 18, 2026, 19:03:28 UTC) |
| message | `clone: from github.com:benthomasson/ftl-reasons.git` | Conventional `<subcommand>: detail` format |

Message vocabulary present in this file: `clone:`, `reset: moving to <arg>`, `pull: Fast-forward`. Notably absent: `commit:`, `merge:`, `rebase (finish):`.

The selectors `main@{n}` index directly into this file: `main@{0}` = `4a7b744` (current tip), `main@{15}` = `0cc147a` (the post-clone value).

**Full timeline** (dates converted from the epoch timestamps; all UTC):

| # | When (UTC) | Op | main moved |
|---|---|---|---|
| 1 | Wed Nov 18, 19:03:28 | clone | (birth) → `0cc147a` |
| 2 | Wed Nov 18, 20:24:49 | reset to `b66c371~1` | `0cc147a` → `007e4a0` |
| 3 | Thu Nov 19, 20:55:02 | pull (ff) | `007e4a0` → `88ce806` |
| 4–10 | Nov 21–27, ~09:00 | pull (ff) | → `746f707` … `13a7a0e` |
| 11–14 | Nov 28–Dec 5, ~16:00 | pull (ff) | → `bd4f999` … `f675923` |
| 15 | Sun Dec 6, 09:00:08 | pull (ff) | → `9e0c283` |
| 16 | Tue Dec 8, 09:00:09 | pull (ff) | → `4a7b744` |

## Patterns

- **Event sourcing / append-only ledger**: current state = last line's `new-oid` (a fold over events). History is never rewritten except by reflog expiry.
- **Sentinel-as-null**: the all-zeros OID marks ref birth — first-class "did not exist" semantics.
- **Literal argument echo**: line 2's `reset: moving to b66c3713...~1` preserves the argument *exactly as typed*. A human at a terminal would more likely type `HEAD~1`; a raw SHA with `~1` suggests a script or a pinned rollback ("back off exactly this commit").
- **Local-only metadata**: unlike everything else in Git's distributed model, reflogs never travel via push/fetch/clone. Every clone has an independent one.
- **Scheduled sync cadence**: timestamps cluster at exactly 09:00:0x and 16:00:0x UTC with seconds-level jitter (09:00:00, 09:00:01, 09:00:05…), consistent with a cron-style job; the outliers (19:03 clone, 20:24 reset, 20:55 pull, 01:00 pull) look manual.

## Dependencies

- **Producers**: `git clone` (line 1), `git reset` (line 2), `git pull`'s merge step (lines 3–16). All ref updates flow through the same lock-write-append machinery, gated by `core.logAllRefUpdates` (default `true` in non-bare repos).
- **Consumers**: `git reflog show main`, `git log -g main`, `main@{n}` and `main@{<date>}` selectors (date selectors use the timestamps in field 5), and `git gc` reachability analysis.
- **Config**: `gc.reflogExpire` (default 90 days) and `gc.reflogExpireUnreachable` (default 30 days) control retention.
- **Sibling files**: `.git/refs/heads/main` (must contain `4a7b744...`), `.git/logs/HEAD` (records the same movements plus checkouts), `.git/logs/refs/remotes/origin/*` (fetch-driven).
- **The "Imported By" list is spurious**: no Python module can import this. If your analysis tooling reports otherwise, exclude `.git/**` from its crawl.

## Flow

**Write path** (every entry): the invoking command acquires `refs/heads/main.lock`, writes the new OID to the ref file, then appends one line here — and a parallel line to `.git/logs/HEAD`, since HEAD is attached to main. The message is supplied by the command: clone writes `clone: from <url>`, reset writes `reset: moving to <arg>` verbatim, pull writes `pull: Fast-forward` when the merge is a fast-forward.

**Read path**: `main@{n}` walks backward through recorded values; `main@{yesterday}`-style selectors binary-search the timestamps.

**Expiry path**: `git gc --auto` runs `git reflog expire`, rewriting this file to drop old entries.

**Crucial subtlety**: a `git pull` that finds nothing new moves no ref and **appends nothing**. So the near-daily entries mark days the *upstream* repo actually advanced — the 2–3 day gaps (Nov 29–30, Dec 2–3, Dec 7) are either no-op pulls (invisible here) or skipped runs; you'd need `.git/logs/refs/remotes/origin/main` to distinguish.

## Invariants

1. **Chain continuity**: `old-oid(i+1) == new-oid(i)` for all 16 entries — e.g., line 2 starts at `0cc147af...`, line 1's target; line 16 starts at `9e0c2835...`, line 15's target. Any break indicates corruption or hand-editing.
2. **Birth sentinel**: line 1's old-oid is 40 zeros.
3. **Tip correspondence**: the final new-oid (`4a7b744a...`) must equal the contents of `.git/refs/heads/main`.
4. **Monotonic timestamps**: strictly increasing from `1795028608` to `1796720409`.
5. **Fixed-width OIDs**: 40 hex chars ⇒ this repository uses SHA-1 object format (SHA-256 repos would have 64).
6. **One line per movement, single-line messages, TAB-delimited header** — parsers split on the first tab.
7. **Behavioral invariant (observed, not enforced)**: zero local commits/merges/rebases; every pull found `main` strictly behind `origin/main`.

## Error Handling

This file *is* the error-handling mechanism — Git's undo history for ref operations. Line 2 is the worked example: the reset to `b66c371~1` discarded the pre-reset tip, but `0cc147af` remains recorded, so it's recoverable as `main@{15}` (note: reflog positions shift as entries append — it was `main@{1}` at the time) and protected from `git gc` until expiry.

Other failure semantics a maintainer should know:

- **Missing file**: Git degrades gracefully — `git reflog` returns nothing; the repository remains fully functional. Deleting the log is always safe for correctness, but destroys recovery history.
- **Corrupt lines**: the reflog parser skips malformed entries; deleting the file is the standard fix.
- **Silence as signal**: a conflicted or aborted merge writes no branch-reflog entry until completion — the total absence of `pull: Merge made by the 'ort' strategy` entries proves this machine never diverged or hit a conflict.
- **Expiry is the real hazard**: after ~90 days (default), entries vanish and recovery guarantees lapse.

## Topics to Explore

- [file] `.git/logs/HEAD` — Companion log that also records checkout/switch events; diffing it against this file reconstructs the full HEAD movement, including any detached-HEAD work this file can't see.
- [file] `.git/logs/refs/remotes/origin/main` — Fetch-side history; shows exactly when `origin/main` advanced, letting you distinguish no-op pulls from skipped days in the 2–3 day gaps.
- [diff] `007e4a0..0cc147a` — Reconstructs what the lone manual reset backed out; `git show b66c3713` reveals the excluded commit and likely explains why the operator pinned back one revision 81 minutes after cloning.
- [general] `reflog-expiry-and-gc` — How `git reflog expire` and `gc.reflogExpire`/`gc.reflogExpireUnreachable` silently rewrite this file, defining the recovery window for every SHA recorded here.
- [file] `reasons/merkle.py` — The project's own content-addressed hashing; comparing it to Git's object model (the SHAs in this log) shows the same architectural idea implemented inside the application.

## Beliefs

- `reflog-entries-form-sha-chain` — Every entry's old OID equals the previous entry's new OID, producing an unbroken 16-entry chain from the all-zeros birth OID to tip `4a7b744`.
- `main-never-diverges-from-origin` — All 14 pull entries read "pull: Fast-forward" and there are zero `commit:`, `merge:`, or `rebase:` entries, so this clone has never authored history on `main`.
- `reflog-requires-ref-movement` — A `git pull` on an up-to-date branch appends no entry, so this file's near-daily entries mark days upstream advanced, not every pull executed.
- `reflog-prevents-gc-pruning` — Recording `0cc147af` as a post-reset value keeps it and its ancestors reachable for `git gc` until reflog expiry, making the pre-reset state recoverable as `main@{15}`.
- `reflog-is-clone-local` — This file exists only in this clone's `.git/` directory, is never tracked or transferred by push/fetch/clone, and has no Python importers — the "Imported By" list is a static-analysis artifact.
