---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: Run `importlib.metadata.version("mcp")` and `python -c "import mcp.server.fastmcp as f; print(f.__file__)"` to determine whether the `utilities/func_metadata.py` path even exists in the installed wheel

# Why These Two Probes Are Necessary

## The question being answered

`mcp/server/fastmcp/utilities/func_metadata.py` is a **private** module inside the MCP Python SDK. The SDK's 1.x line vendors a FastMCP server under `mcp/server/fastmcp/`, and that module contains the `func_metadata()` helper that `@mcp.tool()` registration uses to convert a Python function signature into a pydantic model + JSON schema for clients. It is not part of any public API contract.

This repo's only coupling to the package is one import: `reasons/mcp_server.py:16`, `from mcp.server.fastmcp import FastMCP` — the single fastmcp match in the entire codebase. So if you're chasing a traceback that bottoms out in `utilities/func_metadata.py`, or considering a monkeypatch of it, the first sanity check is: **does that file exist in the wheel installed in the environment that runs `reasons-mcp`?** Nothing in the repo can answer that statically:

- `pyproject.toml` pins the extra as `mcp = ["mcp>=1.0"]` — a floor with no ceiling, and no lockfile appears in the observations, so the installed version floats with whatever pip resolved at install time.
- The changelog grep for "mcp" returned **zero matches**, so no version history is recorded.
- The grep for `func_metadata` returned **zero matches** — the codebase never references it, so any interest in that path originates outside the repo (a traceback, an upstream issue, a proposed patch).

## Probe 1: `importlib.metadata.version("mcp")` — *which distribution got installed?*

```bash
python -c "from importlib.metadata import version; print(version('mcp'))"
```

This reads the `METADATA` file from `mcp-<version>.dist-info` in site-packages — it never imports the package. It answers "given the `mcp>=1.0` floor, what did this environment actually resolve to?", which matters because the private layout under `mcp/server/fastmcp/` can change between releases. The version number is your key into the matching upstream source tag.

Two edge readings that are informative rather than noise:

- **`PackageNotFoundError`** — `mcp` is only an optional extra (`dependencies = []` in pyproject; the pin lives under `[project.optional-dependencies]`). `tests/test_mcp_server.py` acknowledges this with a module-level `pytest.importorskip("mcp")`, so the test suite *skips* rather than fails without the extra. If the probe raises, install with `pip install '.[mcp]'` before anything else.
- **Distribution name confusion** — the distribution is `mcp` (the SDK), *not* the standalone `fastmcp` 2.x package, whose docs reference different module paths. That mismatch is a common source of phantom `utilities/func_metadata.py` references.

There's precedent for this exact pattern in the codebase: `reasons/metadata.py:17` and `reasons/cli.py:13` both do `from importlib.metadata import version` to report the repo's own version.

## Probe 2: `__file__` — *what does this interpreter actually load?*

```bash
python -c "import mcp.server.fastmcp as f; print(f.__file__)"
# → e.g. .../site-packages/mcp/server/fastmcp/__init__.py
```

This performs a real import and prints the resolved location of the package's `__init__.py` (reliable here: `requires-python = ">=3.10"`, regular package). The file you care about is `<that directory>/utilities/func_metadata.py` — so `ls` it, or use the definitive no-execution check:

```bash
python -c "import importlib.util; print(importlib.util.find_spec('mcp.server.fastmcp.utilities.func_metadata'))"
# → a ModuleSpec (exists) or None (absent)
```

Why import when you already have the version? Because import resolution is what the *running code* experiences, and it can disagree with pip's records: multiple virtualenvs, editable installs, or a stray `mcp/` directory on `sys.path` all cause the interpreter to load something other than the expected wheel. Run this with the **same interpreter that runs the server** — pyproject's `[project.scripts]` declares `reasons-mcp = "reasons.mcp_server:main"`, so the venv containing that console script is the one that must be probed. Probing system Python while the server runs in a venv is the classic false negative.

## Why run both

The probes answer orthogonal questions, and their disagreement is diagnostic:

| `version("mcp")` | `__file__` probe | Interpretation |
|---|---|---|
| e.g. `1.x.y` | site-packages path, `utilities/func_metadata.py` present | Path is real here; tracebacks/patches against it are plausible |
| prints a version | path exists but no `utilities/func_metadata.py` | That release has a different private layout — don't code against the path |
| `PackageNotFoundError` | `ModuleNotFoundError` | The `[mcp]` extra isn't installed — moot until you install it |
| prints a version | path inside a checkout / editable location | Not a wheel install; `sys.path` is shadowing it |

A useful third command: `pip show -f mcp` prints the wheel's installed-file list (`RECORD`), enumerating every file without importing anything.

## What the observations don't establish

- The implementation probe actually read `reasons_lib/mcp_server.py`, a **3-line re-export shim** (`from reasons.mcp_server import *`); only line 16 of the real `reasons/mcp_server.py` was observed. Without the full module we can't tell whether tools are registered via `@mcp.tool()` decorators — which put `func_metadata()` on the code path at registration time — or via explicit schemas, which bypass it.
- No lockfile or environment report exists, so the installed version is unknowable without running the probes.
- Whatever artifact motivated this question (traceback, upstream issue, patch proposal) is not in the repo — zero grep hits — so we can't say which upstream version it assumed.

## Topics to Explore

- [file] `reasons/mcp_server.py` — The real server implementation (only line 16 was observed); shows whether tools are registered via `@mcp.tool()` decorators, which determines whether `func_metadata` ever executes at runtime.
- [function] `reasons/mcp_server.py:main` — The console-script entry point (`reasons-mcp` in pyproject.toml); reading it confirms how the server is constructed and which environment the probes must run in.
- [file] `tests/test_mcp_server.py` — The `pytest.importorskip("mcp")` guard and the tool-function tests (`search`, `show`, `explain`, `list_beliefs`, `add`, `retract`) whose signatures are what `func_metadata` would convert into JSON schemas.
- [general] `mcp-version-pinning-policy` — Whether the floor-only `mcp>=1.0` extra should gain an upper bound or a lockfile, since anything referencing private paths like `server/fastmcp/utilities/func_metadata.py` depends on unpublished layout details.
- [general] `wheel-file-enumeration` — `pip show -f mcp` and the `RECORD` file inside `mcp-<version>.dist-info` as a definitive, import-free way to enumerate what a wheel actually installed.

## Beliefs

- `mcp-pin-is-floor-only` — `pyproject.toml` declares the MCP dependency as `mcp = ["mcp>=1.0"]` with no upper bound and no lockfile, so the installed version — and the internal layout of `mcp/server/fastmcp/` — is not fixed by the repo.
- `mcp-extra-is-optional` — `mcp` appears only under `[project.optional-dependencies]` (core `dependencies = []`), so environments without the `[mcp]` extra have no mcp distribution and `importlib.metadata.version("mcp")` will raise `PackageNotFoundError`.
- `fastmcp-import-is-sole-coupling-point` — `reasons/mcp_server.py:16` (`from mcp.server.fastmcp import FastMCP`) is the codebase's only import from the mcp package, and no file references `func_metadata` (grep count: 0).
- `version-probing-has-repo-precedent` — `reasons/metadata.py:17` and `reasons/cli.py:13` both import `from importlib.metadata import version`, so the probe technique is an established pattern in this codebase.
- `mcp-tests-skip-without-extra` — `tests/test_mcp_server.py` guards the whole module with `pytest.importorskip("mcp")`, so a passing test run does not prove that `mcp` (or any particular version of it) is installed.
