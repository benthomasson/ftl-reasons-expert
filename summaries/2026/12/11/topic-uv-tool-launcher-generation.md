---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: The uv crate that builds the per-tool shim and trampoline; the counterpart to pip's `distlib.scripts`.

# The uv shim/trampoline crate — cannot be explained from these observations

## Verdict: insufficient evidence

The concept you're asking about — uv's counterpart to `distlib.scripts`, i.e. the crate that emits per-tool launcher shims (and, on Windows, a small native **trampoline** executable with the target path appended) — **is not present in the gathered observations at all.** Two searches confirm this directly:

| Search | Pattern | Result |
|---|---|---|
| `search_trampoline_all_files` | `trampoline` | `total_count: 0` |
| `search_distlib_all_files` | `distlib` | `total_count: 0` |

There is no `Cargo.toml`, no `crates/` directory, no `.rs` file, and no vendored uv source in `list_repo_depth_two`. The repository is a **Python package** (`ftl-reasons`), built by setuptools:

```toml
# pyproject.toml:1-3
[build-system]
requires = ["setuptools>=68.0"]
build-backend = "setuptools.build_meta"
```

So this repo is a **consumer** of uv's shim behavior, not the crate that implements it. Any explanation of the crate's internals (how the trampoline binary is embedded, how the shebang/launcher is generated) would be me importing outside knowledge — flagged as such below — rather than reading the code.

## What the observations *do* show

### 1. The two commands that will be shimmed

`pyproject.toml:26-28` declares exactly two console entry points:

```toml
[project.scripts]
reasons = "reasons.cli:main"
reasons-mcp = "reasons.mcp_server:main"
```

These two lines are the *input* to whatever tool writes the launcher. `reasons/mcp_server.py` and `reasons/cli.py` both exist at repo root depth two, so both targets resolve.

### 2. uv is present only as a CLI, in three roles

- **CI**: `.github/workflows/tests.yml:19-20`, `48-49`, `65-66` `uses: astral-sh/setup-uv@v5`; the workflow then runs `uv python install` (`:23`, `:52`, `:69`) and `uv run …` (`:26`, `:57`, `:73`).
- **Repo-local execution**: `CLAUDE.md:55-68` documents `uv run reasons <subcommand>` throughout.
- **Tool installation**: `.claude/skills/reasons/SKILL.md:25` — `reasons $ARGUMENTS` (if installed via `uv tool install -e ~/git/ftl-reasons`)`, with `:26` as the `uv run` fallback.

Line 25 is the only place in the whole observation set where uv's shim machinery is actually *exercised*: `uv tool install` is what consumes the `[project.scripts]` table and materializes an executable `reasons` on `PATH`. Everything else is `uv run`, which resolves the entry point in-process via the project environment and does not need a persistent shim.

### 3. Naming collision worth calling out

34 hits for `shim` exist, but **none are executable launchers**. All of them are Python import-path compatibility stubs:

```
CLAUDE.md:35            # backwards-compat shim — re-exports from reasons/
reasons_lib/__init__.py:1  """Backwards-compatibility shim — use ``import reasons`` instead."""
reasons_lib/api.py:1       """... use ``from reasons.api`` ..."""
```

`reasons_lib/` mirrors `reasons/` file-for-file (`api.py`, `ask.py`, `cli.py`, `mcp_server.py`, …). This is *module-alias* shimming, a completely different problem from *console-script* shimming. When reasoning about uv's trampoline crate, do not let these 34 hits mislead you.

## What the uv crate actually does (external knowledge — not from these observations)

Labeling this clearly because the searched corpus doesn't contain it: uv's implementation lives in `crates/uv-trampoline` in the `astral-sh/uv` repository. The design mirrors `distlib.scripts` but solves the Windows problem differently — rather than writing a `.exe` launcher from a template, uv ships a **precompiled trampoline binary** (one per architecture, plus a console-vs-GUI variant) and produces the shim by concatenating that binary with a trailer carrying the target interpreter path and module entry point. On Unix the shim is a plain text file with a `#!` line, much like pip's. Verify all of this against the actual uv source before repeating it.

**None of that is confirmed by the data above.**

## What is missing to answer the question properly

1. The `astral-sh/uv` source tree, specifically `crates/uv-trampoline/` — or a `Cargo.toml`/`.rs` file anywhere in scope.
2. The *output* of a `uv tool install`: the generated `reasons` script/shim body and, on Windows, the produced `.exe` and its trailer bytes.
3. The `uv` version in use — `astral-sh/setup-uv@v5` pins the action, not the binary; shim layout has changed across releases.
4. Any build hook in this repo that inspects or overrides entry points — none is visible; `[tool.setuptools] packages = ["reasons", "reasons_lib"]` (`pyproject.toml:31-32`) is the only packaging config.

## Topics to Explore

- [repo] `astral-sh/uv` — Source of the shim/trampoline implementation the question is about; start at `crates/uv-trampoline` and the tool-install code path that writes launchers
- [file] `pyproject.toml` — Lines 26-28 supply the two entry points (`reasons`, `reasons-mcp`) that any installer must turn into shims
- [file] `.claude/skills/reasons/SKILL.md` — Line 25 is the sole documented `uv tool install` invocation, i.e. the only place shim generation is triggered here
- [general] `uv-tool-install-artifacts` — Capture what `uv tool install -e ~/git/ftl-reasons` actually writes to disk and diff it against pip's `distlib.scripts` output
- [file] `reasons_lib/__init__.py` — Contrast a module-alias shim with an executable launcher shim; the same word means two different things in this repo

## Beliefs

- `trampoline-appears-nowhere-in-repo` — A full-text search for `trampoline` across all files returns zero matches, so no trampoline implementation or generated trampoline is in scope.
- `distlib-appears-nowhere-in-repo` — A full-text search for `distlib` returns zero matches; pip's script generator is neither vendored nor referenced.
- `project-scripts-declares-two-entry-points` — `pyproject.toml:26-28` maps `reasons` to `reasons.cli:main` and `reasons-mcp` to `reasons.mcp_server:main`, and no other console scripts exist.
- `ftl-reasons-is-a-setuptools-project` — The build backend is `setuptools.build_meta` with `setuptools>=68.0`, so uv's build backend and its shim crate are not used to produce this package.
- `reasons-shim-is-a-module-alias-not-a-launcher` — All 34 `shim` matches describe `reasons_lib/` re-export stubs for Python imports, unrelated to executable console-script shims.
- `uv-tool-install-requires-project-scripts` — The documented `uv tool install -e ~/git/ftl-reasons` flow depends on the `[project.scripts]` table to know which executables to generate.
