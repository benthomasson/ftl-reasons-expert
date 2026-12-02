---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: How `uv tool install` / `uvx` generate launchers differently from pip, even though both read the same `entry_points.txt`.

# How `uv tool install` / `uvx` and `pip` generate launchers from the same `entry_points.txt`

## The shared input contract

Both tools consume the same declaration in `pyproject.toml`:

- `[project.scripts]` at `pyproject.toml:26`
- `reasons = "reasons.cli:main"` and `reasons-mcp = "reasons.mcp_server:main"` (lines 27–28)

At install time, the backend (`setuptools.build_meta` here) writes that mapping into `ftl-reasons-0.59.0.dist-info/entry_points.txt` inside the installed distribution. That file is the *only* thing both tools need — it's a `console_scripts` group mapping `command_name → module:callable`. Everything that differs afterwards is in how each tool turns that mapping into an executable on `PATH`.

## What pip does

`pip install` operates on the **currently active environment** (or `--user` / system). For each `console_scripts` entry, pip's wheel installer (`src/pip/_internal/operations/install/wheel.py`, backed by `src/pip/_vendor/distlib/scripts.py`) writes a real script file into `<env>/bin/` (or `Scripts\` on Windows):

- **Unix**: a small Python script whose shebang is the **interpreter that pip ran under** (`sys.executable`), and whose body directly imports the callable — roughly `from reasons.cli import main` then `sys.exit(main())`. Older pip used `pkg_resources.load_entry_point('ftl-reasons', 'console_scripts', 'reasons')`.
- **Windows**: a `reasons.exe` copy of `distlib`'s launcher (`t64.exe`/`w64.exe`) with the `#!<python path>` header embedded, plus `reasons-script.py`. For long shebangs it also emits `_launcher.py`.

Consequences of pip's design:

- The shebang **hardcodes the installing interpreter**, so moving the venv, upgrading the base Python, or long paths on macOS break the launcher (the classic "long shebang" problem).
- The script is installed into *whatever env pip was pointed at*; there is no isolation from `pip install --user` collisions with system packages.
- `pip uninstall` removes the `.dist-info` and any launcher whose name matches.

## What `uv tool install` does

`uv tool install` (per `SKILL.md:25`, `uv tool install -e ~/git/ftl-reasons`) never touches the ambient environment. It:

1. Creates a **dedicated uv-managed virtualenv** under its tool cache (e.g. `~/.local/share/uv/tools/ftl-reasons/`), installs `ftl-reasons` into that env only.
2. Reads `entry_points.txt` from that env's `dist-info` — same file, same `reasons`/`reasons-mcp` mapping.
3. Writes a **launcher shim** into `~/.local/bin/` whose interpreter is the *tool env's* Python, not the shell's active venv. On Unix this is a small script/native-shim that `exec`s the tool env Python; on Windows it's a `.exe` built from `uv-trampoline` (one universal binary, target interpreter path appended) instead of distlib's per-arch copies.

So the **body is essentially the same** (`import reasons.cli.main; main()`); the differences are:

- **Which interpreter the shebang/header points at** — always the tool's private env.
- **Isolation** — the tool env lives in uv's cache, not in `$VIRTUAL_ENV` or user site-packages. `pip install` into a system Python on a PEP 668 system would refuse without `--break-system-packages`; `uv tool install` never runs into that because it never installs into the system env.
- **`-e` (editable)** semantics are honored by the launcher pointing at the tool env, which points at `~/git/ftl-reasons`; editing `reasons/cli.py` is picked up because the launcher re-imports on each run.
- **Uninstall** removes the private env and the shim together.

## What `uvx` does (and `uv tool run`)

`uvx` is `uv tool run` — a **one-shot** version of the above with one critical difference: **no launcher is written to `PATH` at all**. `uvx` resolves (or builds/caches) the ephemeral env for the spec, then directly execs the entry point in that env. It's "install-and-run, discard the launcher."

That is why the fallback in `SKILL.md:27` is spelled:

```
uvx --from ftl-reasons reasons $ARGUMENTS
```

