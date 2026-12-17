---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: Inspect any generated wheel or sdist outside the repo to confirm whether `reasons_lib/` is present in shipped artifacts.

## Assessment

The observations show that `reasons_lib` is **declared** as a package, but they do **not** confirm that a generated wheel or sdist actually contains it.

Evidence in favor of inclusion:

- `pyproject.toml:31` explicitly sets:
  ```toml
  [tool.setuptools]
  packages = ["reasons", "reasons_lib"]
  ```
- `pyproject.toml:2` sets the backend to `setuptools.build_meta`, so this package list is the relevant packaging configuration.
- `reasons_lib/` exists as a top-level directory in `list_repo_root`.
- `CLAUDE.md:35` describes `reasons_lib/` as a “backwards-compat shim — re-exports from `reasons/`”.

However, the observations do **not** include any artifact inspection:

- `grep_build_commands` found zero matches for `python -m build`, `pip wheel`, `twine`, `sdist`, `wheel`, or `dist/` across the repo, including `.github/workflows`.
- `list_tmp_artifacts` failed with a path restriction error:
  `'/tmp/uv-setuptools-b928638b0ca2deb6.lock' is not in the subpath of '/home/forge/repo'`
- No wheel or sdist file listing was provided.
- `.gitignore` ignores `dist/` and `build/`, so a local build output would not be visible in normal repo listings anyway.

So the current conclusion is: **`reasons_lib` should be included by the setuptools package configuration, but its presence in shipped artifacts is not yet confirmed by the gathered observations.**

## How to Confirm

Build artifacts outside the repo, then inspect the archive contents directly rather than trusting `packages = [...]`.

```bash
python -m build --sdist --wheel --outdir /tmp/ftl-reasons-dist
```

Then inspect outside the repo:

```bash
cd /tmp/ftl-reasons-dist
unzip -l ./*.whl | grep -E '(^|/)reasons_lib/'
tar -tzf ./*.tar.gz | grep -E '(^|/)reasons_lib/'
```

Expected patterns:

- Wheel: `reasons_lib/__init__.py`, `reasons_lib/...`
- Sdist: `ftl-reasons-0.59.0/reasons_lib/...`

You can also install the wheel into an isolated target and check the installed tree:

```bash
rm -rf /tmp/ftl-reasons-install
python -m pip install --no-deps --target /tmp/ftl-reasons-install /tmp/ftl-reasons-dist/*.whl
test -d /tmp/ftl-reasons-install/reasons_lib && echo "reasons_lib present"
```

If the archive listing lacks `reasons_lib/`, then the explicit package list in `pyproject.toml:31` is not producing the intended artifact contents.

## Topics to Explore

- [file] `pyproject.toml` — The `[tool.setuptools] packages` setting controls which packages setuptools includes in wheels and sdists.
- [file] `.github/workflows/tests.yml` — Confirm whether CI actually builds or uploads artifacts; the grep observation found no build commands.
- [general] `build-artifact-verification` — Practice building into `/tmp` and listing wheel/sdist contents to verify shipped packages.
- [file] `CLAUDE.md` — Documents that `reasons_lib/` is a backwards-compatibility shim re-exporting from `reasons/`.
- [general] `setuptools-package-discovery` — Explore how explicit `packages = [...]` differs from automatic package discovery and how package data is included.

## Beliefs

- `pyproject-packages-include-reasons-lib` — `pyproject.toml:31` explicitly lists `reasons_lib` in `[tool.setuptools] packages`.
- `build-backend-is-setuptools` — `pyproject.toml:2` sets the build backend to `setuptools.build_meta`.
- `reasons-lib-is-backwards-compat-shim` — `CLAUDE.md:35` describes `reasons_lib/` as a backwards-compat shim that re-exports from `reasons/`.
- `ci-workflow-lacks-observed-build-commands` — The provided grep for build, wheel, sdist, twine, and dist patterns returned zero matches.
- `artifact-contents-are-not-confirmed` — No wheel or sdist file listing was provided, so shipped artifact contents remain unverified.
