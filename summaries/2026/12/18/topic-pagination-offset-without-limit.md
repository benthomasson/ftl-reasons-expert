---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Investigate whether any caller passes `offset` without `limit`; if so, this is either a bug or relies on the silent-drop behavior.

## Investigation Result

Based on the observations, I do **not** see a confirmed caller that omits `limit` while passing `offset`. However, there is one important semantic case where `limit` is converted to `None`, and a few call sites where the surrounding lines are missing, so a final conclusion requires reading those call sites and callees.

### Confirmed call patterns

1. **`mcp_server.py:59-71` passes both `limit` and `offset`, but converts `limit=0` to `None`.**

   ```python
   include_out: bool = False, limit: int = 0, offset: int = 0) -> str:
   ...
   include_out=include_out, limit=limit or None, offset=offset)
   ```

   This is not strictly “offset without limit” at the Python call level: it still passes the `limit` keyword. But semantically, when an MCP caller leaves `limit` at its default `0`, the downstream call receives `limit=None` and a possibly nonzero `offset`. If the callee silently ignores `offset` when `limit` is falsy/`None`, then `mcp_server.py:71` would rely on that behavior. The observed API code does not obviously do that: `api.py:852` and `api.py:3341` apply offset by slicing when `offset` is truthy, independent of limit.

2. **`mcp_server.py:102-119` declares both `limit` and `offset` and forwards `offset`.**

   Line 119 shows `offset=offset,` but the surrounding lines are not included. We cannot tell whether line 118 passes `limit=limit`, `limit=limit or None`, or omits `limit`. This is the biggest missing piece for MCP callers.

3. **`cli.py:1412-1418` passes both together.**

   ```python
   offset = getattr(args, "offset", 0)
   ...
   limit=limit, offset=offset, regex=regex,
   ```

   This is a safe call pattern: both are forwarded explicitly.

4. **`cli.py:462-471` forwards `offset` but the snippet does not show whether `limit` is on the adjacent line.**

   Line 471 is just `offset=offset,`. Since the earlier pattern search did not show `limit=` on that line, this is a candidate worth checking. If the surrounding call also passes `limit=limit`, it is fine. If not, the CLI may pass offset without limit.

5. **`cli.py:2270` forwards `offset=args.offset` but no `limit=` is visible on that line.**

   This is another candidate. The parser at `cli.py:3518`, `3933`, and `4362` defines `--offset` with default `0`, so users can technically supply `--offset` without `--limit` unless the CLI validates otherwise. Whether that becomes an API call without `limit` depends on the command handler.

### Callee behavior visible in the observations

- `api.py:852`: `if offset: nodes = nodes[offset:]`  
  This applies offset independently by slicing to the end. Offset without limit would work here, not be dropped.

- `api.py:3341-3342`: `if offset: matched_ids = matched_ids[offset:]`  
  Same pattern: offset is applied by slicing, independent of a limit guard in the visible code.

- `api.py:3965`: `nodes = nodes[offset:offset + limit]`  
  This path is different. It requires `limit` to be a usable number. If `limit=0`, the result is empty. If `limit=None`, this raises `TypeError`. So this function is sensitive to the value of `limit`; it does not silently drop offset, but it may break or return nothing depending on the default.

- `pg.py:1170`: `limit=None, offset=0` and `pg.py:1239`: `query_params.extend([limit, offset])`  
  The PostgreSQL path binds both parameters together. In PostgreSQL, `LIMIT NULL` is generally equivalent to no limit, so `limit=None, offset=N` should still apply the offset if the SQL is `LIMIT %s OFFSET %s`. But we would need the exact SQL text around `pg.py:1239` to be certain.

### Conclusion

No caller in the provided observations is definitively passing `offset` without any `limit` keyword. The most suspicious case is `mcp_server.py:71`, which converts `limit=0` to `limit=None` while forwarding `offset`. This is either safe, if the downstream API/SQL applies offset independently, or a latent bug, if some layer treats “no limit” as “ignore offset.”

The visible API code suggests offset is applied independently in at least `api.py:852` and `api.py:3341`, and `pg.py` binds both parameters, so there is no clear evidence of a silent-drop bug. The remaining risk is concentrated in the unshown portions of `mcp_server.py:102-119`, `cli.py` call sites around lines 462-471 and 2270, and the function surrounding `api.py:3850-3965`.

## Topics to Explore

- [file] `reasons/mcp_server.py` — Inspect full bodies around lines 59-71 and 102-119 to confirm whether `limit` is always forwarded and whether `limit=None` with nonzero `offset` is intentional.
- [file] `reasons/api.py` — Read the full implementations around lines 787-852, 3243-3342, and 3850-3965 to verify how each function handles `offset` when `limit` is `0`, `None`, or omitted.
- [file] `reasons/cli.py` — Check the command handlers around lines 462-471 and 2270 to see whether `--offset` can reach an API call without a corresponding `--limit`.
- [file] `reasons/pg.py` — Inspect the SQL construction around lines 1170-1239 to confirm that `LIMIT NULL OFFSET n` is actually emitted and behaves as expected.
- [general] `offset-without-limit-tests` — Add or inspect tests that call each paginated API with `offset > 0` and no explicit limit, including the MCP and CLI paths.

## Beliefs

- `mcp-server-converts-zero-limit-to-none` — `reasons/mcp_server.py:71` forwards `limit=limit or None` while still forwarding `offset`.
- `api-search-applies-offset-by-slicing` — `reasons/api.py:3341-3342` applies `offset` by slicing `matched_ids` when `offset` is truthy.
- `api-list-path-slices-with-offset-plus-limit` — `reasons/api.py:3965` uses `nodes[offset:offset + limit]`, so that path requires a usable numeric `limit`.
- `pg-query-binds-limit-and-offset-together` — `reasons/pg.py:1239` extends query params with both `limit` and `offset`, so PostgreSQL behavior depends on the exact SQL clause around that line.
- `cli-offset-options-default-to-zero` — `reasons/cli.py:3518`, `3933`, and `4362` define `--offset` with a default of `0`.
