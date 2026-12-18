---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: snapshot `dir(reasons_lib.<module>)` before/after the change so you catch any accidentally-dropped names before cutting a release.

# Snapshotting `dir(reasons_lib.<module>)` for release safety

## TL;DR

Right now there is **nothing** in the repo that protects `reasons_lib` from accidentally dropping public names. It is a 3-line wildcard shim (`reasons_lib/__init__.py` line 3: `from reasons import *`), there is **no `__all__`** in either package (grep for `__all__` → 0 matches), and there are **no tests or tooling** that reference `reasons_lib` (grep for `reasons_lib` and `dir(reasons_lib` → 0 matches). You need to add an explicit snapshot-and-diff step yourself. The rest of this explains the current surface, what the snapshot will and won't catch, and how to wire it into a release check.

## What the snapshot would catch *today*

`reasons_lib/__init__.py` is:

```python
"""Backwards-compatibility shim — use ``import reasons`` instead."""
from reasons import *  # noqa: F401,F403
```

And `reasons/__init__.py` brings in only:

- `dataclass` and `field` (line 3: `from dataclasses import dataclass, field`)
- `Justification`, `Node`, `Nogood` (the three dataclasses)

Because neither file defines `__all__`, Python's `from reasons import *` re-exports **every non-underscore module-level binding** in `reasons`. That means today `dir(reasons_lib)` includes **`dataclass` and `field`** alongside the three classes. That is almost certainly not what the shim is meant to re-export, but under the "no name may disappear" rule you're about to define, those two are part of the effective public surface — and if you later tighten `reasons/__init__.py` with `__all__ = ["Justification", "Node", "Nogood"]`, the snapshot will flag `dataclass` and `field` as dropped. That's the snapshot *working correctly*, and it's exactly the scenario you want a human to review before cutting a release.

## The pitfall: `reasons_lib.<module>` may not exist

The observation only shows `reasons_lib/__init__.py` and `pyproject.toml` declares `packages = ["reasons", "reasons_lib"]`. Based on the pyproject scripts (`reasons-mcp = "reasons.mcp_server:main"`, `reasons = "reasons.cli:main"`), `reasons` clearly has submodules (`reasons.api`, `reasons.pubsub`, `reasons.mcp_server`, `reasons.cli`, ...). There is **no evidence** that `reasons_lib` has any submodule shims — only `__init__.py` is observed. If those submodules don't exist on disk, `dir(reasons_lib.api)` will raise `ModuleNotFoundError`, and the *real* API-drop risk for users calling `from reasons_lib.api import ...` is silent breakage, not a name vanishing from a `dir()` snapshot.

Confirm this before writing the script:

```bash
ls reasons_lib/          # only __init__.py?
python -c "import reasons_lib.api"  # does it work today?
```

If `reasons_lib` truly has no submodules, then the answer to "snapshot `dir(reasons_lib.<module>)`" is **you have nothing to snapshot yet** — the shim is a single `__init__.py`, and the guard belongs on `dir(reasons_lib)` plus `dir(reasons)`.

## A snapshot script that actually covers the surface

```python
# scripts/snapshot_api.py
import importlib, json, pkgutil, sys

def names(mod):
    public = sorted(n for n in dir(mod) if not n.startswith("_"))
    # if __all__ is later added, also capture the explicit contract
    explicit = sorted(getattr(mod, "__all__", public))
    return {"dir": public, "__all__": explicit}

def snapshot(pkg_name: str) -> dict:
    out = {}
    pkg = importlib.import_module(pkg_name)
    out[pkg_name] = names(pkg)
    for _, sub, _ in pkgutil.walk_packages(pkg.__path__, prefix=pkg_name + "."):
        try:
            mod = importlib.import_module(sub)
            out[sub] = names(mod)
        except Exception as e:
            out[sub] = {"__error__": repr(e)}
    return out

if __name__ == "__main__":
    packages = sys.argv[1:] or ["reasons", "reasons_lib"]
    data = {p: snapshot(p) for p in packages}
    json.dump(data, sys.stdout, indent=2, sort_keys=True)
```

Why `__all__` is captured separately: `dir()` ignores `__all__`, so `dir(reasons_lib)` would still show `dataclass` even after you add `__all__ = ["Justification", "Node", "Nogood"]`. Capturing both fields means you catch (a) what's *actually in the namespace* and (b) what the *advertised contract* is. Diff both.

## The diff gate

