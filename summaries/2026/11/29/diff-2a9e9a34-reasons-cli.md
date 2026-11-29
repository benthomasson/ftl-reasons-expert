---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Diff: reasons/cli.py (2a9e9a34)

## Step 1: Relevance Check

The diff **is still relevant**. The observations confirm the current code still contains the changes:
- `cmd_stats` exists at `reasons/cli.py:514` and is registered at line 4111.
- `cmd_list_nogoods` exists at line 2158 and is registered at line 4173.
- `api.get_stats` (api.py:870) and `api.list_nogoods` (api.py:3743) exist and are unchanged in spirit, and tests reference both (`test_api.py`, `test_cli.py`).

Nothing in the diff has been superseded or removed.

## Step 2: Beliefs

The commit message states the core motivation ("fast overview (direct SQL, no full network load)"), which is a deliberate design decision. The diff also reveals how "blocked"/"blocker" counts are computed (only active IN outlists), how premise vs. derived is derived (justification-row presence), and how the two commands hook into the existing backend-dispatch pattern.

## Beliefs

- `stats-command-uses-direct-sql` — The `stats` command is backed by `api.get_stats`, which counts IN/OUT, premises, derived, nogoods, blocked, and blockers via direct SQL queries instead of loading the full network, making it fast even on large databases.

- `blocked-and-blocker-counts-require-active-blockers` — `get_stats` only counts a node as blocked (and its outlist node as a blocker) when the outlist entry is currently IN, so the blocked/blocker counts reflect gating that is active at query time rather than historical outlist edges.

- `derived-count-is-complement-of-premise-count` — In stats, a premise is defined as a node with no rows in `justifications`, and `derived_count` is computed as `total - premise_count`, so the two categories partition all beliefs.

- `stats-command-supports-json-output` — The `stats` subcommand provides a `--json` flag that emits the raw `get_stats` result dict as indented JSON, while its default output is a human-readable summary of the same fields.

- `both-new-commands-use-backend-kwargs` — Both `cmd_stats` and `cmd_list_nogoods` obtain database/backend configuration through `_backend_kwargs(args)` (and `api` dispatches to the PostgreSQL backend when `pg_conninfo` is set), so they work uniformly across SQLite and PostgreSQL backends.

## Maintenance Signals

- No existing beliefs were retrieved via `reasons_search` (no `reasons.db` present), so I could not reference specific belief IDs. Beliefs of the following kinds may need review:
  - Any belief enumerating the CLI command set or dispatch map (e.g., "the CLI supports commands X, Y, Z") should be updated to include `stats` and `list-nogoods`.
  - Any belief claiming the API surface lacks read-only summary/listing helpers, or that a status overview requires a full network load, is now outdated — `get_stats` provides a no-full-load path and `list_nogoods` exposes recorded nogoods.
  - Any belief about how "blocked" is defined (e.g., based on the presence of an outlist) should be refined: `get_stats` counts blocked only when the blocker is IN.
