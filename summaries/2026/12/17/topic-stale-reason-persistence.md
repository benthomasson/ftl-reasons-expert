---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: Find the caller that turns `check_stale`'s `reason` into `metadata.stale_reason`; without it, the Stage 1→2 link is real but unproven.

## Short answer

No caller in the observed code turns `check_stale`’s returned `reason` into `metadata.stale_reason`.

The observations prove three separate things:

1. `reasons/check_stale.py:185` defines `check_stale(...)`, and its result dicts include a `reason` field. For example, the partial implementation shows `results.append({..., "reason": "source_deleted"})`.
2. `reasons/cli.py:1135-1136` calls `api.check_stale(...)`.
3. `metadata.stale_reason` is written in `reasons/import_beliefs.py:251-252` and `reasons/pg.py:2465-2466`, but those assignments are:

```python
metadata["stale_reason"] = claim["stale_reason"]
```

That comes from an imported claim field, not from a `check_stale` result’s `"reason"`.

So the Stage 1 → Stage 2 link is not proven by these snippets. The code has both ends of the link:

- Stage 1: `check_stale` returns `reason`.
- Stage 2: `compact.py`, `export_markdown.py`, `propose_update.py`, `api.py`, and `pg.py` read `metadata.stale_reason`.

But the observed caller that writes `metadata["stale_reason"] = result["reason"]` is missing.

## Evidence

### 1. `check_stale` returns `reason`

`reasons/check_stale.py:185` defines:

```python
def check_stale(
    network: Network,
    repos: dict[str, Path] | None = None,
    db_dir: Path | None = None,
    upgrade_hashes: bool = False,
    git_aware: bool = False,
) -> tuple[list[dict], int, int]:
```

The partial implementation shows result dictionaries built with `"reason"`, e.g.:

```python
results.append({
    "node_id": nid,
    "old_hash": node.source_hash,
    "new_hash": None,
    "source": node.source,
    "source_path": None,
    "reason": "source_deleted",
})
```

The docstring also says the function returns `(stale_results, upgraded_count, sha_bumped_count)`.

### 2. `cmd_check_stale` calls `api.check_stale`

`reasons/cli.py:1135-1136`:

```python
def cmd_check_stale(args):
    result = api.check_stale(upgrade_hashes=args.upgrade_hashes,
```

The observed lines stop there. They do not show the rest of the command implementation, so they do not prove that `cmd_check_stale` writes each result’s `reason` into `node.metadata["stale_reason"]`.

### 3. `api.check_stale` is a dispatcher/wrapper

`reasons/api.py:2752` defines `check_stale`, and the observed lines show:

```python
return _pg_dispatch(pg_conninfo, domain_id, "check_stale", ...)
```

and:

```python
from .check_stale import check_stale as _check, count_unhashed_pins
```

Those are dispatch/import lines, not the persistence mapping from `result["reason"]` to `metadata.stale_reason`.

### 4. The only observed `metadata["stale_reason"]` writes are import paths

The assignment search found:

- `reasons/import_beliefs.py:252`

```python
metadata["stale_reason"] = claim["stale_reason"]
```

- `reasons/pg.py:2466`

```python
metadata["stale_reason"] = claim["stale_reason"]
```

Those are accompanied by reads/initialization in `reasons/import_beliefs.py:91`, `reasons/import_beliefs.py:117`, and `reasons/pg.py:2465`, indicating the value comes from an imported markdown/claim field named `stale_reason`, not from `check_stale`’s returned `"reason"`.

### 5. Other `stale_reason` references read it, not write it

Observed readers include:

- `reasons/compact.py:100`
- `reasons/export_markdown.py:54`
- `reasons/export_markdown.py:103`
- `reasons/propose_update.py:112-113`
- `reasons/api.py:5307`
- `reasons/pg.py:1968`

For example, `reasons/compact.py:100`:

```python
retract_reason = node.metadata.get("retract_reason") or node.metadata.get("stale_reason")
```

This proves `metadata.stale_reason` is consumed downstream, but not how it was produced from `check_stale`.

### 6. Tests do not prove the link either

The observed tests either construct `metadata.stale_reason` directly or assert import behavior:

- `tests/test_compact.py:150` constructs metadata with `"stale_reason": "new data"`.
- `tests/test_export_markdown.py:43` constructs metadata with `"stale_reason": "superseded"`.
- `tests/test_propose_update.py:36` constructs metadata with `"stale_reason": "content_changed"`.
- `tests/test_import_beliefs.py:123` and `tests/test_import_beliefs.py:174` assert that importing a claim sets `metadata["stale_reason"]`.

None of the observed tests assert that running `check_stale` produces `metadata["stale_reason"]`.

## What is missing

To prove the link, we need one of these:

1. The remainder of `reasons/cli.py:cmd_check_stale` after `result = api.check_stale(...)`.
2. The full `reasons/api.py:check_stale` wrapper body.
3. The full `reasons/pg.py:check_stale` implementation at `reasons/pg.py:855` and its callers.
4. A search for `result["reason"]`, `r["reason"]`, `.get("reason")`, `stale_results`, `metadata["stale_reason"] =`, `setdefault("stale_reason"`, or any helper such as `mark_stale(...)` / `retract_node(...)`.

Without one of those, the Stage 1 → Stage 2 link is plausible but unproven.

## Topics to Explore

- [function] `reasons/cli.py:cmd_check_stale` — Inspect the full command body after `api.check_stale(...)` to see whether it persists each result’s `"reason"` into `node.metadata["stale_reason"]`.
- [function] `reasons/api.py:check_stale` — Verify both the PostgreSQL dispatch path and the local `_check` path, looking for metadata mutation after results are returned.
- [function] `reasons/pg.py:check_stale` — Check the PostgreSQL implementation and its callers for conversion of stale-result reasons into `metadata.stale_reason`.
- [general] `check-stale-result-persistence` — Search broadly for `result["reason"]`, `stale_results`, `metadata["stale_reason"] =`, `setdefault("stale_reason"`, and helper functions that mark or retract nodes.
- [file] `reasons/import_beliefs.py` — Confirm that its `stale_reason` write path is import-only and derives from parsed markdown/claim data, not from `check_stale`.

## Beliefs

- `check-stale-returns-reason-in-result-dicts` — `reasons/check_stale.py:check_stale` returns result dictionaries containing a `"reason"` field such as `"source_deleted"`.
- `observed-stale-reason-assignments-are-import-only` — The observed writes to `metadata["stale_reason"]` occur in `reasons/import_beliefs.py` and `reasons/pg.py` and assign from `claim["stale_reason"]`.
- `check-stale-callers-do-not-show-persistence-in-observations` — The observed `cmd_check_stale`, `api.check_stale`, and `pg.check_stale` locations do not show an assignment from `check_stale`’s `"reason"` to `metadata.stale_reason`.
- `metadata-stale-reason-is-read-downstream` — `reasons/compact.py`, `reasons/export_markdown.py`, `reasons/propose_update.py`, `reasons/api.py`, and `reasons/pg.py` read `metadata.stale_reason`.
- `stale-reason-tests-use-fixtures-or-imports` — Observed tests construct `metadata.stale_reason` directly or assert import behavior, not `check_stale`-to-metadata persistence.
