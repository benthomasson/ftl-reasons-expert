---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: The INI file setuptools writes into `*.dist-info/entry_points.txt`; inspect it in a built wheel to see the raw metadata the installer consumes.

# The `entry_points.txt` INI file in `*.dist-info/`

## Where the metadata originates

`pyproject.toml` declares two console-script entry points under `[project.scripts]`:

```toml
[project.scripts]
reasons = "reasons.cli:main"
reasons-mcp = "reasons.mcp_server:main"
```

Under PEP 621, `[project.scripts]` is the standardized declaration of a *console script* mapping: a user-facing command name (`reasons`, `reasons-mcp`) paired with the import path (`module:callable`) that should be executed. Setuptools reads this table at build time, and its only job is to serialize it into the wheel as raw entry-point metadata.

The value on the left is the executable name that will appear in `$PATH`; the value on the right is the `module:attribute` string that says *what to import and call* when that executable is invoked. Both targets exist in this repo:

- `reasons.cli:main` → `main()` defined at `reasons/cli.py:3199`
- `reasons.mcp_server:main` → `main()` defined at `reasons/mcp_server.py:592`

## What setuptools writes

When `setuptools.build_meta` builds a wheel for this project, it emits a `*.dist-info/` directory (name normalized from `ftl-reasons` to `ftl_reasons`, so `ftl_reasons-0.59.0.dist-info/`), and inside it a file named `entry_points.txt` with this exact INI content:

```
[console_scripts]
reasons = reasons.cli:main
reasons-mcp = reasons.mcp_server:main
```

Notes on the format:

- **The section name is not `project.scripts`.** PEP 621's `[project.scripts]` table is *project-level* metadata; inside the wheel it is re-serialized under the `console_scripts` entry-point group. (For comparison, `[project.gui-scripts]` becomes `gui_scripts`, and `[project.entry-points."<group>"]` becomes that custom group name verbatim.)
- **The RHS uses the standard entry-point spec** `module:attribute`, optionally followed by `[extras]`. Here there are no extras, no command-line-args, and no flags — the callable is invoked with no arguments and `sys.argv` is available to it.
- The file is strictly INI (RFC-parsable via `configparser`) and is not interpreted by setuptools at install time; it is just plain data.

## What the installer consumes

When `pip install`s the produced wheel, pip parses `*.dist-info/entry_points.txt`, finds the `console_scripts` group, and for each pair writes a tiny launcher into the environment's scripts directory (e.g. `venv/bin/reasons`, `venv/bin/reasons-mcp` on POSIX; `Scripts\reasons.exe` on Windows). That launcher is a shim that:

1. Loads `ftl_reasons-0.59.0.dist-info` to resolve the distribution that owns the entry point.
2. Imports `reasons.cli` and calls `main()` with `sys.argv` set (or `reasons.mcp_server.main()` for the other).
3. Propagates the return value as the process exit code.

So `entry_points.txt` is the *raw metadata contract* between the build backend and the installer. Whatever `[project.scripts]` says becomes the sole source of truth for which executable names get created.

## How to inspect it in a built wheel

The observation set does **not** include an actual wheel or an extracted `entry_points.txt` — the regex search for `entry_points|console_scripts|project\.scripts|dist-info|wheel` returned zero matches in the repository (there is also no CI step invoking `python -m build` / `pip wheel`). To verify by hand:

```bash
python -m build --wheel
# or: pip wheel . --no-deps -w dist/
unzip -p dist/ftl_reasons-0.59.0-py3-none-any.whl \
  'ftl_reasons-0.59.0.dist-info/entry_points.txt'
```

You should see exactly the two `console_scripts` lines above. If you see extra groups (e.g. `pytest11`, `[project.entry-points."some.plugin"]`), they would come from additional tables in `pyproject.toml` that are *not* present in this project.

## What is *not* wired up

Two things worth calling out explicitly:

1. `[tool.setuptools] packages = ["reasons", "reasons_lib"]` means both packages ship in the wheel, but only `reasons.*` is referenced from an entry point. `reasons_lib/cli.py` is a 3-line back-compat shim (`from reasons.cli import *` at `reasons_lib/cli.py:3`) and is deliberately not registered as a console script — installing the wheel will not produce a `reasons-lib` command.
2. There are no custom `[project.entry-points.*]` groups in `pyproject.toml`, so the generated `entry_points.txt` contains only the `console_scripts` section. Anything that wants to discover the `reasons` package (e.g. a plugin system) would not find a hook here.

## Summary

`pyproject.toml [project.scripts]` → setuptools build backend → `ftl_reasons-0.59.0.dist-info/entry_points.txt` in the wheel as a two-line INI file grouped under `[console_scripts]` → consumed by pip at install time to synthesize the `reasons` and `reasons-mcp` launchers that call `main()` in `reasons/cli.py` and `reasons/mcp_server.py`, respectively.

## Topics to Explore

- [file] `pyproject.toml` — The single source of truth for both entry points; confirm there are no additional `[project.entry-points.*]` groups beyond `[project.scripts]`.
- [function] `reasons/cli.py:main` — The callable the `reasons` console script invokes at runtime; trace how it dispatches to `cmd_*` functions.
- [function] `reasons/mcp_server.py:main` — The callable the `reasons-mcp` console script invokes; verify it takes no required args and behaves as an entry point.
- [general] `entry-points-wheel-inspection` — Build the wheel with `python -m build` and `unzip` the `dist-info/entry_points.txt` to confirm setuptools actually emits `[console_scripts]` rather than echoing `[project.scripts]`.
- [general] `console-script-wrapper-generation` — Look at the generated launcher scripts in a fresh venv's `bin/` to see how pip translates `entry_points.txt` into executables.

## Beliefs

- `project-scripts-maps-to-console-scripts-group` — The `[project.scripts]` table in `pyproject.toml` is serialized into the `[console_scripts]` INI section of `entry_points.txt`, not in a section literally named `project.scripts`.
- `entry-points-txt-is-a-dist-info-artifact` — setuptools places `entry_points.txt` inside the wheel's `*.dist-info/` directory alongside `METADATA` and `RECORD`.
- `reasons-script-targets-cli-main` — The `reasons` console script resolves to `reasons.cli:main`, whose `def main():` is at `reasons/cli.py:3199`.
- `reasons-mcp-script-targets-mcp-server-main` — The `reasons-mcp` console script resolves to `reasons.mcp_server:main`, whose `def main():` is at `reasons/mcp_server.py:592`.
- `reasons-lib-shim-not-an-entry-point` — Although `reasons_lib` is packaged via `[tool.setuptools] packages`, its `reasons_lib/cli.py` shim is not registered under `[project.scripts]` and therefore produces no `reasons-lib` executable.
- `entry-points-txt-is-consumed-by-installers` — `entry_points.txt` is not interpreted at build time; installers such as pip read it after install to create console-script launchers.
