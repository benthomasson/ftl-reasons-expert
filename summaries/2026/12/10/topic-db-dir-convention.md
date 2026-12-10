---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: Determine whether `db_dir` is always the directory containing `reasons.db` or a project/repo root, because that affects how portable relative source paths are.

## Answer

**`db_dir` is always the parent directory of the database file — not an independently-discovered project or repo root.** It *coincides* with the project/repo root only by convention (when `reasons.db` sits at the root of the working tree). Every observed assignment is a mechanical `.parent` of `db_path`:

- `reasons/verify.py:59` — `db_dir = Path(db_path).parent if db_path else None`
- `reasons/api.py:2786`, `2852`, `2938`, `2966`, `2992`, `3023` — `db_dir = P(db_path).resolve().parent`
- `reasons/api.py:5077`, `5211` — `db_dir = Path(db_path).parent if db_path else None`

The docstring at `reasons/check_quotes.py:308` states the contract explicitly: *"db_dir: directory of the database, for sources relative to it."*

There is **no upward normalization** — no `git rev-parse`, no walk from `db_dir` toward a repo root. The only walk-up in the observations is in `reasons/mcp_server.py:31-36`, and that exists to *locate* `reasons.db` from the cwd, not to convert a located DB into a root.

### Where the "repo root" reading comes from

The helper that consumes `db_dir` (`resolve_source_path`) treats it as one candidate base in a fallback chain. Per `reasons/check_stale.py:154-166`:

> *"...to the agent's repo), then db_dir (for expert repos where sources live next to reasons.db), then repos dict by first path component, then ~/git/ fallback."*

and the code: `if db_dir: p = db_dir / source`.

So mechanically `db_dir` is just a directory; *semantically* it is a **candidate repo root** — the convention being that an "expert" publishes `reasons.db` at the root of their repo, with source paths listed relative to that root. This is consistent with `reasons/import_agent.py:271` and `:344`, which record `network.repos[agent_name] = str(Path(source_path).resolve().parent)` — the repo map is what actually anchors portability, not the DB location.

### The default case makes them coincide

`reasons/cli.py:3396` uses `--db default=api.DEFAULT_DB`, and `reasons/api.py:31` defines `DEFAULT_DB = "reasons.db"`. Since the default is relative, `Path("reasons.db").resolve().parent` is the **current working directory**, which in normal CLI usage is the project root. So in the common case `db_dir == cwd == project root`, but this is a consequence of where the user put `reasons.db`, not an invariant of the code.

### Portability consequences

- **Relative source paths are anchored to the DB file's location.** Moving `reasons.db` without moving the source tree changes what `db_dir / source` points to.
- **`db_dir` is one fallback among several**, not the sole anchor (`check_stale.py:154`), so a portable layout can also rely on the `repos` table or the `~/git/` fallback.
- **`reasons.db` is explicitly gitignored and regenerated** (`reasons/export_card.py:145`), which means the DB's location is a *runtime* concern; the durable portable artifact is `network.json`, with source paths resolved at check time. Relative source paths therefore must be portable against whatever root the resolver ends up selecting — `db_dir` is the "sources live next to the DB" case, not the universal rule.

### What the observations do not settle

The body of `resolve_source_path` is referenced (`check_stale.py:188-237`, `check_quotes.py:296-361`, `api.py:5077-5224`) but not included. The exact ordering and whether each candidate is existence-tested (which would let `db_dir` "win" only when the file is present) cannot be confirmed from what's shown — only the docstring narrative in `check_stale.py:154`.

## Topics to Explore

- [function] `reasons/check_stale.py:resolve_source_path` — The actual fallback chain (agent repo → db_dir → repos → `~/git/`); confirms whether each candidate is existence-tested and how conflicts are resolved.
- [file] `reasons/api.py` — `DEFAULT_DB` and the flow of `--db` into every api entry point that recomputes `db_dir`; verify no other call site resolves the path differently.
- [file] `reasons/import_agent.py` — How `network.repos` is populated; this is the mechanism that makes relative sources portable across machines when `db_dir` is wrong.
- [general] `relative-source-path-portability` — Test moving `reasons.db` relative to its source tree and observe `check_stale` / `verify` behavior; confirms the "db_dir-anchored" failure mode.
- [file] `reasons/mcp_server.py` — Contrast the upward-search-for-`reasons.db` behavior (lines 31-36) with the CLI's relative default; shows the two ways a DB is located.

## Beliefs

- `db-dir-is-db-parent` — Every observed assignment computes `db_dir` as `Path(db_path).parent` (or `.resolve().parent`): `verify.py:59`, `api.py:2786/2852/2938/2966/2992/3023/5077/5211`.
- `db-dir-defaults-to-cwd` — With the default `--db reasons.db` (`cli.py:3396`, `api.py:31`), `Path("reasons.db").resolve().parent` is the current working directory, so `db_dir` matches the CLI's project root in the common case.
- `db-dir-has-no-repo-root-normalization` — No observed code converts `db_dir` into a repo root via git or an upward walk; the walk-up in `mcp_server.py:31-36` is only for locating the DB.
- `relative-source-resolution-falls-back-through-repos` — `check_stale.py:154` documents the chain "agent repo → db_dir → repos dict → `~/git/`", so relative paths are not solely anchored to `db_dir`.
- `reasons-db-is-regenerated-not-portable-artifact` — `export_card.py:145` marks `reasons.db` as gitignored and regenerated from `network.json`; `db_dir` anchoring is therefore a runtime concern rather than the durable portability mechanism.
