---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: `git log -p --follow -- pyproject.toml` to reconstruct every `[project.scripts]` version ever committed and detect any historical `rms-mcp` entry.

## What the command actually does

```
git log -p --follow -- pyproject.toml
```

Decomposed flag-by-flag:

| Flag | Meaning for this query |
|---|---|
| `git log` | Walk commits reachable from `HEAD`, newest → oldest. |
| `-p` / `--patch` | Emit a unified diff for **each commit that touches the path**, not the full file. |
| `--follow` | Enable rename detection for the single pathspec: when a commit renames `old/path` → `pyproject.toml`, include the pre-rename history of that file too. Requires exactly one path (which is why `-- pyproject.toml` is present). |
| `--` | End-of-options; everything after is a pathspec, so `pyproject.toml` isn't parsed as a branch/tag. |

The output is a chronological series of hunks of the form:

```
commit <sha>
Author: ...
Date: ...

    <subject>

diff --git a/pyproject.toml b/pyproject.toml
@@ -24,9 +24,9 @@ [project.optional-dependencies]
 ...
 [project.scripts]
-reasons = "rms.cli:main"
-reasons-mcp = "rms.mcp_server:main"
+reasons = "reasons.cli:main"
+reasons-mcp = "reasons.mcp_server:main"
```

## Reconstructing every `[project.scripts]` version

The **baseline** comes from the current tree (see `search_for_project_scripts_declarations` and `search_mcp_references_in_pyproject`):

- `pyproject.toml` line 26: `[project.scripts]`
- line 27: `reasons = "reasons.cli:main"`
- line 28: `reasons-mcp = "reasons.mcp_server:main"`
- line 19: `mcp = ["mcp>=1.0"]` (the optional dependency that backs the MCP server)
- `reasons/mcp_server.py` usage docstring (lines ~1–7) shows `reasons-mcp` as the installed console command

To walk history, treat each hunk that includes `[project.scripts]` as a "version":

