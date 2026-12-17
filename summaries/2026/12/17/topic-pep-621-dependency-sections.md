---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: Clarifies the difference between `project.name`, runtime dependencies, optional dependencies, and build-system requirements.

## Packaging model in this repo

The four concepts live in different sections of `pyproject.toml` and have different install behavior:

| Concept | Location | Example | What it means |
|---|---|---|---|
| Distribution name | `[project]` → `name` | `ftl-reasons` at `pyproject.toml` line 6 | The name used by pip/PyPI to identify and install the package. It is not a dependency and not necessarily the import package name. |
| Runtime dependencies | `[project]` → `dependencies` | `[]` at `pyproject.toml` line 12 | Packages installed by default when someone installs the project. Here the core package declares no third-party runtime dependencies. |
| Optional dependencies | `[project.optional-dependencies]` | `test`, `pg`, `cluster`, `llm`, etc. at `pyproject.toml` lines 14–24 | Dependency groups installed only when an extra is explicitly requested, e.g. `pip install "ftl-reasons[test]"`. |
| Build-system requirements | `[build-system]` → `requires` | `setuptools>=68.0` at `pyproject.toml` lines 1–2 | Packages needed to build/install the project. These are for the build backend, not for the application at runtime. |

### `project.name`

`project.name = "ftl-reasons"` at `pyproject.toml` line 6 is the distribution name. It is what `README.md` line 20 uses:

```bash
pip install ftl-reasons
```

That name is packaging metadata. It is not the same as the import package name. The actual importable packages are configured at `pyproject.toml` line 31:

```toml
packages = ["reasons", "reasons_lib"]
```

So the distribution is `ftl-reasons`, while code imports likely come from `reasons` / `reasons_lib`. Also, `reasons` is separately declared as a console script entry point at `pyproject.toml` line 27.

### Runtime dependencies

`dependencies = []` at `pyproject.toml` line 12 means the base install has no declared third-party runtime dependencies. So:

```bash
pip install ftl-reasons
```

installs the project itself but does not pull in `pytest`, `psycopg`, `langchain-anthropic`, etc. according to this metadata.

This is distinct from `requires-python = ">=3.10"` at `pyproject.toml` line 11, which is an interpreter compatibility constraint, not a dependency.

### Optional dependencies / extras

`[project.optional-dependencies]` starts at `pyproject.toml` line 14. These are named groups such as:

- `test` at line 15: `pytest`, `pytest-cov`, `pyyaml`
- `pg` at line 16: `psycopg[binary]>=3.1`
- `cluster` at line 18: `sentence-transformers`, `scikit-learn`
- `mcp` at line 19: `mcp>=1.0`
- `api`, `vertex`, `langfuse`, `openai`, and aggregated `llm` at lines 20–24

These are not installed by default. They require explicit selection, for example `CONTRIBUTING.md` line 13:

```bash
pip install -e ".[test]"
```

That means “install this project in editable mode, plus the optional `test` extra.” The test tools come from `pyproject.toml` line 15, not from runtime `dependencies`.

### Build-system requirements

`[build-system]` starts at `pyproject.toml` line 1, with:

```toml
requires = ["setuptools>=68.0"]
build-backend = "setuptools.build_meta"
```

`setuptools>=68.0` is needed to build/install the package. It is not the same as an application runtime dependency. A build frontend such as pip or uv uses this to create the build environment and run the backend. The resulting wheel is what gets installed; the build requirement is not intended to define what the application imports at runtime.

## Topics to Explore

- [file] `pyproject.toml` — Review the complete `[project]` and optional-dependency declarations to see every extra and how extras such as `llm` compose other dependency groups.
- [file] `CONTRIBUTING.md` — Shows the editable install using the `test` extra and the expected pytest workflow.
- [file] `README.md` — Documents the base install command and user-facing usage without extras.
- [general] `optional-dependency-selection` — Map which extras are needed for PostgreSQL, clustering, MCP, and LLM providers.
- [general] `build-isolation` — Understand how PEP 517 build-system requirements are installed separately from runtime dependencies.

## Beliefs

- `project-name-is-distribution-metadata` — `project.name = "ftl-reasons"` in `pyproject.toml` line 6 names the installable distribution, not a runtime dependency.
- `runtime-dependencies-are-empty` — `pyproject.toml` line 12 declares `dependencies = []`, so the base install has no third-party runtime dependencies from the core project metadata.
- `optional-extras-require-explicit-selection` — Extras under `pyproject.toml` lines 14–24 are installed only when requested via syntax like `.[test]` in `CONTRIBUTING.md` line 13.
- `test-extra-contains-pytest` — The `test` extra includes `pytest`, `pytest-cov`, and `pyyaml` in `pyproject.toml` line 15.
- `build-system-requires-setuptools` — `pyproject.toml` lines 1–2 declare `setuptools>=68.0` as a build requirement, separate from runtime dependencies.
