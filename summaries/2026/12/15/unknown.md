---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# File: .git/packed-refs

# `.git/packed-refs`

> Note: this is **not** project source code. It's a Git internal data file (part of the repository's `.git` directory), so "the code" here is the *format and the Git machinery that reads/writes it*. The Python package (`reasons/`, `reasons_lib/`) never touches it directly — but every `git` command a developer runs on this checkout does.

## Purpose

`packed-refs` is a **compacted, read-mostly snapshot of Git refs** (`refs/heads/*`, `refs/tags/*`, `refs/remotes/*`, `refs/notes/*`). Normally each ref is a separate tiny file under `.git/refs/…` containing a 40-hex object name. On repos with many refs (like this one, with ~130 remote-tracking branches pushed to `origin`), that's a lot of inodes and syscalls. `git pack-refs` collapses them into this single file, which the ref backend can `mmap()` and binary-search.

Its responsibility is narrow: **map refname → object name, for refs that are not currently "loose"**. It is a cache/snapshot, never the authority — a loose file at `.git/refs/remotes/origin/main` always wins over the entry in this file, so the packed file can legitimately be *stale relative to a loose ref*. `git gc` / `git pack-refs --all --prune` regenerate it and delete the redundant loose files.

In this repo the file contains **only remote-tracking refs from `origin`**, i.e. it is a record of which commit each branch on the GitHub remote pointed at the last time refs were packed (e.g. `0cc147af74755f722d3407e6f139ce5bec43af37 refs/remotes/origin/main`). Those `issue-*`, `fix/*`, `feature/*` names are remote branches, not local working branches — most do not exist as loose refs on this checkout, and only exist at all because of this file.

## Key Components

The format is line-oriented, LF-terminated:

1. **Header line (line 1)**
   ```
   # pack-refs with: peeled fully-peeled sorted
   ```
   Mandatory first line. `# pack-refs with: ` is the literal prefix; the rest is a space-separated **capability list**. Anything after `with:` is a feature declaration, mirroring the capabilities convention of the wire protocol:
   - `peeled` — the file *may* contain `^<sha>` lines that dereference annotated tags to the object they ultimately point at.
   - `fully-peeled` — **all** peelable tags in the file (annotated tags *and* tags-to-tags) are peeled, not merely some of them. Implies `peeled`.
   - `sorted` — entries are in strict byte-wise ascending order of refname, enabling binary search instead of a linear scan.

   Readers must ignore unknown capabilities (forward compatibility). If the header is missing or a capability is absent, the reader falls back: `sorted` absent → linear scan, `peeled` absent → assume no `^` lines.

2. **Ref lines** — `<sha> SP <refname> LF`
   - Exactly 40 lowercase hex digits for SHA-1 repos (64 for SHA-256 repos). No abbreviation, no leading `+`.
   - `<refname>` is the fully qualified name. Every line here begins with `refs/remotes/origin/`.
   - Example: `27e2f8f2ea5ecc918413f0aecb88c430886573dd refs/remotes/origin/258-hive-proposal-lifecycle`

3. **Peeled lines** — `^<sha> LF`, immediately following the tag ref they belong to. **No `^` lines appear in this file**, which is a concrete, testable fact: it contains zero annotated tags (all refs are branches). So the `peeled`/`fully-peeled` flags are declared but unused.

4. **The entry set itself** — the "components" a developer cares about here are the refs. `refs/remotes/origin/main` is the one that determines what `git log origin/main`, `git diff origin/main...HEAD`, and CI diffs against. Ordering is byte-wise on the *whole* refname, which is why `258-hive-proposal-lifecycle` sorts first (`'2'` = 0x32 precedes `'a'` = 0x61) and `fix/…` precedes `full-sources-natural-search` (`'/'` = 0x2F sorts before `'u'`? no — compare `fix/` vs `full`: `'i'` < `'u'`, so `fix/*` first; within `feature/` vs `fix/`: `'e'` < `'i'`, so `feature/*` precedes `fix/*` — visible in the file).

