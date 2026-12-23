---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: Search the repository for ASGI/WSGI app definitions, `uvicorn`, `gunicorn`, `add_route`, `router`, or framework-specific route declarations.

# Search Result: There Is No Web Layer in This Repo

**Bottom line:** This repository contains **no ASGI/WSGI application object, no `uvicorn`/`gunicorn`/`hypercorn`/`daphne` usage, no `add_route`/`APIRouter`/`mount()` calls, and no HTTP route declarations anywhere.** The only "server" is an MCP tool server that runs over **stdio** (`reasons/mcp_server.py`), and the only HTTP code is a **client** (`reasons/mind_service.py`). The word `api` in `reasons/api.py` means *Python function library*, not HTTP interface.

(Line numbers below are 1-based approximations derived from the retrieved content, since the observations only report `start_line: 0`.)

## ⚠️ First, a data-quality caveat about the zero-match results

Both automated pattern searches returned `total_count: 0`, but that result is provably wrong as a literal content scan. The retrieved contents of `reasons/mcp_server.py` contain, verbatim:

- `from mcp.server.fastmcp import FastMCP` (~line 16, inside the `try/except` import guard, lines ~15–21)
- `mcp = FastMCP("reasons")` (~line 24)
- Thirteen-plus `@mcp.tool()` decorators starting after the `# --- Tier 1: Core ---` comment (~line 56)

`FastMCP`, `fastmcp`, and `@mcp\.` were all in the searched patterns, so a correct scan would have flagged this file. The zero counts are a tooling artifact (stale index or excluded path). **However, the file contents still support the same conclusion** — FastMCP isn't a web framework, so the "no web layer" verdict stands. Just don't cite the grep counts as evidence; cite the files.

## What each "suspicious" candidate actually is

| Candidate | Location | Verdict |
|---|---|---|
| Web framework / server | `pyproject.toml` | **None.** Base `dependencies = []` (line 12). None of the ten optional extras (lines 14–24) pulls a web framework or server. Note the `api` extra (line 20) is `langchain-anthropic` — "API" meaning *LLM provider* APIs, a second naming trap. |
| Entry points | `pyproject.toml` `[project.scripts]` (lines 26–28) | Two console scripts, both non-HTTP: `reasons = "reasons.cli:main"` and `reasons-mcp = "reasons.mcp_server:main"`. |
| "The API" | `reasons/api.py` (6,704 lines) | **A Python library, not a server.** Its docstring: *"standalone functions that any Python caller can use (CLI, LangGraph tools, scripts)... Each function opens the database, operates, saves, and closes. All functions return dicts suitable for JSON serialization."* Its visible imports are stdlib + internal modules only (`Justification`, `pubsub`, `metadata`, `network`, `storage`). |
| Compat shim | `reasons_lib/api.py` (3 lines) | `from reasons.api import *` — re-export, nothing else. |
| The only server | `reasons/mcp_server.py` (600 lines) | **MCP over stdio.** See below. |
| The only HTTP code | `reasons/mind_service.py` (82 lines) | **Client only.** See below. |

## `reasons/mcp_server.py`: a server, but not a *web* server

`mcp.server.fastmcp.FastMCP` comes from the `mcp` package (the Model Context Protocol SDK — the `mcp` extra at `pyproject.toml` line 19). It is a **tool registry**, not an HTTP framework:

- Its "routes" are `@mcp.tool()` registrations — plain functions exposed to MCP clients (Claude Code etc.), not URL endpoints. The first 300 lines show 13 tools: `search`, `show`, `explain`, `list_beliefs`, `add`, `retract`, `assert_belief`, `what_if`, `add_justification`, `nogood`, `trace`, `compact`, and `propose_update`, organized into "Tier 1: Core", "Tier 2: Reasoning", and "Tier 3: Proposals".
- Per the module docstring (line 1), it runs **over stdio**: the `reasons-mcp` command is launched as a *subprocess* by an MCP client (`claude mcp add reasons -- reasons-mcp`). There is no port binding, no middleware, no request/response pipeline.
- Every tool is a thin wrapper: it resolves the DB path via `_get_db()` (~line 45; which uses `REASONS_DB` or walks up from cwd via `_find_db()`, ~line 29) and delegates to a `reasons.api` function, JSON-serializing the result.
- The import guard (lines ~15–21) raises a helpful `ImportError` pointing at `pip install 'ftl-reasons[mcp]'` — the only coupling between the server and the packaging extras.

## `reasons/mind_service.py`: HTTP endpoints that belong to someone else

