---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: Search installed packages, plugins, and historical pickles outside this repo for `reasons_lib` references.

## What this task actually asks for

The instruction is an **outward-facing search task**: the repo already documents `reasons_lib` as a compatibility alias, so the next question is whether anything *outside* this checkout still depends on the `reasons_lib` import path — third-party installed distributions, plugin entry points, and pickled objects whose module paths embed `reasons_lib.*`.

The observations provided are all **in-repo** evidence. They establish *why* the external search matters, but they do **not** contain the actual search results (no installed-distribution list, no `importlib.metadata.entry_points()` dump, no pickle inventory). So the answer below separates what the repo proves from what the task still needs to discover.

## What the repo evidence establishes

**1. `reasons_lib` is a pure backwards-compat shim.**
`reasons_lib/__init__.py` is three lines:

```python
"""Backwards-compatibility shim — use ``import reasons`` instead."""
from reasons import *  # noqa: F401,F403
```

`CLAUDE.md:35` documents it as "backwards-compat shim — re-exports from `reasons/`", and `CLAUDE.md:24` says `reasons/` is "importable as `import reasons` (also aliased as reasons_lib for backwards compat)". `CHANGELOG.md:136` shows `reasons_lib.api` was a public Python API layer.

**2. It ships in the wheel.**
`pyproject.toml:31` — `packages = ["reasons", "reasons_lib"]`. Distribution name is `ftl-reasons` (`pyproject.toml:6`), version `0.58.0`.

**3. No `reasons_lib` console scripts or entry points are declared.**
`[project.scripts]` maps only `reasons` → `reasons.cli:main` and `reasons-mcp` → `reasons.mcp_server:main` (`pyproject.toml:28-30`). The `plugin_entry_point_config` scan returned **0 matches** for `entry_point|entry-points|plugins|plugin` in the repo. So this project neither declares nor consumes plugin entry points today.

**4. No pickle usage in this repo.**
`pickle_usage_sites` returned **0 matches** for `pickle|cloudpickle|\.pkl|\.pickle`. That is an *absence in source*, not proof that historical pickles don't exist on operators' disks or in serialized caches.

**5. There used to be many `reasons_lib.*` submodules.**
`.forge/proposed-entries.json` lines 2–14 enumerate documentation entries for `reasons_lib.__init__`, `reasons_lib.api`, `reasons_lib.check_stale.check_stale`, `reasons_lib.cli`, `reasons_lib.compact`, `reasons_lib.derive`, `reasons_lib.import_agent`, `reasons_lib.network._justification_valid`, `reasons_lib.network._propagate`, `reasons_lib.network.add_nogood`, `reasons_lib.network.challenge`, `reasons_lib.network`, and `reasons_lib.storage`. That historical module tree matters because **pickle stores `module.qualname`**; an old pickle of `reasons_lib.network.Network` will try `import reasons_lib.network` on load.

## Why the external search is non-trivial

Two concrete risks the observations expose:

- **The shim only exports what `reasons` exports at top level.** `reasons/__init__.py`'s observed `from_imports` list contains only `dataclasses: dataclass, field`, so `from reasons import *` re-exports a shallow surface. Unpickling `reasons_lib.api` or `reasons_lib.network.Network` would require the submodule `reasons_lib/api.py` or `reasons_lib/network/` to exist — and only `reasons_lib/__init__.py` is shown. Submodule paths from the `.forge/proposed-entries.json` list are therefore the highest-probability external breakages.
- **No entry-point surface exists to interrogate in-repo**, so any plugin reliance on `reasons_lib` lives in *other* distributions' `entry_points.txt` inside their `*.dist-info` directories.

## How the external search should be performed

**Installed packages.** Enumerate distributions rather than guessing paths:
```python
import importlib.metadata as md
for dist in md.distributions():
    for f in dist.files or []:
        if "reasons_lib" in str(f):
            print(dist.metadata["Name"], f)
```
Also grep site-packages for string hits (`grep -rn "reasons_lib" $(python -c "import site;print(' '.join(site.getsitepackages()))")`), including `*.dist-info/RECORD`, `METADATA`, and lockfiles (`requirements.txt`, `poetry.lock`, `uv.lock`).

**Plugins.** Dump every entry point group and inspect the dotted value strings:
```python
for ep in md.entry_points():
    if "reasons_lib" in ep.value or "reasons_lib" in ep.module:
        print(ep.group, ep.name, ep.value)
```
Check the well-known groups (`console_scripts`, `pytest11`, `mcp.*` given the `mcp` extra at `pyproject.toml:19`) plus any project-specific group.

**Historical pickles.** Do **not** use bare `pickle.load` on untrusted files. Instead scan magic bytes (`\x80\x04`, `\x80\x05`), and audit class references with a restricted `Unpickler` that overrides `find_class` to *log* `reasons_lib.*` without importing. Cover `.pkl`, `.pickle`, `joblib`, `shelve`, `dill`, `cloudpickle`, and `.ipynb` embedded outputs.

**Other serialized state.** `__pycache__/*.pyc` (module path baked into the header), Jupyter checkpoints, and any Forge belief store produced by the `.forge/report.json` pipeline (`260` proposed from `17` entries) if that pipeline persists objects.

## What is missing from the observations

The task cannot be completed from these inputs alone. Missing artifacts: (a) `pip list` / `importlib.metadata.distributions()` output for the runtime environment, (b) an `entry_points()` enumeration, (c) a filesystem/bytecode scan outside the repo, and (d) contents of `reasons/__init__.py` beyond the `dataclasses` import — needed to know exactly which names `from reasons import *` re-exports and therefore which `reasons_lib` references remain resolvable.

## Topics to Explore

- [file] `pyproject.toml` — Lines 28–33 define the distribution name, console scripts, and the two packaged modules; the boundary any external search must reconcile against.
- [file] `reasons_lib/__init__.py` — The entire shim is three lines; confirms `import *`-only re-export with no submodule stubs.
- [file] `.forge/proposed-entries.json` — Lines 2–14 list the historical `reasons_lib.*` submodule tree (`api`, `network`, `storage`, `derive`, …) that external pickles could reference.
- [general] `pickle-module-path-audit` — Plan for scanning `.pkl`/joblib/shelve files with a restricted `Unpickler.find_class` logger before any real load.
- [general] `entry-points-scan` — Enumeration strategy across `console_scripts`, `pytest11`, and `mcp.*` groups to find plugins importing `reasons_lib`.

## Beliefs

- `reasons_lib-is-a-backwards-compatibility-shim` — `reasons_lib/__init__.py` re-exports `reasons` via `from reasons import *` and contains no other code.
- `ftl-reasons-ships-both-reasons-and-reasons_lib` — `pyproject.toml:31` packages both top-level modules in the `ftl-reasons` wheel.
- `reasons-has-no-declared-plugin-entry-points` — Repo scan for `entry_point|entry-points|plugins|plugin` returned 0 matches.
- `reasons-has-no-in-repo-pickle-usage` — Repo scan for `pickle|cloudpickle|.pkl|.pickle` returned 0 matches, leaving external pickle risk unmeasured.
- `reasons_lib-historically-exposed-submodules` — `.forge/proposed-entries.json` lines 2–14 enumerate `reasons_lib.api`, `reasons_lib.network.*`, `reasons_lib.storage`, etc., so old pickles may embed those module paths.
- `console-scripts-map-to-reasons-not-reasons_lib` — `pyproject.toml:28-30` binds `reasons` and `reasons-mcp` to `reasons.cli:main` and `reasons.mcp_server:main` only.
