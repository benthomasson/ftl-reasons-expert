---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: Patterns for keeping optional extras importable without making them mandatory for the base package.

## How this codebase keeps optional extras optional

The package uses two complementary patterns:

1. **Packaging-level separation** in `pyproject.toml`
2. **Runtime import guards / deferred failure** in optional modules

### 1. The base package has no mandatory third-party dependencies

`pyproject.toml:12` declares:

```toml
dependencies = []
```

So `pip install ftl-reasons` installs the base package without pulling in PostgreSQL, LLM, clustering, MCP, or other third-party SDKs.

Optional capabilities are declared under `[project.optional-dependencies]` at `pyproject.toml:14-24`:

- `pg = ["psycopg[binary]>=3.1"]`
- `cluster = ["sentence-transformers>=2.2", "scikit-learn>=1.2"]`
- `mcp = ["mcp>=1.0"]`
- `llm = ["langchain-anthropic>=0.3", "langchain-google-vertexai>=2.0", "langfuse>=2.0"]`
- and others such as `api`, `vertex`, `langfuse`, `openai`

This means a user installs only what they need, e.g. `pip install 'ftl-reasons[pg]'`, while the base import path remains dependency-free.

### 2. The package root does not eagerly import optional modules

`reasons/__init__.py:1-59` only defines core data models:

- `Justification`
- `Node`
- `Nogood`

It does **not** import `reasons.pg`, `reasons.llm`, `reasons.cluster`, `reasons.mcp_client`, or other integration modules. Therefore:

```python
import reasons
```

does not trigger optional dependency imports.

The compatibility shim `reasons_lib/__init__.py:1-3` also stays safe because it only does:

```python
from reasons import *
```

Since `reasons` itself does not eagerly import optional integrations, the shim remains base-install-safe.

### 3. Guarded imports inside optional modules

Optional modules use `try/except ImportError` at import time so the module can still be imported when the extra is missing.

#### PostgreSQL: `reasons/pg.py`

`reasons/pg.py:15-19` does:

```python
try:
    import psycopg
    from psycopg.rows import dict_row
except ImportError:
    psycopg = None
```

Then `_require_psycopg()` checks at use time and raises an actionable `ImportError` telling the user to install `psycopg`.

`PgApi.__init__` calls `_require_psycopg()`, so:

- `import reasons.pg` works without `psycopg`
- constructing `PgApi(...)` fails with a clear install message if `psycopg` is missing

This is the clearest example of **import-time tolerance + use-time enforcement**.

#### Other guarded optional modules

The search results show the same general pattern in several modules:

- `reasons/cluster.py:12-17` — `try` / `except ImportError`
- `reasons/llm.py:20-44` — several guarded provider imports
- `reasons/mcp_client.py:13-17` — guarded MCP client import

The exact fallback values and error messages are not fully visible in the observations, but the presence of `except ImportError` shows the modules are designed not to fail merely because an optional SDK is absent.

### 4. Some integrations avoid third-party dependencies entirely

Not every optional feature needs an extra. Some modules implement integrations with the standard library:

- `reasons/hf.py:1-5` imports only stdlib modules such as `json`, `os`, `pathlib`, and `urllib.request`; HuggingFace access is done through HTTP rather than a mandatory SDK.
- `reasons/embeddings.py` uses `urllib.request`, `json`, `hashlib`, `struct`, etc., and defines an `Embedder` callable type plus `http_embedder(...)`. It talks to OpenAI-compatible embedding endpoints without importing a third-party client.

This is another useful pattern: **if the integration can be implemented over a stable HTTP API with stdlib, do that instead of adding a mandatory or guarded SDK dependency**.

### 5. Entry points are separated from the base import path

`pyproject.toml:26-28` defines console scripts:

```toml
reasons = "reasons.cli:main"
reasons-mcp = "reasons.mcp_server:main"
```

The MCP extra is declared separately at `pyproject.toml:19`. This keeps the MCP server as an optional surface rather than something imported by `reasons/__init__.py`.

### What is not fully observable

The observations do not include the full contents of:

- `reasons/cluster.py`
- `reasons/llm.py`
- `reasons/mcp_client.py`
- `reasons/mcp_server.py`
- `reasons/cli.py`

So we can confirm the guarded-import pattern exists, but we cannot fully verify every fallback object, every error message, or whether all console entry points defer optional imports correctly. The import-guard search is also truncated: only 30 of 239 matches are shown.

## Topics to Explore

- [file] `reasons/llm.py` — Inspect the full set of guarded provider imports and how missing LLM SDKs are reported at call time.
- [function] `reasons/pg.py:_require_psycopg` — Central use-time dependency check for the PostgreSQL extra.
- [file] `reasons/mcp_server.py` — Verify whether the `reasons-mcp` entry point defers the `mcp` import so it fails cleanly when the `mcp` extra is absent.
- [file] `reasons/cluster.py` — Check the exact fallback behavior for missing `sentence-transformers` and `scikit-learn`.
- [general] `optional-dependency-error-messages` — Audit whether every optional integration gives an actionable install hint when its extra is missing.

## Beliefs

- `base-install-has-no-runtime-dependencies` — `pyproject.toml` declares `dependencies = []`, so the base package installs without third-party runtime dependencies.
- `optional-extras-are-declared-in-pyproject` — Optional capabilities such as `pg`, `cluster`, `mcp`, and `llm` are declared under `[project.optional-dependencies]`.
- `reasons-init-does-not-import-optional-modules` — `reasons/__init__.py` only defines core dataclasses and does not eagerly import optional integration modules.
- `pg-module-guards-psycopg-import` — `reasons/pg.py` catches `ImportError` for `psycopg` and raises an actionable error via `_require_psycopg` when `PgApi` is constructed.
- `embeddings-use-stdlib-http` — `reasons/embeddings.py` implements embedding requests with `urllib.request` rather than importing a third-party SDK.
