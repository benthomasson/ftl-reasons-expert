---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Whether `reasons.api.search/lookup/compact/export_network/trace_access_tags` simply forward `visible_to` to `PgApi`, or filter at the api layer (affects correctness when `visible_to=None`).

# Do `search`/`lookup`/`compact`/`export_network`/`trace_access_tags` forward `visible_to` or filter at the api layer?

## Short answer

**They forward.** On the PostgreSQL path, `visible_to` — including `None` — is passed verbatim through `_pg_dispatch` to the matching `PgApi` method. The api-layer access filtering (`_is_visible` plus its `visible_to is not None` guards) runs **only on the sqlite path**, where the api layer actually loads a `Network`. So the dichotomy in the question is really "both, one per backend": filter at the api layer for sqlite, forward for PG.

**Consequence:** when `visible_to=None`, PG-path correctness is decided entirely inside `PgApi`, which the observations never show. That's the open risk.

**Caveat:** the module read of `reasons/api.py` returned only lines 1–1000, and the five function bodies live at lines 1151 (`trace_access_tags`), 1886 (`export_network`), 3036 (`compact`), 3112 (`lookup`), and 3236 (`search`). Their dispatch branches were not literally observed. The conclusion is a high-confidence inference from a pattern that is uniform across every dispatch we *can* see.

## 1. The dispatch mechanism is a verbatim pass-through

`_pg_dispatch` (defined right after `clear_network_cache` near the top of `reasons/api.py`, within the observed 1–1000 range):

```python
def _pg_dispatch(pg_conninfo, domain_id, method_name, **kwargs):
    """Dispatch a call to the PostgreSQL backend."""
    from .pg import PgApi
    with PgApi(pg_conninfo, domain_id) as pg:
        return getattr(pg, method_name)(**kwargs)
```

It loads no `Network`, never calls `_is_visible`, and does no post-processing — it's `getattr(...)(**kwargs)` and return. So "filtering at the api layer" for the PG path would require an api function to either pre-transform `visible_to` or post-filter the dispatch result. Nothing in the observed 1,000 lines does either, and every observed dispatch returns the dispatch result directly.

## 2. Observed precedent: every dispatch forwards `visible_to` unchanged

Two `visible_to`-aware functions are visible in the read:

```python
# get_status
if pg_conninfo:
    return _pg_dispatch(pg_conninfo, domain_id, "get_status",
                        visible_to=visible_to)

# show_node
if pg_conninfo:
    return _pg_dispatch(pg_conninfo, domain_id, "show_node",
                        node_id=node_id, visible_to=visible_to)
```

Two details worth noting:

- **No `None`-coercion.** `visible_to` is forwarded as-is, so `None` reaches `PgApi` as `None`.
- **`visible_to` is the one parameter deliberately preserved.** `get_status`'s dispatch silently *drops* `namespace`, `status_filter`, `premises_only`, `limit`, and `offset` — yet keeps `visible_to`. That only makes sense if `PgApi` is expected to enforce it server-side. (It's also a warning that dispatch fidelity is per-function: sqlite-only params like `search`'s formatting/depth options may be dropped or handled differently on the PG path.)

## 3. Signature pairing: `PgApi` is built to receive `visible_to`

Each of the five functions has a `PgApi` counterpart with `visible_to` in a matched position, defaulting to `None` on **both** sides:

| `reasons/api.py` | `reasons/pg.py` (`PgApi`, class at line 98) |
|---|---|
| `trace_access_tags(node_id, visible_to=None, …)` — line 1151 | `trace_access_tags(self, node_id, visible_to=None)` — line 2144 |
| `export_network(visible_to=None, …)` — line 1886 | `export_network(self, visible_to=None)` — line 1342 |
| `compact(budget=500, truncate=True, visible_to=None, …)` — line 3036 | `compact(self, budget=500, truncate=True, visible_to=None, include_out=False)` — line 1830 |
| `lookup(query, visible_to=None, …)` — line 3112 | `lookup(self, query, visible_to=None, include_out=False)` — line 940 |
| `search(query, visible_to=None, …)` — line 3236 | `search(self, query, visible_to=None, format="markdown", include_out=False)` — line 736 |

If the api layer filtered before dispatch, `PgApi` wouldn't need these parameters at all. There's also a structural argument: on the PG path the api layer never materializes nodes, so it *can't* perform the promised filtering. E.g., `trace_access_tags` must raise `PermissionError` on a forbidden node (pinned by `test_api_trace_access_tags_raises_on_forbidden`), and `export_network` must drop nogoods touching invisible nodes (pinned by `test_export_network_filters_nogoods`) — on the PG path, only `PgApi` is in a position to make those checks.

## 4. api-layer filtering exists — but only on the sqlite branch

On the sqlite path, filtering uses `_is_visible` (defined near the top of `reasons/api.py`):

