---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: Locate the service that serves `/api/agents/{agent_id}/...`; its WSGI-vs-ASGI identity is the deciding factor for `%2F` behavior and is not present in these observations.

# Locating the Service Behind `/api/agents/{agent_id}/...`

## The short version

The endpoints are real, but **everything the observations found about them is client-side**. `reasons/mind_service.py` *constructs and calls* these URLs against some external base URL; the codebase under examination never *serves* them. Every probe for a web framework or server came back empty, so the WSGI-vs-ASGI question — the fact that would decide `%2F` behavior — is unanswerable from this repo alone.

## The evidence

**1. All six `api/agents` matches are outbound URL construction, not route registration.**

- `reasons/mind_service.py:33-34` — docstring `"GET /api/agents/{agent_id}/export — download full network JSON"`, followed by `endpoint = f"{url}/api/agents/{agent_id}/export"`.
- `reasons/mind_service.py:55-56` — `"POST /api/agents/{agent_id}/beliefs — push one belief"`, with `endpoint = f"{url}/api/agents/{agent_id}/beliefs"`.
- `tests/test_mind_service.py:84` and `:122` assert `req.full_url == "http://localhost/api/agents/agent-1/export|beliefs"`.

The `f"{url}/..."` pattern and tests asserting on a request object's `.full_url` (an `urllib.request.Request` attribute) is the signature of an HTTP **client**. There is no `@app.route(...)` / `@router.get(...)` anywhere for these paths — if the server lived in this repo, route registrations would have matched the same grep.

**2. Nothing in this package can serve HTTP at all.**

- The repo-wide grep for `Flask|FastAPI|Starlette|Quart|uvicorn|gunicorn|hypercorn|waitress|ASGI|WSGI` returned **zero matches**.
- `pyproject.toml` declares `dependencies = []`, and no optional extra contains a web framework — the extras are pytest, psycopg, sentence-transformers/sklearn, MCP, and LLM client packages.
- The only entry points are `reasons = "reasons.cli:main"` and `reasons-mcp = "reasons.mcp_server:main"`. The MCP server speaks the MCP protocol, not a REST surface at `/api/agents/...`.
- The docs grep for `uvicorn|gunicorn|flask run|serve` also returned zero matches — there aren't even run instructions.

**3. `reasons/api.py` is a name-level red herring.** Its docstring calls it a *"Functional Python API... Each function opens the database, operates, saves, and closes."* It's ~6,700 lines of functions operating directly on SQLite via `Storage`/`Network` — a library API, not an HTTP service. `reasons_lib/api.py` and `reasons_lib/mind_service.py` are 3-line back-compat shims re-exporting from `reasons`, so nothing is hidden there either.

**Conclusion:** `ftl-reasons` is a *consumer* of a separately deployed "mind service." The tests pin the default base URL to `http://localhost` and mock the HTTP layer entirely (asserting on the request object, never opening a socket), so even the test suite reveals nothing about the serving stack.

## Why WSGI-vs-ASGI decides `%2F` behavior

If `agent_id` contains a slash and is percent-encoded (`agent%2F1`), what the router sees depends entirely on the serving stack:

- **WSGI** (e.g., Flask under gunicorn/uWSGI/waitress): the application receives only `PATH_INFO`, which the server has already percent-decoded. Whether `%2F` survives that decoding is server-specific (and has even varied across server versions); once it's decoded to a literal `/`, the router sees `/api/agents/agent/1/export` — three segments where the route expects one — and the information that it was *encoded* is lost before routing. The route 404s unless the converter is slash-matching (Werkzeug's `<path:agent_id>`).
- **ASGI** (e.g., FastAPI/Starlette under uvicorn/hypercorn): the app receives the decoded `scope["path"]` *plus* the optional raw bytes in `scope["raw_path"]`, so frameworks have a standards-defined way to distinguish an encoded slash from a real one. Whether they route on it depends on the framework/version.

So predicting slash-bearing agent IDs requires knowing (a) the framework's router semantics and (b) the server's decoding behavior — i.e., precisely the WSGI-vs-ASGI identity that is absent here.

**One client-side caveat:** the current client never produces `%2F` at all. `reasons/mind_service.py:34` and `:56` interpolate `agent_id` with **no** `urllib.parse.quote`, so a `/` in an ID becomes a literal path separator and simply targets the wrong route. The `%2F` question becomes live the moment someone "fixes" the client to quote IDs — at which point the server's stack becomes the deciding factor. Note also that this library's own IDs are namespaced with `:` rather than `/` (see `_resolve_namespace` in `reasons/api.py`), so whether slash-bearing agent IDs are even in scope depends on the external service's ID scheme.

## What's missing

- The **server-side codebase or deployment artifacts** for the mind service (another repo, Dockerfile, compose file, k8s spec, or reverse-proxy config — none were searched).
- The **full body of `reasons/mind_service.py`** — only lines 33–56 were surfaced by grep. How the base `url` is configured (parameter default vs. env var), which HTTP client and auth are used, are all unknown.
- The **agent-ID charset contract** of the external service.

## Topics to Explore

- [file] `reasons/mind_service.py` — Read the full file to learn how the base `url` is supplied (env var vs. parameter default `http://localhost`), which HTTP client is used, and whether `agent_id` is ever percent-encoded; the grep only surfaced lines 33–56.
- [general] `mind-service-deployment` — Find the separate repo or deployment spec (Dockerfile, docker-compose, k8s manifests, nginx config) that actually serves `/api/agents/...`; that is where the WSGI/ASGI question gets answered.
- [general] `wsgi-vs-asgi-path-decoding` — Study how WSGI's pre-decoded `PATH_INFO` versus ASGI's `scope["path"]`/`scope["raw_path"]` affect `%2F` survival into path parameters, per server (gunicorn, uWSGI, waitress, uvicorn) and router (Werkzeug vs. Starlette).
- [file] `tests/test_mind_service.py` — Inspect how the HTTP layer is faked around lines 84 and 122 to confirm which symbol is patched; this proves the suite never exercises a real server and reveals the default base URL.
- [general] `agent-id-charset` — Determine the allowed characters in agent IDs at the external service; if IDs can contain `/`, the client at `reasons/mind_service.py:34,56` needs quoting and the server needs slash-tolerant routing (e.g., `<path:agent_id>` or `:path` converters).

## Beliefs

- `mind-service-is-http-client-not-server` — `reasons/mind_service.py:34` and `:56` build outbound request URLs of the form `f"{url}/api/agents/{agent_id}/..."`; this repo defines no route handlers for those paths.
- `repo-declares-no-web-framework` — `pyproject.toml` has `dependencies = []` with no web framework among any optional extra, and the repo-wide grep for Flask/FastAPI/Starlette/uvicorn/gunicorn/WSGI/ASGI returned zero matches.
- `reasons-api-is-library-not-http-api` — `reasons/api.py` implements a functional Python API over SQLite where each function opens the database, operates, saves, and closes; it cannot serve HTTP endpoints.
- `client-omits-percent-encoding` — `agent_id` is interpolated into endpoint URLs without `urllib.parse.quote`, so a `/` in an agent_id is sent as a literal path separator rather than `%2F`.
- `tests-never-exercise-a-real-server` — `tests/test_mind_service.py:84` and `:122` assert on a mocked request object's `full_url` against `http://localhost`, so the test suite reveals nothing about the serving stack's WSGI/ASGI identity.
