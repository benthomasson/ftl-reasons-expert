---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Topic: Explains how `setuptools.build_meta` produces `.dist-info` plus `__editable__` finder/path artifacts.

# How `setuptools.build_meta` produces `.dist-info` + `__editable__` artifacts

## What the observations actually contain

The gathered data only shows **the input configuration** for the build backend — not the artifacts themselves. Concretely:

- `pyproject.toml:2` — `requires = ["setuptools>=68.0"]`
- `pyproject.toml:3` — `build-backend = "setuptools.build_meta"`
- `pyproject.toml:6-9` — project metadata: `name = "ftl-reasons"`, `version = "0.59.0"`, description, readme, license, `requires-python`, dependencies
- `pyproject.toml:27-29` — `[project.scripts]` with `reasons = "reasons.cli:main"` and `reasons-mcp = "reasons.mcp_server:main"`
- `pyproject.toml:30-31` — `[tool.setuptools] packages = ["reasons", "reasons_lib"]`
- Top-level layout: `reasons/` and `reasons_lib/` directories, each with an `__init__.py` and ~35 modules (`reasons/cli.py`, `reasons/mcp_server.py`, etc.)

The `find_editable_artifact_references` pattern (`__editable__|dist-info|editable`) matched **zero** files, and `find_ci_install_commands` matched **zero** files. So there is no committed build output, no `pip install -e` log, no `.dist-info` directory, and no `__editable__*.py` / `*.pth` file to inspect. Everything below is the mechanism that setuptools ≥ 68 applies to *this* configuration — it is not directly observable in the repo snapshot.

## 1. Backend selection (PEP 517 / PEP 660)

`pyproject.toml:3` declares `build-backend = "setuptools.build_meta"`. When pip/uv/build sees this, it creates an isolated build env from `requires` (`pyproject.toml:2`, `setuptools>=68.0` — 68 is the release where PEP 660 editable builds became the default path) and imports the backend module. The relevant hook entry points in `setuptools.build_meta` are:

- `get_requires_for_build_wheel` / `get_requires_for_build_editable` — extra build deps (e.g. `wheel`).
- `build_wheel(wheel_directory, config_settings=None, metadata_directory=None)` — produces a normal wheel.
- `build_editable(...)` — produces an **editable wheel** (PEP 660). This is the hook that produces the `__editable__` artifacts.
- `prepare_metadata_for_build_wheel` / `..._editable` — can emit a `.dist-info` dir alone, without a wheel.

`pip install -e .` calls `build_editable`; `pip install .` / `uv build` call `build_wheel`. Both go through the same setuptools `Distribution` object, which is constructed from the `pyproject.toml` metadata.

## 2. From `[project]` to `.dist-info/`

The normalized project name is derived from `pyproject.toml:6` (`ftl-reasons` → `ftl_reasons`), so the metadata directory is named:

```
ftl_reasons-0.59.0.dist-info/
```

Inside that directory, the following files are generated for this project:

| File in `.dist-info/` | Source in this repo |
|---|---|
| `METADATA` | `[project]` block: `Name: ftl-reasons`, `Version: 0.59.0`, `Summary: Reasons — automatic belief retraction…` (`pyproject.toml:7-8`), `Requires-Python: >=3.10` (`pyproject.toml:10`), the empty `dependencies = []` (`pyproject.toml:11`), and one `Provides-Extra:` + `Requires-Dist:` pair per entry in `[project.optional-dependencies]` (`pyproject.toml:13-23`: `test`, `pg`, `test-pg`, `cluster`, `mcp`, `api`, `vertex`, `langfuse`, `openai`, `llm`), plus the readme body rendered into the long description. |
| `entry_points.txt` | `[project.scripts]` at `pyproject.toml:27-29` → `[console_scripts]` with `reasons = reasons.cli:main` and `reasons-mcp = reasons.mcp_server:main`. |
| `top_level.txt` | The two package roots declared at `pyproject.toml:31`: `reasons` and `reasons_lib`. |
| `WHEEL` | Setuptools-generated; contains `Wheel-Version: 1.0`, `Generator: setuptools (<version>)`, `Root-Is-Purelib: true` (this is a pure-Python project). |
| `RECORD` | SHA-256 hashes + sizes for every file in the wheel, including these metadata files. |
| `direct_url.json` | Added by pip (not setuptools) on install, pointing back at the source directory with `"dir_info": {"editable": true}` for editable installs. |

The `.dist-info` is produced **whether or not the install is editable** — that's why `pip show ftl-reasons` works identically after `pip install .` and `pip install -e .`.

## 3. From `build_editable` to `__editable__` artifacts

The `build_editable` hook has *two* strategies, and it picks one based on the `Distribution` topology:

