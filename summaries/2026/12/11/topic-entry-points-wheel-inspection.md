---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: Build the wheel with `python -m build` and `unzip` the `dist-info/entry_points.txt` to confirm setuptools actually emits `[console_scripts]` rather than echoing `[project.scripts]`.

This check is about the difference between **source configuration** and **built wheel metadata**.

In the source tree, `pyproject.toml` declares the scripts using the PEP 621 table:

```toml
# pyproject.toml:26
[project.scripts]
reasons = "reasons.cli:main"
reasons-mcp = "reasons.mcp_server:main"
```

That is only the input format. When setuptools builds a wheel, it should translate those entries into the wheel’s `*.dist-info/entry_points.txt` using the entry-point group name `[console_scripts]`, not the pyproject table name `[project.scripts]`.

The build backend is configured at the top of `pyproject.toml`:

```toml
# pyproject.toml:1-2
[build-system]
requires = ["setuptools>=68.0"]
build-backend = "setuptools.build_meta"
```

So the verification should be done against the built artifact, not by grepping the repo. In fact, the observations show:

- `pyproject.toml:26` contains `[project.scripts]`
- no source match for `[console_scripts]`
- no docs/CI matches for `entry_points.txt` or wheel entry-point checks

That absence is expected: `[console_scripts]` should appear only after setuptools processes `[project.scripts]`.

## Build and inspect the wheel

From the repository root:

```bash
python -m pip install build
rm -rf dist build *.egg-info
python -m build --wheel
```

Then inspect the wheel metadata:

```bash
unzip -l dist/ftl_reasons-0.59.0-*.whl | grep entry_points.txt
unzip -p dist/ftl_reasons-0.59.0-*.whl \
  'ftl_reasons-0.59.0.dist-info/entry_points.txt'
```

Expected output:

```ini
[console_scripts]
reasons = reasons.cli:main
reasons-mcp = reasons.mcp_server:main
```

Not:

```ini
[project.scripts]
reasons = reasons.cli:main
reasons-mcp = reasons.mcp_server:main
```

If the output contains `[console_scripts]`, that confirms setuptools correctly mapped the PEP 621 `[project.scripts]` table into wheel entry-point metadata. If it contains `[project.scripts]`, or if `entry_points.txt` is missing, that indicates either a build-backend/setuptools issue or that the wrong metadata file was inspected.

One caveat: the observations do not include an actual build log or the contents of a built `entry_points.txt`, so we cannot yet assert that the current wheel emits `[console_scripts]`. The check above is still required. Also, `reasons/cli.py:1-160` shows command functions such as `cmd_init`, `cmd_add`, and `cmd_retract`, but the excerpt does not include `def main`; the entry point target `reasons.cli:main` should be confirmed later in that file.

## Topics to Explore

- [file] `pyproject.toml` — Declares the setuptools build backend, `[project.scripts]` at line 26, and package selection at line 30.
- [general] `wheel-entry-points-verification` — Add the `python -m build` plus `unzip entry_points.txt` check to CI so packaging regressions are caught automatically.
- [file] `reasons/cli.py` — Contains the `reasons.cli` module targeted by the `reasons` console script; confirm the `main` symbol exists and dispatches the CLI correctly.
- [file] `reasons_lib/cli.py` — Re-exports `reasons.cli`; worth understanding why both packages exist and whether any entry point should target `reasons_lib` instead.
- [general] `setuptools-project-scripts-mapping` — Explore how PEP 621 `[project.scripts]` is normalized into wheel `[console_scripts]` metadata by setuptools.

## Beliefs

- `project-scripts-map-to-console-scripts` — The two `pyproject.toml:26-28` script entries are expected to appear under `[console_scripts]` in the built wheel’s `entry_points.txt`.
- `build-backend-is-setuptools` — `pyproject.toml:1-2` declares `setuptools.build_meta` and requires `setuptools>=68.0`.
- `entry-point-targets-reasons-cli` — The `reasons` entry point targets `reasons.cli:main`, and `reasons-mcp` targets `reasons.mcp_server:main`.
- `repo-has-no-source-console-scripts` — The source grep found `[project.scripts]` at `pyproject.toml:26` but no `console_scripts` or `entry_points.txt` references.
- `no-automated-entrypoint-check` — No CI or documentation grep hits were found for `python -m build`, `entry_points.txt`, or wheel entry-point verification.
