---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: Run `pip show ftl-reasons` and `python -c "from importlib.metadata import version; print(version('ftl-reasons'))"` in the actual environment to close the gap the observations left open.

## Explanation

### The gap

Three facts in the observations disagree about the version:

- `pyproject.toml` line 7: `version = "0.59.0"` — the *build-time declared* version.
- `CHANGELOG.md` top entry (line ~7): `## [0.18.0] - 2026-04-25` — the newest *documented* release.
- `search_dunder_version` returned **0 matches** — the importable package does **not** expose `__version__`. `reasons/__init__.py` only declares the `Justification`, `Node`, and `Nogood` dataclasses; nothing sets a version attribute.

So you cannot ask the source tree "what version am I?" — there is no `reasons.__version__`. The only authoritative source is the **installed distribution metadata** on disk, keyed by the PyPI distribution name `ftl-reasons` (line 6 of `pyproject.toml`), which differs from the import name `reasons` (declared in `[tool.setuptools] packages = ["reasons", "reasons_lib"]`).

### What each command actually does

**`pip show ftl-reasons`**

Reads the `*.dist-info/METADATA` and `RECORD` files from site-packages, using the **hyphenated distribution name**. It prints Name, Version, Summary, License, Location (the site-packages path), Requires, Required-by, and — if the install is editable — an `Editable project location:` line. It exits 1 with `WARNING: Package(s) not found` if the distribution is not installed in the interpreter that `pip` is bound to.

**`python -c "from importlib.metadata import version; print(version('ftl-reasons'))"`**

Reads the same `.dist-info/METADATA` via `importlib.metadata`, from the interpreter that `python` resolves to, and prints the `Version:` field. Raises `importlib.metadata.PackageNotFoundError` if not installed.

Note the pairing: **pass the distribution name `ftl-reasons`, not the import name `reasons`**. `importlib.metadata.version('reasons')` would fail because there is no `reasons` dist-info — the PyPI package is `ftl-reasons`. This is why the test omits `import reasons; reasons.__version__` entirely (which would be an `AttributeError` per `search_dunder_version`).

### Why run both

`pip show` reports what **pip's** interpreter sees; the `python -c …` line reports what the **running interpreter** sees. In a healthy venv they agree. In a broken environment they diverge:

| `pip show` | `importlib` | Interpretation |
|---|---|---|
| `0.59.0` | `0.59.0` | Installed wheel matches pyproject; CHANGELOG is just behind (it tops out at 0.18.0). |
| `0.18.0` (or older) | `0.18.0` | Stale install — probably an editable install from before the version bumped, or a stale wheel. Fix: `python -m pip install -e . --force-reinstall`. |
| Shows a version | `PackageNotFoundError` | `pip` and `python` belong to **different interpreters / venvs**. Reinvoke as `python -m pip show ftl-reasons`. |
| "Package(s) not found" (exit 1) | `PackageNotFoundError` | Not installed; the code you exercised came from `sys.path` (cwd source tree) with no dist-info. |
| `Location: .../site-packages` + `Editable project location:` line | prints a version | Editable install; metadata is cached from the last `pip install -e`, so a version bump in `pyproject.toml` doesn't propagate until reinstall. |

### What this closes and what it opens

Running both gives you the **ground truth of the environment being debugged** — the answer to "version of code that actually runs" — which is what `pyproject.toml`'s `0.59.0` and the CHANGELOG's `0.18.0` cannot provide on their own. The output also tells you the install *shape* (editable vs. wheel, which venv, which site-packages), which is what you need to explain why the pyproject and changelog numbers disagree.

### What's still missing from the observations

- **Which interpreter/venv you're in** — you need `which python`, `python -m pip --version`, or `print(sys.executable)` alongside the two commands to fully interpret the result. The observations give no venv path.
- **When `0.59.0` was written** — `git log -1 --format=%ci -- pyproject.toml` to compare against the dist-info mtime (`stat site-packages/ftl_reasons-*.dist-info/METADATA`).
- **Whether the 0.18.0 → 0.59.0 gap is real** — the CHANGELOG excerpt in the observation stops at line 120; versions 0.19.0 through 0.58.0 may be below line 120 or may not exist at all. Worth diffing before concluding "changelog is stale."
- **Install source** — whether it's `pip install ftl-reasons` (PyPI per README) or `pip install -e .` (source). `pip show` includes this only implicitly via the `Editable project location:` line.

## Topics to Explore

- [file] `pyproject.toml` — Contains both keys the test hits: `name = "ftl-reasons"` (line 6) and `version = "0.59.0"` (line 7); also `[tool.setuptools] packages` explains why import name ≠ distribution name.
- [file] `CHANGELOG.md` — Top entry is `[0.18.0]`, not pyproject's `0.59.0`; explore whether intermediate versions (0.19.0–0.58.0) exist below the 120-line excerpt or whether the changelog is simply behind.
- [function] `reasons/__init__.py:Justification` — Demonstrates what the importable `reasons` package actually exposes (dataclasses only); notably no `__version__`, which is why `importlib.metadata` is required.
- [file] `reasons_lib/__init__.py` — Backwards-compat shim (`from reasons import *`) from the `rms`→`reasons` rename; old installs may still be reachable under a different name, affecting `pip show` output.
- [general] `editable-vs-wheel-install` — Whether the environment was `pip install -e .` or a PyPI wheel determines whether `pip show` reflects `pyproject.toml` line 7 or a cached release.

## Beliefs

- `ftl-reasons-is-distribution-name` — The PyPI distribution name is `ftl-reasons` (`pyproject.toml` line 6) while the importable module is `reasons` (`[tool.setuptools] packages`); the two names differ, so `importlib.metadata.version('ftl-reasons')` must be used, not `import reasons`.
- `reasons-has-no-dunder-version` — `reasons/__init__.py` does not define `__version__`; the empty `search_dunder_version` result confirms the version must be read from installed distribution metadata.
- `importlib-metadata-requires-distribution-name` — `importlib.metadata.version('ftl-reasons')` keys off the hyphenated distribution name, not the importable module name `reasons`.
- `changelog-lags-pyproject-version` — `CHANGELOG.md`'s newest entry is `[0.18.0]` (line ~7) while `pyproject.toml` declares `version = "0.59.0"` (line 7), so the changelog does not reflect the declared distribution version.
- `reasons-lib-is-backwards-compat-shim` — `reasons_lib/__init__.py:1` re-exports everything from `reasons` via `from reasons import *`, preserving the pre-0.3.0 import path after the `rms`→`reasons` rename documented in `CHANGELOG.md` under `[0.3.0]`.
