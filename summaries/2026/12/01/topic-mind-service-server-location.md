---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: The actual FastAPI/Flask app that hosts these routes is not in this snapshot; search sibling packages, deployment configs, and compose files.

# Where is the FastAPI/Flask app? It isn't in this snapshot.

## Short answer

The route-handling web app is **not** in this repository. Every signal in the observations points to this repo being a **library** that a separate host application (in a sibling package/repo, or an external deployment repo) imports and mounts routes on top of. The "API" in this codebase means *Python callable API*, not *HTTP API*.

## Evidence

### 1. No web framework is present anywhere
- `find_fastapi_usage` — pattern `FastAPI`, **0 matches**.
- `find_flask_usage` — pattern `Flask`, **0 matches**.
- `find_apirouter_usage` — pattern `APIRouter|app\s*=\s*(FastAPI|Flask)`, **0 matches**.

So there is no `app = FastAPI()`, no `APIRouter()` declaration, and no Flask blueprint instance in the snapshot. Whatever routes exist elsewhere are constructed in code that isn't here.

### 2. `pyproject.toml` confirms it's a library, with no web dependency
`pyproject.toml` (lines cited below are from the file's own numbering):
- `[project]` declares `dependencies = []` — the core install pulls in **no** runtime web framework or ASGI/WSGI server.
- The `api` optional extra is a red herring: `api = ["langchain-anthropic>=0.3"]`. That's the **Anthropic LLM API**, not a web API. Same for `vertex`, `openai`, `llm` extras.
- The only console scripts are:
  - `reasons = "reasons.cli:main"` → CLI entry point
  - `reasons-mcp = "reasons.mcp_server:main"` → MCP server entry point
  
  There is **no** `uvicorn`/`gunicorn`/`asgi` script, which is what a hosted FastAPI app would declare.
- `[tool.setuptools] packages = ["reasons", "reasons_lib"]` — only these two packages ship.

If FastAPI were added, it would have to be declared by the *host* project, not this one.

### 3. `reasons/api.py` is explicit about what "api" means
The module docstring (lines 1–6 of `reasons/api.py`, file length 6,316 lines) states:

> "This module provides standalone functions that any Python caller can use (CLI, LangGraph tools, scripts) without dealing with Storage lifecycle or argparse. Each function opens the database, operates, saves, and closes. All functions return dicts suitable for JSON serialization."

That is the design contract for a **transport-agnostic function surface**:

- **Per-call DB lifecycle** — e.g. `_get_node_tags(db_path, ...)` at `reasons/api.py` opens `sqlite3.connect(db_path)` and closes it in a `finally` block. No shared connection pool, no request-scoped session.
- **JSON-serializable returns** — every public function returns a dict, so a route handler can simply `return result`.
- **Default DB path** — `DEFAULT_DB = "reasons.db"`.
- **Module-level cache** — `_network_cache: dict[str, tuple[float, Network]] = {}` is process-global, which is fine for a single-process CLI/MCP but would need thought in a multi-worker web deployment.

A route layer would just be thin wrappers like `return api.show_node(node_id, db_path=...)`. That wrapper code is precisely what's missing.

### 4. `reasons_lib/api.py` is a re-export shim, still not HTTP
The entire file is 3 lines:

```python
from reasons.api import *  # noqa: F401,F403
```

This tells you `reasons_lib` is a thin alias package (likely for compatibility/rename), and the public function surface is still `reasons.api`. It is **not** a server app.

### 5. Deployment/compose search returned only false positives
`search_for_compose_or_deployment` (pattern `docker-compose|compose\.ya?ml|Dockerfile|uvicorn|gunicorn|deploy`) returned 9 hits, **none** of which are deployment configs:

| File | Why it matched | What it actually is |
|---|---|---|
| `.git/hooks/push-to-checkout.sample:43` | `push_to_deploy()` | Git sample hook boilerplate |
| `reasons/pg.py:4` | "multi-tenant deployment" | A docstring comment |
| `tests/test_build_wiki.py:42,106,110,114` | node IDs like `deploy-ci-pipeline`, `deploy-prod` | Fixture data |
| `tests/test_derive.py:786,794` | node ID `safe-to-deploy` | Fixture data |
| `tests/test_network_cache.py:157` | "deployment" in a node description | Fixture data |

There is **no** `Dockerfile`, `docker-compose.yml`, `compose.yaml`, `Procfile`, `helm/`, `k8s/`, or `uvicorn`/`gunicorn` invocation in the tree.

### 6. Only CI, and it's test-only
`.github/workflows` contains exactly one file: `tests.yml`. No `deploy.yml`, `release.yml`, or publish workflow that would reveal a hosting target.

## Where the host app probably lives

The strongest in-repo hint that a hosted service *exists* is `reasons/pg.py:4`:

> "Enables concurrent writers and multi-tenant deployment."

Multi-tenancy only makes sense behind a web server. So the likely topology is:

```
[ out-of-snapshot host repo ]
    FastAPI/Flask app
        imports reasons.api (or reasons_lib.api)   ← this library
        configures DB path / Postgres via reasons.pg
        receives HTTP request → calls api.<fn>() → returns dict as JSON
```

Two plausible locations for the missing app:
1. A **sibling directory/repo** such as `../reasons-server`, `../reasons-web`, or a monorepo sibling package that was excluded from this snapshot.
2. A **separate deployment repo** with compose/helm/terraform that pins `ftl-reasons==0.59.0` and supplies the ASGI app.

## What's missing to confirm

The observations don't let us name the host app. To locate it we'd need any of:

- A directory listing above the snapshot root (is there a `../reasons-server` sibling?).
- The presence of `Dockerfile`/`compose.yaml`/`pyproject.toml` files outside `reasons/` and `reasons_lib/`.
- An `infra/`, `ops/`, `deploy/`, or `helm/` directory anywhere in the tree.
- Any file importing from `reasons.api` outside `reasons/` and `tests/` — that import site *is* the host.
- A reverse-proxy config (nginx/Caddy) or `.env.example` referencing the service port.
- The `tests.yml` workflow content — it might reveal a `docker build` or service-container setup.

**Bottom line:** the routes have a home, but this snapshot contains only the *logic* those routes call, plus the CLI and MCP transports. The FastAPI/Flask app is a downstream consumer, not a member of this tree.

## Topics to Explore

- [file] `reasons/mcp_server.py` — The one in-repo transport layer (`reasons-mcp` entry point); it demonstrates the canonical pattern of wrapping `reasons.api` functions for an external protocol, so it's the closest analogue to the missing HTTP layer.
- [file] `reasons/pg.py` — Docstring at line 4 claims concurrent writers and "multi-tenant deployment," which is the strongest evidence a hosted/multi-tenant server consumes this library.
- [function] `reasons/api.py:_get_node_tags` — Shows the per-call open/close SQLite connection lifecycle that any route wrapper must respect (no request-scoped connection reuse).
- [file] `reasons_lib/api.py` — The 3-line star re-export shim; clarifies why two package names exist and which one a host app should import.
- [general] `sibling-host-app-discovery` — Search outside the snapshot (parent directories, `infra/`, `deploy/`, `helm/`, nginx configs, `Procfile`, and any import of `reasons.api` outside `reasons/` and `tests/`) to identify the actual FastAPI/Flask app.

## Beliefs

- `reasons-api-is-transport-agnostic` — `reasons/api.py` exposes standalone functions that open/close the DB per call and return JSON-serializable dicts, with no HTTP framework involved.
- `api-extra-is-an-llm-dependency` — The `api` optional dependency group in `pyproject.toml` installs `langchain-anthropic`, not FastAPI or Flask.
- `entry-points-are-cli-and-mcp-only` — `pyproject.toml` declares only `reasons` (CLI) and `reasons-mcp` (MCP server) console scripts; no ASGI/WSGI server script exists.
- `reasons-lib-api-replaces-reasons-api-imports` — `reasons_lib/api.py` is a 3-line `from reasons.api import *` shim, so any host app may import from either name.
- `pg-module-enables-multi-tenant-deployment` — `reasons/pg.py:4` states the Postgres backend is for concurrent writers and multi-tenant deployment, implying a hosted consumer outside this snapshot.
- `deployment-configs-absent-from-snapshot` — The grep for compose/Dockerfile/uvicorn/gunicorn/deploy yields only git hook boilerplate, a docstring, and test fixture node names; no real deployment config exists here.