- **`.pth`-only ("lenient") mode** — when the package layout is simple (no `package_dir` remapping, no need to hide non-package top-level dirs), setuptools emits a single `.pth` file whose contents are the project root. Python's `site` module reads the `.pth` at interpreter startup and appends the path to `sys.path`. Nothing named `__editable__` is generated in that case.
- **Finder mode ("strict" / "compat")** — when the mapping is non-trivial, or when the user passes `--config-settings editable_mode=strict`, setuptools writes **two** artifacts into the installation's `site-packages`:
  1. `__editable__.ftl_reasons-0.59.0.pth` — a one-liner: `import __editable___ftl_reasons_0_59_0_finder; __editable___ftl_reasons_0_59_0_finder.install()`.
  2. `__editable___ftl_reasons_0_59_0_finder.py` — a `MetaPathFinder` module containing a `MAPPING` dict of `{top_level_package_name: absolute_path_to_source_dir}` and an `install()` function that registers the finder on `sys.meta_path`.

For **this** project, the explicit package list `packages = ["reasons", "reasons_lib"]` at `pyproject.toml:31` is exactly the kind of non-trivial configuration that pushes setuptools toward **finder mode**: the `MAPPING` in the generated `__editable___ftl_reasons_0_59_0_finder.py` would look like

```python
MAPPING = {
    'reasons':     '/abs/path/to/repo/reasons',
    'reasons_lib': '/abs/path/to/repo/reasons_lib',
}
```

…so `import reasons.cli` and `import reasons_lib.storage` resolve to the source tree, but `tests/` and any other top-level directory are **not** importable — which is the whole point of strict editable mode. In contrast, plain `.pth` mode would have exposed the entire repo root on `sys.path`.

Either way, the editable wheel still ships a complete `.dist-info/` (same files as §2), **plus** whichever `__editable__*` files were chosen. The `.dist-info` is what makes the install visible to `importlib.metadata`; the `__editable__*` artifacts are what make the *imports* resolve to the source tree instead of to a copied package.

## 4. What the observations cannot confirm

- Whether the user actually installs editable (the repo has no `pip install -e` call in CI — `find_ci_install_commands` returned 0 matches, so likely not exercised by any checked-in workflow).
- Whether setuptools chose `.pth`-only or finder mode at install time (that depends on the `--config-settings`, if any).
- The exact `RECORD` hashes, `WHEEL` generator string, and `direct_url.json` contents — none of these files are present in the snapshot.

To verify, the maintainer would need to run `pip install -e . --config-settings editable_mode=strict` and inspect `site-packages/__editable__*` plus `site-packages/ftl_reasons-0.59.0.dist-info/`.

## Topics to Explore

- [file] `pyproject.toml` — The only build configuration in the repo; lines 2–3 select the backend, line 31 constrains the editable finder's `MAPPING`
- [general] `setuptools editable_wheel` — The `setuptools/command/editable_wheel.py` command that emits the `.pth` and `__editable__*finder.py` files; reading it explains when finder mode is chosen
- [general] `PEP 660 build_editable` — The hook contract `setuptools.build_meta` implements; explains why an editable wheel is a real wheel with `.dist-info`
- [general] `dist-info-contents` — Install the project and inspect `ftl_reasons-0.59.0.dist-info/METADATA`, `entry_points.txt`, `top_level.txt`, `RECORD` to confirm the mapping in §2
- [file] `reasons/cli.py` — The target of the `reasons = "reasons.cli:main"` entry point declared at `pyproject.toml:27`

## Beliefs

- `build-backend-is-setuptools-build-meta` — `pyproject.toml:3` sets `build-backend = "setuptools.build_meta"`, so pip invokes `setuptools.build_meta.build_wheel` for sdist/wheel builds and `build_editable` for `pip install -e`.
- `setuptools-requires-at-least-68` — `pyproject.toml:2` pins `setuptools>=68.0`, the version whose default editable install path is PEP 660 `build_editable` rather than legacy `setup.py develop`.
- `project-declares-two-packages` — `pyproject.toml:31` lists exactly `["reasons", "reasons_lib"]`, so the editable finder's `MAPPING` (if finder mode is used) will contain exactly those two top-level names and will not expose `tests/`.
- `project-metadata-produces-dist-info` — The `[project]` block at `pyproject.toml:6-23` (name `ftl-reasons`, version `0.59.0`, extras) is rendered into `ftl_reasons-0.59.0.dist-info/METADATA` on both normal and editable installs.
- `project-scripts-produces-entry-points-txt` — `[project.scripts]` at `pyproject.toml:27-29` produces `entry_points.txt` inside the `.dist-info` with `reasons` and `reasons-mcp` console-script entries, which is what installs the executables into `bin/`.
