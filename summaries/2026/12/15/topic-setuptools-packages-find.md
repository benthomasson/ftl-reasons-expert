---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: Compare explicit `packages = [...]` with `[tool.setuptools.packages.find]` for recursive subpackage discovery.

# Comparing Explicit `packages = [...]` and `[tool.setuptools.packages.find]`

## What the current config does

`pyproject.toml` lines 30–31 use the **explicit list** form:

```toml
[tool.setuptools]
packages = ["reasons", "reasons_lib"]
```

Because the build backend is `setuptools.build_meta` (line 3) and there is **no `setup.py`** in the repo root (`check_setup_py` entries contain no `setup.py`), this list is the *entire* contract for what gets installed. Concretely:

- `reasons/` is shipped, and every `.py` file directly inside it (`reasons/api.py`, `reasons/cli.py`, … `reasons/verify.py` — 36 entries) is installed as part of that package.
- `reasons_lib/` is shipped the same way (33 files).
- `tests/` is **not** listed, so it is not installed — the correct choice for a test directory.
- `reasons.db` (a top-level data file) is not a package, so it is not installed either.

The alternative is the **discovery** form:

```toml
[tool.setuptools.packages.find]
where = ["."]
include = ["reasons*", "reasons_lib*"]
exclude = ["tests*"]
```

With `find`, setuptools walks the directory tree at build time and treats every directory containing `__init__.py` (or, with `find_namespace`, every directory matching the include patterns) as a package.

## How they differ for recursive subpackages

The core distinction is *where the source of truth lives*:

| Aspect | `packages = [...]` | `packages.find` |
|---|---|---|
| Discovery | Manual list | Filesystem scan at build time |
| Subpackage `reasons/plugins/` | **Omitted** unless added to the list — silent data loss at install time | Auto-included if `include = ["reasons*"]` |
| New top-level package `reasons_ext/` | Omitted unless added | Omitted unless matched by `include` |
| Accidental leak (`tests/`, `examples/`) | Cannot happen from this file | Needs `exclude` to be explicit |
| Namespace packages (PEP 420) | Must be named individually | `find_namespace:` variant surfaces them |
| Failure mode when forgotten | Your import works locally but breaks after `pip install .` | Extra files may be packaged silently |
| Build-time cost | None | Small directory walk |

The **silent failure** is the important gotcha. In this repo today, `reasons/` has 36 entries, all of them `.py` files — the observation lists no subdirectories — and `reasons_lib/` has 33 entries, again all `.py` files. So there are currently **no subpackages** to lose. The explicit list is safe *today*, but the moment someone adds `reasons/plugins/__init__.py`, a plain `pip install .` will succeed and the subpackage simply won't be there. Development (`pip install -e .`) partially masks this because editable installs add the source root to `sys.path`, so `import reasons.plugins` works locally — the bug only surfaces for end users.

## Why you might still want explicit packages here

Because `reasons/` and `reasons_lib/` look like a **mirrored pair** (same file set: `api.py`, `cli.py`, `derive.py`, `mcp_server.py`, etc.), the author likely wants tight control over *which* of the two is actually shipped. A bare `find` with `where = ["."]` and no `include` would also sweep in `tests/` (and any future tooling directory). The explicit list is effectively doing `include = ["reasons", "reasons_lib"]` without relying on the filesystem — a fair default for a two-package library where both names are stable.

The trade-off only flips when you expect the package tree to grow. A good middle ground is:

```toml
[tool.setuptools.packages.find]
where = ["."]
include = ["reasons*", "reasons_lib*"]
exclude = ["tests*"]
```

This keeps the "only these two roots" guarantee of line 31 while automatically picking up `reasons/plugins/`, `reasons_lib/services/`, etc.

## Practical recommendation for this repo

Keep the explicit form only if you are willing to also state it in `CONTRIBUTING.md` — adding a subpackage requires a matching edit to `pyproject.toml` line 31. Otherwise, migrate to `find` with an `include`/`exclude` pair that reproduces the current set (`reasons`, `reasons_lib`), and verify with `python -m build && unzip -l dist/*.whl | grep 'reasons'` that no extra directories sneak into the wheel. Note that this repo's `pyproject.toml` already declares `setuptools>=68.0` (line 2), which is well past the versions where `find` behaviour changed — no version pin concerns.

## Topics to Explore

- [file] `pyproject.toml` — Re-read lines 30–31 and decide whether to keep `packages` explicit or convert to `[tool.setuptools.packages.find]` with `include`/`exclude`
- [general] `wheel-manifest-audit` — Build the wheel and list its contents to confirm which directories actually ship today (should be `reasons/` and `reasons_lib/` only)
- [general] `editable-install-masking` — Test `pip install .` (non-editable) in a clean venv to see whether any subpackage would be silently dropped under the current explicit list
- [file] `reasons/cli.py` — Entry point referenced from `[project.scripts]` line 27 (`reasons = "reasons.cli:main"`); confirms that the installed `reasons` package must expose `cli.main`
- [general] `reasons-vs-reasons_lib-mirroring` — Investigate why the two package roots share almost-identical filenames; this duplication is the main reason to keep package discovery tightly scoped rather than a blanket `find`

## Beliefs

- `explicit-packages-omits-subpackages` — `pyproject.toml` line 31 declares only `reasons` and `reasons_lib`; any directory containing `__init__.py` nested inside them is not installed unless added to that list.
- `no-subpackages-currently-exist` — `reasons/` has 36 entries and `reasons_lib/` has 33 entries, all of which are `.py` files with no subdirectories, so the explicit list currently loses nothing.
- `tests-not-installed` — `tests/` is not present in the `packages` list at `pyproject.toml:31`, so it is correctly excluded from the built distribution.
- `editable-installs-can-mask-missing-packages` — Because editable installs add the source root to `sys.path`, a missing subpackage discovered only under `reasons/` would import fine in development but fail after `pip install .`.
- `find-config-requires-explicit-exclude` — Replacing line 31 with `[tool.setuptools.packages.find]` and no `exclude` would sweep `tests/` into the installation, since `where = ["."]` scans the repo root that contains `tests/` (per `check_setup_py`).
