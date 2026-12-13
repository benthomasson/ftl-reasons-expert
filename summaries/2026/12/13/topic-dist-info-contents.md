---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: Install the project and inspect `ftl_reasons-0.59.0.dist-info/METADATA`, `entry_points.txt`, `top_level.txt`, `RECORD` to confirm the mapping in §2

## What this check is verifying

The goal is to confirm that the installed distribution has the expected mapping:

| Concept | Expected mapping |
|---|---|
| Distribution/project name | `ftl-reasons` |
| Version | `0.59.0` |
| Installed dist-info directory | `ftl_reasons-0.59.0.dist-info` |
| Import packages | `reasons`, `reasons_lib` |
| Console scripts | `reasons`, `reasons-mcp` |
| Script implementations | `reasons.cli:main`, `reasons.mcp_server:main` |

The source of truth is `pyproject.toml`:

- `pyproject.toml:6` declares `name = "ftl-reasons"`.
- `pyproject.toml:7` declares `version = "0.59.0"`.
- `pyproject.toml:11` declares `requires-python = ">=3.10"`.
- `pyproject.toml:12` declares no mandatory runtime dependencies: `dependencies = []`.
- `pyproject.toml:14-24` declares optional extras such as `test`, `pg`, `mcp`, `api`, `vertex`, `llm`, etc.
- `pyproject.toml:26-28` declares the console scripts:
  - `reasons = "reasons.cli:main"`
  - `reasons-mcp = "reasons.mcp_server:main"`
- `pyproject.toml:30-31` explicitly packages `reasons` and `reasons_lib`.

The actual generated `dist-info` files are not included in the observations, so the exact `METADATA`, `entry_points.txt`, `top_level.txt`, and `RECORD` contents must be confirmed by installing the project in a clean environment.

## Install and inspect

Use a clean virtual environment and a non-editable install, because editable installs can produce a different layout and `RECORD`.

```bash
python -m venv .venv
source .venv/bin/activate

python -m pip install --upgrade pip
python -m pip install .

python - <<'PY'
import importlib.metadata as md
from pathlib import Path

dist = md.distribution("ftl-reasons")
dist_info = Path(dist._path)

print("dist-info:", dist_info)
for filename in ("METADATA", "entry_points.txt", "top_level.txt", "RECORD"):
    path = dist_info / filename
    print(f"\n===== {filename} =====")
    print(path.read_text())
PY
```

`pip show -f ftl-reasons` is also useful because it reports the installed files from `RECORD`.

## Expected findings

### `METADATA`

This file should identify the distribution as `ftl-reasons` version `0.59.0`:

```text
Name: ftl-reasons
Version: 0.59.0
Summary: Reasons — automatic belief retraction and dependency-directed backtracking
Requires-Python: >=3.10
```

Because `pyproject.toml:12` has `dependencies = []`, there should be no unconditional `Requires-Dist` lines. Optional dependencies from `pyproject.toml:14-24` should appear as extras, for example:

```text
Provides-Extra: test
Requires-Dist: pytest; extra == "test"
Requires-Dist: pytest-cov; extra == "test"
Requires-Dist: pyyaml; extra == "test"

Provides-Extra: pg
Requires-Dist: psycopg[binary]>=3.1; extra == "pg"
```

This confirms the distribution metadata and optional dependency mapping.

### `entry_points.txt`

This file should contain:

```ini
[console_scripts]
reasons = reasons.cli:main
reasons-mcp = reasons.mcp_server:main
```

That directly confirms `pyproject.toml:27-28`.

The observed `reasons/cli.py` is the implementation module for the first entry point. It imports the API layer at `reasons/cli.py:13` and defines command handlers such as `cmd_init` at `reasons/cli.py:16`. The observed excerpt does not include the `main` symbol, so confirm `main` in the full `reasons/cli.py` or by running:

```bash
reasons --help
```

Likewise, `reasons-mcp` should be executable through `reasons.mcp_server:main`; `reasons/mcp_server.py` was not included in the observations, so verify it appears in `RECORD`.

### `top_level.txt`

This file should contain the top-level import packages:

```text
reasons
reasons_lib
```

That confirms `pyproject.toml:31`:

