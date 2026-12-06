---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Diff: reasons/api.py (07dd01a6)

## Step 1: Relevance Check

The diff adds the `check_quotes` function to `reasons/api.py`. The observations confirm this function still exists in the current file at `reasons/api.py:2803`, with the same core shape (PostgreSQL `NotImplementedError`, lazy import of `reasons.check_quotes`, reading `node_sources`, delegating to `_check`). The CLI wiring (`cmd_check_quotes`, `check-quotes` dispatch) and the companion module `reasons/check_quotes.py` are also present.

One nuance: the current tests call `api.check_quotes(..., visible_to=...)`, a parameter that is **not** in this diff — so the function has been extended (access-tag filtering added later), but the diff's change is not superseded; its effects remain visible. **Diff is relevant.**

## Beliefs

- `check-quotes-delegates-to-check-quotes-module` — `api.check_quotes` performs only DB/repo plumbing (network load, `node_sources` query, repo path resolution to `Path`) and imports its literal-matching logic lazily from `reasons/check_quotes.py` as `_check`; the algorithm lives in the separate module, keeping the API wrapper thin.

- `check-quotes-is-sqlite-only` — `check_quotes` raises `NotImplementedError` when `pg_conninfo` is passed instead of dispatching to the PostgreSQL backend, matching the commit's "SQLite only" constraint (unlike most API functions that go through `_pg_dispatch`).

- `check-quotes-reads-node-sources-with-fallback` — Per-node sources are loaded from the `node_sources` table as `(source_ref, pinned_lines)` tuples ordered by `rowid`, and an `OperationalError` (e.g. table absent) is swallowed to produce an empty source list rather than failing.

- `check-quotes-is-read-only` — `check_quotes` opens the network with `_with_network(db_path)` (no `write=True`), so it never saves; this is the mechanism behind the docstring's "Read-only" guarantee and its reuse of the cached network.

- `check-quotes-defaults-to-network-repos` — When `repos` is not supplied, `check_quotes` falls back to `net.repos`, converting each value to a `Path` before passing it to the core checker; `db_dir` is derived from the resolved `db_path` and passed alongside for relative source resolution.

Self-correction on scope: the diff's `check_quotes` signature omits `visible_to`, and default behavior checks only IN nodes (`include_out=False`) with a minimum quotation/piece length of 12. Quotation detection (guillemets/curly/straight quotes, ellipsis-splitting, pinned-line-then-whole-file search, FOUND/FOUND ELSEWHERE/MISSING/UNRESOLVED statuses, exit-1-on-MISSING) is established by this change per the commit message.

## Belief Maintenance Signals

- Any belief describing the exact parameter list of `api.check_quotes` should be updated: the tests call it with `visible_to`, which does not exist in this diff, indicating a later extension adding access-tag filtering (a tagged node raises `PermissionError` when not visible).
- `check-quotes-defaults-to-network-repos` / `check-quotes-reads-node-sources-with-fallback` — a belief stating `check_quotes` never filters by tags should be revised, since current tests assert `visible_to=[]` excludes tagged nodes; the read path now consults access tags in addition to `node_sources`.
- No existing recorded beliefs were found via search (no `reasons.db`), so no other direct id-level updates can be cited; the signals above are the categories most likely affected.
