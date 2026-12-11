---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: Look at the generated launcher scripts in a fresh venv's `bin/` to see how pip translates `entry_points.txt` into executables.

## How pip translates `[project.scripts]` into executables

The chain you'd observe in a fresh venv has five links. The observations cover the first and third-to-fifth links directly (pyproject declaration, Python callable, shim) and the second link (wheel metadata) implicitly via the build backend setting.

### 1. Source of truth: `pyproject.toml`

The declaration lives at `pyproject.toml:26`:

```
[project.scripts]
reasons = "reasons.cli:main"
reasons-mcp = "reasons.mcp_server:main"
```

The value is an entry-point spec of the form `module.path:callable`. `reasons.cli:main` means "import `main` from the `reasons.cli` module." Note that the *only* declared scripts are those two — `reasons_lib.cli:main` is **not** declared, so no `reasons-lib` binary is created.

The build-system header (`pyproject.toml` lines 1–3 in the file, per the backend setting):

```
requires = ["setuptools>=68.0"]
build-backend = "setuptools.build_meta"
```

This is important: `[project.scripts]` is a PEP 621 convention. It's the **setuptools build backend** that reads it and emits it as `[console_scripts]` in the wheel's metadata. If the backend were, say, hatchling or flit, the exact section name in the emitted `entry_points.txt` would still be `[console_scripts]` — that's the format pip cares about.

### 2. Wheel metadata: `*.dist-info/entry_points.txt`

When `python -m build` / `pip wheel` runs, setuptools writes the distribution's metadata. Inside the built wheel, at `<name>-<version>.dist-info/entry_points.txt`, you'd see:

```
[console_scripts]
reasons = reasons.cli:main
reasons-mcp = reasons.mcp_server:main
```

The `[project.scripts]` table is **renamed** to `[console_scripts]` in the wheel — `entry_points.txt` (the `importlib.metadata` format) has no `[project.scripts]` section. If the project had used `[project.gui-scripts]` you'd see `[gui_scripts]` instead, and pip would generate windowed launchers on Windows.

For this repo, `entry_points.txt` would contain exactly two entries — a validation step worth performing manually to confirm the renames in the pyproject table work as expected.

### 3. Launcher generation: what pip does in `bin/`

When you `pip install ftl-reasons` into a fresh venv, pip reads `entry_points.txt` from the wheel and, for each `[console_scripts]` line, generates an executable. On POSIX this means `venv/bin/reasons` and `venv/bin/reasons-mcp`. Each is a small text file with:

1. A shebang line pointing at the venv's interpreter: `#!/path/to/venv/bin/python`
2. A few imports (`import re`, `import sys`)
3. The `from reasons.cli import main` line — literally the left-hand side of the `:` in the entry-point spec
4. A `if __name__ == '__main__':` guard that normalizes `sys.argv[0]` (stripping `-script.pyw`/`.exe` extensions) and calls `sys.exit(main())`

So `venv/bin/reasons` is (approximately):

```python
#!/path/to/venv/bin/python
# -*- coding: utf-8 -*-
import re
import sys
from reasons.cli import main

if __name__ == '__main__':
    sys.argv[0] = re.sub(r'(-script\.pyw|\.exe)?$', '', sys.argv[0])
    sys.exit(main())
```

Two consequences worth flagging:

- **The script is a thin shim, not the app.** There's no `from reasons.cli import cmd_init` here — just the declared callable. If `main` were missing or misspelled, the launcher would fail on the `from … import` line and Python would raise `ImportError` before the app's argparse even ran. The declaration at `pyproject.toml:26` is therefore a **contract** with the module on the other side.
- **`sys.argv[0]` is normalized to `'reasons'`**, which matters for `argparse`'s `prog=` behavior. This is exactly what `tests/test_cli.py:14` replicates: `argv = ["reasons"]` in `run_cli()` before patching `sys.argv` — so the test harness simulates the launcher's argv shape.

### 4. Runtime: `main()` in `reasons/cli.py`

The launcher imports `main` and calls `sys.exit(main())`. That `main` is not shown in the returned 220-line slice of `reasons/cli.py` (which starts with `def cmd_init(args):` at line ~15), but it is referenced directly by 20+ test files via `from reasons.cli import main` (for example `tests/test_cli.py:10`, `tests/test_ask.py:16`, `tests/test_derive.py:906`). Given the tests, `main()`:

