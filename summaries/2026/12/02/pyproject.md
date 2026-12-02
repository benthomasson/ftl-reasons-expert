---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# File: pyproject.toml

# `pyproject.toml` — `ftl-reasons` project configuration

## 1. Purpose

This is the **single source of truth for how `ftl-reasons` is built, installed, and run**. It is consumed by:

- **pip / build frontends** (PEP 517/518) — resolves build requirements, installs the package, exposes console scripts.
- **setuptools** — the actual build backend that reads `[project]`, `[project.scripts]`, and `[tool.setuptools]` to produce a wheel/sdist.
- **pytest** — reads `[tool.pytest.ini_options]` when you run `pytest` with no arguments, scoping the test run to `tests/`.

It owns package identity (`ftl-reasons`, version `0.59.0`), the **distribution of optional dependency groups**, and the two executable commands (`reasons`, `reasons-mcp`). It is *not* a runtime module — nothing in `reasons/` or `tests/` imports it; it is parsed.

## 2. Key Components

### Build system (`[build-system]`)
```toml
requires = ["setuptools>=68.0"]
build-backend = "setuptools.build_meta"
```
Pins the modern setuptools backend. `>=68.0` is needed for the current `[project]` table support (PEP 621). No `wheel` is listed — setuptools' own backend produces wheels directly.

### Core metadata (`[project]`)
- **`name = "ftl-reasons"`** — the PyPI/normalized distribution name. Note this differs from the *import* package names (`reasons`, `reasons_lib`).
- **`version = "0.59.0"`** — static version (not dynamic). Updating it is a manual step; it must be bumped alongside `CHANGELOG.md` if a release is cut from this file.
- **`description`** — product pitch: "automatic belief retraction and dependency-directed backtracking".
- **`readme = "README.md"`** — long description pulls from the repo README.
- **`license = "MIT"`** — SPDX string (PEP 639 style; not the deprecated `license = {text=...}` form).
- **`requires-python = ">=3.10"`** — hard floor; PEP 604 (`X | Y`) and `match` semantics are assumed to be available in the source.
- **`dependencies = []`** — **the base install has zero third-party runtime dependencies**. Every non-stdlib capability is gated behind an optional extra. This is an explicit architectural choice: `reasons` should work with only the standard library.

### Optional extras (`[project.optional-dependencies]`)

| Extra | Pulls in | Purpose |
|---|---|---|
| `test` | `pytest`, `pytest-cov`, `pyyaml` | Test harness |
| `pg` | `psycopg[binary]>=3.1` | Postgres storage backend (`reasons/pg.py`) |
| `test-pg` | `psycopg[binary]>=3.1`, `pytest`, `pytest-cov` | Combined for CI |
| `cluster` | `sentence-transformers>=2.2`, `scikit-learn>=1.2` | Embedding/clustering (`reasons/cluster.py`) |
| `mcp` | `mcp>=1.0` | MCP server (`reasons/mcp_server.py`) |
| `api` | `langchain-anthropic>=0.3` | Anthropic model access |
| `vertex` | `langchain-google-vertexai>=2.0` | Vertex model access |
| `langfuse` | `langfuse>=2.0` | Observability |
| `openai` | `openai>=1.0` | OpenAI direct SDK |
| `llm` | union of `api`, `vertex`, `langfuse` | "Full" LLM stack |

The `llm` extra is a **composed meta-extra** that reproduces `api + vertex + langfuse`. `openai` is *not* folded into `llm` — so `pip install ftl-reasons[llm]` will not give you `openai`. That asymmetry is worth noting when debugging "missing dependency" reports.

### Console scripts (`[project.scripts]`)
```toml
reasons     = "reasons.cli:main"
reasons-mcp = "reasons.mcp_server:main"
```
Two thin wrappers generated into `bin/`. Both targets must be callable with no args and return an `int`-like exit status (standard console-script contract: return value becomes exit code, `None` = 0).