`--from` decouples the *distribution to install* (`ftl-reasons`, the project name) from the *command to run* (`reasons`). In uvx, `uvx reasons` alone would look for a distribution literally named `reasons`; because `ftl-reasons` ≠ `reasons`, the `entry_points.txt` mapping must be consulted explicitly via `--from`. With `uv tool install`, the same disambiguation happens once at install time, and the persistent shim just remembers it.

## `uv run` (for contrast)

`uv run reasons ...` (used throughout `CLAUDE.md:55–80`) sits between pip and tools: it uses the **project environment** (`uv run` syncs one), so the entry point is resolved from that env's `entry_points.txt` exactly like pip would in that venv. It does not generate a launcher; each invocation resolves the command from the project env. So:

| Mode | Env | Persistent launcher | Interpreter baked into launcher |
|---|---|---|---|
| `pip install` | active/user/system | yes | `sys.executable` at install time |
| `uv run reasons` | project env | no (per-invocation) | project env python |
| `uv tool install` | uv tool cache env | yes | tool cache env python |
| `uvx --from … reasons` | ephemeral/cached env | **no** | ephemeral env python |

## What the observations don't show

The gathered observations are all *this project's* files (`pyproject.toml`, docs, `reasons/cli.py`, `reasons_lib/cli.py`). They demonstrate the **input** (two console scripts at `pyproject.toml:26`) and the **call sites** (`uv run reasons`, `uvx --from ftl-reasons reasons`, `uv tool install -e …`), but they contain **zero** of pip's `wheel.py`/`distlib/scripts.py` launcher-generation code, and zero of uv's `uv-tool` / `uv-trampoline` Rust sources. The specific byte-level launcher formats described above are from each tool's external implementation, not inferable from this repo alone. If you wanted first-party evidence, you'd need to read those two tool sources.

A useful side-effect visible in *this* repo: `reasons_lib/cli.py` is a 3-line re-export (`from reasons.cli import *`), and `[tool.setuptools] packages = ["reasons", "reasons_lib"]` installs both top-level packages. The launcher generated by either tool still targets `reasons.cli:main` — the `reasons_lib` re-export is *not* what the launcher calls, which is a good sanity check that launcher generation is purely driven by the `entry_points.txt` mapping and not by whatever `cli.py` happens to import.

## Topics to Explore

- [file] `pyproject.toml` — Lines 26–28 are the only source of truth for the `reasons` / `reasons-mcp` launchers; both pip and uv derive everything from it.
- [file] `reasons/cli.py` — Contains the 4,192-line implementation behind `reasons.cli:main` that every launcher ultimately imports.
- [file] `.claude/skills/reasons/SKILL.md` — Documents the three invocation modes (`uv tool install -e`, `uv run reasons`, `uvx --from ftl-reasons reasons`) side-by-side.
- [general] `uv-tool-launcher-generation` — The uv crate that builds the per-tool shim and trampoline; the counterpart to pip's `distlib.scripts`.
- [general] `pep-668-externally-managed` — Why `uv tool install` avoids the system-env refusal that pip hits.

## Beliefs

- `ftl-reasons-has-two-console-scripts` — `pyproject.toml:26–28` declares exactly two `[project.scripts]` entries: `reasons = "reasons.cli:main"` and `reasons-mcp = "reasons.mcp_server:main"`.
- `command-name-differs-from-distribution-name` — The distribution is `ftl-reasons` (project name), which matches neither command name, so `uvx` must use `--from ftl-reasons reasons` (SKILL.md:27) instead of `uvx reasons`.
- `reasons-entry-point-implements-cli-main` — The `reasons` command resolves to `reasons.cli:main`; `reasons_lib/cli.py` is only a 3-line `from reasons.cli import *` re-export and is not the launcher target.
- `uv-run-requires-project-entry-points` — `uv run reasons ...` (used in `CLAUDE.md:55–80`) resolves the command from the project environment's installed `entry_points.txt`, so it depends on `ftl-reasons` being installed into that env.
- `uv-tool-install-produces-persistent-launcher` — `uv tool install -e ~/git/ftl-reasons` (SKILL.md:25) creates a persistent shim in uv's tool bin dir; `uvx` (SKILL.md:27) does not, making it the fallback when no persistent install exists.
