---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Comparing `pip`'s POSIX script template, its Windows `.exe` stub (from distlib), and `uv`/`pipx`-generated launchers to see how the same `entry_points.txt` becomes visibly different binaries

# Same `entry_points.txt`, Four Different Binaries

## What the observations actually contain (and don't)

Before comparing launchers, be clear about scope: **none of the launcher-generation machinery lives in this repo.** The two greps confirm it — `entry_points|console_scripts|project\.scripts` returned 0 matches in source files, and `pipx|distlib|launcher|uv |\.exe` returned 0 matches. The launcher code lives in pip (vendored distlib), uv, and pipx. What this repo contributes is three things:

1. **The spec**: `[project.scripts]` in `pyproject.toml` (lines 26–28):
   ```toml
   [project.scripts]
   reasons = "reasons.cli:main"
   reasons-mcp = "reasons.mcp_server:main"
   ```
2. **The targets**: `def main():` at `reasons/cli.py:3390` and `reasons/mcp_server.py:592` — both zero-argument callables, the simplest possible entry-point form (`module:function`, no dotted attribute), so every generator takes its simplest template path.
3. **The install modes**: `README.md` (~lines 17–33) documents three: `pip install`, `uv tool install`, and `uvx`; `CLAUDE.md`'s Commands section uses a fourth mode, `uv run reasons ...`.

One search caveat: the `uv ` grep returning 0 despite `uv tool install` in the README tells you the doc search was scoped/quirky — don't over-trust negative grep results.

## The common intermediate: `entry_points.txt`

setuptools (the build backend, `pyproject.toml` line 3) serializes `[project.scripts]` into the wheel's `ftl_reasons-0.59.0.dist-info/entry_points.txt` (note hyphen→underscore normalization of the *distribution* name, while *script* names like `reasons-mcp` keep their hyphens):

```ini
[console_scripts]
reasons = reasons.cli:main
reasons-mcp = reasons.mcp_server:main
```

Every tool — pip, uv, pipx — parses this same file. Everything after that parse is tool-specific.

## pip on POSIX: a text file with a shebang

