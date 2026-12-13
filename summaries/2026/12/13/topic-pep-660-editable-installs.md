---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: Explains how modern editable installs create `.pth`/finder files and accompanying `.dist-info` metadata.

# How modern editable installs work — and how this project lands in that machinery

## First, a boundary check

The repository as observed contains **none** of the artifacts in question:

- `search_editable_metadata_terms` looked for `editable|__editable__|\.pth|dist-info|finder` and returned **0 matches**.
- The only editable-related hit in the whole repo is a shell command a human runs: `CONTRIBUTING.md:13` → `pip install -e ".[test]"`.

That is expected and correct. `.pth` files, `__editable__*` finder modules and `.dist-info` directories are **produced at install time into `site-packages`**, not into the source tree. What the repo *does* contain is the input that determines their contents and filenames: the build backend declaration and the project metadata in `pyproject.toml`.

So the explanation below is the mechanism, pinned to the concrete values this project feeds into it.

---

## 1. What actually happens when someone runs the install command

`CONTRIBUTING.md:13`:

```bash
pip install -e ".[test]"
```

`-e` / `--editable` makes pip call the **PEP 660** editable hook on the build backend instead of the classic `build_wheel` hook. The backend is declared in `pyproject.toml:1-3`:

```toml
[build-system]
requires = ["setuptools>=68.0"]        # line 2
build-backend = "setuptools.build_meta" # line 3
```

So **setuptools** (≥68, per line 2) owns the whole layout decision. No custom `build_editable` hook exists in this repo — the pattern search for `editable|finder|.pth` found nothing, so there is no override.

The backend returns an *editable wheel* named roughly:

```
ftl_reasons-0.59.0-0.editable-py3-none-any.whl
```

Note the `0.editable` build tag — the wheel filename itself advertises that this is not real code, and the tag is derived from `name` + `version` at `pyproject.toml:5-6` (`ftl-reasons`, `0.59.0`).

pip then unpacks that wheel into `site-packages` like any other wheel. The wheel contains only two kinds of payload: **(a)** a `.pth` file, optionally plus a finder module, and **(b)** a `<dist-info>` metadata directory.

---

## 2. Artifact family A: the `.pth` (and usually a finder)

### 2a. The simple/"static" form

If the project layout is simple — top-level packages sitting directly next to `pyproject.toml`, addressable by a single root path — setuptools emits a one-line `.pth` file whose only line is a bare filesystem path:

```
# site-packages/__editable__.ftl_reasons-0.59.0.pth
/home/you/git/ftl-reasons
```

`site.py` processes `site-packages/*.pth` at interpreter startup and appends every non-`import` line to `sys.path`. Result: `import reasons` resolves to `/home/you/git/ftl-reasons/reasons`.

The cost is that **the whole project root is now on `sys.path`**, so `tests/`, `docs/`, `scripts/` etc. become importable too. That is the classic pre-2023 behaviour, just moved out of `easy-install.pth`.

### 2b. The finder / meta-path form

When the layout is not representable by one path (src-layout, namespace packages, or an explicit non-trivial mapping), setuptools emits **two** files:

```
# site-packages/__editable__.ftl_reasons-0.59.0.pth
import __editable___ftl_reasons_0_59_0_finder; __editable___ftl_reasons_0_59_0_finder.install()
```

and the module it imports (name mangled because module names cannot contain `.` or `-`):

```python
# site-packages/__editable___ftl_reasons_0_59_0_finder.py  (sketch)
import sys
from importlib.machinery import ModuleSpec
from importlib.util import spec_from_file_location
from pathlib import Path

MAPPING = {                                     # <- built from these two names
    'reasons':     '/home/you/git/ftl-reasons/reasons',
    'reasons_lib': '/home/you/git/ftl-reasons/reasons_lib',
}
NAMESPACES = {}                                 # setuptools namespaces, if any

class _EditableFinder:
    @classmethod
    def find_spec(cls, fullname, path=None, target=None):
        if fullname in MAPPING:                 # top-level: reasons, reasons_lib
            return cls._find_spec(fullname, Path(MAPPING[fullname]))
        for pkg, pkg_path in reversed(list(MAPPING.items())):
            if fullname.startswith(f"{pkg}."):  # submodules: reasons.cli, ...
                rest = fullname[len(pkg) + 1:].split(".")
                return cls._find_spec(fullname, Path(pkg_path, *rest))
        return None

def install():
    if not any(f is _EditableFinder for f in sys.meta_path):
        sys.meta_path.append(_EditableFinder)   # appended, not inserted
```