This module uses stdlib `urllib.request` (not even an HTTP *library*, let alone a framework) to talk to an **external** service, "agentic-mind-service":

- `fetch_export()` (~line 32): `GET {MIND_SERVICE_URL}/api/agents/{agent_id}/export`
- `push_belief()` (~line 51): `POST {MIND_SERVICE_URL}/api/agents/{agent_id}/beliefs`

Those `/api/...` path strings are *remote* endpoints of another system, configured via `MIND_SERVICE_URL`/`MIND_AGENT_ID`/`MIND_API_KEY` — not routes defined here. This is exactly the kind of string that fools naive "find the routes" greps.

## Corroborating evidence

- `CLAUDE.md`'s project tree lists modules (`network`, `api`, `storage`, `cli`, import/export, `check_stale`, `merkle`, `compact`) — no `server.py`, `app.py`, `web/`, or `routes/`. All documented commands are `uv run reasons ...` CLI invocations.
- `reasons/api.py`'s `_with_network` context manager implements a load/operate/save/close cycle per call (with an mtime-keyed `_network_cache` and in-process `pubsub` change events). That's a batch-call model, structurally incompatible with a long-lived request-handler design — further confirming nothing here was built to be served.

## What the observations don't prove

1. **The tail of `reasons/mcp_server.py` (lines ~300–600) was not retrieved.** That's where `main()` — the `reasons-mcp` entry point — presumably calls `mcp.run()`. The docstring says stdio, but modern FastMCP *can* serve SSE/streamable-HTTP; read `main()` before asserting "never binds a port" in a design doc.
2. **Only 300 of 6,704 lines of `reasons/api.py`** were retrieved — though a 6.7k-line module with route registrations at the bottom is implausible given its docstring and the CLI-oriented test suite.
3. **Deployment configs** (Dockerfile, Procfile, compose, CI) weren't searched — the places `uvicorn`/`gunicorn` commands would actually hide if they existed.

If your underlying task was "find the web app to deploy or modify" — there isn't one. If it was "expose this system over HTTP," the intended seams are (a) the MCP server, or (b) a thin FastAPI/Flask layer over `reasons/api.py`, which is already JSON-dict-shaped and is exactly what the MCP tools wrap.

## Topics to Explore

- [function] `reasons/mcp_server.py:main` — The `reasons-mcp` entry point lives in the unretrieved tail (lines ~300–600); reading it confirms the transport (stdio vs. SSE/streamable-HTTP) and how the FastMCP instance is actually run.
- [file] `reasons/api.py` — The 6,704-line functional core that every interface (CLI, MCP tools, LangGraph) wraps; the natural seam if you ever need to add an HTTP layer.
- [file] `reasons/mind_service.py` — The repo's only HTTP code: a stdlib urllib client for the external agentic-mind-service, defining the sync contract (GET export, POST belief, Bearer auth).
- [general] `mcp-transports` — FastMCP supports stdio and streamable-HTTP/SSE transports; understanding when MCP servers get mounted inside ASGI apps explains why framework-detection searches sometimes hit MCP code.
- [general] `grep-reproduction` — Re-run the framework search manually (e.g., `rg -n "FastMCP|@mcp\.|uvicorn|gunicorn"`) to confirm the zero-match report was a stale-index/excluded-path artifact rather than a real absence.

## Beliefs

- `repo-contains-no-web-server` — No ASGI/WSGI app object, no uvicorn/gunicorn configuration, and no HTTP route declarations exist anywhere in the repository; pyproject.toml declares no web-framework dependency in the base or any optional extra.
- `mcp-server-runs-over-stdio` — reasons/mcp_server.py exposes its tools via FastMCP over stdio, launched as a subprocess by MCP clients (e.g., `claude mcp add reasons -- reasons-mcp`), rather than binding a network port.
- `mcp-tools-wrap-functional-api` — Every `@mcp.tool()` function in reasons/mcp_server.py is a thin wrapper that calls a `reasons.api` function with `db_path=_get_db()` and JSON-serializes the returned dict.
- `reasons-mcp-requires-mcp-extra` — Importing reasons/mcp_server.py raises ImportError at module load unless the optional `mcp` extra (`mcp>=1.0`, pyproject.toml line 19) is installed; the base package has zero dependencies.
- `mind-service-is-client-only` — reasons/mind_service.py uses stdlib urllib to call the external agentic-mind-service; the `/api/agents/{agent_id}/...` endpoints it references are remote routes, not declarations in this repo.