### Package selection (`[tool.setuptools]`)
```toml
packages = ["reasons", "reasons_lib"]
```
**Manual, not auto-discovery.** If a new top-level package is added to the repo, it will *not* be included in wheels until it's listed here. The dual layout (`reasons` + `reasons_lib`) is declared explicitly because the two directory trees are near-identical mirrors — see Topics below.

### Pytest config (`[tool.pytest.ini_options]`)
```toml
testpaths = ["tests"]
```
Prevents accidental collection from the `reasons/` and `reasons_lib/` trees (which would double-execute every test if a test file were ever dropped there).

## 3. Patterns

- **Feature-flag by extras**: rather than requiring everything, the project uses mini "install profiles". A user installing `pip install ftl-reasons` gets *nothing* third-party; they opt in per capability. This is the standard "thin core, optional backends" pattern.
- **Meta-extra composition** (`llm` == `api + vertex + langfuse`) — reduces user-side typing but requires discipline to keep the union in sync when a new sub-extra is added.
- **Distribution/import name split**: `ftl-reasons` (PyPI name) vs `reasons` (import name) is a common idiom to allow namespaced branding without polluting the import namespace.
- **Two-package mirror**: the presence of both `reasons/` and `reasons_lib/` at the repo root is unusual and worth understanding before editing this file — it may be a rename-migration where one is a shim.
- **Static version**: no `setuptools_scm`, no `__version__` import trick. The version here and any `__version__` constant are independent and can drift.

## 4. Dependencies

**This file consumes (build-time):**
- `setuptools>=68.0` — provided by the build frontend based on `[build-system].requires`.

**This file consumes (test-time):**
- `pytest`, `pytest-cov`, `pyyaml` — via the `test` extra.

**Consumers of this file:**
- `pip install .` / `pip install -e .` — reads `[project]`, `[project.optional-dependencies]`, `[project.scripts]`.
- pipx / uv / any PEP 517 frontend.
- **pytest** — reads `[tool.pytest.ini_options]` on every invocation.
- **Shell completion generators** — via the console scripts.
- **Doctest discovery**, coverage, and editors (VS Code Python extension reads it too).

**What this file depends on in the repo (implicit contract):**
- `README.md` **must exist** and be valid UTF-8 — `readme = "README.md"` will fail the build otherwise.
- `reasons/cli.py:main` and `reasons/mcp_server.py:main` **must exist and be importable** — otherwise `pip install` succeeds but `reasons` in the shell crashes with `ImportError`.
- `tests/` must exist — pytest will exit non-zero if `testpaths` points nowhere.

## 5. Flow

There is no runtime control flow; `pyproject.toml` is **declarative**. The "flow" is the pip install path:

1. `pip install ftl-reasons` reads `[build-system]`, creates an isolated build env with `setuptools>=68.0`.
2. Frontend invokes `setuptools.build_meta:build_wheel`.
3. Backend reads `[project]` (name, version, python-requires), validates `readme` and `license`.
4. `[tool.setuptools].packages` is consulted → `reasons` and `reasons_lib` are copied into the wheel.
5. `[project.scripts]` is emitted as `reasons = reasons.cli:main` / `reasons-mcp = reasons.mcp_server:main` in `entry_points.txt`, which pip materializes as `~/.local/bin/reasons` etc.
6. `[project.optional-dependencies]` becomes `Requires-Dist` entries with `extra == "..."` markers.
7. At runtime, `pip install ftl-reasons[pg,mcp,llm]` triggers install of `psycopg`, `mcp`, and the LangChain/Vertex/Langfuse stack.

For pytest: `pytest` with no args → reads `testpaths` → collects from `tests/` only.

## 6. Invariants

