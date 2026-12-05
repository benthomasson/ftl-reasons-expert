---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Investigate `_pg_dispatch` and `reasons/pg.py` to see which API functions have PG parity and why tag operations were left SQLite-only.

# `_pg_dispatch` and PG Parity in `reasons/pg.py`

## The dispatch mechanism

`_pg_dispatch` is a thin adapter declared at `reasons/api.py:184`:

```python
def _pg_dispatch(pg_conninfo, domain_id, method_name, **kwargs):
```

Its implicit contract is: open a `PgApi` context manager (defined in `reasons/pg.py`), call `getattr(pg_api, method_name)(**kwargs)`, and return the result. The two smoke tests at `tests/test_pg_dispatch.py` (`TestPgDispatch.test_dispatch_calls_pgapi_method` and `test_dispatch_passes_kwargs`) encode exactly this — the first asserts `_pg_dispatch(..., "get_status")` returns `mock_pg.get_status()`, the second asserts `_pg_dispatch(..., "show_node", node_id="a")` produces `mock_pg.show_node(node_id="a")`.

So "PG parity" for a function in `reasons/api.py` means: it branches on `pg_conninfo` and delegates to `_pg_dispatch(..., "<method>")` — or, for the import/hash/lookup/repo cluster, jumps straight to a `PgApi` instance.

## Which API functions have PG parity

From the `_pg_dispatch` grep (30 call sites shown, `total_count` reported as 58), the dispatched methods fall into clear groups:

| Category | Dispatched `PgApi` method (api.py line) |
|---|---|
| Schema / namespaces | `init_db` (204), `ensure_namespace` (227), `list_namespaces` (252) |
| Core mutation | `add_node` (315), `add_justification` (434), `retract_node` (485), `assert_node` (762), `propagate` (776) |
| What-if | `what_if_retract` (524), `what_if_assert` (591), `what_if_supersede` (659) |
| Reporting | `get_status` (800), `get_stats` (881), `show_node` (950), `explain_node` (1112), `trace_assumptions` (1135), `trace_access_tags` (1160), `find_culprits` (1180), `summarize` (1226), `get_log` (1876) |
| Structure edits | `convert_to_premise` (1194), `remove_justification` (1207), `supersede` (1244), `set_metadata` (1299) |
| Argumentation | `challenge` (1804), `defend` (1824), `add_nogood` (1838) |
| Export | `get_belief_set` (1864), `export_network` (1893) |

That is 29 distinct methods, plus the `_pg_dispatch` definition itself = the 30 grep entries shown.

The test file confirms parity for an *additional* cluster that isn't in the dispatch grep above — `import_json`, `import_beliefs`, `import_agent`, `sync_agent`, `hash_sources`, `check_stale`, `lookup`, `add_repo`, `list_repos` all reach a `PgApi` instance (see `TestImportJsonDispatch`, `TestImportBeliefsDispatch`, `TestImportAgentDispatch`, `TestSyncAgentDispatch`, `TestHashSourcesDispatch`, `TestCheckStaleDispatch`, `TestLookupDispatch`, `TestAddRepoDispatch`, `TestListReposDispatch` in `tests/test_pg_dispatch.py`). These use a slightly different entry path than `_pg_dispatch`, which is why the grep only shows 30 of the claimed 58 usages.

`export_markdown` (`TestExportMarkdownPgPath`) has no PG branch of its own — it wraps `export_network`, which is dispatched at `reasons/api.py:1893`. So it gets parity for free.

## What's missing from the observations

Three observations are unreliable for answering "which API functions lack PG parity":

1. **`list_api_functions` returned 0 matches.** With no full `def ` inventory of `reasons/api.py`, we cannot compute the set difference "API functions that neither call `_pg_dispatch` nor construct a `PgApi`."
2. **`list_pg_functions` returned 0 matches.** We therefore don't know every method `PgApi` actually implements — only the ones reached via the dispatch grep and the tests.
3. **`grep_tag_operations` returned 0 matches for `tag|tags|access_tag|...`** — but the visible `reasons/pg.py` lines *contain* `access_tags` (in `PgApi.add_node`), `_inherit_access_tags` (called from both `add_node` and `add_justification`), and `trace_access_tags` (dispatched at `api.py:1160`). That grep is a false negative: either it was run on the wrong path or the pattern missed the actual symbol names.

