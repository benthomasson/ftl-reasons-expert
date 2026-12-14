---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# File: .git/FETCH_HEAD

# `.git/FETCH_HEAD` — Git's Per-Fetch Bookkeeping File

A note up front: this is **not application source code**. It is a Git-internal artifact living inside the repository's metadata directory. It has no relationship to the Python modules in `reasons/` or `reasons_lib/`; it is written by Git itself. It happens to sit in a repo whose branch list (issue/feature branches like `258-hive-proposal-lifecycle`, `issue-196-build-wiki`, `fix/issue-25-check-stale-...`) reveals the project's one-branch-per-issue workflow, but that is incidental to what the file *is*.

## Purpose

`FETCH_HEAD` is the record Git writes after every successful `git fetch` (and therefore every `git pull`, since pull is fetch + merge/rebase). It answers one question for subsequent commands:

> "What did the last fetch see on the remote, and which of those heads should `git merge FETCH_HEAD` consider mergeable?"

It is a **cache of the most recent fetch operation**, consumed primarily by `git merge FETCH_HEAD`, `git pull`, `git request-pull`, and any tooling that wants to inspect "what the remote had at the moment of last fetch" without re-contacting the network.

## Key Components (Line Format)

There are no classes or functions — the "API" is the line grammar. Each line is:

```
<SHA-1>\t<status>\t<ref-description>
```

Fields are **tab-separated** and there are exactly three conceptual columns:

| Field | Example | Meaning |
|-------|---------|---------|
| SHA-1 | `4a7b744a2e69f75c4826ed3a29bee3f10e1232ba` | Full 40-hex commit/object ID of the fetched ref's tip |
| Status | *(empty)* or `not-for-merge` | Whether `git merge FETCH_HEAD` should consider this line |
| Ref description | `branch 'main' of github.com:benthomasson/ftl-reasons` | Human/script-friendly description, typically `branch '<name>' of <url>`; tags use `tag '<name>' of <url>` |

In this specific file:

- **Line 1**: `4a7b744a…` with an **empty** status field for `branch 'main' of github.com:benthomasson/ftl-reasons`. This is the sole *merge candidate*. Every later line has `not-for-merge`.
- **Lines 2..N**: ~100 entries, all `not-for-merge`, all `branch '<name>' of github.com:benthomasson/ftl-reasons`. This means the fetch targeted a single remote (`origin` pointed at that URL) and Git fetched the entire configured refspec.

The empty status field on line 1 is the key structural detail: it means **`git merge FETCH_HEAD` would merge `origin/main` into whatever branch was checked out at fetch time**. If the repo had been on a branch tracking, say, `origin/258-hive-proposal-lifecycle`, that line would have had the empty status instead.

## Patterns

1. **Line-oriented record file** — A plain-text, one-record-per-line data file. Cheap to write, trivially diffable, read by shell scripts with `awk -F'\t'`. Same idiom Git uses for `.git/packed-refs`, `.git/logs/HEAD`, etc.
2. **Pseudo-ref** — `FETCH_HEAD` is treated by many porcelain commands as if it were a rev name (`git merge FETCH_HEAD`, `git log FETCH_HEAD`, `git diff master FETCH_HEAD`). It resolves to the merge candidate line(s), not the whole file.
3. **Atomic rewrite via lockfile + rename** — Git writes `.git/FETCH_HEAD.lock`, flushes, then `rename()`s it onto `.git/FETCH_HEAD`. Concurrent fetches cannot observe a half-written file; a partially failed fetch leaves the previous `FETCH_HEAD` intact.
4. **Ephemeral cache, not state** — The file is regenerated wholesale on each fetch. It is inside `.git/` and therefore **never tracked, never committed, never cloned**, and safe to delete.
5. **`not-for-merge` as a negative marker** — Rather than fight the default (everything merges), Git writes the union of fetched refs and *subtracts* non-mergeable ones with an explicit flag. The merge candidate is the one line where the flag is absent.

## Dependencies

**This file depends on:**
- The repository's remote configuration (`.git/config` `[remote "origin"]` `url` + `fetch` refspecs) — determines which branches appear.
- The current branch's upstream configuration (`branch.<name>.merge`) — determines which line(s) get the empty status.
- The successful negotiation and pack transfer performed by `git fetch` — the SHAs are tips of what was actually received.

**Commands that depend on this file (the "imported_by" analogue):**
- `git merge FETCH_HEAD` — direct consumer; merges all lines lacking `not-for-merge`.
- `git pull` — runs `fetch` then immediately `merge FETCH_HEAD` (or `rebase` against it).
- `git request-pull <url>` — uses it when summarizing a fetch against a bare URL.
- Ad-hoc tooling/scripts that scrape `.git/FETCH_HEAD` for "what was the remote at last fetch".

