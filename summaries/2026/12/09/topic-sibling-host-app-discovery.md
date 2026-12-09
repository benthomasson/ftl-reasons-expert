---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: Search outside the snapshot (parent directories, `infra/`, `deploy/`, `helm/`, nginx configs, `Procfile`, and any import of `reasons.api` outside `reasons/` and `tests/`) to identify the actual FastAPI/Flask app.

## What the observations actually show

The task was to search **outside the snapshot** — parent directories, `infra/`, `deploy/`, `helm/`, nginx configs, `Procfile`, and every import of `reasons.api` outside `reasons/` and `tests/` — to locate the real FastAPI/Flask app. The gathered evidence points the other way: **there is no FastAPI/Flask app in this repository.** This is a CLI + library package plus an MCP server, not a web service.

### 1. Framework definition search returned zero

`find_web_framework_app_definitions` matched `(FastAPI|Flask|APIRouter|create_app|app\s*=\s*(FastAPI|Flask))` and returned **0 matches**. If any of `reasons/`, `reasons_lib/`, `tests/`, or the top-level files declared an app, this would have caught it.

### 2. Runtime entrypoint search returned zero

`find_runtime_entrypoint_references` matched `(uvicorn|gunicorn|flask run|fastapi run|app:app|ASGI|WSGI)` and also returned **0 matches**. There is no server invocation surface anywhere in the searched scope — no ASGI/WSGI shim, no `app:app` string, no `uvicorn.run(...)`.

### 3. `pyproject.toml` declares only CLI and MCP entrypoints

`pyproject.toml` (`[project.scripts]`) declares exactly two entry points:

```toml
reasons      = "reasons.cli:main"
reasons-mcp  = "reasons.mcp_server:main"
```

No `server = "uvicorn ..."`, no `app = "reasons.app:app"`. The optional dependency groups (`pg`, `cluster`, `mcp`, `api`, `vertex`, `langfuse`, `openai`, `llm`) add **client-side** libraries (`langchain-anthropic`, `langchain-google-vertexai`, `openai`, `mcp`, `psycopg`) — not web frameworks.

### 4. `reasons/api.py` is a functional library API, not an HTTP app

`reasons/api.py` (6,702 lines) is superficially app-like because of its module name, but its own docstring (lines 1–7) is explicit:

> "Functional Python API for the Reason Maintenance System. This module provides standalone functions that any Python caller can use (CLI, LangGraph tools, scripts) without dealing with Storage lifecycle or argparse. Each function opens the database, operates, saves, and closes."

The functions visible in the first 250 lines confirm this:

- `_with_network(db_path, write=False)` (line ~130) — a context-manager-style helper wrapping `Storage.load()` / `Storage.save()`, with a per-path mtime cache `_network_cache`.
- `init_db(...)`, `ensure_namespace(...)`, `list_namespaces(...)` — plain Python functions that return dicts, not decorators or route handlers.
- `_pg_dispatch(pg_conninfo, domain_id, method_name, **kwargs)` (line ~212) — dispatches to a `PgApi` backend; this is a data-layer abstraction, not HTTP.
- `clear_network_cache(...)` — in-memory cache control.

None of these are `@app.get`-style handlers. The file is the *library* surface consumed by `reasons/cli.py` and `reasons/mcp_server.py`.

### 5. The only cross-package import of `reasons.api` is a shim

`find_reasons_api_imports` found 24 hits, all inside `reasons/` or `tests/`, plus `reasons_lib/api.py`. The only non-test, non-`reasons/` import is:

```python
# reasons_lib/api.py (3 lines total)
"""Backwards-compatibility shim — use ``from reasons.api`` instead."""
from reasons.api import *  # noqa: F401,F403
```

So `reasons_lib` is not an app — it's a deprecated re-export. Inside `reasons/`, the only consumers are `reasons/pg.py:943` (`_STOP_WORDS`) and `reasons/pg.py:1324` (`_TOPIC_STOP_WORDS`) — internal constants shared with the PostgreSQL backend. There is **no external consumer** in the snapshot that could be a web front-end.

### 6. Parent-directory listing shows no deployment directories

`inspect_parent_directories` on `..` returns 26 entries: `../repo/`, `../workspace/`, and `../generate_stories.py`. There is **no `infra/`, `deploy/`, `helm/`, `Procfile`, `Dockerfile`, `nginx.conf`, or `docker-compose.yml`**. The `../workspace/` subdirectories are entirely data (`costs/`, `entries/`, `logs/`, `reviews/`, `summaries/`, `wiki/`) plus a Markdown notes file (`CLAUDE.md`, `README.md`, `beliefs.md`, `proposed-beliefs.md`) and two SQLite files (`network.json`, `reasons.db`). None of that is deployable server config.

