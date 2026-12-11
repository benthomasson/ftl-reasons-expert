---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: Why `uv tool install` avoids the system-env refusal that pip hits.

# Why `uv tool install` sidesteps the pip "externally-managed" refusal

## Short answer

The refusal is not about this project — it's about **which interpreter's `site-packages` you write into**. pip, invoked as bare `pip install ftl-reasons`, targets whatever interpreter is first on `PATH`. On a distro/Homebrew-managed Python that interpreter carries a PEP 668 `EXTERNALLY-MANAGED` marker, so pip aborts:

```
error: externally-managed-environment
× This environment is externally managed
```

`uv tool install ftl-reasons` never touches that interpreter's environment. It builds a **dedicated venv per tool** (under `~/.local/share/uv/tools/ftl-reasons`) using an interpreter uv selects itself, installs the package there, and drops an executable shim in `~/.local/bin`. Since no system `site-packages` is written to, the PEP 668 guard is never consulted.

## What the repo actually shows

The repository contributes only the **metadata half** of this story — the isolation half lives in the `uv` binary, which is not in these observations.

- `README.md:20` — `pip install ftl-reasons`
- `README.md:26` — `uv tool install ftl-reasons`
- `README.md` (Install section, after line 26) — `uvx ftl-reasons <command>`, i.e. the same isolated-execution idea but ephemeral (no persistent tool env).
- `.claude/skills/reasons/SKILL.md:25` — `uv tool install -e ~/git/ftl-reasons`, confirming editable installs also land in the tool env rather than the system env.

The piece that makes the tool *runnable by bare name* once installed is `pyproject.toml:26-28`:

```toml
[project.scripts]
reasons = "reasons.cli:main"
reasons-mcp = "reasons.mcp_server:main"
```

`uv tool install` reads `[project.scripts]` and generates the `reasons` launcher inside the tool venv; that launcher is what gets exposed on `PATH`. `pip install` reads the same table and writes the same kind of launcher — but into the target environment, which is exactly the environment PEP 668 forbids.

Two supporting details in `pyproject.toml`:

- `pyproject.toml:12` — `dependencies = []`. The tool venv therefore contains essentially just `ftl-reasons`; nothing forces a resolution against packages already installed system-wide.
- `pyproject.toml:11` — `requires-python = ">=3.10"`. uv can satisfy this from any compatible interpreter it manages (or one given with `--python`), so it is not obliged to reuse the system interpreter at all.

## Why the README can list both without contradiction

`pip install` is not universally broken — it is broken **in a managed system interpreter**. The other documented pip path is `CONTRIBUTING.md:13`:

```
pip install -e ".[test]"
```

That is the contributor flow, which presumes an activated project venv (the same venv `uv run reasons ...` uses throughout `CLAUDE.md:55-80`). Inside a venv there is no `EXTERNALLY-MANAGED` marker, so pip proceeds normally. The user-facing `README.md:20` line is the one that depends on the reader's environment being unmanaged or already virtualised; `README.md:26` removes that dependency.

## What the observations do *not* contain

I can explain the metadata side from these files, but the following are missing and would be needed to prove the claim end-to-end rather than assert it:

1. The actual pip failure text and the interpreter it came from (`which python`, `python -c "import sysconfig; print(sysconfig.get_path('stdlib'))"`), plus the `EXTERNALLY-MANAGED` file's location.
2. The `uv` version and `uv tool dir` output, to confirm where the tool venv was created on this machine.
3. Any uv source — nothing in this repo implements the isolation; `.claude/skills/reasons/SKILL.md` and `README.md` only *document* invoking it.
4. Whether `~/.local/bin` is on `PATH`, which determines whether the shim is actually reachable after `uv tool install`.

## Topics to Explore

- [file] `pyproject.toml` — `[project.scripts]` at lines 26–28 is the contract both pip and `uv tool install` consume to build the `reasons` launcher
- [file] `CONTRIBUTING.md` — Line 13's `pip install -e ".[test]"` only makes sense inside an activated venv; check the surrounding instructions for that assumption
- [general] `pep-668-externally-managed` — How the `EXTERNALLY-MANAGED` marker is discovered and which installers honour it
- [general] `uv-tool-venv-layout` — What `uv tool dir` and `~/.local/share/uv/tools/ftl-reasons` contain, and how the `~/.local/bin` shim is generated
- [file] `.claude/skills/reasons/SKILL.md` — Line 25's editable tool install shows the dev loop that replaces a system-wide `pip install -e`

## Beliefs

- `uv-tool-install-uses-project-scripts-entrypoint` — `uv tool install` generates the `reasons` executable from the `reasons = "reasons.cli:main"` entry at `pyproject.toml:27`, not from any file in the repo.
- `ftl-reasons-declares-no-runtime-dependencies` — `pyproject.toml:12` sets `dependencies = []`, so a tool environment for this package contains no third-party runtime packages.
- `system-env-refusal-is-external-to-repo` — No file in the observed codebase implements or suppresses the PEP 668 refusal; only `README.md:20` and `README.md:26` document the two install paths.
- `readme-documents-pip-and-uv-tool-paths` — `README.md` presents `pip install ftl-reasons` (line 20) and `uv tool install ftl-reasons` (line 26) as alternatives, plus `uvx` for no-install execution.
- `editable-install-targets-tool-env` — `.claude/skills/reasons/SKILL.md:25` documents `uv tool install -e ~/git/ftl-reasons`, an editable install into the uv tool environment rather than the system environment.
