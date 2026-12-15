---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: The flags that expand ripgrep's view to include gitignored and dotfile paths, useful when auditing `.venv/`, `.coverage`, or `.code-expert/`.

## Ripgrep Flags for Auditing Hidden and Ignored Paths

### The honest finding: this codebase does not use ripgrep

Despite the topic, the observations contain **zero** ripgrep invocations or flag references. The targeted searches confirm this:

- `ripgrep_flag_usage_py` searched for `ripgrep|--hidden|--no-ignore|--unrestricted|\brg\b|-uu` across Python files and returned **0 matches**.
- `ripgrep_docs_md` searched the same tokens (plus `.venv`, `.coverage`, `.code-expert`) across markdown docs and only matched the venv setup commands in `CONTRIBUTING.md:11-12`.
- `reasons/cli.py` (240 lines inspected, 4468 total) is a thin argparse wrapper around `reasons.api` — its imports are only `argparse`, `json`, `os`, `sys`, `pathlib.Path`, `importlib.metadata.version`, and `.api` (see `cli_imports`). No subprocess, no `shutil.which("rg")`, no `RipgrepProcess`.
- `reasons_lib/cli.py` is a 3-line re-export shim (`from reasons.cli import *`).

So **the codebase gives no evidence of a ripgrep search layer** to configure. The closest thing to the `.venv/`, `.coverage/`, `.code-expert/` topic is a *test-exclusion* set, not a search-inclusion set.

### What the codebase does contain around these paths

`tests/conftest.py:17-18` defines:

```python
_TOOL_ARTEFACTS = {".pytest_cache", "__pycache__", ".venv", "uv.lock",
".coverage", "coverage.xml", "htmlcov"}
```

and line 23 uses it to filter test collection (`if name not in _TOOL_ARTEFACTS and not name.startswith(".coverage.")`). This is the **opposite** intent of the topic: it excludes these paths from pytest discovery so the test suite doesn't wander into the venv or coverage output. It is not a ripgrep config, and it lives in test fixtures — not in a search/audit command.

`CONTRIBUTING.md:11-12` merely documents `python -m venv .venv` / `source .venv/bin/activate`. Again, lifecycle setup, not search scope.

### The flags themselves (general ripgrep knowledge, not from this repo)

Since the reader is asking what these flags *are*, here they are — but note these do not appear in the observed code and cannot be verified against it:

| Flag | Effect | What it unlocks |
|---|---|---|
| `--hidden` | Includes dotfiles/dot-directories (`.venv/`, `.coverage`, `.code-expert/`) | Dotfile trees |
| `--no-ignore` | Ignores `.gitignore`, `.ignore`, `.rgignore`, global ignores | Gitignored build/env dirs |
| `--no-ignore-vcs` | Only stop respecting VCS ignore files (`.gitignore`) | Narrower than `--no-ignore` |
| `--no-ignore-parent` | Don't crawl up to parent `.gitignore`s | Repos embedded inside larger trees |
| `--no-ignore-global` | Don't apply `~/.config/ripgrep/ignore` | Cross-project audit hygiene |
| `-u` / `--unrestricted` | Level 1: `--no-ignore` | Gitignored files |
| `-uu` | Level 2: `--no-ignore --hidden` | **Gitignored + dotfiles** — the combo needed to see `.venv/`, `.code-expert/` |
| `-uuu` | Level 3: also `--binary` | Binary artefacts in `.venv/` |
| `-g`/`--glob` / `--iglob` | Explicit include/exclude patterns | Targeted audits of one artefact family |

For auditing `.venv/`, `.coverage`, and `.code-expert/` specifically, the idiomatic invocation is `rg -uu <pattern>` (or the granular pair `rg --hidden --no-ignore <pattern>`), often combined with `-g '.venv/**'` to keep results scoped.

### What's missing from the observations

To actually answer "which flags *this project* uses," we would need:

1. Any script, Makefile, `tox.ini`, `noxfile.py`, `pre-commit` config, or CI workflow that shells out to `rg`.
2. A search/replace or audit module that would justify a `ripgrep` dependency in `pyproject.toml`.
3. A `--files` / `--type` filter definition if the project ships custom rg globs.
4. Confirmation that `tests/conftest.py`'s `_TOOL_ARTEFACTS` is not itself consumed by a search helper elsewhere (only its definition and one usage are visible).

## Topics to Explore

- [file] `tests/conftest.py` — Home of `_TOOL_ARTEFACTS` (lines 17-23); check whether any helper reads this set to drive a search command rather than just pytest collection.
- [general] `ripgrep-unrestricted-flag-docs` — Verify the `-u`/`-uu`/`-uuu` escalation against the official `rg --help` reference for the exact rg version the project targets.
- [general] `audit-search-invocations` — Search the full repo (including `Makefile`, `.github/workflows/`, `pre-commit`, `tox.ini`, `pyproject.toml`) for `rg `, `ripgrep`, or `subprocess` calls to confirm whether a search layer exists outside the captured files.
- [file] `reasons/cli.py` — 4468-line argparse wrapper; confirm no subcommand shells out to `rg` for repository audits.
- [general] `gitignore-scope-precedence` — Understand the ignore-file hierarchy (`--no-ignore-vcs` vs `--no-ignore-dot` vs `--no-ignore-parent`) before choosing granular flags over the blunt `-uu`.

## Beliefs

- `codebase-has-no-ripgrep-invocations` — No source file in the observations invokes `rg`, `ripgrep`, or passes `--hidden`/`--no-ignore`/`--unrestricted`/`-uu`.
- `conftest-excludes-tool-artefacts` — `tests/conftest.py` defines `_TOOL_ARTEFACTS` (lines 17-18) containing `.venv`, `.coverage`, and friends, and filters test collection by it (line 23).
- `reasons-cli-wraps-reasons-api` — `reasons/cli.py` is a thin argparse layer whose `cmd_*` functions delegate to `reasons.api`, with no search subprocess.
- `reasons-cli-has-stdlib-only-deps` — `cli_imports` shows `reasons/cli.py` imports only `argparse`, `json`, `os`, `sys`, `pathlib.Path`, `importlib.metadata.version`, and `.api` — no ripgrep binding.
- `reasons-lib-cli-reexports-reasons-cli` — `reasons_lib/cli.py` (3 lines, line 1 `from reasons.cli import *`) is a pure re-export shim.
