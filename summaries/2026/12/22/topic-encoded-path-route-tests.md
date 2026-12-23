---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: Exercise the actual server with paths like `/foo%2Fbar` and `/foo%20bar` to observe route matching and decoded parameter values.

# Exercising `/foo%2Fbar` and `/foo%20bar` Against "The Server" — Verdict First

**The exercise as stated cannot be run against this codebase as observed: there is no HTTP server to exercise.** The observations show a pure in-process Python library, not a web service. Below I walk through the evidence, what's missing, what the exercise *would* demonstrate once a server is found or written, and where it would bite this particular API.

## 1. The evidence: no HTTP layer exists in the observed material

Four independent probes came back completely empty:

| Probe | Pattern searched | Result |
|---|---|---|
| `identify_web_framework` | `FastAPI\|Flask\|aiohttp\|uvicorn\|Starlette\|Bottle\|app\.run\|@app\.` | 0 matches |
| `find_url_decoding_logic` | `unquote\|quote(\|percent\|%2F\|path_params\|raw_path\|request\.path\|url_path` | 0 matches |
| `find_server_startup_command` | `serve\|runserver\|host\|port` | 0 matches |
| Route definitions | (manual scan of read files) | none |

The zero hit on `port` is itself telling — that string is nearly unavoidable in any real server module. Either the search scope was narrower than the whole repo, or the repo genuinely has no web layer. Either way, the observations are **insufficient** to identify "the actual server."

The files that *were* read confirm the library character:

- **`reasons/api.py`, lines 0–8 (module docstring):** *"Functional Python API for the Reason Maintenance System... standalone functions that any Python caller can use (CLI, LangGraph tools, scripts) without dealing with Storage lifecycle or argparse. Each function opens the database, operates, saves, and closes. All functions return dicts suitable for JSON serialization."*
- Every observed function follows the same shape — `def f(..., db_path=DEFAULT_DB, pg_conninfo=None, domain_id=None) -> dict` — e.g. `init_db` (~line 196), `ensure_namespace` (~line 219), `list_namespaces` (~line 243). No `Request`/`Response` objects, no route decorators, no socket binding, no `unquote` anywhere.
- **`reasons_lib/api.py`** is a 3-line backward-compat shim: `from reasons.api import *`. It adds no behavior.
- **`tests/test_api.py`** (first 250 of 2,441 lines) exercises the API via direct in-process calls — `api.add_node("a", "Premise A", db_path=db_path)`, `api.show_node("a", ...)` in `TestShowNode`. No `TestClient`, no `requests`, no localhost URLs. The `db_path` fixture builds a temp SQLite file via `tmp_path`.

So there is literally nothing listening on a port to receive `/foo%2Fbar`.

## 2. What's missing to perform the exercise

1. A framework dependency or hand-rolled `http.server` — zero grep hits.
2. Route declarations mapping paths to handlers over these functions — none observed.
3. Any percent-decoding or raw-path handling — zero hits, so even *custom* decoding logic is absent.
4. A startup command binding host/port — zero hits.

Before concluding no server exists at all, check the **~6,450 unread lines of `reasons/api.py`** (observations cover only lines 0–249 of 6,704), the rest of `tests/test_api.py`, **`reasons/pubsub.py`** (imported at `reasons/api.py` ~line 22; its `has_subscribers`/`publish` API could plausibly back a WebSocket/SSE layer), any CLI module (the docstring names "CLI" as a caller — a `serve` subcommand could live there), and packaging metadata for a web dependency or console script.

## 3. What the exercise is designed to teach (once a target exists)

`%2F` is the percent-encoding of `/`; `%20` of a space. Sending both probes a server reveals **when decoding happens relative to route matching**, and **what the captured parameter contains**:

- **`%20` is the easy case.** A space doesn't alter segment structure. Under virtually every Python stack the parameter arrives *decoded*: a route `/{x}` matching `/foo%20bar` yields `x == "foo bar"`, not `"foo%20bar"`. The test confirms decoding happens before the handler sees the value.
- **`%2F` is the hard case.** Mainstream stacks decode *before* matching (Werkzeug matches against decoded `PATH_INFO`; uvicorn computes `scope["path"] = unquote(raw_path)` for Starlette/FastAPI). So `/foo%2Fbar` becomes indistinguishable from `/foo/bar` at routing time — two segments. A single-segment route `/{x}` will 404 (or a route `/foo/{x}` matches with `x == "bar"`); the value `"foo/bar"` is only capturable via an explicit multi-segment converter (`<path:x>` in Flask, `{x:path}` in FastAPI/Starlette) or by reading `raw_path`. This is general framework knowledge, not observed code — but the zero-hit grep confirms this codebase never touches any of it.

