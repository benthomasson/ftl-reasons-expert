---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: The read-only HTTP endpoint (`/api/packages/ftl-reasons/recent`) that wraps BigQuery; easiest first stop.

# The `/api/packages/ftl-reasons/recent` Endpoint

## Short answer: the observations do not contain this endpoint

Before walking through anything, I want to flag a mismatch between the reader's question and the evidence:

- **`/api/packages` pattern matches: 0** across the entire observed tree.
- **`bigquery|BigQuery|google\.cloud` matches: 0** across the entire observed tree.
- The 23 `ftl-reasons` matches are all **package-name references** — `pip install 'ftl-reasons[...]'` strings in `reasons/cluster.py`, `reasons/llm.py`, `reasons/mcp_server.py`, and version/generator strings in `reasons/metadata.py` — not HTTP routes.

So the described endpoint (a read-only HTTP route wrapping BigQuery under `/api/packages/{pkg}/recent`) **is not present in the gathered observations**. The closest thing in the codebase — `reasons/api.py` — is a **SQLite-backed Python function library**, not an HTTP/BigQuery layer.

I can, however, explain what *is* there and precisely what would need to be located to explain the endpoint as described.

## What the observations do show

### `reasons/api.py` — standalone, SQLite-backed function library (6,702 lines)

The module docstring (lines 1–6) explicitly states its purpose:

> *"This module provides standalone functions that any Python caller can use (CLI, LangGraph tools, scripts) without dealing with Storage lifecycle or argparse. Each function opens the database, operates, saves, and closes."*

Its imports (`reasons/api.py`, listed under `imports_reasons_api`) are the smoking gun:

- `sqlite3`, `os`, `json`, `pathlib.Path`
- `.storage.Storage`, `.storage.PROPOSALS_SCHEMA`, `.network.Network`, `.metadata.build_meta`, `.pubsub`
- **No** `google.cloud.bigquery`, **no** HTTP framework (`fastapi`, `flask`, `starlette`), **no** routing primitives.

Key structural anchors:

- `DEFAULT_DB = "reasons.db"` — the default file is a SQLite path, not a cloud table.
- `_with_network(db_path, write=False)` — a context-manager pattern that caches a `Network` keyed by `(db_path, mtime)` in `_network_cache`. This is a **file-mtime cache**, which would make no sense for a BigQuery-backed read endpoint.
- `init_db`, `ensure_namespace`, `list_namespaces`, `add_node`, `retract_node`, `assert_node`, `propagate`, `get_status`, `show_node`, `explain_node`, `list_nodes`, `get_belief_set`, `get_log`, `export_network` — a belief-network CRUD surface.
- `_pg_dispatch(pg_conninfo, domain_id, method_name, **kwargs)` — the alternat backend is **PostgreSQL** (`from .pg import PgApi`), again **not** BigQuery.

### `reasons_lib/api.py` — a 3-line compatibility shim

```python
from reasons.api import *  # noqa: F401,F403
```

This confirms `reasons_lib` is just an alias for `reasons`. If the endpoint's handler imports `from reasons_lib.api import ...`, it is ultimately hitting the SQLite library, not BigQuery.

### `tests/test_api.py` (2,441 lines)

The test surface exercises the SQLite functions (`init_db`, `add_node`, `retract_node`, `explain_node`, `list_nodes`, etc.) against a `tmp_path` SQLite DB fixture. **There are no HTTP-client tests** (`TestClient`, `httpx`, `requests`) and **no BigQuery mocks**.

### `reasons/metadata.py`

The `generator` string is `"ftl-reasons/<version>"` — the only place `ftl-reasons` appears in a *runtime* string (as opposed to pip-install hints). This is metadata stamping, not a route namespace.

## What's missing to actually explain the endpoint

To answer the original question, the reader needs observations we don't have:

1. **The HTTP server module** — a file with a router/decorator (`@app.get`, `@router.get`, `APIRouter`) matching `/api/packages/{pkg}/recent`.
2. **The BigQuery client layer** — a module importing `google.cloud.bigquery`, defining a `Client`, a dataset, a table, and a query like `SELECT ... FROM ... ORDER BY published_at DESC LIMIT N`.
3. **The package data model** — schema for the `packages` table/collection (`name`, `version`, `published_at`, `release_notes`, `sha256`, etc.).
4. **The response contract** — what the JSON blob looks like (list of releases? single latest? pagination cursor?).
5. **Auth/read-only enforcement** — anything that makes it "read-only" (dependency on a read-only credential, `SELECT`-only IAM, a `ReadOnlyClient` wrapper).

Without those, everything below is context, not an explanation.

## Topics to Explore

- [general] `locate-http-router` — Run a repo-wide search for `APIRouter`, `@app.get`, `@app.route`, `FastAPI(`, `Flask(`; the `/api/packages/...` route must be registered somewhere and the observations do not contain it.
- [general] `locate-bigquery-client` — Search for `google.cloud.bigquery`, `bigquery.Client`, `QueryJobConfig`, and `from google.cloud import`; the observations show zero matches, but the endpoint cannot exist without one.
- [general] `locate-packages-dataset-schema` — Find dbt models, SQL files, or `.sqlx` files defining the BigQuery table the endpoint reads (`packages` / `releases` / `package_versions`), to learn the columns being sorted/filtered.
- [file] `reasons/api.py` — Even though it's SQLite, it defines the domain vocabulary (`Network`, `Node`, `Justification`, `metadata.build_meta`) and the `_with_network` caching pattern that any HTTP wrapper around a store would likely mirror.
- [file] `reasons/metadata.py` — Shows how `ftl-reasons/<version>` is produced and stamped into exports; the `/api/packages/ftl-reasons/recent` route name likely echoes this same `ftl-reasons` identity.

## Beliefs

- `reasons-api-uses-sqlite-not-bigquery` — `reasons/api.py` imports `sqlite3` and `Storage`, defines `DEFAULT_DB = "reasons.db"`, and contains no `google.cloud.bigquery` import; it is not the BigQuery endpoint wrapper.
- `reasons-lib-api-reexports-reasons-api` — `reasons_lib/api.py` is a single `from reasons.api import *` shim, so both import paths resolve to the same SQLite-backed functions.
- `no-api-packages-route-in-observed-tree` — A repo-wide search for `/api/packages` returned zero matches, so the described route is not defined in any observed file.
- `no-bigquery-references-in-observed-tree` — A search for `bigquery|BigQuery|google\.cloud` returned zero matches; the BigQuery integration described by the endpoint is absent from the observations.
- `ftl-reasons-matches-are-package-identity-references` — All 23 `ftl-reasons` matches are pip-install hints (`reasons/cluster.py`, `reasons/llm.py`, `reasons/mcp_server.py`) or the generator/version string built in `reasons/metadata.py`, not route paths.