5. **Companion artifacts in `.git/`**:
   - `.git/packed-refs.lock` — created by `commit_packed_refs()` while rewriting; the rename of the lockfile over `packed-refs` is what makes updates atomic.
   - `.git/refs/remotes/origin/*` — loose overrides; when present, they shadow entries here.
   - `git show-ref`, `git for-each-ref`, `git branch -r`, `git rev-parse refs/remotes/origin/main` all read through this file.

## Patterns

- **Pack file / single flat database instead of a directory tree of files.** Same motivation as `.git/objects/pack/*.pack` vs loose objects: fewer inodes, one `mmap`, cache-friendly.
- **Self-describing format with a capability/feature-flag header** (same idiom as Git's `version` and HTTP-style capability negotiation). This is what allows `sorted` and `fully-peeled` to be added without breaking old Git binaries.
- **Layered storage with a precedence rule** — `packed` (bulk, cold) underneath `loose` (small, hot, authoritative). Writes go to the top layer; a periodic compaction rewrites the bottom layer. This is the classic LSM-ish "flush and compact" pattern applied to refs.
- **Sorted array + binary search** — the whole reason `sorted` exists. `refs/packed-backend.c::find_reference_location()` performs a narrowing search over the mmap'd buffer; `find_reference_location_1()` is the linear fallback used when `sorted` is absent.
- **Lockfile + atomic rename** for durability (`packed-refs.lock` → `packed-refs`).
- **Read-mostly, disposable derived state** — the file can be deleted and regenerated; nothing in the Python code depends on it.

## Dependencies

**This file depends on:** nothing in `reasons/` or `reasons_lib/`. It is written by Git (`builtin/pack-refs.c`, `refs/packed-backend.c`) and by any `git gc --auto` invoked by `git fetch`, `git commit`, `git merge`, or `git pull` when `gc.packRefs` is enabled (default `true`).

**What depends on it (implicitly, and this is the part that matters for maintainers):**
- Any tooling that enumerates refs: `git branch -r`, `git show-ref`, `git for-each-ref`, `git rev-parse`, `git ls-remote`-style CI scripts.
- GitHub Actions checkout / PR diffing, if it compares against `origin/main` — that refname resolves through this file unless a loose ref shadows it.
- Release/version tagging workflows (`pyproject.toml` version ↔ `git describe`) if they read tags; tags here would need `^` peeled lines if annotated.
- Nothing in the test suite (`tests/`) reads this path.

## Flow

There is no execution flow in the file itself; the relevant flows are Git's:

**Read path**: `resolve_ref` → `packed_ref_store` → `create_snapshot()` mmaps `packed-refs`, parses the header once, then for a given refname either binary-searches (when `sorted`) or scans. Loose refs are probed *before* the packed snapshot for the "last one wins" precedence.

**Write path**: a ref update (`git fetch`, `git push`, `git update-ref`) writes a **loose** file; it does **not** rewrite `packed-refs`. Only `git pack-refs --all --prune` (or `git gc`) does: it takes `packed-refs.lock`, re-reads loose refs, rewrites the whole file with the header capabilities it supports (`peeled fully-peeled sorted`), `fsync`s, renames over `packed-refs`, then unlinks the now-redundant loose files it captured.

**Consequence for this checkout**: after a `git fetch`, new/updated remote branches appear as loose files under `.git/refs/remotes/origin/`; this file lags behind until the next `gc`. A branch that was *deleted* on the remote may still be listed here until `git fetch --prune` + `git gc` — a stale entry here is the usual cause of "why does `git branch -r` show a branch that's gone."

## Invariants

- Byte 0 of the file is `#`; the first line must parse as `# pack-refs with: <capabilities>`.
- Header flags are honest: if `sorted` is present, every refname is in strict ascending byte order and there are no duplicate refnames.
- Each ref line is exactly `40 hex SP refname LF` (SHA-1); refnames are fully qualified and never end in `/` or contain a space, `^`, `~`, `:`, `?`, `*`, `[`, `\`, or `..`.
- A `^<sha>` line may only follow a tag ref whose object is an annotated tag, and only if `peeled` is declared; with `fully-peeled`, *every* peelable tag must have one.
- Loose refs shadow packed refs of the same name — packed entries are never assumed current.
- The file is replaced atomically (write lock, rename); readers never see a half-written file.
- In *this* file: all ~130 entries are `refs/remotes/origin/*`; there are no local branches, no tags, and no `^` lines; the listing ends at `refs/remotes/origin/topics-command` (consistent with sorted order, so the file ends there or was trimmed at that point).

## Error Handling

- **Missing/unreadable file** is not an error — the packed ref backend simply treats the layer as empty; refs are then resolved from loose files or reported as unknown.
- **Unparseable first line / bad header**: Git tolerates a file with no capabilities (treats it as unsorted, unpeeled) and will generally accept a legacy header; a thoroughly invalid line is a hard failure.
- **Malformed ref line** (wrong hash length, missing space, truncated line): `die_invalid_line()` in `refs/packed-backend.c` calls `die(_("unexpected line in %s: %s"), …)` — i.e. **fatal**, aborting the Git command, not a silent skip. This is why hand-editing the file is a bad idea.
- **Duplicate or unsorted entries when `sorted` is claimed** produce an inconsistency the backend detects while building the snapshot and turns into a fatal error rather than silently picking one.
- **Write failures** (ENOSPC, permissions) surface through the lockfile: `packed-refs.lock` is left behind, the rename never happens, the old file stays valid, and Git reports "cannot update packed refs" / "Unable to create '…/packed-refs.lock': File exists". The stale lock must be removed manually.
- **Recovery**: the file is derived state — `rm .git/packed-refs` loses no committed history, only the *remote-tracking snapshot*; the next `git fetch` recreates loose refs and the next `git gc` repacks them. But any ref that exists *only* here (no loose file) will appear deleted until refetched.

## Topics to Explore

- [file] `.git/refs/remotes/origin/` — Loose refs that shadow this file; compare against the packed list to see which remote branches were fetched since the last `gc`.
- [general] `git-pack-refs` — The command and its flags (`--all`, `--prune`, `--no-peeled`), plus `gc.packRefs` config, that produce this exact header capability line.
- [general] `packed-refs-format` — The official `gitformat-pack` documentation section that pins down the header capability syntax and the `^` peeled-line rule.
- [general] `ref-storage-precedence` — How Git's `files` ref backend merges the loose and packed layers, and why a packed entry can be silently obsolete.
- [repo] `.github/workflows` — The CI that consumes `refs/remotes/origin/main` on checkout; a stale packed ref can change what a workflow diffs against.

## Beliefs

- `packed-refs-contains-only-remote-tracking-refs` — Every entry in this file is under `refs/remotes/origin/`; it holds no local branches and no tags.
- `packed-refs-declares-sorted-capability` — The header advertises `sorted`, so Git resolves refnames by binary search over the mmap'd file rather than a linear scan.
- `packed-refs-has-no-peeled-lines` — There are no `^<sha>` continuation lines, which is consistent with the file containing zero annotated tags.
- `loose-refs-shadow-packed-refs` — A loose file under `.git/refs/` always overrides a matching entry here, so entries in this file may be stale until the next `git pack-refs`/`git gc`.
- `malformed-packed-refs-line-is-fatal` — A line that fails parsing causes Git to `die("unexpected line in …")` rather than skip the entry, so the file must not be hand-edited.
- `deleting-packed-refs-loses-only-remote-tracking-state` — Because the file is derived, removing it costs only the snapshot of remote branch positions; commits and object data are unaffected and the refs return on the next `git fetch`.