```python
def _is_visible(node, visible_to: list[str]) -> bool:
    tags = node.metadata.get("access_tags", [])
    if not tags:
        return True
    visible_set = set(visible_to)   # would TypeError on None
    return all(t in visible_set for t in tags)
```

Because `set(None)` raises, every call site guards with `visible_to is not None` before invoking it — e.g. in `get_status`: `if visible_to is not None and not _is_visible(node, visible_to): continue`, and in `show_node` the same guard precedes the `PermissionError`. So `None` is an explicit **privileged mode**: no access filtering at all. `tests/test_access_tags.py` pins this down (`test_list_nodes_visible_to_none_shows_all`, `test_show_node_no_filter`) and also pins the filtering behavior of all five functions on sqlite (`test_search_respects_visible_to`, `test_search_neighbors_filtered`, `test_lookup_respects_visible_to`, `test_compact_respects_visible_to`, `test_export_network_respects_visible_to`).

Note the `None`-handling is **per call site**, not centralized in `_is_visible` — a divergence in any one of the five functions would be a local, easy-to-miss change.

## 5. Where the `visible_to=None` correctness risk actually lives

Given the forward-verbatim design, a caller passing `visible_to=None` with `pg_conninfo` set hands `None` to `PgApi`, and one of three things happens:

1. `PgApi` mirrors sqlite semantics (`None` → no restriction) → backends agree: `None` = see everything.
2. `PgApi` treats `None` as "caller holds no tags" (≈ `[]`) → PG callers omitting `visible_to` silently see only untagged content while identical sqlite callers see everything — a backend-dependent hide/leak divergence.
3. One of the five api functions coerces or post-filters after all → a third behavior.

**The observations cannot distinguish 1 from 2.** Only `PgApi`'s signatures were captured (pg.py lines 736, 940, 1342, 1830, 2144) — no method bodies, so we don't know how `visible_to` becomes SQL or what `None` does there. Furthermore, every observed `visible_to` test runs against sqlite (the `db_path` fixture; no test passes `pg_conninfo`), so PG-path access control — including the `None` case — is untested in the observed suite.

## 6. Observation anomalies worth flagging

Two greps (`all_visible_to_references_in_reasons`, `visible_to_usage_in_tests`) returned **zero matches** despite `visible_to` being plainly present throughout the read content of `reasons/api.py` and `tests/test_access_tags.py`. Those searches were evidently mis-scoped and should be disregarded; the file-content reads are the authoritative evidence here.

## Topics to Explore

- [function] `reasons/api.py:search` — Read the body at line 3236 to confirm the `if pg_conninfo:` branch forwards `visible_to` verbatim, and to see how sqlite-only params (format/depth/include_out) are handled per backend.
- [function] `reasons/pg.py:search` — The body at line 736 shows how `visible_to` is translated into a SQL visibility clause and, critically, what `None` does — the open correctness question for `visible_to=None`.
- [file] `reasons/pg.py` — The `PgApi` class (line 98) implements the whole PG backend; scanning for a shared visibility-WHERE-clause helper reveals whether `None`-handling is consistent across all five methods.
- [function] `reasons/api.py:get_status` — The one observed dispatch that deliberately drops parameters (namespace, status_filter, premises_only, limit, offset) while keeping `visible_to`; a model for how dispatch fidelity can silently vary per function.
- [general] `pg-path-access-tag-tests` — Whether any test suite exercises `visible_to` against `PgApi`; the observed `tests/test_access_tags.py` is sqlite-only, so PG-path access control may be entirely untested.

## Beliefs

- `pg-dispatch-forwards-kwargs-verbatim` — `_pg_dispatch` in `reasons/api.py` passes its kwargs unchanged to the named `PgApi` method and returns the result directly; it never loads a `Network`, calls `_is_visible`, or post-filters.
- `visible-to-none-bypasses-sqlite-filtering` — On the sqlite path, `visible_to=None` disables access-tag filtering because every check is guarded by `visible_to is not None`, making `None` a privileged see-everything mode (pinned by `test_show_node_no_filter` and `test_list_nodes_visible_to_none_shows_all`).
- `pgapi-owns-pg-path-access-filtering` — On the PG path, access filtering is delegated to `PgApi` methods, whose signatures accept `visible_to=None` in positions matching the api-layer functions (pg.py:2144/1342/1830/940/736 pair with api.py:1151/1886/3036/3112/3236).
- `get-status-pg-dispatch-drops-filters` — `get_status`'s PG dispatch forwards only `visible_to`, silently dropping `namespace`, `status_filter`, `premises_only`, `limit`, and `offset`.
- `access-tag-tests-are-sqlite-only` — All observed `visible_to` tests in `tests/test_access_tags.py` run against the sqlite backend via `db_path` fixtures; none pass `pg_conninfo`, so PG-path access control is untested in the observed suite.
