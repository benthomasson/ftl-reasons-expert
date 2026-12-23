---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: Search deployment configs and entrypoints for an ASGI/WSGI app not covered by the current grep patterns.

# Searching for a Hidden ASGI/WSGI App: Why the Greps Came Up Empty

## Short answer

Both greps returned zero matches because **this repo contains no first-party ASGI/WSGI app** — but "zero matches" is not the same as "nothing to find." The greps structurally cannot see the two things that come closest to a web deployment here: the MCP server entrypoint (whose HTTP capability comes from *transitive* dependencies) and the external `agentic-mind-service` (whose server lives in another repo). There's also a real observability gap: we never listed the `reasons/` directory or looked for config files by *name*.

## Evidence there's no in-repo web app

- **`pyproject.toml` line ~11: `dependencies = []`.** Zero required runtime dependencies. No web framework can be imported unconditionally anywhere in this package, so no module can be a WSGI/ASGI callable by default.
- **The only entrypoints are CLI-shaped** (`pyproject.toml` lines ~25–27): `reasons = "reasons.cli:main"` and `reasons-mcp = "reasons.mcp_server:main"`. Neither is an `app`-style callable a runner like gunicorn could target.
- **`reasons/api.py` (lines 0–6) explicitly positions itself** as a "functional Python API … for CLI, LangGraph tools, scripts" — an embedded library API, not HTTP handlers. The `api` *extra* (line ~19) is `langchain-anthropic`, i.e. an LLM **client**, not a server — the name would mislead a config-only scan.
- **`reasons/mind_service.py` is a urllib HTTP *client*** (lines 2–5: only `json`, `os`, `urllib`). The actual HTTP app — `agentic-mind-service` — is out-of-repo.
- **`.github/workflows/` contains only `tests.yml`** — no deploy pipeline observed (though we haven't read its contents).

## What the greps structurally miss

**1. The MCP entrypoint is a grep-invisible ASGI host.** `reasons-mcp` (`pyproject.toml` line ~27) targets `reasons.mcp_server:main`. The `mcp` extra (line ~18, `mcp>=1.0`) transitively installs Starlette and uvicorn — the MCP SDK's SSE and streamable-HTTP transports are built on them, and FastMCP-style `run(transport=...)` invokes uvicorn internally. So installing `reasons[mcp]` gives you a fully capable ASGI stack where **no framework name ever appears in this repo's source**. Your patterns (`Starlette`, `uvicorn`, `ASGI`) search this repo's text, not site-packages. Whether `reasons-mcp` actually serves HTTP (vs. stdio-only) depends entirely on `reasons/mcp_server.py` — **which was never read**. This is the single most important missing observation.

**2. The real HTTP app is external.** `mind_service.py` reveals the contract of the external service: `GET /api/agents/{agent_id}/export` (`fetch_export`, line ~37), `POST /api/agents/{agent_id}/beliefs` (`push_belief`, line ~64), Bearer auth, config via `MIND_SERVICE_URL` / `MIND_AGENT_ID` / `MIND_API_KEY` (`_resolve_config`, lines ~13–15). If the task is "find the ASGI/WSGI app," it's that service — in a different repo.

**3. Deployment configs aren't found by content-grepping framework tokens.** A `Procfile` reading `web: uv run reasons-mcp`, a `Dockerfile` with `CMD ["reasons-mcp"]`, `fly.toml`, `render.yaml`, systemd units, or `uwsgi.ini` would match neither pattern. No root directory listing was taken, so we simply don't know whether such files exist.

**4. Pattern coverage gaps**, even for in-repo code: the patterns are case-sensitive (miss lowercase `starlette` in docs), and miss other frameworks/runners (`tornado|sanic|quart|falcon|bottle|litestar|uwsgi|cheroot|gevent|granian`), framework idioms (`@app.get`, `APIRouter`, `app.run(`, `app.mount`), binding tokens (`0.0.0.0`, `port=`, `listen`, `bind`), and MCP transport keywords (`stdio`, `sse`, `streamable`, `SseServerTransport`, `serve_http`).

## Latent serving plumbing that IS in-repo

`reasons/api.py` contains infrastructure that only makes sense in a **resident process**:

- `from . import pubsub` (line ~22), with `pubsub.has_subscribers(db_path)` checked in `_with_network._Ctx.__enter__` (~line 137) and `pubsub.compute_changes(...)` / `pubsub.publish(events, db_path)` fired in `__exit__` (~lines 153–156) — an event bus a web layer (e.g., SSE endpoints) could subscribe to.
- `_network_cache` keyed by db-file mtime (~line 32) — a long-lived-process cache, not a CLI pattern.
- `_pg_dispatch` (~line 182) lazily importing `reasons.pg.PgApi` — a PostgreSQL backend, i.e., a second non-HTTP backend path.

None of these are servers, but they tell you *where* a server would plug in: the known resident host in this repo is the MCP server.

## Observations that would settle this

Reading `reasons/mcp_server.py` (transports used), listing `reasons/` and the repo root (config files, undocumented modules — CLAUDE.md's structure omits at least `pubsub.py`, `metadata.py`, `pg.py`, `mcp_server.py`, `mind_service.py`, so it's a stale map), `README.md`, and `.github/workflows/tests.yml`.

## Topics to Explore

- [file] `reasons/mcp_server.py` — The only non-CLI entrypoint (`reasons-mcp` script); determines whether this repo serves MCP over stdio only or over HTTP, which would make it a de facto Starlette/uvicorn ASGI app via transitive `mcp` dependencies.
- [file] `reasons/pg.py` — `PgApi`, reached via `_pg_dispatch` in `reasons/api.py:~182`; check whether it's a thin storage backend or part of a shared-server architecture.
- [file] `reasons/pubsub.py` — The event bus behind `pubsub.publish` in `reasons/api.py:~156`; determines whether subscribers are in-process callbacks or something a network layer could attach to.
- [general] `deployment-config-filenames` — Filename-based search for `Procfile`, `Dockerfile*`, `docker-compose*`, `fly.toml`, `render.yaml`, `*.service`, `uwsgi.ini`, `gunicorn*.py` — content greps for framework tokens cannot find these.
- [file] `.github/workflows/tests.yml` — The only workflow; verify it's CI-only and contains no deploy/publish jobs that would reveal a hosting target.

## Beliefs

- `package-has-zero-runtime-dependencies` — `pyproject.toml` declares `dependencies = []`, so no web framework can be a required dependency; any serving capability exists only through optional extras.
- `mcp-extra-enables-asgi-serving` — Installing the `mcp` extra (`mcp>=1.0`) transitively provides Starlette and uvicorn, so `reasons-mcp` can host an ASGI app even though no framework name appears anywhere in this repo's source.
- `entrypoints-are-cli-and-mcp-only` — `[project.scripts]` defines exactly two entrypoints: `reasons` → `reasons.cli:main` and `reasons-mcp` → `reasons.mcp_server:main`; there is no WSGI/ASGI callable entrypoint.
- `mind-service-client-externalizes-server` — `reasons/mind_service.py` is a urllib HTTP client for an external `agentic-mind-service` (Bearer-auth REST: `GET /api/agents/{id}/export`, `POST /api/agents/{id}/beliefs`), so the ASGI/WSGI app for this data lives outside this repo.
- `claude-md-structure-omits-modules` — CLAUDE.md's project-structure listing omits at least `pubsub.py`, `metadata.py`, `pg.py`, `mcp_server.py`, and `mind_service.py`, all of which demonstrably exist per `reasons/api.py` imports and `pyproject.toml` scripts.
