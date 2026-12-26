---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# File: pyproject.toml

# `pyproject.toml` — Project Packaging & Tooling Configuration

## 1. Purpose

This is the single source of truth for building, distributing, and installing **ftl-reasons** (v0.59.0), a belief-maintenance engine ("automatic belief retraction and dependency-directed backtracking"). It owns four responsibilities:

1. **Build declaration** — how a wheel/sdist is produced (PEP 517/518).
2. **Metadata & dependency graph** — what gets installed, and which optional "extras" unlock which features.
3. **Entry points** — the two user-facing executables (`reasons`, `reasons-mcp`).
4. **Test discovery config** — where `pytest` looks for tests.

The most consequential line in the file is `dependencies = []` (under `[project]`): **the core package installs zero third-party runtime dependencies.** Everything heavy — Postgres, LLM providers, embeddings, MCP — is opt-in. This file is therefore the contract that defines the boundary between "stdlib core" and "paid features."

## 2. Key Components

### `[build-system]`
- `requires = ["setuptools>=68.0"]` + `build-backend = "setuptools.build_meta"` — standard PEP 517 setuptools backend, built in an isolated environment by `pip`/`build`.

### `[project]` (PEP 621 metadata)
| Key | Value | Note |
|---|---|---|
| `name` | `ftl-reasons` | Distribution name ≠ import name (`reasons`). Users `pip install ftl-reasons`, then `import reasons`. |
| `version` | `0.59.0` | Statically declared — the *only* version source. Must be hand-bumped in lockstep with `CHANGELOG.md`. |
| `readme` | `README.md` | Becomes the PyPI long description; README is a build input. |
| `license` | `MIT` (bare SPDX string) | PEP 639 form — see Error Handling for a setuptools-version nuance. |
| `requires-python` | `>=3.10` | Language floor. Note 3.10 lacks stdlib `tomllib` (3.11+). |
| `dependencies` | `[]` | Deliberately empty core. |

### `[project.optional-dependencies]` — the feature matrix
| Extra | Contents | Backing module(s) |
|---|---|---|
| `test` | pytest, pytest-cov, **pyyaml** | `tests/` (pyyaml implies YAML fixture/export tests) |
| `pg` | `psycopg[binary]>=3.1` | `reasons/pg.py` (tests: `test_pg.py`, `test_pg_dispatch.py`) |
| `test-pg` | pg deps + pytest + pytest-cov | Running the pg suite — **but omits `pyyaml`** |
| `cluster` | sentence-transformers, scikit-learn | `cluster.py`, `embeddings.py` (local embeddings) |
| `mcp` | `mcp>=1.0` | `mcp_server.py`, `mcp_client.py` |
| `api` | langchain-anthropic | `llm.py` (Anthropic path) |
| `vertex` | langchain-google-vertexai | `llm.py` (Vertex path) |
| `langfuse` | langfuse | LLM observability/tracing |
| `openai` | `openai>=1.0` | Likely the remote-embeddings backend (`embeddings.py`) |
| `llm` | api + vertex + langfuse | **Meta-extra** — union of three, deliberately excluding `openai` |

### `[project.scripts]` — console entry points
- `reasons` → `reasons.cli:main`
- `reasons-mcp` → `reasons.mcp_server:main`

These are the *only* two public executables. Both target the `reasons` package, not `reasons_lib`.

### `[tool.setuptools]`
- `packages = ["reasons", "reasons_lib"]` — an explicit **allowlist** that disables auto-discovery.

### `[tool.pytest.ini_options]`
- `testpaths = ["tests"]` — nothing else. No `addopts`, no registered markers.

## 3. Patterns

- **Zero-dependency core + feature extras**: the classic "progressive disclosure" packaging pattern. The core belief engine (`storage.py`, `merkle.py`, `contradictions.py`, `derive.py`, `verify.py`) must run on stdlib alone; integrations are pay-for-what-you-use.
- **Meta-extra composition**: `llm` = `api` ∪ `vertex` ∪ `langfuse`; `test-pg` = `pg` ∪ test tools. Reduces install-command combinatorics for users.
- **Explicit package allowlist**: prevents `tests/` (and the dev artifact `reasons.db` at repo root) from leaking into the wheel — critical in a flat layout where setuptools auto-discovery would otherwise error or over-collect.
- **Dual-package layout**: both `reasons` and `reasons_lib` ship. Comparing the tree, `reasons_lib` mirrors `reasons` minus three modules (`check_quotes.py`, `embeddings.py`, `merkle.py`) — this looks like a refactor/migration in flight. A maintainer must determine which package is authoritative.
- **Binary-vendor pinning**: `psycopg[binary]` spares users a libpq/build-toolchain requirement.
- **No lockfile, no upper bounds**: every extra is floor-only (`>=`), so reproducibility relies entirely on CI (`.github/workflows`).

## 4. Dependencies

**Depends on (build/runtime contracts declared here):**
- `README.md` — read at build time for the long description.
- `reasons/cli.py:main` and `reasons/mcp_server.py:main` — entry-point targets; these symbols must remain at exactly these paths.
- `setuptools` at build time; each extra's third-party libs at runtime.

**Depended on by:**
- `.github/workflows/*` — CI almost certainly installs `.[test]`, `.[test-pg]`, etc., keyed off these extra names.
- `tests/conftest.py` — test gating must align with extra contents (e.g., skip pg tests without psycopg or a `DATABASE_URL`).
- `README.md` / `CONTRIBUTING.md` — documented install commands reference the extra names verbatim.
- Any import guard inside `pg.py`, `llm.py`, `cluster.py`, `mcp_server.py` whose error message says "pip install ftl-reasons[X]" — the extras here define the canonical install strings.