Run the probes with `curl --path-as-is` (to prevent client-side normalization) and record three things per request: status code, which route matched, and whether the parameter arrived encoded or decoded.

## 4. Where this would bite this codebase specifically

If someone wraps `reasons/api.py` in HTTP (the docstring's design makes that a thin routing + `json.dumps` layer), the data model tells you exactly where the edge cases land:

- **Node IDs are the natural path parameter.** `ensure_namespace` (~line 219) builds IDs as `f"{namespace}:active"`, and `_resolve_namespace` (~line 104) prefixes `namespace:` only when the ID lacks a colon. Colons are legal within a single URL segment, so these IDs route fine — but any ID containing `/` or a space becomes unreachable through a default `/nodes/{node_id}` route. Query parameters (`?node_id=foo/bar`) sidestep segment-splitting entirely.
- **Sources look like file paths.** `TestShowNode.test_show` creates a node with `source="repo:file.py"` — a `repo:src/lib/main.py` value contains slashes. Endpoints putting sources or path filters in the URL *path* would make encoded slashes load-bearing.
- **All decoding would live in the missing layer.** Since every `reasons/api.py` function already returns JSON-ready dicts (docstring, line 6), the entire `%2F`/`%20` behavior would be defined by whichever framework gets bolted on — nothing in the current code constrains it.

## Topics to Explore

- [file] `pyproject.toml` — Check declared dependencies and `[project.scripts]` for fastapi/flask/uvicorn/aiohttp or a `serve`-style entry point; the zero-match framework grep means any HTTP layer must be declared outside the files observed.
- [file] `reasons/pubsub.py` — Imported at `reasons/api.py` (~line 22) and invoked from `_with_network.__exit__` via `pubsub.publish(pubsub.compute_changes(...))`; determine whether subscribers are in-process callbacks or network clients, which would imply a server component elsewhere.
- [file] `reasons/api.py` — Only lines 0–249 of 6,704 were read; scan the remaining ~6,450 lines (and the unread bulk of `tests/test_api.py`) for route decorators, `TestClient` usage, or server startup the greps may have missed due to narrow scope.
- [general] `cli-serve-subcommand` — The docstring names CLI and LangGraph tools as the primary callers; locate the CLI module and check whether it exposes an HTTP server mode wrapping these functions.
- [general] `percent-decoding-order` — Learn exactly where uvicorn/Starlette and Werkzeug decode `%2F` relative to route matching (`scope["path"]` vs `scope["raw_path"]`, `PATH_INFO` vs the raw request target) so you can predict the exercise's outcome for whichever framework the server turns out to use.

## Beliefs

- `reasons-api-has-no-http-surface` — `reasons/api.py` (lines 0–249 observed) exposes only in-process functions taking `db_path`/`pg_conninfo` and returning dicts; no request/response objects, route decorators, or percent-decoding logic exist anywhere the probes covered.
- `ensure-namespace-produces-colon-delimited-ids` — `ensure_namespace` (~line 219) creates node ID `f"{namespace}:active"`, and `_resolve_namespace` (~line 104) prefixes `namespace:` only when the ID lacks a colon, so namespaced IDs fit in a single URL path segment without `%2F` encoding.
- `with-network-implements-load-operate-save` — Every write path flows through `_with_network` (~line 115): load the Network (or reuse `_network_cache` keyed by `(db_path, mtime)`), save on clean exit, then `pubsub.publish(pubsub.compute_changes(...))` when `pubsub.has_subscribers(db_path)` is true.
- `api-functions-produce-json-serializable-dicts` — Per the module docstring (lines 0–8), all `reasons/api.py` functions return dicts suitable for JSON serialization, so a future HTTP adapter needs only routing, not result transformation.
- `pg-conninfo-enables-postgres-dispatch` — Functions like `init_db` (~line 196) dispatch to `_pg_dispatch` (~line 189), which opens a `PgApi` connection, only when `pg_conninfo` is truthy; otherwise the SQLite `Storage` path runs.