Because it is a plain file, there is no import graph; the coupling is by **convention on the file format**.

## Flow

1. `git fetch origin` (or `git pull`) reads the remote's refspec from `.git/config`.
2. Git negotiates `have`/`want` over the wire and downloads missing objects into `.git/objects/`.
3. Remote-tracking refs (`refs/remotes/origin/main`, `refs/remotes/origin/258-hive-proposal-lifecycle`, …) are updated.
4. For each fetched ref, Git constructs a `(sha, status, description)` record:
   - `status = not-for-merge` for refs not selected as the merge target.
   - `status = ""` for the ref matching the current branch's upstream (or the explicitly requested `git fetch origin main`).
5. The assembled text is written to `FETCH_HEAD.lock` and renamed to `FETCH_HEAD` atomically.
6. If this was a `pull`, Git reads back the first non-`not-for-merge` line and merges/rebase-onto it.

In this file specifically, step 4 produced **one** merge candidate (`main`) and ~100 non-mergeable branches, consistent with a plain `git fetch` performed while `main` was checked out and configured to track `origin/main`.

## Invariants

- **Exactly 40 hex characters** in the SHA-1 column. Git never writes abbreviated hashes here; short hashes in `FETCH_HEAD` indicate corruption or hand-editing.
- **At least one line** after a successful fetch. An empty or absent `FETCH_HEAD` means no fetch has run (or a fetch failed before the atomic rename).
- **Tabs are the separator, not spaces.** The empty status field is represented by two adjacent tabs (`sha\t\tbranch …`), so naive `split(' ')` parsing breaks.
- **Line order is meaningful.** The first non-`not-for-merge` line is what `git merge FETCH_HEAD` targets by default; subsequent mergeable lines are merged in order if multiple exist (e.g. octopus pulls).
- **Refs are scoped to the current fetch.** It is not cumulative across fetches for different remotes; each fetch replaces it (with `--all`/multi-remote subtlety handled by Git's own locking).

## Error Handling

`FETCH_HEAD` produces and consumes errors in a few characteristic ways:

- **Missing / corrupt file**: `git merge FETCH_HEAD` fails with `fatal: Couldn't find remote ref FETCH_HEAD` or `unable to parse FETCH_HEAD`. The fix is always to re-run `git fetch` — the file is disposable.
- **Failed fetch does not corrupt previous state**: Because writing is atomic (`FETCH_HEAD.lock` → rename), a network error, abort, or Ctrl-C mid-fetch leaves the *previous* `FETCH_HEAD` intact. This is deliberate.
- **Lock contention**: A second concurrent fetch fails with `fatal: Unable to create '.git/FETCH_HEAD.lock': File exists`, rather than interleaving writes from two remotes.
- **No error is stored in the file itself.** Unlike application logs, `FETCH_HEAD` has no error channel — failure simply means the file isn't (re)written. There is no "error key" to inspect.

## Topics to Explore

- [file] `.git/config` — The `[remote "origin"]` section defines `url` and the `fetch` refspec that determines which ~100 branches end up in this file.
- [general] `git-fetch-refspec-semantics` — How `not-for-merge` marking depends on refspecs and the current branch's upstream, and when multiple lines lack the marker.
- [file] `.git/refs/remotes/origin/` — Remote-tracking branches updated in the same fetch that produced this `FETCH_HEAD`; comparing the two shows exactly what the fetch saw.
- [general] `git-atomic-ref-writes` — The `*.lock` + `rename()` idiom that makes `FETCH_HEAD` replacement safe against crashes and concurrent fetches.
- [file] `.git/ORIG_HEAD` — A companion bookkeeping file written by merge/rebase/pull, useful for undoing the merge that `FETCH_HEAD` triggered.

## Beliefs

- `fetch-head-requires-40-char-sha1` — Every record begins with a full 40-hex SHA-1; short hashes are never written here.
- `fetch-head-fields-are-tab-separated` — The record grammar is `<sha>\t<status>\t<branch 'name' of url>`, with an empty status field (`\t\t`) marking a merge candidate.
- `fetch-head-default-merge-target-is-main` — In this file the single merge candidate (line 1, empty status) is `branch 'main' of github.com:benthomasson/ftl-reasons`, so `git merge FETCH_HEAD` would merge `origin/main`.
- `fetch-head-is-ephemeral` — The file is regenerated on every `git fetch`/`git pull`, lives under `.git/`, and is never tracked or committed.
- `fetch-head-writes-are-atomic` — Git rewrites it via `.git/FETCH_HEAD.lock` + rename, so a failed or interrupted fetch leaves the prior file intact and concurrent fetches serialize on the lock.
- `fetch-head-lists-not-for-merge-refs` — All entries except the merge target are explicitly flagged `not-for-merge`; the absence of that flag is the signal, not its presence.
