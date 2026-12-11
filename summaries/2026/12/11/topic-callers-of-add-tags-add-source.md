---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: Search for callers of `add_tags`/`add_source` to understand the intended lifecycle (e.g., do they run *between* `save()` calls, and does anything force a reload of `Network` afterwards?).

## Explanation

### Where the callers live

`add_tags` (`reasons/api.py:1010`) and `add_source` (`reasons/api.py:1079`) have very narrow production call sites:

- **CLI** — `reasons/cli.py:607` invokes `api.add_tags(...)`, and `cmd_add_source` (`reasons/cli.py:638`) invokes `api.add_source(...)` at line 640. The command is registered in the dispatch table at `reasons/cli.py:4389`.
- **Tests** — the remaining ~28 `add_tags` usages and ~15 `add_source` usages are in `tests/test_api.py`, `tests/test_check_quotes.py`, and `tests/test_build_wiki.py`.

There are **no other production callers** — no direct call from inside `reasons/network.py`, and no call from any save path. That already tells us these are *out-of-band* persistence helpers, not part of the `Network` write path.

### PostgreSQL is intentionally gated

Both definitions unconditionally raise first:

- `reasons/api.py:1014` — `raise NotImplementedError("add_tags is not supported with PostgreSQL yet")`
- `reasons/api.py:1085` — `raise NotImplementedError("add_source is not supported with PostgreSQL yet")`

So the intended lifecycle today is **SQLite-backend only**, invoked via the CLI or directly by API consumers/test code — not from inside a running `Network` object.

### What the tests imply about lifecycle

Reading the test names is the fastest signal for intent:

- `test_add_tags` (`tests/test_api.py:2191`), `test_add_source` (`2265`)
- `test_add_tags_idempotent` (`2198–2201`) — calling twice yields the same state
- `test_add_tags_missing_node` (`2204`) and `test_add_source_missing_node` (`2271`) — the node **must already exist in storage** before tags/sources can be attached
- "Survive" tests: `api.add_tags("survive", …)` (`2248`) and `api.add_source("src-survive", …)` (`2284`) — strongly suggest a *save → add_tags → reload → verify* round trip
- Round-trip / export tests: `exp-node` (`2312–2313`), `rt-node` (`2326–2327`) — same pattern
- Cross-node tests: `a` / `b` tags at `2354–2418` — verify tags on one node don't leak to another

Every call passes an explicit `db_path` (e.g., `api.add_tags("tagged-node", [...], db_path=db_path)`), meaning these functions operate on **the persisted store**, not an in-memory `Network` reference.

### What `reasons/storage.py:244` reveals

The only hint about *how* they work internally:

> `# add_tags()/add_source() write directly to these tables,`

That comment is placed above the tag/source table definitions, confirming the design: `add_tags`/`add_source` sit *below* the `Network` abstraction and INSERT straight into the join tables. They are effectively a **supplemental save step** — you persist the `Network` normally, then call these to append tags/sources that the `Network` serializer does not carry on its own.

### The gap: no `save`/`reload` on `Network`

This is the important caveat:

- `network_save_reload_defs` searched `def (save|reload|refresh|load)\b` and found **0 matches**.
- `search_save_reload_cache_usage` searched `(reload|refresh|_cache|save\()` and also found **0 matches**.
- The dumped `Network` class (`reasons/network.py:1–350`) shows `add_node`, `retract`, `assert_node`, `_propagate_access_tags`, etc., but **no save/load methods** — persistence clearly lives elsewhere (likely `storage.py`).

That gap means we **cannot confirm** from these observations:

1. Whether the caller reloads the `Network` after calling `add_tags`/`add_source` (the answer appears to be *yes* — otherwise the in-memory `Network` would not see the new tags — but the reload call itself isn't visible here).
2. Whether `add_tags`/`add_source` must run **between** two `save()` calls or after the final save. The direct-table-write comment and the "survive" tests imply they run **after** the initial save of the node, otherwise the `missing_node` errors would fire — but the exact ordering of `save(); add_tags(); reload()` vs `save(); add_tags(); save()` is not visible in the slices provided.

### Inferred lifecycle (best supported reading)

1. `Network` is constructed in memory and nodes are added via `add_node`.
2. The `Network` is persisted to SQLite (save path — file not in these observations, but referenced by the storage comment).
3. **After** the nodes exist in the DB, callers invoke `api.add_tags(...)` or `api.add_source(...)` with a `db_path`. These write directly into the tag/source tables (`reasons/storage.py:244`), bypassing `Network` serialization.
4. If the caller wants to observe the tags/sources on the in-memory `Network`, it must **reload** the `Network` from storage — because the `Network` object was never notified of the write.
5. Idempotency (per `tests/test_api.py:2198`) is the responsibility of the INSERT logic in the storage layer.

To *fully* confirm steps 3–4, we need to inspect `reasons/storage.py` (the table definitions around line 244 and the save/load functions) and `reasons/cli.py` around `cmd_add_tags` (`~line 607`) and `cmd_add_source` (`line 638`) to see whether the CLI reloads and re-emits state after the write.

## Topics to Explore

- [function] `reasons/api.py:add_tags` — Full body (not just signature) to see exactly which table is written and what it returns
- [function] `reasons/api.py:add_source` — Same for source persistence and to compare error behavior to `add_tags`
- [file] `reasons/storage.py` — The tag/source table schema around line 244 and the surrounding save/load functions that `add_tags`/`add_source` write into
- [function] `reasons/cli.py:cmd_add_source` — Check whether the CLI reloads `Network` or re-emits serialized state after `api.add_source` returns
- [general] `save-reload-lifecycle` — Locate where `Network` is persisted and reloaded, since the `save`/`load`/`reload` search over `network.py` returned zero matches

## Beliefs

- `add-tags-writes-directly-to-db` — `add_tags`/`add_source` write straight to the tag/source tables, bypassing `Network` serialization (per the comment at `reasons/storage.py:244`)
- `add-tags-is-sqlite-only` — Both functions raise `NotImplementedError` before any logic under PostgreSQL (`reasons/api.py:1014`, `reasons/api.py:1085`)
- `add-tags-requires-persisted-node` — Tests pass an explicit `db_path` and expect an error when the node does not already exist (`tests/test_api.py:2204–2206`, `2271–2273`)
- `add-tags-is-idempotent` — `test_add_tags_idempotent` calls `add_tags` twice and expects a stable result (`tests/test_api.py:2198–2201`)
- `add-tags-lifecycle-unconfirmed` — No `save`/`load`/`reload` definitions were found in `reasons/network.py`, so whether a `Network` reload is forced after these calls cannot be confirmed from the current observations
