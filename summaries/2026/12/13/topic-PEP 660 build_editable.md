---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: The hook contract `setuptools.build_meta` implements; explains why an editable wheel is a real wheel with `.dist-info`

# `setuptools.build_meta` and the editable wheel

## 1. What this repo actually declares

`pyproject.toml` builds a two-part contract, and only the first two lines matter to the *backend* question:

```toml
# pyproject.toml
[build-system]
requires = ["setuptools>=68.0"]        # line 2 (per grep)
build-backend = "setuptools.build_meta" # line 3
```

A small caveat on the observation dump: `read_project_build_configuration` reports `total_lines: 35` but returns 34 lines starting at line 1, and the returned text begins with `requires = ...` while the grep hits place `requires` at line 2 and `[tool.setuptools]` at line 30. So the `[build-system]` table header on line 1 was dropped from the excerpt; the grep line numbers are authoritative.

Everything else in the file is *input data* for the backend, not the hook contract:

| `pyproject.toml` | Line(s) | Consumed by | Ends up as |
|---|---|---|---|
| `[project]` name/version/requires-python/dependencies | 5–18 | setuptools' PEP 621 reader | `METADATA` inside `.dist-info` |
| `[project.optional-dependencies]` | 12–18 | same | `Provides-Extra:` + `Requires-Dist: ...; extra == "..."` |
| `[project.scripts]` `reasons`, `reasons-mcp` | 25–27 | same | `entry_points.txt` inside `.dist-info` |
| `[tool.setuptools] packages` | 30–31 | `build_py` | which packages get mapped into the install |

And the only editable-install reference in the repo is the contributor workflow:

```bash
pip install -e ".[test]"   # CONTRIBUTING.md:13
```

There are **zero** `editable` or `dist-info` references in the source (`find_editable_install_references` = 0, `find_dist_info_references` = 0). That's expected, not a gap: `.dist-info` is created in `site-packages` at install time, not in the source tree.

One name collision worth flagging so nobody chases the wrong symbol: `reasons/metadata.py:24` defines a function called `build_meta`, imported by `reasons/export_card.py:3`, `reasons/export_markdown.py:3`, `reasons/api.py:24`, `reasons/pg.py:1423`, `reasons/storage.py:13`. That is the app's own metadata builder (used at `api.py:1943`, `pg.py:1433`, `export_card.py:46`). It has **nothing** to do with `setuptools.build_meta`. The grep at `find_setuptools_build_backend_references` conflates them; only `pyproject.toml:3` is the build backend.

## 2. The hook contract

PEP 517 splits building into two processes:

- **Frontend** — pip/uv/build. Runs in the *user's* interpreter. It reads `[build-system]`, creates an isolated build environment from `requires`, installs `setuptools>=68.0`, then imports `setuptools.build_meta` **inside that environment** and calls hooks. It never imports the project itself.
- **Backend** — `setuptools.build_meta`, a module with module-level functions. It knows how to turn this source tree into an sdist/wheel/metadata, and it talks back to the frontend only by return values and by writing files where told.

The contract is a fixed, versioned set of module-level callables that the frontend may invoke in a subprocess:

| Hook | Mandatory? | What `setuptools.build_meta` does here |
|---|---|---|
| `get_requires_for_build_wheel(config_settings)` | optional | returns extra build deps beyond line 2 (usually `[]` for this pure-Python project) |
| `get_requires_for_build_sdist(...)` | optional | same, for the sdist path |
| `prepare_metadata_for_build_wheel(metadata_directory, config_settings)` | optional | writes `<name>-<version>.dist-info/` **without** building the wheel; pip uses this for dependency resolution |
| `build_wheel(wheel_directory, config_settings, metadata_directory=None)` | **required** | writes `ftl_reasons-0.59.0-py3-none-any.whl` into `wheel_directory` |
| `build_sdist(sdist_directory, config_settings)` | **required** | writes `ftl_reasons-0.59.0.tar.gz` |
| `get_requires_for_build_editable(...)` | optional (PEP 660) | extras for the editable path |
| `prepare_metadata_for_build_editable(metadata_directory, ...)` | optional (PEP 660) | editable `.dist-info`, no wheel |
| `build_editable(wheel_directory, config_settings, metadata_directory=None)` | optional (PEP 660) | writes the editable wheel |