### 7. README documents a CLI, not a server

`README.md` lists ~30 `reasons` subcommands (`init`, `add`, `retract`, `assert`, `status`, `search`, `embed`, `similar`, `export-markdown`, `check-stale`, …). The "Usage" and "Commands" sections show only a shell CLI. The one HTTP reference — `POST {url}/v1/embeddings` — is an **outbound** call to an OpenAI-compatible embeddings server (`reasons embed` / `reasons similar`), not an inbound HTTP server hosted by this package.

## Conclusion

**The "actual app" is one of two console scripts, both already declared in `pyproject.toml`:**

| Kind | Entry point | Purpose |
|---|---|---|
| CLI | `reasons.cli:main` | Primary user-facing app — argparse-driven command surface documented in `README.md` |
| MCP server | `reasons.mcp_server:main` | The only "server" in the repo — an MCP (Model Context Protocol) server, not an HTTP web server |

The functional code they drive lives in `reasons/api.py`. There is no FastAPI app, no Flask app, no `uvicorn`/`gunicorn` invocation, no ASGI/WSGI factory — and the parent-directory and top-level searches do not surface any `infra/`, `deploy/`, `helm/`, nginx configs, or `Procfile` that would hint at one hidden elsewhere.

## What's still missing / worth verifying

- The observations **only list one level of `..`**. If deeper scans of `../repo/`, `../workspace/`, or a sibling checkout were intended, their output isn't shown. A `Dockerfile` inside `../repo/` (not listed) could theoretically exist, but it wouldn't change the framework conclusion because `find_web_framework_app_definitions` would have flagged the imports.
- **Contents of `reasons/cli.py` and `reasons/mcp_server.py` aren't in the observations.** Both are referenced in `pyproject.toml`, so we know they exist, but we haven't confirmed what the `main()` functions do — only that they are the declared entry points.
- **`reasons/pg.py`** references `_STOP_WORDS` and `_TOPIC_STOP_WORDS` from `reasons.api`; the full file isn't shown, so we can't fully rule out that `PgApi` (or a sibling module) exposes something HTTP-shaped. The zero match on the framework pattern makes this very unlikely.

## Topics to Explore

- [file] `reasons/cli.py` — The `reasons = reasons.cli:main` entry point declared in `pyproject.toml`; confirms argparse-based CLI is the primary app surface referenced by the README.
- [file] `reasons/mcp_server.py` — The `reasons-mcp = reasons.mcp_server:main` entry point; the only server-like process in the repo and the correct target if you expected an "app."
- [file] `pyproject.toml` — `[project.scripts]` and the optional-dependency groups (`pg`, `mcp`, `api`, `llm`, etc.) define every runnable entry point and confirm no web framework is bundled.
- [file] `reasons/pg.py` — Imports `_STOP_WORDS` (line 943) and `_TOPIC_STOP_WORDS` (line 1324) from `reasons.api`; verify whether `PgApi` is purely a database backend or exposes any network surface.
- [general] `outbound-http-clients` — The README's `POST {url}/v1/embeddings` and the `reasons embed`/`similar` commands are outbound client calls; tracing them confirms the only HTTP the package speaks is outbound, not inbound.

## Beliefs

- `no-web-framework-present` — `find_web_framework_app_definitions` matched 0 hits for `FastAPI|Flask|APIRouter|create_app|app = FastAPI/Flask` across the searched scope.
- `no-runtime-server-references-present` — `find_runtime_entrypoint_references` matched 0 hits for `uvicorn|gunicorn|flask run|fastapi run|app:app|ASGI|WSGI`.
- `pyproject-declares-only-cli-and-mcp-scripts` — `[project.scripts]` in `pyproject.toml` contains exactly `reasons = "reasons.cli:main"` and `reasons-mcp = "reasons.mcp_server:main"`; no ASGI/WSGI app entry.
- `reasons-api-module-is-a-library-not-an-http-app` — `reasons/api.py`'s docstring and visible functions (`init_db`, `ensure_namespace`, `_with_network`, `_pg_dispatch`) are standalone Python functions wrapping `Storage` lifecycle; no route decorators or app factory.
- `reasons-lib-api-is-a-shim` — `reasons_lib/api.py` is a 3-line file whose only code is `from reasons.api import *`, re-exporting the functional library API.
- `reasons-pg-imports-stop-words-from-reasons-api` — `reasons/pg.py` lines 943 and 1324 import `_STOP_WORDS` and `_TOPIC_STOP_WORDS` from `reasons.api`, the only non-test intra-`reasons` consumption of that module.
- `rules-out-fastapi-flask` — The zero-match result for both framework and runtime patterns, combined with the `[project.scripts]` inventory, rules out any FastAPI/Flask app being shipped by this package.