```bash
# before the change
git stash -u
python scripts/snapshot_api.py reasons reasons_lib > /tmp/api_before.json
git stash pop

# after the change
python scripts/snapshot_api.py reasons reasons_lib > /tmp/api_after.json

python - <<'PY'
import json, sys
before = json.load(open("/tmp/api_before.json"))
after  = json.load(open("/tmp/api_after.json"))
dropped = {}
for pkg in before:
    for mod in before[pkg]:
        for kind in ("dir", "__all__"):
            b = set(before[pkg][mod].get(kind, []))
            a = set(after.get(pkg, {}).get(mod, {}).get(kind, []))
            missing = b - a
            if missing:
                dropped.setdefault(mod, {})[kind] = sorted(missing)
if dropped:
    print(json.dumps(dropped, indent=2))
    sys.exit(1)
print("No names dropped.")
PY
```

Two important details:

1. **Run it on both packages.** `dir(reasons_lib)` is derived from `dir(reasons)`, so a drop in `reasons/__init__.py` will propagate into the shim on the next import — but the `reasons` snapshot lets you localize the regression.
2. **New names are not a failure.** Only `b - a` (dropped) should fail; additions are backwards-compatible. If you want to publish the delta, print `a - b` too but don't exit non-zero on it.

## Integrating into a release

Since the `pyproject.toml` currently has `[project] version = "0.59.0"` and no `[tool.setuptools.packages.find]`, the two packages are installed verbatim. That's a good place to hook a check *before* bumping the version:

- Add `scripts/snapshot_api.py` and a `scripts/check_api_names.py`.
- Add a `[project.scripts] reasons-check-api = "reasons.cli:check_api"` entry (or just a small script) — either way, run it in CI on the release branch.
- Store a committed baseline at `reasons/_api_baseline.json` and fail the build if the current `dir()` surface is a strict subset of the baseline. That way a "drop" is a deliberate diff to the baseline file, not an accidental one.

## What the 47 `snapshot` matches are *not*

The `find_snapshot_mentions` results in `reasons/pubsub.py` (line 8: *"before/after snapshots"*, line 94: *"Diff two truth-value snapshots"*) and in `reasons/api.py` (lines 6063, 6147, 6294, ...) all refer to **data snapshots** — serialized truth values on proposal rows, and pubsub diff events. They are unrelated to Python module API snapshots. If you grep the codebase for "snapshot" looking for prior art, don't be misled: **there is no existing API-surface snapshot tooling.** You are writing it from scratch.

## Gaps in the observations you should close first

1. **`reasons_lib` submodule inventory** — needed before `pkgutil.walk_packages` is meaningful (see above).
2. **What `reasons.api` / `reasons.pubsub` actually re-export** — since `reasons/__init__.py` doesn't import them, they aren't in `dir(reasons)` today, but users may be importing them directly. Snapshots should cover them too.
3. **Whether `pyproject.toml` uses `find_packages()`** — the observed export only lists `packages = ["reasons", "reasons_lib"]`, so any *new* subpackage you add later would need to be added explicitly; if you miss it, neither `import` nor `dir()` will catch it. An `import` smoke test for each declared subpackage (from the list in the `reasons/` directory) belongs alongside the snapshot.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — The three-line shim that defines the entire backwards-compat surface; any name drop here is a user-visible break
- [file] `reasons/__init__.py` — Current public surface of the canonical package; adding `__all__` here is the single highest-leverage fix
- [general] `reasons-lib-submodule-inventory` — Determine whether `reasons_lib` has (or should have) submodule shims for `api`, `pubsub`, `mcp_server`, `cli`
- [diff] `pyproject.toml` — Bump-version and package-listing changes; the release process that the snapshot gate must hook into
- [general] `api-stability-changelog` — A workflow for reviewed, intentional API removals (baseline file + PR diff) so that the snapshot gate doesn't block legitimate tightening

## Beliefs

- `reasons-lib-is-a-wildcard-shim-over-reasons` — `reasons_lib/__init__.py` (line 3) is a single `from reasons import *` and defines no `__all__`, so its public surface is identical to `reasons`'s.
- `no-__all__-anywhere` — A grep for `__all__` across the repo returns zero matches, so the effective public surface of both packages is "every non-underscore module-level name," which happens to include `dataclass` and `field` imported on `reasons/__init__.py` line 3.
- `no-existing-name-stability-tests` — Grepping for `reasons_lib` and for `dir(reasons_lib` returns zero matches, so nothing currently guards against accidentally dropping public names.
- `pyproject-ships-both-packages` — `pyproject.toml` (`[tool.setuptools] packages = ["reasons", "reasons_lib"]`) installs the shim as a real top-level package, so removing a name from it breaks installed consumers.
- `pubsub-and-api-snapshot-matches-are-data-snapshots` — All 47 `snapshot` matches in `reasons/api.py` and `reasons/pubsub.py` refer to proposal/truth-value data serialization, not to Python module API snapshots.
