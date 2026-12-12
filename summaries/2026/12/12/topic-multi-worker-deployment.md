---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: Search the repo for `uvicorn.run`, `gunicorn`, `--workers`, `Procfile`, or systemd units to determine if the multi-process concern is live

## Verdict: the multi-process concern is not live in this repo

The search results are unambiguous: **all four patterns returned `total_count: 0`**. There is no `uvicorn.run(...)` call, no `gunicorn` reference, no `--workers` / `workers=` configuration, and no `Procfile`, `systemd`, `ExecStart`, or `.service` unit anywhere the search covered. Combined with the file layout and `pyproject.toml`, this repo ships as a **library + CLI + stdio MCP server**, not as a deployed HTTP server with a process manager. Multi-process is therefore **not a live concern for this codebase as written**.

### What the evidence actually shows

| Concern | Search pattern | Result |
|---|---|---|
| ASGI app startup | `uvicorn\.run` | 0 matches |
| WSGI/ASGI process manager | `gunicorn` | 0 matches |
| Worker count config | `--workers\|workers\s*=` | 0 matches |
| Deploy descriptors | `Procfile\|systemd\|ExecStart\|\.service` | 0 matches |

Supporting evidence from the layout and packaging:

- **No deployment artifacts.** The top-level repo contains only `reasons/`, `reasons_lib/`, and `tests/` directories plus `pyproject.toml`. There is no `Dockerfile`, no `docker-compose.yml`, no `deploy/` dir, no `k8s/`, no `Procfile` — so there is no place a worker count could be configured even if someone wanted to.
- **`pyproject.toml` declares no server stack.** Dependencies are empty; optional extras are `pg`, `cluster`, `mcp`, `api`, `vertex`, `langfuse`, `openai`, `llm`. None of `uvicorn`, `gunicorn`, `fastapi`, `starlette`, or `flask` are present.
- **Entry points are process-agnostic.** `[project.scripts]` registers only `reasons = "reasons.cli:main"` and `reasons-mcp = "reasons.mcp_server:main"`. An MCP server is normally a stdio/single-process transport, and the CLI is a one-shot command — neither implies worker forks.
- **The "API" is a Python function library, not a web app.** `reasons/api.py` is described in its docstring (lines 1–8) as "Functional Python API for the Reason Maintenance System… standalone functions that any Python caller can use (CLI, LangGraph tools, scripts)." There is no router, no request handler, no ASGI app object.

### Why this matters for the multi-process concern

The reason someone searched for these patterns is almost certainly because `reasons/api.py` holds **process-local mutable state**:

- `_network_cache: dict[str, tuple[float, Network]] = {}` near the top of `reasons/api.py` — an in-memory cache keyed by `(db_path, mtime)`.
- `_with_network(db_path, write=False)` — reloads fresh on writes and updates the cache; reads reuse the cached `Network` if the file mtime is unchanged.
- `clear_network_cache(db_path=None)` — explicitly exists to drop that state.

These constructs only misbehave when **two OS processes** touch the same SQLite DB concurrently, because each process has its own `_network_cache` and each will happily serve stale `Network` objects until it re-stats the file. But the repo **never creates that topology**: nothing here spawns multiple workers, so there is no second process in the picture. The concern is "latent if you embed this in a multi-worker deployment elsewhere," not "live in this repo."

If a downstream consumer wraps `reasons/api.py` in, say, a FastAPI app launched with `uvicorn --workers 4`, the cache invariant breaks immediately — which is exactly why the search was worth doing. The finding is that **no such wrapper lives here**, so within the boundaries of this codebase the multi-process worry is currently dormant.

### What would be missing to make the determination airtight

The observations give me the counts (all zero) and the top-level layout, but not:

- A list of **hidden/ignored files** (a `Procfile` or `.service` could exist but be `.gitignore`d or not enumerated by the `entries` scan).
- A search for **indirect** server launchers: `hypercorn`, `daphne`, `waitress`, `supervisord`, `docker-compose`, `k8s`, `helm`, `ansible`, or `fastapi.FastAPI()` instantiation.
- Confirmation that the `gunicorn`/`uvicorn` search covered **non-Python files** (YAML, TOML, `.env`, shell scripts) rather than only `.py`.

Based on what was provided, the answer stands: **not live.**

## Topics to Explore

- [file] `reasons/api.py` — The in-memory `_network_cache` (`_with_network`, `clear_network_cache`) is the state that would fracture under multi-process; inspect the mtime-invalidation logic to see how stale reads are bounded.
- [file] `reasons/storage.py` — SQLite writer behavior and locking strategy determine what breaks if two processes ever do `Storage(db_path).save(...)` simultaneously.
- [file] `reasons/pubsub.py` — `has_subscribers` / `publish` likely assume a single process observes writes; check whether subscribers are cross-process or same-process only.
- [function] `reasons/mcp_server.py:main` — The only registered server entrypoint; confirm whether it is stdio/single-process or exposes a socket that a supervisor could multiply.
- [general] deployment-topology-assumptions — Search for `hypercorn`, `docker-compose`, `k8s`, `fastapi.FastAPI(`, and check gitignored files to close out the "no deploy artifacts" conclusion.

## Beliefs

- `no-asgi-wsgi-server-in-repo` — The repository contains zero references to `uvicorn`, `gunicorn`, or a worker-count configuration, so no HTTP server process is defined here.
- `no-deployment-descriptors-in-repo` — There are no `Procfile`, systemd, `.service`, Docker, or orchestration files among the top-level entries in the file layout.
- `pyproject-entrypoints-are-cli-and-mcp-only` — `pyproject.toml` registers exactly two console scripts, `reasons` and `reasons-mcp`, with no web-server dependency in `dependencies`.
- `network-cache-is-process-local` — `_network_cache` in `reasons/api.py` is a module-level dict, so any cache coherence guarantee it provides holds only within a single OS process.
- `multi-process-concern-is-not-live` — The search evidence indicates the multi-process concern is latent for external embedders, not active in this repository's own execution model.
