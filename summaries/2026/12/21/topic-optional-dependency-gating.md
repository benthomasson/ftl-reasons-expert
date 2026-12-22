---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: How `pg`, `mcp`, `llm`, `cluster`, `api` extras control imports; determines what actually loads in a bare install.

# How the extras relate to imports — and what a bare install actually loads

## The key framing: extras are install-time constructs, not import-time switches

Nothing in this codebase "controls imports" at runtime. Python's import machinery has no awareness of pip extras. The extras in `pyproject.toml` (lines 14–24, under `[project.optional-dependencies]`) are purely **install-time dependency groups**: `pip install ftl-reasons[pg]` installs `psycopg[binary]>=3.1`; a bare `pip install ftl-reasons` resolves `[project] dependencies`, which is **`[]` (line 12)** — zero third-party packages.

And critically, extras don't gate *code distribution* either. `[tool.setuptools] packages = ["reasons", "reasons_lib"]` (line 31) is unconditional, so **every module ships in every install** — including `reasons.cli` and `reasons.mcp_server`, which the console scripts (lines 27–28) reference. "What loads in a bare install" is therefore entirely a question of *what the import chain touches*, not what's on disk.

## What provably loads in a bare install

We've read the full package roots, so this part is verified:

- **`import reasons`** executes `reasons/__init__.py` (59 lines). Its only import is line 4: `from dataclasses import dataclass, field` — stdlib only. It then defines three dataclasses: `Justification` (line 8), `Node` (line 28), `Nogood` (line 54). No third-party imports, no `__getattr__`, no lazy-import machinery anywhere in the file. **This succeeds in a bare install, always.**
- **`import reasons_lib`** executes a 2-line backwards-compatibility shim (`reasons_lib/__init__.py`, line 2: `from reasons import *  # noqa: F401,F403`) that re-exports the same data model. Also always succeeds.

So the design is clear: the **core is a deliberately dependency-free data model** (Doyle 1979 reason maintenance), and everything heavy is pushed behind an extra.

## The extra → feature mapping (inferred from pyproject.toml)

| Extra | Line | Installs | Implied consumer |
|---|---|---|---|
| `pg` | 16 | `psycopg[binary]>=3.1` | a Postgres-backed node store |
| `cluster` | 18 | `sentence-transformers>=2.2`, `scikit-learn>=1.2` | semantic clustering of nodes |
| `mcp` | 19 | `mcp>=1.0` | `reasons.mcp_server` — the only extra with a *proven* consumer, via the `reasons-mcp = "reasons.mcp_server:main"` entry point (line 28) |
| `api` | 20 | `langchain-anthropic>=0.3` | Anthropic-backed LLM access |
| `llm` | 24 | `langchain-anthropic` + `langchain-google-vertexai` + `langfuse` | **an aggregate**: exactly the union of `api` (line 20) + `vertex` (line 21) + `langfuse` (line 22), with identical version pins |

Note two loose ends: the `openai` extra (line 23) has no observed consumer, and `test-pg` (line 17) omits `pyyaml` even though `test` (line 15) includes it.

## The failure mode: no guards, no lazy imports — anywhere in the searched scope

All three greps returned **zero matches**:

- `ImportError|ModuleNotFoundError|importorskip|importlib` → 0
- `__getattr__|_lazy|_import_optional` → 0
- `psycopg|asyncpg|openai|anthropic|fastapi|sklearn|scikit|mcp` → 0

The first two are the important ones: there is **no graceful handling of missing extras** — no `try/except ImportError` with an actionable "install `ftl-reasons[pg]`" message, no PEP 562 `__getattr__` deferred loading. The implied contract is: *the core import path is clean, and feature modules fail loudly* with a raw `ModuleNotFoundError` if their extra isn't installed.

## What the observations cannot tell us — and one contradiction

Here's the gap you should be aware of: the third grep found **zero** references to `psycopg`, `mcp`, etc., yet `pyproject.toml` itself contains those strings and the `reasons-mcp` entry point proves `reasons/mcp_server.py` exists. So the searches were clearly scoped narrower than the full repo (likely just the two `__init__.py` files). We have **not** observed:

1. **`reasons/cli.py`** — the `reasons` entry point. Does it import pg/llm/cluster feature modules at top level (the bare-install CLI crashes immediately), or lazily inside subcommand handlers (the CLI works; only specific subcommands fail)? This is the single most important open question.
2. **`reasons/mcp_server.py`** — is `import mcp` at module top level (the `reasons-mcp` script crashes at startup in a bare install) or deferred into `main()`?
3. **The modules backing `pg`, `cluster`, and `api`/`llm`** — location and import style unknown.

Note also that console scripts are written at install time regardless of extras — `reasons` and `reasons-mcp` will *exist* as commands in a bare install; whether they *run* depends entirely on those unobserved files.

**Bottom line:** in a bare install, `import reasons` and `import reasons_lib` are guaranteed to work and load only the pure data model. Everything beyond that is presumption until `cli.py` and the feature modules are read.

---

## Topics to Explore

- [file] `reasons/cli.py` — The `reasons` console-script entry point; whether it eagerly imports optional-dep modules at top level or defers imports into subcommands determines if the bare-install CLI works at all.
- [file] `reasons/mcp_server.py` — The `reasons-mcp` entry point and the only module provably tied to an extra; check where `import mcp` happens and whether it's guarded.
- [repo] `reasons/` package layout — The greps found zero third-party imports despite the extras, so the modules backing `pg`, `cluster`, and `llm` are unlocated; enumerate the package to find them.
- [general] `optional-dependency-error-handling` — Decide whether feature modules should keep failing with raw `ModuleNotFoundError` or add guarded imports / PEP 562 `__getattr__` with actionable "pip install ftl-reasons[X]" messages.
- [diff] `pyproject.toml` extras vs. actual imports — Audit whether every extra has a consumer (is `openai` orphaned?) and whether any third-party import lacks a backing extra.

## Beliefs

- `bare-install-has-zero-runtime-deps` — `pyproject.toml` line 12 declares `dependencies = []`, so `pip install ftl-reasons` installs no third-party packages.
- `reasons-core-imports-stdlib-only` — `reasons/__init__.py` imports only `dataclasses` (line 4), and `reasons_lib/__init__.py` only re-exports from `reasons`, so both packages import successfully in a bare install.
- `extras-gate-dependencies-not-distribution` — `[tool.setuptools] packages = ["reasons", "reasons_lib"]` is unconditional, so all modules (including `reasons.cli` and `reasons.mcp_server`) ship in every install; extras only add libraries.
- `llm-extra-aggregates-api-vertex-langfuse` — The `llm` extra contains exactly the packages of the `api`, `vertex`, and `langfuse` extras with identical version pins.
- `no-import-guards-exist` — No `ImportError`/`ModuleNotFoundError` handling or lazy-import hooks exist in the searched files, so a missing extra surfaces as a raw `ModuleNotFoundError` at import time.