Three details worth internalising:

1. **`.pth` lines beginning with `import ` are `exec`'d**, not treated as paths. That single fact is what allows an editable install to run code at interpreter startup. It also means `python -S`, `PYTHONNOUSERSITE`, or a `sitecustomize` that resets `sys.meta_path` will break the editable install.
2. **The finder is appended to `sys.meta_path`**, i.e. after the normal `PathFinder`. A real (non-editable) copy of `reasons` installed in `site-packages` therefore *wins* over the source tree — a common source of "my edits aren't taking effect".
3. **Only the mapped names are intercepted.** Everything else in the project root stays unimportable. That is the whole point of the finder over the bare `.pth`.

`NAMESPACES` handling adds a `sys.path_hooks` entry and a `PATH_PLACEHOLDER` sentinel entry in `sys.path` — not relevant here, since `[tool.setuptools]` at `pyproject.toml:30-31` declares two ordinary packages.

### Which form does *this* project get?

`pyproject.toml:30-31`:

```toml
[tool.setuptools]
packages = ["reasons", "reasons_lib"]
```

There is **no `package-dir` mapping**, so both packages are presumed to live at the project root (flat layout). That is the "simple layout" condition, which recent setuptools prefers to satisfy with the **static `.pth` (form 2a)** pointing at the project root. Forcing the finder is a flag away:

```bash
pip install -e ".[test]" --config-settings editable_mode=strict
```

Caveat, stated plainly: exact strategy selection (`_StaticPth` vs `_LinkTree` vs `_TopLevelFinder`) varies across setuptools releases between 64 and 71+, and the observations don't include a generated `site-packages` listing. The **inputs** are visible (`pyproject.toml:30-31`); the **output** must be verified locally.

---

## 3. Artifact family B: the `.dist-info` directory

The editable wheel carries a full metadata directory, named from `pyproject.toml:5-6`:

```
site-packages/ftl_reasons-0.59.0.dist-info/
```

Contents and where each field comes from:

| File | Content | Source in this repo |
|---|---|---|
| `METADATA` | `Name: ftl-reasons`, `Version: 0.59.0`, `Requires-Python: >=3.10`, `Provides-Extra: test, pg, test-pg, cluster, mcp, api, vertex, langfuse, openai, llm`, plus `Requires-Dist: pytest; extra == "test"` etc. | `pyproject.toml:5-6`, `:11`, `:13-23` |
| `WHEEL` | `Wheel-Version: 1.0`, `Root-Is-Purelib: true`, `Tag: py3-none-any`, generator string naming the setuptools version | backend choice, `pyproject.toml:2` |
| `entry_points.txt` | `[console_scripts]` with `reasons = reasons.cli:main` and `reasons-mcp = reasons.mcp_server:main` | `pyproject.toml:25-27` |
| `top_level.txt` | `reasons` <br> `reasons_lib` | `pyproject.toml:31` (setuptools-specific) |
| `RECORD` | one line per installed file: `path,sha256=<b64>,<size>` | generated |
| `direct_url.json` | `{"url": "file:///home/you/git/ftl-reasons", "dir_info": {"editable": true}}` (PEP 610) | written by pip/uv, not the backend |
| `INSTALLER` | `pip` (or `uv`) | written by the installer |
| `REQUESTED` | empty marker file, present because the user asked for this dist explicitly | installer |

### Why `RECORD` is the load-bearing file

`RECORD` enumerates **every** file the install created, including the generated ones:

```
__editable__.ftl_reasons-0.59.0.pth,sha256=...,142
__editable___ftl_reasons_0_59_0_finder.py,sha256=...,3187
../../../bin/reasons,sha256=...,215
../../../bin/reasons-mcp,sha256=...,219
ftl_reasons-0.59.0.dist-info/METADATA,sha256=...,2048
...
ftl_reasons-0.59.0.dist-info/RECORD,,
```

That is precisely how `pip uninstall ftl-reasons` knows to delete the `.pth` and the finder module. There is no `__init__.py` copy, no `egg-link`, no `easy-install.pth` mutation — the editable install is *fully described* by the files it wrote, and uninstall is a pure `RECORD` replay.

### Why `direct_url.json` matters

It is what makes `pip freeze` print `-e git+file:///.../ftl-reasons#egg=ftl-reasons` instead of a bare `ftl-reasons==0.59.0`, and what lets tooling like `uv pip compile` distinguish a local editable from an index artifact.