That's the whole contract: the frontend requires exactly two functions (`build_wheel`, `build_sdist`), everything else is a capability the backend advertises by existing. A backend missing an optional hook simply means the frontend falls back (e.g. no `build_editable` → PEP 660 unavailable; no `prepare_metadata_*` → pip must build a full wheel to read metadata).

`setuptools>=68.0` on line 2 is the version gate for that contract: PEP 621 `[project]` table support landed in setuptools 61, and the PEP 660 hooks `build_editable` / `prepare_metadata_for_build_editable` landed in 64. So the pin guarantees both the metadata mapping in §1 and the editable path below. There is no `wheel` in `requires` because modern setuptools is itself the `bdist_wheel` provider.

There is also `setuptools.build_meta:__legacy__` — the same hooks with slightly different config defaults, for projects with no `pyproject.toml`. This project doesn't use it; `pyproject.toml:3` names the plain module.

## 3. Why an editable install is a wheel at all

Before PEP 660, `pip install -e .` was an out-of-contract escape hatch: pip ran `setup.py develop`, which mutated `site-packages` behind the frontend's back — no `RECORD`, no reliable uninstall, no isolation. PEP 660 closed the hole by making the editable path go through the *same* unit of exchange as everything else: **the backend must return a wheel path**.

So `pip install -e ".[test]"` (CONTRIBUTING.md:13) resolves to:

1. pip builds an isolated env from `pyproject.toml:2` and installs `setuptools>=68.0`.
2. pip calls `build_editable(wheel_directory, ...)`.
3. setuptools assembles a wheel with the normal name/tag (`ftl_reasons-0.59.0-py3-none-any.whl`) and returns its path.
4. pip installs that wheel with its ordinary wheel installer, writing `RECORD`.

Step 3 is the key: setuptools does **not** invent an "editable archive". It changes only the *payload* — instead of copying `reasons/` and `reasons_lib/` into `site-packages`, it drops a `.pth` file (and, for mapped/namespace layouts, a `__editable___*_finder.py` with a `MAPPING` dict installed as a `MetaPathFinder`). Importing `reasons` then resolves to the working tree. The `"[test]"` part is unrelated to editability — it's a normal extra marker (`extra == "test"`) read from `[project.optional-dependencies]` at lines 12–18, which is why `pytest`, `pytest-cov` and `pyyaml` get pulled in.

The content differences are confined to `Root-Is-Purelib`, the `.pth`/finder module, and `RECORD`. Because that content embeds absolute paths to your checkout, an editable wheel is a build artifact only — PEP 660 forbids uploading or caching it, which is why it never appears in a wheelhouse.

## 4. Why it still has `.dist-info`

`.dist-info` is not a wheel-of-a-certain-flavour directory; it is a **mandatory component of every wheel**, editable or not, defined by the binary distribution format spec. It is what makes an installed distribution *discoverable* and *removable*. So the editable wheel for this project contains, alongside the `.pth`:

- `METADATA` — `Name: ftl-reasons`, `Version: 0.59.0`, `Requires-Python: >=3.10`, `Requires-Dist` lines, generated from `pyproject.toml:5–18`. This is what `importlib.metadata.version("ftl-reasons")` reads, and why dependency resolution can see the project in `pip list`.
- `WHEEL` — wheel format version, tags, `Root-Is-Purelib: true`.
- `entry_points.txt` — `console_scripts` `reasons = reasons.cli:main` and `reasons-mcp = reasons.mcp_server:main`, generated from `pyproject.toml:25–27`. Editable-ness doesn't skip script generation; the script shims in `bin/` are created exactly as for a normal install.
- `RECORD` — the hash/`size=`-less entry list, including the `.pth`. This is what makes `pip uninstall ftl-reasons` actually remove the editable hook and the dist-info rather than leaving litter (the old `setup.py develop` failure mode).
- `top_level.txt`, and for namespace-style layouts `direct_url.json` from the frontend recording that the install came from a local path.

