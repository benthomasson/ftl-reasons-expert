---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Topic: Why default `python -m build` builds the wheel from the sdist and propagates omissions.

## Why the default build behavior matters

`python -m build` is a PEP 517 build frontend. With no `--sdist` or `--wheel` flags, its default two-phase flow is:

1. Build an sdist from the working tree.
2. Unpack that sdist into a temporary directory.
3. Invoke the configured build backend to build the wheel **from that unpacked sdist**, not from the original checkout.

This repo declares `setuptools.build_meta` as the backend in `pyproject.toml` lines 1–3:

```toml
[build-system]
requires = ["setuptools>=68.0"]
build-backend = "setuptools.build_meta"
```

So during the wheel phase, `setuptools` sees only what the sdist contains. If the sdist omitted a file or package, the wheel build cannot recover it from the original repo. That is the “propagation” behavior: **sdist omissions become wheel omissions**.

The likely source of omissions in this repo is the packaging configuration. `pyproject.toml` lines 30–31 explicitly list only two packages:

```toml
[tool.setuptools]
packages = ["reasons", "reasons_lib"]
```

This is not package discovery. Any nested/subpackage under `reasons/` or `reasons_lib/` that is not separately listed will not be treated as a package by `setuptools`. Similarly, there is no visible `MANIFEST.in` in the repo-root listing, no `[tool.setuptools.package-data]` section, and no `packages.find` configuration in the provided `pyproject.toml`. Therefore non-Python files or nested packages can be absent from the sdist, and then absent from the wheel.

There is also no documented custom build command in the provided search results (`search_docs_for_build_commands` returned 0 matches), and the only GitHub workflow shown is `.github/workflows/tests.yml`, so the default `python -m build` behavior is not being overridden by project docs or CI.

The observations do **not** include the contents of `reasons/` or `reasons_lib/`, nor the actual file lists inside `dist/*.tar.gz` and `dist/*.whl`. So the exact omitted file cannot be named from these observations alone. To verify it, run `python -m build --sdist`, inspect the tarball, then run `python -m build` and compare the sdist and wheel contents.

## Topics to Explore

- [file] `pyproject.toml` — Re-read the `[build-system]` and `[tool.setuptools]` blocks to see backend selection and explicit package inclusion.
- [repo] `reasons/` — Inspect for nested packages or non-Python data files that the explicit `packages = ["reasons"]` entry would omit.
- [repo] `reasons_lib/` — Check whether the second declared package has subpackages or package data that needs separate configuration.
- [general] `sdist-vs-wheel-contents` — Run `python -m build` and compare `dist/*.tar.gz` with `dist/*.whl` to confirm which files propagate or disappear.
- [file] `.github/workflows/tests.yml` — Confirm whether CI builds distributions or only runs tests, since that determines whether packaging omissions are caught automatically.

## Beliefs

- `default-build-produces-wheel-from-sdist` — `python -m build` with neither `--sdist` nor `--wheel` builds an sdist first and then builds the wheel from that sdist.
- `build-backend-is-setuptools` — `pyproject.toml` lines 1–3 declare `setuptools>=68.0` and `setuptools.build_meta` as the build backend.
- `setuptools-packages-are-explicit` — `pyproject.toml` lines 30–31 list only `reasons` and `reasons_lib` in `[tool.setuptools].packages`.
- `no-manifest-or-setup-file-in-root` — The repository root listing contains no `MANIFEST.in`, `setup.py`, or `setup.cfg`.
- `reasons-db-is-gitignored` — `.gitignore` line 5 matches `*.db`, so `reasons.db` is ignored by git.