1. Every `-` line inside the block is the **previous** version.
2. Every `+` line inside the block is the **new** version.
3. Use `-U` to guarantee full block context: `git log -p --follow -U20 -- pyproject.toml`.
4. Correlate each hunk with the `version = "…"` line in the same diff's `[project]` section so you can map "scripts block at commit X" to a release version.
5. **Caveat:** `-p` only shows *changed* hunks, not the entire block. If a commit adds `reasons` but leaves `reasons-mcp` untouched, you won't see the untouched line. For a strict "every version" reconstruction you need to materialize the block at each commit:

   ```bash
   for c in $(git log --follow --format=%H -- pyproject.toml); do
     git show "$c:$(git log --follow --format=%H --diff-filter=R --name-status "$c..HEAD" -- pyproject.toml | head -1 | cut -f1 || echo pyproject.toml)" \
       | sed -n '/^\[project\.scripts\]/,/^\[/p'
   done
   ```

   (in practice most people just accept the `-p -U20` approach, because each commit's hunk is enough to reconstruct the block when the whole block is visible in the context lines).

## Detecting historical `rms-mcp`

The current tree has **zero** matches for `rms-mcp` (`search_for_rms_mcp_anywhere.total_count = 0`), so any `rms-mcp` occurrence is purely historical. Three complementary queries:

```bash
# (a) Show every commit that added/removed the literal string (pickaxe; precise)
git log -S 'rms-mcp' -p -- pyproject.toml

# (b) Regex over the patch stream (fast, but can also match +/- lines in
#     non-[project.scripts] blocks, e.g. dependency lines)
git log -p --follow -- pyproject.toml | grep -n 'rms-mcp'

# (c) Include all branches / reflog (catches sidebar branches / tags)
git log --all -S 'rms-mcp' -p -- pyproject.toml
```

The `CHANGELOG.md` entry for **0.3.0** is strong prior evidence:

> Renamed from `rms` to `reasons` (CLI, library, package) based on 5pp LLM accuracy improvement in ablation study

Combined with today's `reasons-mcp` at `pyproject.toml` line 28, the most likely earlier spelling is `rms-mcp = "rms.mcp_server:main"` in a `[project.scripts]` block for versions ≤ 0.2.x. That name would have been **added** to `pyproject.toml` at the same commit that introduced the MCP server, **removed/replaced** at the 0.3.0 rename commit, and never reintroduced. `git log -S 'rms-mcp'` is the cleanest way to prove or refute this.

Also worth noting: the `reasons_lib/mcp_server.py` shim (`from reasons.mcp_server import *`) suggests the package itself moved from `reasons_lib`-style to `reasons`-style at some point — but `[project.scripts]` only points to `reasons.*`, so the shim is for import compatibility, not entry points.

## What the observations **don't** give us

The observations are a **static snapshot** of the working tree (plus a partial changelog). They cannot prove the historical shape of `[project.scripts]`; only running the git command itself can. Specific gaps:

- **No `git log` output was returned** — so we cannot confirm whether a `rms-mcp` line ever existed in `pyproject.toml`, only that the project was renamed from `rms` → `reasons` at 0.3.0.
- **Pre-PEP-621 packaging is invisible.** `search_packaging_entrypoint_conventions` finds only `[project.scripts]` at line 26 — no `setup.py` or `setup.cfg` in the current tree. But if the project ever shipped entry points via `entry_points = {"console_scripts": […]}` in `setup.py`, `--follow -- pyproject.toml` will not see it. A parallel query like `git log -p --follow -- setup.py` (or `git log -S 'rms-mcp' -- '*.py'`) would be needed.
- **`--follow` only follows a single file.** A rename like `pyproject.toml → packaging/pyproject.toml` will be tracked, but a split/merge across files won't. To be safe, cross-check with `git log --all --follow --name-status -- pyproject.toml`.
- **The changelog excerpt stops at 0.18.0** while the current `pyproject.toml` is `version = "0.59.0"` — 41 releases of history are not in the supplied excerpt, so even if the changelog records the rename, later releases that touched `[project.scripts]` are not visible here.
- **`--follow` and case-insensitive filesystems** can silently miss `Pyproject.toml`-style renames.

## Topics to Explore

- [repo] `pyproject.toml` — Run `git log -p --follow -U20 -- pyproject.toml` locally and diff the reconstructed `[project.scripts]` blocks against each `version = "…"` line to build the release-by-release table.
- [general] `git-pickaxe-S-flag` — Compare `git log -S 'rms-mcp'` (pickaxe) vs. `git log -p | grep 'rms-mcp'`; the pickaxe only reports commits where the *count* of the string changed, which is usually what you want for "did this line ever exist?"
- [file] `CHANGELOG.md` — Cross-reference the 0.3.0 "Renamed from `rms` to `reasons`" entry against the git history of `pyproject.toml` to confirm the exact commit and the line that was added/removed.
- [function] `reasons/mcp_server.py:main` — The `reasons-mcp` script at `pyproject.toml:28` resolves to this symbol; confirm the historical `rms-mcp` target was `rms.mcp_server:main` (i.e., the same module before the package rename).
- [general] `setup.py-entry-points-history` — Run `git log -p --follow -- setup.py setup.cfg` to catch any pre-PEP-621 `console_scripts` declarations that `--follow pyproject.toml` cannot see.

## Beliefs

- `project-scripts-contains-reasons-mcp` — `pyproject.toml` line 28 declares `reasons-mcp = "reasons.mcp_server:main"` inside `[project.scripts]` (line 26), and this is the only entry-point declaration in the current tree.
- `rms-mcp-absent-from-current-tree` — A repo-wide search for `rms-mcp` returns 0 matches, so any occurrence must be recovered from git history, not from the working tree.
- `project-renamed-from-rms-to-reasons` — `CHANGELOG.md` records under `[0.3.0]` that the project was "Renamed from `rms` to `reasons` (CLI, library, package)," implying earlier commits likely used `rms-*` entry-point names.
- `mcp-optional-dependency-required` — `pyproject.toml` line 19 declares `mcp = ["mcp>=1.0"]` as an optional dependency, and `reasons/mcp_server.py` raises `ImportError` when `mcp` is missing — so `reasons-mcp` cannot run without `ftl-reasons[mcp]`.
- `pyproject-scripts-is-the-only-entry-point-format` — Searching for `console_scripts|entry_points|project.scripts` returns only `pyproject.toml:26`, confirming the current configuration is PEP 621-only; any `setup.py`-based entry points must live in history.