The same is true one step earlier: `prepare_metadata_for_build_editable` returns a **bare `.dist-info` directory** with no wheel at all — this is the backend's way of saying "here is the metadata, resolve dependencies against it before you bother building anything." So `.dist-info` existing without a wheel is normal and expected, and its existence inside an editable wheel is not a quirk but the format's invariant.

Net: "editable" is a property of the *installed payload* (`.pth`/finder pointing at source), not of the *distribution format*. The `.dist-info` is what makes the install a first-class citizen of pip's world — resolvable, listable, and uninstallable — and it is present precisely because the editable path produces a conforming wheel instead of bypassing the wheel format.

## 5. What the observations don't tell us

- The actual generated wheel contents and tag were not inspected — only inferred from `pyproject.toml:3` and the pure-Python layout. Verify with `python -m build --wheel` and `unzip -l`, or `pip install -e . --no-deps -v` to see the backend calls echoed.
- Whether the developer workflow uses pip (CONTRIBUTING.md:13) or `uv` (README mentions `uv tool install`, `uvx`) — both are PEP 517 frontends, but the `uv` editable strategy differs.
- `[tool.setuptools] packages = ["reasons", "reasons_lib"]` (line 31) is an explicit allow-list, so the editable mapping covers only those two import roots. Confirm nothing in `tests/` relies on being importable as a package.

## Topics to Explore

- [file] `pyproject.toml` — The `[build-system]` table and the `[project]`→`.dist-info` mapping are all declared here; line 2 gates PEP 517/660 support and line 31 gates which packages the editable finder maps.
- [file] `CONTRIBUTING.md` — Line 13 is the only `pip install -e ".[test]"` in the repo; trace how the `test` extra and the editable hook combine in one command.
- [general] `pep-660-editable-wheel-internals` — Compare setuptools' two strategies: a plain `.pth` with a path vs. `__editable___<pkg>_finder.py` with a `MAPPING` dict used when packages must be remapped.
- [function] `reasons/metadata.py:build_meta` — Disambiguate this application-level metadata builder from `setuptools.build_meta`; it's imported at `api.py:24`, `pg.py:1423`, `storage.py:13`, `export_card.py:3`, `export_markdown.py:3`.
- [general] `wheel-dist-info-layout` — Enumerate `METADATA`, `WHEEL`, `RECORD`, `entry_points.txt`, `top_level.txt` and map each back to the exact `pyproject.toml` lines that produce it.

## Beliefs

- `build-backend-declaration-selects-setuptools-build-meta` — `pyproject.toml:3` naming `setuptools.build_meta` is what makes any PEP 517 frontend call `build_wheel`/`build_sdist` on that module instead of running `setup.py`.
- `setuptools-68-requirement-enables-pep-660-editable-builds` — The `requires = ["setuptools>=68.0"]` pin at `pyproject.toml:2` guarantees `build_editable` and `prepare_metadata_for_build_editable` exist (PEP 660 hooks shipped in setuptools 64).
- `project-table-produces-dist-info-metadata` — The `[project]` table at `pyproject.toml:5–18` is the sole source for `METADATA` (`Name`, `Version: 0.59.0`, `Requires-Python: >=3.10`, `Requires-Dist`), which is why the editable install is still visible to `importlib.metadata.version`.
- `project-scripts-produce-entry-points-txt` — `[project.scripts]` at `pyproject.toml:25–27` generates `entry_points.txt` in `.dist-info`, so `reasons` and `reasons-mcp` console scripts are installed identically for editable and non-editable installs.
- `setuptools-packages-list-restricts-editable-mapping` — `[tool.setuptools] packages = ["reasons", "reasons_lib"]` at `pyproject.toml:31` limits the editable import mapping to those two roots; other directories are not importable from the editable install.
- `reasons-metadata-build-meta-is-unrelated-to-build-backend` — `reasons/metadata.py:24` defines an application-level `build_meta` used by `api.py`, `pg.py`, `storage.py`, `export_card.py`, `export_markdown.py`; it shares only a name with `setuptools.build_meta`.