pip (via vendored distlib's `ScriptMaker`) generates `<venv>/bin/reasons` — a **plain-text Python script**, readable with `cat`:

```python
#!/home/you/.venvs/reasons-env/bin/python3
# -*- coding: utf-8 -*-
import re
import sys

from reasons.cli import main

if __name__ == '__main__':
    sys.argv[0] = re.sub(r'(-script\.pyw|\.py1?|\.exe)?$', '', sys.argv[0])
    sys.exit(main())
```

Key properties:

- **Interpreter binding is the shebang line** — an absolute path into the venv. Move or rename the venv and it breaks. `pip install --force-reinstall` regenerates it.
- **The `re.sub` strips `.exe`-style suffixes from `argv[0]`** — a cross-platform artifact baked into the shared template, pointless on Linux but harmless.
- **`sys.exit(main())` is the exit-code contract.** `main()` returning `None` → exit 0; an int → that code. The CLI handles errors itself — e.g. `cmd_init`'s `except FileExistsError` handler in `reasons/cli.py` prints to stderr and calls `sys.exit(1)` (~line 31). The launcher just propagates.
- The import is `from reasons.cli import main` — a **package import**, matching `cli.py`'s own `from . import api` (line 15). You cannot `python cli.py` directly; the launcher is what makes the relative import work by importing through the package.
- If the interpreter path contains spaces or exceeds the kernel's shebang buffer, distlib switches to a `/bin/sh` polyglot prologue (`#!/bin/sh` + `'''exec' "<python>" "$0" "$@"`), which is valid shell *and* a Python triple-quoted string.

Note also `cli.py:13` — `from importlib.metadata import version as _pkg_version`. That call only succeeds because the launcher bound you to the venv interpreter, putting `ftl_reasons-0.59.0.dist-info` on `sys.path`. Run the same code under a bare system Python and it raises `PackageNotFoundError`.

## pip on Windows: distlib's `.exe` stub

Windows can't rely on shebangs or `.py` associations, so pip generates `Scripts\reasons.exe` — a **real PE binary**. But it isn't compiled per-install: distlib ships prebuilt stub binaries *inside pip itself* (`t64.exe`/`t32.exe`/ARM64 variants; `tw*` variants for `gui_scripts`). The stub is **copied**, and a payload is **appended** to the copy:

- the shebang line (the absolute venv `python.exe` path), and
- a zipapp containing the same generated `__main__.py` script shown above.

At runtime the stub parses its own tail, extracts the interpreter path, and re-executes itself under that interpreter — Python happily runs the `.exe` as a zipapp because zip reading scans for the central directory from the file's end. So: same venv-move fragility as POSIX, but the artifact is opaque bytes instead of readable text, and gains an `.exe` suffix (`reasons-mcp.exe`). Since this package only declares `[project.scripts]` (→ `console_scripts`), the `tw*.exe`/`pythonw` path for `[project.gui-scripts]` is never exercised — relevant for `reasons-mcp`, which needs a console for MCP stdio transport.

## uv: Rust trampolines — and sometimes no launcher at all

`uv tool install ftl-reasons` (README ~line 26) creates a venv under `~/.local/share/uv/tools/ftl-reasons/` and puts `~/.local/bin/reasons` there — but recent uv versions generate a **native trampoline binary on *all* platforms**, not just Windows. The trampoline reads its configuration — interpreter path plus the `reasons.cli:main` target — from a small JSON sidecar adjacent to the executable, then execs the interpreter. Practical consequences:

- No shebang-length or spaces-in-path problems.
- The binding is repairable: rewriting the sidecar re-points the script without touching every binary.
- `head -1` shows binary garbage, not an interpreter path — the most visible difference from pip's POSIX output.

Two more modes from the README/CLAUDE.md:

- **`uvx ftl-reasons <command>`** (README ~line 32): materializes **no PATH binary at all** — it runs from a cached ephemeral environment. The same `entry_points.txt`, zero persistent artifacts.
- **`uv run reasons ...`** (every command in CLAUDE.md): executes `.venv/bin/reasons`, and since uv created that venv, the script is a uv trampoline. So even the "same" `reasons` command differs between the CLAUDE.md dev workflow and a pip-installed workflow.

## pipx: an exposer, not a generator

pipx doesn't have its own launcher template. `pipx install ftl-reasons` builds `~/.local/pipx/venvs/ftl-reasons/` **using pip**, so `venvs/ftl-reasons/bin/reasons` is byte-for-byte pip's artifact from above. pipx then *exposes* it: symlinked into `~/.local/bin` on Linux/macOS, copied on Windows. So a "pipx-generated launcher" on Linux is pip's shebang script reached through a symlink — one extra hop: PATH entry → symlink → venv script → embedded interpreter.

The interesting wrinkle: pipx can swap its backend (`pipx install --uv`, or newer default-config equivalents), in which case the exposed `reasons` becomes uv's trampoline instead. Same package, same `entry_points.txt`, different binary — decided by a flag on the installing tool, not by anything in this repo.

## Side-by-side

| | `pip install` (POSIX) | `pip install` (Windows) | `uv tool install` | `uvx` | `pipx install` |
|---|---|---|---|---|---|
| Artifact | `bin/reasons` | `Scripts\reasons.exe` | `~/.local/bin/reasons` + sidecar | none on PATH | link/copy of backend's artifact |
| Format | text script | PE binary (copied distlib stub + appended shebang/zipapp) | Rust trampoline binary | — | inherits |
| Interpreter binding | line-1 shebang | embedded shebang payload | JSON sidecar | resolved at run time | via inner artifact |
| `cat`-able | yes | no | no | n/a | yes (pip backend, POSIX) |
| Survives venv move | no | no | sidecar rewritable | n/a | no |

## What's missing from the observations

- **No built artifacts**: no wheel, no `ftl_reasons-0.59.0.dist-info/entry_points.txt` in the tree — those exist only after a build; the file's contents above are inferred from the setuptools backend's standard behavior.
- **No installer sources**: the distlib `ScriptMaker`, `launcher.c`, and uv's trampoline crate are external; their exact behavior (especially uv's trampoline rollout and sidecar format, and pipx's expose semantics) is **version-sensitive**, and the observations pin no tool versions.
- The definitive comparison is empirical: build the wheel, install it three ways, and `file`/`head -1` each artifact.

## Topics to Explore

- [repo] `pypa/distlib` — `ScriptMaker` in `distlib/scripts.py` and the C `launcher.c` are the single source of both the POSIX template and the Windows `.exe` stub that pip vendors; reading them explains every quirk (the argv[0] regex, the `/bin/sh` polyglot, the appended zipapp).
- [repo] `astral-sh/uv` — the `uv-trampoline` crate shows why entry points became binary-plus-sidecar on all platforms, and how interpreter re-pointing works without rewriting every script.
- [diff] `<venv>/bin/reasons` (pip) vs `~/.local/bin/reasons` (uv tool) — Install the same wheel both ways and compare byte-for-byte: text shebang script vs binary trampoline + JSON sidecar; also diff `Scripts\reasons.exe` payloads before/after editing the embedded shebang.
- [general] `entry-points-txt-artifact` — Run `uv build` or `python -m build` and inspect `ftl_reasons-0.59.0.dist-info/entry_points.txt` inside the wheel to see the intermediate artifact every tool consumes, including the `console_scripts` vs `gui_scripts` group distinction.
- [function] `reasons/mcp_server.py:main` — The second entry point; verify why it must be a `console_scripts` (stdio transport for MCP) and what would change on Windows if it were declared under `[project.gui-scripts]` instead.

## Beliefs

- `project-scripts-maps-to-console-scripts` — The `[project.scripts]` table in `pyproject.toml` (lines 26–28) is serialized by setuptools into the `[console_scripts]` group of `entry_points.txt` inside the wheel's `ftl_reasons-0.59.0.dist-info`, which pip, uv, and pipx all parse.
- `launcher-calls-main-with-zero-arguments` — Every launcher variant imports the entry-point target as a package module (`from reasons.cli import main`) and calls it with zero arguments, passing its return value to `sys.exit`; both targets, `reasons/cli.py:3390` and `reasons/mcp_server.py:592`, take no parameters.
- `pip-posix-launcher-is-shebang-text-script` — After `pip install ftl-reasons` on Linux/macOS, `bin/reasons` is a plain-text Python script whose first line hardcodes the absolute path of the venv interpreter, and which breaks if the venv is moved.
- `pip-windows-exe-copies-shipped-stub` — `Scripts\reasons.exe` is a byte-copy of a prebuilt distlib launcher stub (shipped inside pip) with an appended shebang and zipapp payload, not code compiled at install time.
- `uv-launchers-are-binary-trampolines` — `uv tool install ftl-reasons` produces a native trampoline executable whose interpreter binding lives in an adjacent JSON sidecar rather than a shebang line, on all platforms in recent uv versions — while `uvx ftl-reasons` produces no PATH executable at all.
