---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: Find call sites of `list_gated` (or whichever function now contains the argument) to trace where a `retracted=` kwarg could originate.

## Tracing `retracted=` origin for `list_gated`

### Observed call sites

There are two **definitions** of `list_gated`:

| # | Location | Notes |
|---|----------|-------|
| 1 | `reasons/api.py:4086` — `def list_gated(` | The public API entry point (signature truncated in observation) |
| 2 | `reasons/mcp_server.py:557` — `def list_gated(output_format: str = "json") -> str:` | MCP wrapper, no `retracted` param |

Runtime **call sites** (excluding tests) are only three:

1. **`reasons/mcp_server.py:565`** — `result = api.list_gated(db_path=_get_db())`
   → No `retracted=` kwarg. Only forwards `db_path`.

2. **`reasons/cli.py:2311`** — `result = api.list_gated(` **(body not shown)**
   → The next lines are *not* in the observation, so we cannot yet see whether `cmd_list_gated` builds a `retracted` argument or pulls it off `args`.

3. **`reasons/api.py:4524`** — `gated_data = list_gated(**vis, **backend)`
   → **This is the strongest candidate.** It splats two dicts into kwargs. If either `vis` or `backend` contains a key named `retracted`, that would surface as a `retracted=` kwarg with no literal `retracted` appearing on the source line. A plain `grep "list_gated"` would not reveal it.

4. **`reasons/api.py:4097`** — `return _pg_dispatch(pg_conninfo, domain_id, "list_gated", …)`
   → This is a Postgres *dispatch* path, not a direct `retracted=` call, but if `_pg_dispatch` forwards `**kwargs` to the backend, a `retracted` could originate from whatever `api.list_gated`'s body collects and forwards.

Test call sites all use `db_path=...` or no args (`tests/test_api.py:467,475,486,494,507,514`; `tests/test_pg.py:378,386,397,405,413`; `tests/test_mcp_server.py:252,637`), so they are not plausible origins.

### Where a `retracted=` could actually come from

Given the visible observations:

- **Not from MCP**: `reasons/mcp_server.py:557` declares `list_gated(output_format="json")`, and line 565 calls `api.list_gated(db_path=_get_db())` with only `db_path`. There is no way for a `retracted` kwarg to leak out of this layer unless `api.list_gated` itself accepts it.
- **Probably not from CLI**: `cmd_list_gated` at `reasons/cli.py:2309` only has the `api.list_gated(` opening shown at line 2311; the rest of the body (including whether it does `retracted=args.retracted`) is missing.
- **Most likely from `reasons/api.py:4524` splatting `**vis, **backend`** — any producer of `vis` or `backend` that includes a `retracted` key would turn into a kwarg at that call. This is the one place where a `retracted` string wouldn’t need to appear at all in a `grep list_gated` result.
- **Possibly from `_pg_dispatch` at `reasons/api.py:4097`** — if the dispatch helper forwards arbitrary kwargs, but nothing in the visible text shows `retracted` being passed through.
- **The 397 `retracted`/`_retracted` matches** (e.g., `reasons/import_agent.py:277-537`) only show the first 30 in the observation. None of the shown matches pass `retracted` to `list_gated`, but the remaining 367 are not visible, so we cannot definitively rule out a `retracted=` call site that was truncated from the grep output.

### What's still missing to pin it down

1. The **full signature and body of `reasons/api.py:4086`’s `list_gated`** — does it even declare a `retracted` parameter? If not, any `retracted=` kwarg would raise `TypeError`, which narrows the search considerably.
2. The **full body of `cmd_list_gated`** (`reasons/cli.py:2309-23xx`) — does it map `args.retracted` (or similar) into the `api.list_gated(...)` call?
3. The **definitions of `vis` and `backend`** just before `reasons/api.py:4524` — which function encloses this splat, and where do those dicts come from?
4. The **full `_pg_dispatch` signature** in `reasons/api.py` — whether it forwards `**kwargs` to the PG implementation (`reasons/pg.py:1258: def list_gated(self, visible_to=None)`), which itself does **not** advertise a `retracted` parameter.
5. The remaining **367 `retracted` grep matches** — specifically any that appear as `retracted=` in a call context rather than metadata assignment (the visible slice is dominated by `_retracted` metadata in `import_agent.py`, which is unrelated).

## Topics to Explore

- [file] `reasons/api.py` — Read the full `list_gated` signature at line 4086 and the enclosing function that contains the `**vis, **backend` splat at line 4524
- [function] `reasons/cli.py:cmd_list_gated` — Determine whether the CLI converts an args field into a `retracted=` argument before calling `api.list_gated` at line 2311
- [function] `reasons/api.py:_pg_dispatch` — Check whether the dispatcher forwards arbitrary kwargs to `reasons/pg.py:list_gated`, which only declares `visible_to=None`
- [file] `reasons/pg.py` — Inspect the Postgres backend implementation of `list_gated(self, visible_to=None)` at line 1258 to see how kwargs are consumed
- [general] `retracted-grep-remainder` — Run the `retracted` grep with pagination to inspect the ~367 matches not shown in the observation, filtered for `retracted=`

## Beliefs

- `list-gated-has-two-definitions` — `list_gated` is defined independently in `reasons/api.py:4086` and `reasons/mcp_server.py:557`, with the MCP version being a thin wrapper over the API version.
- `mcp-list-gated-delegates-without-retracted` — `reasons/mcp_server.py:565` calls `api.list_gated(db_path=_get_db())` and does not pass a `retracted` kwarg.
- `api-4524-splats-vis-and-backend` — `reasons/api.py:4524` invokes `list_gated(**vis, **backend)`, so any `retracted` key inside `vis` or `backend` becomes a `retracted=` kwarg at that call site.
- `pg-list-gated-signature-lacks-retracted` — `reasons/pg.py:1258` defines `def list_gated(self, visible_to=None)`, exposing no `retracted` parameter to the dispatcher.
- `retracted-appears-as-metadata-not-kwarg` — The visible `retracted` matches (e.g., `reasons/import_agent.py:311,412,426,467,498`) set node `metadata["_retracted"]`, not a `retracted=` kwarg on `list_gated`.