- **`requires-python >= 3.10` is enforced at install time.** Using `X | Y` in source is safe; backporting to 3.9 requires raising effort to strip PEP 604.
- **`dependencies = []` is a hard invariant.** If someone adds a runtime import of `psycopg` or `anthropic` in a base module, `pip install ftl-reasons` will succeed but every CLI invocation will fail with `ImportError` unless the relevant extra is installed. Any new base import must go through lazy import guards (e.g., import inside a function, or inside the module's `try/except ImportError`).
- **Every console-script target must be importable in a fresh env.** `reasons.cli:main` and `reasons.mcp_server:main` are smoke-tested by every user's first invocation.
- **Both `reasons` and `reasons_lib` must be listed in `tool.setuptools.packages`.** Adding a third top-level package requires an explicit line here.
- **Version is duplicated.** `version = "0.59.0"` here plus any `__version__` in `reasons/__init__.py` plus the changelog top entry must be kept in sync; otherwise `reasons --version` may print something different from `pip show ftl-reasons`.
- **`openai` is not part of `llm`.** This is an intentional (or at least real) fact you can rely on when reasoning about install profiles.

## 7. Error Handling

This file has no error handling of its own — errors manifest as failures in *consumers*:

- **TOML syntax error** → `pip` aborts with a `parse error` before any build step; no partial install.
- **Missing `README.md`** → `setuptools` build fails: `error: The readme file does not exist`.
- **Missing entry-point module** → wheel installs fine, but `reasons` in the shell raises `ImportError: cannot import name 'main' from 'reasons.cli'`. Exit code 1.
- **Missing optional dependency at runtime** → e.g., `import psycopg` inside `reasons/storage.py` on a non-`[pg]` install raises `ModuleNotFoundError`. These are *not* converted to friendly messages by this file; conversion is the responsibility of the module that imports the optional dep.
- **`requires-python` mismatch** → pip refuses to install (hard error at resolution time), unless the user passes `--ignore-requires-python`.
- **`tool.setuptools.packages` omission** → silent: a new subpackage ships only in `sdist` (or not at all), and `ImportError` appears at import time, not at build time. This is the most dangerous silent failure.

There is **no version-conflict arbitration** in this file — no pins (`==`) except in optional extras where ranges (`>=`) are used, so users can pick up newer transitive versions and sometimes break (particularly `langchain-*`).

## Topics to Explore

- [file] `reasons/cli.py` — Contains `main`, the entry point for the `reasons` console script advertised by `[project.scripts]`; check exit-code contract and whether it imports optional deps lazily.
- [file] `reasons/mcp_server.py` — Contains `main`, the entry point for `reasons-mcp`; verify it handles the `mcp` extra being absent gracefully.
- [file] `reasons/llm.py` — Determines why `langchain-anthropic`, `langchain-google-vertexai`, and `langfuse` are the composition of the `llm` extra (and why `openai` is not).
- [general] `dual-package-layout` — Understand whether `reasons_lib/` is a legacy mirror, a rename shim, or the true source for `reasons/`; this affects whether `[tool.setuptools].packages` needs both.
- [file] `.github/workflows/` — CI almost certainly installs with specific extras (`[test,test-pg,llm,...]`); cross-check the matrix against the extras declared here before adding a new one.

## Beliefs

- `ew-empty-core-dependencies` — The base package declares `dependencies = []`; every third-party runtime import must be gated behind an optional extra.
- `python-min-version-is-310` — `requires-python = ">=3.10"` is enforced at install time; source may use PEP 604 syntax.
- `distribution-name-is-ftl-reasons` — The PyPI distribution is `ftl-reasons` while the Python import package is `reasons`.
- `llm-extra-requires-api-vertex-langfuse` — The `llm` extra is composed of `langchain-anthropic`, `langchain-google-vertexai`, and `langfuse`, and intentionally excludes `openai`.
- `scripts-require-cli-main-and-mcp-server-main` — Both `reasons.cli:main` and `reasons.mcp_server:main` must exist and be importable, or the installed console scripts fail at first invocation.
- `setuptools-packages-enumerated-explicitly` — `tool.setuptools.packages` lists exactly `["reasons", "reasons_lib"]`; discovery is off, so new top-level packages must be added manually.
- `pytest-scoped-to-tests-dir` — `tool.pytest.ini_options.testpaths = ["tests"]` restricts collection to `tests/`, preventing duplicate collection from the two source trees.
- `build-backend-is-setuptools` — `build-backend = "setuptools.build_meta"` with `requires = ["setuptools>=68.0"]`; there is no poetry, hatch, or flit backend.