- Reads `sys.argv[1:]` (since `sys.argv[0]` is the launcher name)
- Dispatches to a `cmd_*` function via an argparse subparser (e.g. `cmd_init` at `reasons/cli.py`, `cmd_add`, `cmd_add_justification`, `cmd_retract` …)
- Uses `sys.exit(1)` for errors in `cmd_*` (e.g. `cmd_init` on `FileExistsError`, shown in the snippet)
- Returns normally on success, so `sys.exit(main())` exits with `0`

That's why the launcher wraps the call in `sys.exit()`: the successful path returns `None` (treated as exit code `0`) while error paths raise `SystemExit` with the code set by the inner `sys.exit(1)`.

### 5. The `reasons_lib` shim is *not* a launcher

`reasons_lib/cli.py` is only three lines: a wildcard re-export from `reasons.cli`:

```python
from reasons.cli import *  # noqa: F401,F403
```

Because `[project.scripts]` never points at `reasons_lib.cli:main`, no `venv/bin/reasons-lib` is created. The shim exists purely for downstream `from reasons_lib.cli import …` imports. In `find_cli_entrypoint_references`, every match is either the shim itself or a test importing `reasons.cli`; there is no reference to `reasons_lib.cli:main` anywhere, which confirms the shim is **not** a dispatch target for any generated executable.

### What the observations do not contain

To fully answer "look at the generated launcher scripts," the following were not provided and would need to be inspected directly:

- The actual contents of `venv/bin/reasons` and `venv/bin/reasons-mcp` after `pip install -e .` — these confirm the shebang, import line, and `sys.exit(main())` guard, plus whether pip used a template (modern pip) or distlib's `t32.exe`/`t64.exe` stub (Windows, in `Scripts\reasons.exe`).
- The contents of `*.dist-info/entry_points.txt` to verify the `[project.scripts]` → `[console_scripts]` rename happened as expected.
- The definition of `main()` in `reasons/cli.py` (only its callers were shown) — needed to verify the `sys.argv` contract and exit codes.
- The definition of `main()` in `reasons/mcp_server.py`, which backs the `reasons-mcp` entry point.
- `pip --version` / `setuptools --version` in the venv, which determine which launcher template (and therefore the exact script bytes) is emitted.

The above is based on standard pip behavior and the observable facts in `pyproject.toml:26`; the actual generated files were not part of the observations.

## Topics to Explore

- [file] `pyproject.toml` — Lines 26–28 are the single source of truth for the two console scripts; verify that any future entry point addition also appears in `entry_points.txt` after a rebuild
- [function] `reasons/cli.py:main` — The exact `argparse` setup, `sys.argv` reading, and exit-code contract that the generated `venv/bin/reasons` launcher delegates to
- [function] `reasons/mcp_server.py:main` — The callable backing the `reasons-mcp` entry point; confirm it doesn't expect a different argv shape than `sys.exit(main())` supplies
- [file] `reasons_lib/cli.py` — Wildcard re-export shim; understand why it exists and why it is deliberately *not* listed in `[project.scripts]`
- [general] `pip-launcher-templates` — Comparing `pip`'s POSIX script template, its Windows `.exe` stub (from distlib), and `uv`/`pipx`-generated launchers to see how the same `entry_points.txt` becomes visibly different binaries

## Beliefs

- `pyproject-declares-two-console-scripts` — `[project.scripts]` at `pyproject.toml:26` declares exactly two entry points: `reasons = reasons.cli:main` and `reasons-mcp = reasons.mcp_server:main`.
- `reasons-launcher-imports-reasons-cli-main` — The generated `venv/bin/reasons` imports `main` from `reasons.cli` and calls `sys.exit(main())`; it does not import any `cmd_*` helper.
- `reasons-mcp-launcher-targets-mcp-server` — `reasons-mcp` maps to `reasons.mcp_server:main`, an entirely separate module from `reasons.cli`.
- `setuptools-backend-emits-console-scripts-section` — Because the build backend is `setuptools.build_meta` (`pyproject.toml:2`), the `[project.scripts]` table is emitted as `[console_scripts]` in the wheel's `entry_points.txt`, which is what pip reads.
- `reasons-lib-cli-is-not-a-launcher` — `reasons_lib/cli.py` re-exports `reasons.cli` via wildcard but has no corresponding `[project.scripts]` entry, so no `reasons-lib` executable is ever generated in `bin/`.
