---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: Find the CLI command that calls `hash_sources` to see whether it filters nodes and saves the network afterward.

# Finding the CLI command that calls `hash_sources`

## The command

The CLI subcommand is `hash-sources`, wired up in `reasons/cli.py`:

- **Handler definition**: `def cmd_hash_sources(args):` — `reasons/cli.py:1112`
- **Dispatcher registration**: `"hash-sources": cmd_hash_sources,` — `reasons/cli.py:4146`

The handler itself is only three lines of substance (`reasons/cli.py:1112-1113`):

```python
def cmd_hash_sources(args):
    result = api.hash_sources(force=args.force, **_backend_kwargs(args))
```

## Does the CLI filter nodes?

**No.** `cmd_hash_sources` does not filter which nodes get hashed. Its body (`reasons/cli.py:1112-1135`) only:

1. Calls `api.hash_sources(...)` (line 1113).
2. Short-circuits with a "No nodes to hash …" message if `result["hashed"]` is empty (line 1115).
3. Iterates over `result["hashed"]` and prints `"backfilled"` or `"re-hashed"` for each item.
4. Prints a summary based on `result["count"]`.

There is no selection predicate, no `if node.source …`, no node-ID filtering in the handler. Any filtering of *which* nodes are considered (e.g., "only nodes with a source but no hash") must happen one layer down.

## Does it save the network afterward?

**No — not inside the CLI handler.** There is no `save_network`, `network.save`, or equivalent call between lines 1112 and 1135. The handler only reads the `result` dict and prints.

## Where the actual work happens (and the gap)

Because the CLI is a thin wrapper, the filtering and/or persistence would have to live in one of the two callees:

- `api.hash_sources` — `reasons/api.py:2827`
  - For PostgreSQL: delegates via `_pg_dispatch(pg_conninfo, domain_id, "hash_sources", …)` — `reasons/api.py:2838`
  - For SQLite: `from .check_stale import hash_sources as _hash` — `reasons/api.py:2841`
- `check_stale.hash_sources(net, …)` — `reasons/check_stale.py:160` (the real implementation)
- `PgApi.hash_sources(self, force=False, repos=None)` — `reasons/pg.py:798`

**What the observations don't show:** the bodies of `reasons/check_stale.py` (around line 160) and `reasons/api.py` (around lines 2827-2850) are not included. So we cannot definitively answer whether:

- `check_stale.hash_sources` filters to only nodes with `source` set (or only nodes with missing/stale hashes when `force=False`), or
- it saves the mutated `Network` back to disk after updating `source_hash` fields.

The tests at `tests/test_check_stale.py:307-372` confirm the function signature accepts a `Network` object and returns a result, but not the save behavior. `tests/test_cli.py:1059-1076` exercises the CLI end-to-end (`test_hash_sources_nothing_to_hash`, `test_hash_sources_backfill`, `test_hash_sources_force`), which would implicitly verify persistence, but those bodies are not in the observations either.

## Bottom line

- The CLI entry point is **`reasons hash-sources`** → `cmd_hash_sources` (`reasons/cli.py:1112`, registered at `:4146`).
- The **CLI layer does not filter nodes and does not save the network** — it's a pure formatter over the return value of `api.hash_sources`.
- To confirm whether filtering and post-run saving occur, you must read `reasons/check_stale.py` around line 160 (the SQLite path) and `reasons/pg.py` around line 798 (the PG path). Those files were not included in the observations.

## Topics to Explore

- [file] `reasons/check_stale.py` — Contains the real `hash_sources(net, ...)` at line 160; this is where node filtering and any post-run persistence would live
- [function] `reasons/api.py:hash_sources` — The dispatch layer at line 2827 that decides between `_pg_dispatch` and `check_stale.hash_sources`
- [function] `reasons/pg.py:hash_sources` — The PostgreSQL implementation at line 798; serializes/updates hashes via the PG backend rather than an in-memory `Network`
- [general] `network-persistence` — How and where `Network` objects are written back to disk after CLI mutations (e.g., `save_network` or equivalent not visible in the excerpts)
- [file] `tests/test_cli.py` — Lines 1059-1076 exercise `hash-sources` end-to-end and would reveal whether mutated hashes persist across invocations

## Beliefs

- `cmd-hash-sources-invokes-api-hash-sources` — `cmd_hash_sources` at `reasons/cli.py:1112` calls `api.hash_sources(force=args.force, **_backend_kwargs(args))` at line 1113.
- `hash-sources-command-maps-to-cmd-hash-sources` — The CLI name `"hash-sources"` is registered against `cmd_hash_sources` in the command dict at `reasons/cli.py:4146`.
- `api-hash-sources-dispatches-by-backend` — `api.hash_sources` at `reasons/api.py:2827` routes to `_pg_dispatch(... "hash_sources" ...)` for PG (line 2838) or to `check_stale.hash_sources` for SQLite (line 2841).
- `cli-hash-sources-is-a-thin-formatter` — `cmd_hash_sources` contains no node filtering and no save call; it only iterates `result["hashed"]` and prints.
- `hash-sources-returns-hashed-and-count` — The `hash_sources` return contract has at least `"hashed"` (list) and `"count"` (int) keys, normalized per `tests/test_pg_dispatch.py:369` and consumed at `reasons/cli.py:1115-1133`.
