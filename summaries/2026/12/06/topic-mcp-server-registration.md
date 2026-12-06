---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: The `reasons-mcp = "reasons.mcp_server:main"` entry point suggests external registration under the name `reasons-mcp`; worth confirming whether an `rms-mcp` alias ever existed externally.

# Entry Point Analysis: `reasons-mcp` vs. Possible `rms-mcp` Alias

## What the observations establish

**Current registration (definitive):**
`pyproject.toml` line 28 declares exactly two console scripts:

```
reasons     = "reasons.cli:main"
reasons-mcp = "reasons.mcp_server:main"
```

So in the shipped package, the only MCP-facing executable is `reasons-mcp`, which dispatches to `main` in `reasons/mcp_server.py`.

**Internal references to `reasons-mcp` (all consistent):**
- `reasons/mcp_server.py` lines 4, 5, 8, 9 — module docstring describes invocation and Claude Code registration (`claude mcp add reasons -- reasons-mcp`, plus the `REASONS_DB=...` variant).
- `pyproject.toml` line 28 — the entry point itself.

That's the full surface. The MCP server registers itself with Claude under the *logical* MCP name `reasons` (`FastMCP("reasons")` at `reasons/mcp_server.py:~22`), but the *executable name* is `reasons-mcp`. These are two different identifiers — this distinction matters below.

**No `rms-mcp` anywhere:**
- `search_rms_mcp_alias` returned `total_count: 0` across the repo.

So no source file, docstring, README, or `pyproject.toml` currently references an `rms-mcp` alias.

## The rename hint

`CHANGELOG.md` line 109 says:

> Renamed from `rms` to `reasons` (CLI, library, package) based on 5pp LLM accuracy improvement in ablation study

This tells us the project **was** at one point named `rms`, and the rename touched the CLI, library, and package naming. It does **not**, however, say anything about the MCP entry point specifically — either the `rms` CLI script (`rms = "rms.cli:main"` in an old `pyproject.toml`) or a hypothetical `rms-mcp`.

That's the crux: the CHANGELOG establishes that a rename *happened*, which makes the existence of an earlier `rms-mcp` plausible, but the observations contain **zero direct evidence** of it. Absence from current source is expected regardless (renames delete old names), so `search_rms_mcp_alias → 0` is *consistent with* both "it never existed" and "it existed and was cleanly removed."

## What "externally" would mean

The question is about **external registration**, i.e., what appeared in a *published* package's metadata (`pyproject.toml` `[project.scripts]` table, or `setup.py` `entry_points['console_scripts']`) and therefore was installed as a shell-visible executable for downstream users. Two failure modes worth distinguishing:

1. **Local-only alias**: an `rms-mcp` script existed in some dev branch but was never published — no user ever got it.
2. **Published alias**: `pip install ftl-reasons==X.Y.Z` at some version actually put an `rms-mcp` executable on `$PATH`, and any user's `~/.claude.json` or Claude Code config may reference it.

The codebase alone cannot distinguish these.

## What's missing (and how to close the gap)

To answer the question definitively, you need artifacts that are **not** in the observations:

- **Git history of `pyproject.toml`**: `git log -p --follow -- pyproject.toml | grep -nE "rms-mcp|rms\\b"` would show every version of the `[project.scripts]` table ever committed, including pre-rename states.
- **CHANGELOG entries below line 109** (and above it): the line at 109 is likely inside a specific release section; surrounding entries may carry an "MCP server added/renamed" note with dates.
- **Published PyPI metadata**: `pip index versions ftl-reasons` + fetching old `*.whl`/`*.tar.gz` `METADATA`/`entry_points.txt` would show exactly which executables shipped per version.
- **Tagged release diffs**: `git diff <tag-before-rename> <tag-after-rename> -- pyproject.toml`.

If none of those turn up `rms-mcp`, the alias never existed externally. If any do, you need to grep users' Claude Code configs for `rms-mcp` — which is out of scope here.

## Bottom line

The current, authoritative answer from the codebase is: **`reasons-mcp` is the sole MCP entry point shipped today, and no `rms-mcp` alias exists in-tree.** The CHANGELOG rename notice is suggestive but non-committal about MCP specifically. Confirming "externally" requires git history and PyPI metadata, neither of which these observations include.

## Topics to Explore

- [file] `pyproject.toml` — Confirm the `[project.scripts]` block (lines 26–28) is the only place entry points are declared, and whether old renames left traces in comments.
- [file] `CHANGELOG.md` — Read the full release history around line 109 to see whether the `rms` → `reasons` rename entry enumerates MCP or only CLI/library/package.
- [general] `git-history-pyproject` — `git log -p --follow -- pyproject.toml` to reconstruct every `[project.scripts]` version ever committed and detect any historical `rms-mcp` entry.
- [general] `pypi-published-entrypoints` — Inspect `entry_points.txt` inside past `ftl-reasons` wheels to establish what executables were actually installed by users.
- [function] `reasons/mcp_server.py:main` — Verify how `main` boots `FastMCP("reasons")` and whether it reads any env var or argv that could imply an aliasing scheme.

## Beliefs

- `reasons-mcp-is-the-only-mcp-console-script` — `[project.scripts]` in `pyproject.toml` declares exactly two scripts, `reasons` and `reasons-mcp`, with no other aliases.
- `reasons-mcp-maps-to-mcp-server-main` — The `reasons-mcp` entry point resolves to `reasons.mcp_server:main`.
- `mcp-server-registers-as-reasons-not-reasons-mcp` — `FastMCP("reasons")` in `reasons/mcp_server.py` names the MCP server `reasons`; `reasons-mcp` is only the shell executable, not the MCP identity.
- `rms-to-reasons-rename-precedes-current-name` — `CHANGELOG.md` line 109 records a rename from `rms` to `reasons` covering CLI, library, and package.
- `codebase-has-no-rms-mcp-reference` — A repository-wide search for `rms-mcp` returns zero matches, so any historical alias is not represented in current source.
- `external-rms-mcp-existence-unverified` — Determining whether `rms-mcp` ever shipped requires git history and PyPI metadata not included in the gathered observations.