## 5. Flow

**Build:** `pip install .` → isolated env with setuptools → reads `[project]` → wheel contains only `reasons/`, `reasons_lib/`, `entry_points.txt`, and METADATA (MIT, `>=3.10`, empty Requires-Dist).

**Install:** `pip install ftl-reasons` installs *nothing* beyond the package itself. `pip install "ftl-reasons[llm]"` resolves the three langchain/langfuse deps. pip generates console wrappers: `bin/reasons` ≈ `from reasons.cli import main; sys.exit(main())`.

**Runtime:** `reasons <subcommand>` → argparse dispatch in `cli.py` → core engine (pure stdlib). `reasons-mcp` → `mcp_server.py` starts a stdio MCP server exposing belief operations (ask, report, propose…) to LLM clients; requires the `mcp` extra.

**Test:** `pytest` from repo root → `[tool.pytest.ini_options]` sets rootdir here → collects `tests/` only.

## 6. Invariants

1. **Stdlib-only import invariant**: any module in `reasons`/`reasons_lib` importable at startup must not require a third-party package. New optional deps require (a) an extra here and (b) a guarded import in the module — adding a bare top-level `import psycopg` in core code breaks the empty-`dependencies` promise.
2. **Allowlist exhaustiveness**: `packages = ["reasons", "reasons_lib"]` is a flat list. Modules *inside* those directories ship automatically, but a new *subpackage* (e.g., `reasons.adapters`) or a third top-level package **will silently not ship** — it must be added manually.
3. **Entry-point stability**: renaming `cli.main` or `mcp_server.main` doesn't fail the build or install — it fails only when a user runs the command. Refactors must preserve these callables.
4. **Python floor**: code may use 3.10 features (match, `X | Y` unions) but nothing from 3.11+ (including `tomllib`) without a fallback.
5. **Version single-sourcing**: `version = "0.59.0"` here is the only version; release tooling must keep it and `CHANGELOG.md` in sync manually (no `dynamic = ["version"]`, no git-tag derivation).
6. **pytest root coupling**: `testpaths` only applies when pytest's rootdir resolves to this directory.

## 7. Error Handling

This file produces errors at three distinct times — knowing *when* is the key debugging skill:

- **Build time** (fail-fast): setuptools validates the PEP 621 schema — a missing `README.md` or malformed table aborts the build. ⚠️ **Nuance**: `license = "MIT"` as a bare SPDX string is the PEP 639 form, which setuptools only supports since v77. The declared floor (`>=68.0`) is below that; in practice pip resolves to the latest setuptools so builds succeed, but pinning an old setuptools would fail. Worth bumping the floor.
- **Install time** (silent-ish): `pip install ftl-reasons[clustr]` (typo'd extra) emits a warning but **succeeds**, installing only the core. The failure surfaces later as an `ImportError`.
- **Runtime** (deferred): the expected contract in modules like `pg.py`/`llm.py` is a guarded import that raises a helpful `ImportError` naming the exact extra ("install ftl-reasons[pg]"). Verify this — the extras declared here are only useful if the error messages match them.
- **No upper bounds anywhere** means upstream breakage (e.g., a major `mcp` SDK release) flows straight into users' environments; CI is the only net.

---

## Topics to Explore

- [repo] `reasons_lib` — Determine why it duplicates `reasons` almost module-for-module (missing only `check_quotes.py`, `embeddings.py`, `merkle.py`): is it the extracted core, a legacy copy, or a migration in progress, and which package should new code target?
- [function] `reasons/cli.py:main` — The target of the `reasons` console script; the subcommand dispatch surface every user hits first.
- [file] `tests/conftest.py` — How pg/LLM/embedding tests are gated, given this pyproject registers no pytest markers and `test-pg` omits `pyyaml` — this is where skip logic must live.
- [general] `optional-import-guards` — Verify that `pg.py`, `llm.py`, `cluster.py`, and `mcp_server.py` guard their third-party imports and produce error messages matching the extra names declared here.
- [repo] `.github/workflows` — The CI install matrix (which extras are tested, which Python versions) — the de facto substitute for the missing lockfile and upper bounds.

## Beliefs

- `core-runtime-has-zero-required-dependencies` — `pip install ftl-reasons` installs no third-party runtime packages; every external library is opt-in via an extra, so the core engine must run on the Python stdlib alone.
- `package-allowlist-ships-only-reasons-and-reasons-lib` — The built wheel contains only the `reasons` and `reasons_lib` packages; `tests/` and the repo-root `reasons.db` are never installed.
- `llm-extra-combines-api-vertex-langfuse` — The `llm` extra is exactly the union of the `api`, `vertex`, and `langfuse` extras, and deliberately excludes `openai`.
- `test-pg-extra-omits-pyyaml` — `test-pg` includes psycopg, pytest, and pytest-cov but not `pyyaml` (unlike the `test` extra), so a pg-only test environment cannot parse YAML fixtures.
- `reasons-lib-lacks-check-quotes-embeddings-merkle` — `reasons_lib` mirrors `reasons` (32 vs 35 modules) but omits `check_quotes`, `embeddings`, and `merkle`, indicating the two packages are not yet fully synchronized.
