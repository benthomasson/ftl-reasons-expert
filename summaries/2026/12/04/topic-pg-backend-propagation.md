---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: Trace `_pg_dispatch(..., "add_nogood")` and `_pg_dispatch(..., "propagate")` to compare PostgreSQL behavior with the in-memory network.

## Trace summary

The observations are **not sufficient to complete a literal call trace** for `_pg_dispatch(..., "add_nogood")` or `_pg_dispatch(..., "propagate")`.

What is visible:

- `_pg_dispatch` is defined at `reasons/api.py:184` as:
  ```python
  def _pg_dispatch(pg_conninfo, domain_id, method_name, **kwargs):
  ```
- `add_nogood` is defined at `reasons/api.py:1831`.
- `propagate` is defined at `reasons/api.py:773`.
- A single-line regex search for direct calls like `_pg_dispatch(..., "add_nogood")` or `_pg_dispatch(..., "propagate")` found **zero matches**. That is inconclusive because the call could be multiline or routed through another helper.
- The symbol search found `add_nogood` and `propagate` only in `reasons/api.py`; it did **not** report `PgApi.add_nogood` or `PgApi.propagate` in `reasons/pg.py`.
- The first 300 lines of `tests/test_pg_dispatch.py` test `_pg_dispatch` with `get_status`, `show_node`, `import_json`, `import_beliefs`, and `import_agent`, but not `add_nogood` or `propagate`.

So the trace below is conditional: it describes what would happen based on the observed dispatcher pattern and schema, while flagging missing implementation.

## Inferred `_pg_dispatch` behavior

The tests in `tests/test_pg_dispatch.py:TestPgDispatch` show the intended contract:

- `test_dispatch_calls_pgapi_method` patches `reasons.pg.PgApi`, calls:
  ```python
  _pg_dispatch("postgresql://...", "proj-1", "get_status")
  ```
  and expects the return value from `mock_pg.get_status`.
- `test_dispatch_passes_kwargs` calls:
  ```python
  _pg_dispatch("postgresql://...", "proj-1", "show_node", node_id="a")
  ```
  and asserts:
  ```python
  mock_pg.show_node.assert_called_once_with(node_id="a")
  ```

That strongly implies `_pg_dispatch` does something like:

```python
with PgApi(pg_conninfo, domain_id) as pg:
    method = getattr(pg, method_name)
    return method(**kwargs)
```

`PgApi` is defined in `reasons/pg.py`. Its `__init__` opens a `psycopg` connection with `autocommit=False`; `__enter__` returns `self`; `__exit__` rolls back on exception and closes the connection.

## Conditional trace: `_pg_dispatch(..., "add_nogood")`

If an API call reaches the PostgreSQL branch for `add_nogood`, the expected path is:

1. Caller invokes `reasons.api.add_nogood(...)` at `reasons/api.py:1831`.
2. That function would need to call `_pg_dispatch(pg_conninfo, domain_id, "add_nogood", ...)`.
3. `_pg_dispatch` would open `PgApi(pg_conninfo, domain_id)`.
4. `_pg_dispatch` would invoke the `PgApi` method named `add_nogood` with the supplied kwargs.
5. If implemented, `PgApi.add_nogood` would persist the nogood into the `rms_nogoods` table shown in `reasons/pg.py:SCHEMA`.
   - Columns: `id`, `domain_id`, `nodes JSONB`, `discovered`, `resolution`.
   - It would likely run inside the `PgApi` transaction and commit at the method boundary.
   - It may also log to `rms_propagation_log`, but that is not visible.

However, the provided observations do **not** show a `PgApi.add_nogood` definition. If `_pg_dispatch` uses direct `getattr(pg, "add_nogood")`, and no such method exists or no alias handles it, that dispatch would fail with `AttributeError`. That is a key missing piece.

For the in-memory network path:

- `Network.__init__` in `reasons/network.py` initializes:
  ```python
  self.nogoods: list[Nogood] = []
  ```
- `Network` also keeps `self.log` as an in-memory propagation audit list.
- The API-level `add_nogood` with `db_path` would likely load a `Network`, append a `Nogood` to `network.nogoods`, and save the network.
- Adding a nogood does not appear to update the dependents index directly, because nogoods are not justifications. Truth propagation would be a separate `propagate` or resolution step.

Comparison:

| Aspect | PostgreSQL dispatch | In-memory network |
|---|---|---|
| Nogood storage | `rms_nogoods` table | `Network.nogoods` list |
| Transaction | Per-operation SQL transaction | Load/modify/save network |
| Multi-tenant support | `domain_id` on nogood rows | Single DB file |
| Propagation impact | Must be implemented separately in SQL/PgApi | In-memory object state plus later propagation |

## Conditional trace: `_pg_dispatch(..., "propagate")`

If an API call reaches the PostgreSQL branch for `propagate`, the expected path is:

1. Caller invokes `reasons.api.propagate(...)` at `reasons/api.py:773`.
2. That function would need to call `_pg_dispatch(pg_conninfo, domain_id, "propagate", ...)`.
3. `_pg_dispatch` would open `PgApi(pg_conninfo, domain_id)`.
4. `_pg_dispatch` would invoke `PgApi.propagate(...)`.
5. If implemented, `PgApi.propagate` would need to:
   - Read relevant nodes and justifications from `rms_nodes` and `rms_justifications`.
   - Recompute truth values according to SL/CP justifications.
   - Update `rms_nodes.truth_value`.
   - Append audit entries to `rms_propagation_log`.
   - Avoid loading the entire network into Python, consistent with the `reasons/pg.py` docstring: “Each operation is a SQL transaction — no full-network load/save.”

The schema shows how PostgreSQL would likely support this:

- `rms_justifications.antecedents` is `JSONB`.
- `rms_justifications.outlist` is `JSONB`.
- There are GIN indexes:
  ```sql
  CREATE INDEX ... ON rms_justifications USING gin(antecedents);
  CREATE INDEX ... ON rms_justifications USING gin(outlist);
  ```
- This means PostgreSQL propagation can query justifications by JSONB containment rather than maintaining an in-memory reverse `dependents` set.

However, the observations do **not** show a `PgApi.propagate` definition. The symbol search found `propagate` only at `reasons/api.py:773`, not in `reasons/pg.py`. Unless `PgApi` provides it dynamically elsewhere, a direct dispatch to `"propagate"` would not resolve under the observed code.

For the in-memory network path:

- `Network.retract` and `Network.assert_node` in `reasons/network.py` both call:
  ```python
  changed.extend(self._propagate(node_id))
  ```
- `Network._rebuild_dependents` rebuilds the reverse dependency index from justifications.
- `Network.verify_dependents` compares the live `dependents` sets against what justifications imply.
- The in-memory propagation algorithm therefore works over Python `Node` objects and `node.dependents` sets.
- The top-level `propagate` API likely loads a `Network` from `db_path`, runs the in-memory propagation/repair routine, and saves the network.

Comparison:

| Aspect | PostgreSQL dispatch | In-memory network |
|---|---|---|
| Propagation state | SQL rows in `rms_nodes` / `rms_justifications` | `Network.nodes` dict of `Node` objects |
| Dependency lookup | JSONB queries on `antecedents` and `outlist` | `node.dependents` reverse index |
| Audit log | `rms_propagation_log` table | `Network.log` list |
| Transaction model | Per-operation SQL transaction | Full network load/save |
| Concurrency | Supports concurrent writers via DB transactions | Single-file/single-network model |

## What is missing

To complete a literal trace, the following are needed:

- The body of `_pg_dispatch` at `reasons/api.py:184`.
- The bodies of `reasons/api.py:add_nogood` and `reasons/api.py:propagate`, especially how they choose between `db_path` and `pg_conninfo`/`domain_id`.
- `PgApi.add_nogood` and `PgApi.propagate` implementations in `reasons/pg.py`, if they exist.
- The rest of `reasons/network.py` after line 350, especially `Network._propagate` and any full-network propagation method.
- Dispatch tests for `add_nogood` and `propagate` in `tests/test_pg_dispatch.py`; the provided first 300 lines do not cover them.

## Topics to Explore

- [function] `reasons/api.py:_pg_dispatch` — Confirms the exact dynamic dispatch mechanism, error handling, and whether method names map directly to `PgApi` attributes.
- [function] `reasons/api.py:add_nogood` — Shows whether `add_nogood` supports PostgreSQL and what kwargs it passes to `_pg_dispatch`.
- [function] `reasons/api.py:propagate` — Shows whether `propagate` is SQLite-only, PostgreSQL-capable, or routed through another helper.
- [function] `reasons/pg.py:PgApi.propagate` — Reveals whether PostgreSQL propagation exists and how it recomputes truth values using SQL/JSONB.
- [function] `reasons/network.py:Network._propagate` — Explains the in-memory cascade algorithm and how it uses the `dependents` reverse index.

## Beliefs

- `pg-dispatch-uses-pgapi-method-name` — `_pg_dispatch` invokes the `PgApi` method named by `method_name` with supplied kwargs, as shown by `tests/test_pg_dispatch.py:TestPgDispatch`.
- `pgapi-uses-transactional-psycopg-connection` — `PgApi.__init__` opens `psycopg.connect(..., autocommit=False)`, and `PgApi.__exit__` rolls back on exception.
- `network-stores-nogoods-in-memory-list` — `Network.__init__` initializes `self.nogoods` as a Python list, while PostgreSQL defines a persistent `rms_nogoods` table.
- `pg-justifications-are-jsonb-indexed-for-propagation` — `rms_justifications.antecedents` and `outlist` are JSONB columns with GIN indexes, enabling SQL-side dependency lookup.
- `no-pgapi-add-nogood-or-propagate-definitions-observed` — The provided symbol search found `add_nogood` and `propagate` only in `reasons/api.py`, not as `PgApi` methods.