### The metadata is a snapshot

`METADATA` is frozen at install time. Bumping `version` at `pyproject.toml:6`, adding an extra at `:13-23`, or adding a script at `:25-27` has **no effect** until you re-run the command at `CONTRIBUTING.md:13`. Editing `reasons/cli.py` takes effect instantly; editing the scripts table does not.

---

## 4. Runtime flow, end to end

```
interpreter start
  └─ site.py scans site-packages/*.pth
       └─ __editable__.ftl_reasons-0.59.0.pth
            ├─ static form:  sys.path.append('/home/you/git/ftl-reasons')
            └─ finder form:  import __editable___…_finder; ….install()
                              └─ sys.meta_path.append(_EditableFinder)

import reasons
  └─ sys.meta_path … PathFinder (miss) … _EditableFinder (hit)
       └─ ModuleSpec for /home/you/git/ftl-reasons/reasons/__init__.py

reasons (console script)
  └─ wrapper generated from dist-info/entry_points.txt
       └─ from reasons.cli import main; sys.exit(main())
```

The console-script wrappers are the place where the finder is *first exercised in anger*: `reasons` at `pyproject.toml:26` and `reasons-mcp` at `:27` both go through the import hook on every invocation.

---

## 5. What the observations cannot tell you

The observations give the **declarations** but not the **results**. To close the gap, run:

```bash
python -c "import site,glob,os; p=site.getsitepackages()[0]; print(*sorted(glob.glob(p+'/__editable__*')+glob.glob(p+'/ftl_reasons*')), sep='\n')"
python -m pip show -f ftl-reasons          # reads dist-info; lists RECORD
cat "$(python -c 'import site;print(site.getsitepackages()[0])')"/__editable__.ftl_reasons-0.59.0.pth
python -c "import sys; print([type(f).__name__ for f in sys.meta_path])"
```

Also missing: whether `.github/workflows/tests.yml` installs editable or from a built wheel. If it builds a wheel, the finder path is never exercised in CI, and editable-only breakage (e.g. a module importable from source but absent from `packages` at `pyproject.toml:31`) would slip through.

---

## Topics to Explore

- [file] `pyproject.toml` — Lines 30-31 are the sole input to the generated `MAPPING`/static `.pth`; line 2 pins the setuptools version that decides which of the three editable strategies runs.
- [file] `CONTRIBUTING.md` — Line 13 is the only place in the repo that invokes the PEP 660 `build_editable` hook; check whether any other doc suggests a non-editable install and drifts from it.
- [general] `setuptools-editable-strategies` — The `_StaticPth` / `_LinkTree` / `_TopLevelFinder` selection logic in setuptools' `editable_wheel.py`; this is what determines whether you get a one-line `.pth` or a `__editable__*_finder.py`.
- [file] `.github/workflows/tests.yml` — Verify whether CI installs editable or from a wheel; the answer determines whether the finder/meta-path path has any test coverage at all.
- [general] `pep-660-build-editable` — The backend hook contract (`build_editable`, `prepare_metadata_for_build_editable`) that pip and uv implement against, and why `editable_mode=compat` exists as an escape hatch.

## Beliefs

- `editable-artifacts-are-generated-not-committed` — The repository contains zero matches for `editable`, `__editable__`, `.pth`, `dist-info` or `finder`; every such file is created in `site-packages` at install time.
- `build-backend-is-setuptools-build-meta` — `pyproject.toml:2-3` declares `requires = ["setuptools>=68.0"]` and `build-backend = "setuptools.build_meta"`, so all editable layout decisions belong to setuptools, not to any in-repo hook.
- `explicit-package-list-drives-finder-mapping` — `pyproject.toml:31` names exactly `reasons` and `reasons_lib`, so any generated finder's `MAPPING` has precisely those two top-level keys and nothing else from the project root is importable.
- `project-scripts-produce-entry-points-txt` — `pyproject.toml:25-27` generates `entry_points.txt` inside `ftl_reasons-0.59.0.dist-info` and two console-script wrappers that import through the editable hook on every run.
- `dist-info-record-enables-uninstall` — The `.dist-info/RECORD` enumerates the generated `.pth` and `__editable__*_finder.py`, which is the only mechanism by which `pip uninstall` removes them.
- `install-command-applies-test-extra` — `CONTRIBUTING.md:13` uses `pip install -e ".[test]"`, so the installed `METADATA` carries `Requires-Dist: pytest; extra == "test"` and the matching `Provides-Extra: test`.