```toml
packages = ["reasons", "reasons_lib"]
```

`reasons` is the primary package. `reasons_lib` is intentionally installed as a compatibility shim:

- `reasons_lib/__init__.py:2` does `from reasons import *`.
- `reasons_lib/cli.py:2` does `from reasons.cli import *`.

So `top_level.txt` should not list only `reasons`; `reasons_lib` is expected because it is a declared package and provides legacy import compatibility.

### `RECORD`

`RECORD` is a CSV-like manifest of installed files, with hashes for most entries and no hash for `RECORD` itself. Expect entries such as:

```text
ftl_reasons-0.59.0.dist-info/METADATA,sha256=...
ftl_reasons-0.59.0.dist-info/entry_points.txt,sha256=...
ftl_reasons-0.59.0.dist-info/top_level.txt,sha256=...
ftl_reasons-0.59.0.dist-info/RECORD,,
reasons/__init__.py,sha256=...
reasons/cli.py,sha256=...
reasons_lib/__init__.py,sha256=...
reasons_lib/cli.py,sha256=...
```

The exact paths for console scripts are environment-dependent. In a POSIX virtualenv they may look like `../../../bin/reasons` and `../../../bin/reasons-mcp`; on Windows they may be `.exe` files under `Scripts`.

`RECORD` confirms that the files declared in `pyproject.toml` were actually installed. In particular:

- `reasons/__init__.py` should exist and contain the data model classes `Justification`, `Node`, and `Nogood` from `reasons/__init__.py:6-59`.
- `reasons_lib/__init__.py` and `reasons_lib/cli.py` should be installed because of the compatibility shim.
- `reasons/mcp_server.py` should appear if the `reasons-mcp` entry point is valid.

## Common mismatch checks

- If the dist-info directory is named differently, check the normalized project name. `ftl-reasons` normally becomes `ftl_reasons-0.59.0.dist-info`.
- If `entry_points.txt` is missing or lacks one of the scripts, check `pyproject.toml:26-28` and rebuild/reinstall.
- If `top_level.txt` contains extra packages, compare against `pyproject.toml:31`.
- If `METADATA` shows mandatory dependencies, check whether `dependencies` in `pyproject.toml:12` is actually empty.
- If using `pip install -e .`, the `RECORD` and editable-install metadata may differ. Use a clean non-editable install for this inspection.
- If an older version was previously installed, run `pip uninstall -y ftl-reasons` and reinstall.

## Topics to Explore

- [file] `pyproject.toml` — Source of truth for metadata, extras, console scripts, and packaged top-level modules; compare each declaration to the generated dist-info files.
- [function] `reasons/cli.py:main` — The actual entry point target for the `reasons` command; the observed excerpt does not include it, so verify command dispatch and exit behavior.
- [file] `reasons/mcp_server.py` — Entry point target for `reasons-mcp`; confirm the file exists and defines `main`.
- [file] `reasons_lib/__init__.py` — Compatibility shim that explains why `reasons_lib` appears in `top_level.txt` and `RECORD`.
- [general] `editable-vs-wheel-install` — Why editable installs may not produce the same dist-info and `RECORD` layout as a normal wheel install.

## Beliefs

- `distribution-name-maps-to-ftl-reasons-dist-info` — The `ftl-reasons` distribution at version `0.59.0` is expected to install as `ftl_reasons-0.59.0.dist-info` with `Name: ftl-reasons` in `METADATA`.
- `ftl-reasons-provides-reasons-and-reasons-lib-top-levels` — `top_level.txt` should list `reasons` and `reasons_lib` because both are explicitly packaged in `pyproject.toml:31`.
- `reasons-script-maps-to-reasons-cli-main` — `entry_points.txt` should map the `reasons` console script to `reasons.cli:main` from `pyproject.toml:27`.
- `reasons-mcp-script-maps-to-reasons-mcp-server-main` — `entry_points.txt` should map `reasons-mcp` to `reasons.mcp_server:main` from `pyproject.toml:28`.
- `core-install-has-no-mandatory-dependencies` — `METADATA` should contain no unconditional `Requires-Dist` entries because `pyproject.toml:12` sets `dependencies = []`; optional dependencies appear only with extra markers.