## What we *can* say about tag operations

The premise that "tag operations were left SQLite-only" is only partially supported by the visible code. What `reasons/pg.py` shows:

- **Storage exists**: `SCHEMA` defines `metadata JSONB DEFAULT '{}'` on `rms_nodes`, and `add_node` accepts `access_tags=None`, writing `metadata["access_tags"] = sorted(access_tags)` before insertion.
- **Inheritance exists**: `_inherit_access_tags(cur, node_id, justifications)` runs at the tail of both `add_node` and `add_justification`, so the "tags flow from antecedents into consequents" rule is present in PG.
- **Inspection exists**: `trace_access_tags` is dispatched to PG at `reasons/api.py:1160`.

What we *cannot* conclude from these observations:

- Whether an explicit mutation API (`add_tag`, `remove_tag`, `set_access_tags`, `list_access_tags`) exists at all in `reasons/api.py`. If it exists, we don't know whether it fails to dispatch, or was simply never ported.
- Whether any source comment records a "SQLite-only" design decision. The `find_sqlite_only_or_pg_parity_comments` results only match `tests/test_pg_dispatch.py` (all of them `postgresql://` connection strings) — none are from `reasons/api.py` or `reasons/pg.py`.
- Whether the `total_count: 58` dispatch matches include additional import/hash/lookup calls we can't see.

A defensible inference from the shape of the code (not a verified fact): tags piggyback on the JSONB `metadata` column, so PG "inherited" tag support for free via `add_node(access_tags=...)`, `_inherit_access_tags`, and `trace_access_tags`. If any tag-mutation helper (`add_tag`/`remove_tag`) exists, it likely lives outside the metadata-driven path and was never wired to `_pg_dispatch` — but confirming that requires the missing greps.

## Missing pieces (what to look at next)

- Full `def ` inventory of `reasons/api.py` (so the set of non-dispatching functions can be computed).
- Full `def ` inventory of `reasons/pg.py` (to see if `add_tag`/`remove_tag`/`set_access_tags` methods exist there but are unreachable).
- A reliable grep for `access_tag` across `reasons/api.py`, `reasons/pg.py`, and the SQLite backend module.
- The `_pg_dispatch` body itself (lines 184–200 were not returned by the observations) — specifically how it handles `ImportError` and rollback.

## Topics to Explore

- [file] `reasons/api.py` — Full function inventory is needed to compute the set of API functions without `_pg_dispatch` branches
- [file] `reasons/pg.py` — Confirm whether `PgApi` defines any `add_tag` / `remove_tag` methods that just are not dispatched
- [function] `reasons/api.py:_pg_dispatch` — Verify exception, transaction, and connection-lifecycle handling in the wrapper itself
- [general] `sqlite-tag-backend` — Locate the SQLite-only tag operations to see what surface area actually diverges
- [diff] `reasons/pg.py` history — Commit messages may record why tag mutations were scoped out of the PG port

## Beliefs

- `pg-dispatch-requires-pgapi` — `_pg_dispatch` invokes methods on a `PgApi` context manager (`reasons/pg.py`), verified by `TestPgDispatch` at `tests/test_pg_dispatch.py:18-40`
- `access-tags-stored-in-metadata` — `PgApi.add_node` in `reasons/pg.py` writes `metadata["access_tags"] = sorted(access_tags)` into the JSONB `metadata` column when `access_tags` is provided
- `access-tags-inherited-by-pg` — `_inherit_access_tags(cur, node_id, justifications)` is called after both `add_node` and `add_justification` in the visible `reasons/pg.py`
- `trace-access-tags-has-pg-parity` — `reasons/api.py:1160` dispatches `trace_access_tags` to PG, so at least the inspection side of tags is not SQLite-only
- `export-markdown-reuses-export-network` — `export_markdown` calls `export_network` (dispatched to PG at `reasons/api.py:1893`) rather than branching on `pg_conninfo` directly
- `pg-dispatch-covers-29-methods` — The `_pg_dispatch` grep shows 29 distinct method names across schema, mutation, what-if, reporting, structure-edit, argumentation, and export categories
