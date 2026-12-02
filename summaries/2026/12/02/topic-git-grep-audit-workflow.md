---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: Wire the audit-grade command (explicit `paths` + `rev`) into a shell script or a new `@mcp.tool()` in `reasons/mcp_server.py` that returns `{pattern, paths, rev, matches}`.

# Wiring an Audit-Grade Grep into `reasons/mcp_server.py` (or a shell script)

The tool you want — a function that takes `(pattern, paths, rev)` and returns `{pattern, paths, rev, matches}` — **does not exist yet** in this codebase. It's neither in `reasons/api.py`, `reasons/cli.py`, nor `reasons/mcp_server.py`. So this is a new feature, not a wiring exercise.

What *does* exist are two close cousins you should model it on:

1. **`search-sources`** — searches a pre-built FTS5 chunks DB (`tests/test_search_sources.py`; registered at `reasons/cli.py:4166` as `"search-sources": cmd_search_sources`). Takes `(query, db, top_k, format)` — **no** `paths` or `rev`.
2. **`reasons search`** — the MCP tool `search()` in `reasons/mcp_server.py:58-71`, which searches the *belief* network, not files. This is your template for tool wiring.

The "audit-grade" part (`paths` + `rev` recorded in the output) is what makes the new command different. Reproducibility is the point: anyone with the same `rev` and `paths` can re-run the pattern and get the same matches.

---

## Pattern to copy: how MCP tools are written here

Every tool in `reasons/mcp_server.py` follows the same three rules:

1. **Thin wrapper around `api.*`** — see `search()` at line 58, `show()` at line 74, `explain()` at line 84. The tool body is typically 1-2 lines.
2. **Return `json.dumps(...)` strings**, never raw dicts. Look at `show()` at line 77: `return json.dumps(api.show_node(...), indent=2)`.
3. **Don't raise across the MCP boundary** — convert errors to `{"error": ...}` dicts. See `show()` lines 78-80:
   ```python
   except KeyError:
       return json.dumps({"error": f"Node '{node_id}' not found"})
   ```

Database path comes from `_get_db()` (lines 43-51), which chains `_find_db()` (lines 29-40: `REASONS_DB` env → walk up from cwd → `api.DEFAULT_DB`). **Your audit tool should probably bypass `_get_db()`** — it's not a belief-network operation, it's a filesystem/git operation. That separation is what makes it "audit-grade" independent of DB state.

---

## Recommended shape as a new MCP tool

Add to `reasons/mcp_server.py`, near the top of the Tier 2 section (around line 167 where `what_if` lives) or as a new Tier 4 section:

```python
import subprocess

@mcp.tool()
def audit(pattern: str, paths: list[str], rev: str = "HEAD") -> str:
    """Audit-grade grep: search explicit paths at an explicit git revision.

    Args:
        pattern: Regex or literal to search for
        paths: Explicit file/directory paths (no implicit defaults)
        rev: Git revision — commit sha, tag, branch, or "HEAD" for working tree

    Returns: {pattern, paths, rev, matches}
    """
    cmd = ["git", "grep", "-n", pattern, rev, "--", *paths]
    try:
        proc = subprocess.run(cmd, capture_output=True, text=True, check=False)
    except FileNotFoundError:
        return json.dumps({"error": "git not installed"})
    return json.dumps({
        "pattern": pattern,
        "paths": paths,
        "rev": rev,
        "matches": proc.stdout.splitlines(),
    }, indent=2)
```

The `list[str]` signature for `paths` matches existing style — see `nogood(node_ids: list[str])` at `mcp_server.py:216` and `propose_nogood(node_ids: list[str])` at line 386.

### Matching test

Follow the pattern in `tests/test_mcp_server.py` — the `db` fixture at lines 11-20 shows how to set `mcp_server._db`, and any test class (e.g. `TestShowTool` starting line 107) shows the bare-function + `json.loads()` style:

```python
class TestAuditTool:
    def test_returns_shape(self, tmp_path, monkeypatch):
        repo = tmp_path / "repo"
        repo.mkdir()
        (repo / "hello.txt").write_text("needle in haystack\n")
        monkeypatch.chdir(repo)
        subprocess.run(["git", "init", "-q"], check=True)
        subprocess.run(["git", "add", "."], check=True)
        subprocess.run(["git", "-c", "user.email=t@t", "-c", "user.name=t",
                        "commit", "-qm", "x"], check=True)
        out = json.loads(mcp_server.audit("needle", ["hello.txt"], rev="HEAD"))
        assert out["pattern"] == "needle"
        assert out["paths"] == ["hello.txt"]
        assert out["rev"] == "HEAD"
        assert any("needle" in m for m in out["matches"])
```

---

## Alternative: shell script via `[project.scripts]`

`pyproject.toml` lines 25-27 declare console entry points:

```toml
[project.scripts]
reasons = "reasons.cli:main"
reasons-mcp = "reasons.mcp_server:main"
```

So the natural shell wiring is:

```toml
reasons-audit = "reasons.audit:main"
```

with a minimal `reasons/audit.py`:

```python
import json, subprocess, sys

def main():
    pattern, *rest = sys.argv[1:]
    *paths, rev = rest
    proc = subprocess.run(["git", "grep", "-n", pattern, rev, "--", *paths],
                          capture_output=True, text=True)
    print(json.dumps({
        "pattern": pattern, "paths": paths,
        "rev": rev, "matches": proc.stdout.splitlines(),
    }))
```

A pure-bash version is also viable but a Python entry point reuses the packaging path that `reasons-mcp` already proves works.

---

## What's missing from the observations

- **`reasons/ask.py` was not read.** `search_source_chunks` is imported in `tests/test_search_sources.py:7`, but its real signature and whether it can be reused (e.g., if the audit command should return fuzzy chunks in addition to exact grep hits) isn't verified.
- **`cmd_search_sources` body (line 1351+)** is only referenced by name. Its exact shape is inferred entirely from its tests (query/db/top_k/format).
- **`mcp_server.py` is truncated at 500/600 lines.** Tests reference `mcp_server.status()`, `list_gated()`, `reject_proposal()`, `export_markdown()`, `topics()` — none of which appear in the visible 500 lines. The remaining ~100 lines may contain additional tool patterns worth matching.
- **No `bin/` or `scripts/` directory is shown**, so there's no established convention for standalone shell scripts to follow.

---

## Topics to Explore

- [function] `reasons/mcp_server.py:search` — Cleanest existing example of an MCP tool: thin wrapper, JSON return, passes `_get_db()` — the exact template for `audit`.
- [function] `reasons/cli.py:cmd_search_sources` — Closest existing "search files" command; shows the argument + format-print pattern if you go the CLI route instead.
- [file] `reasons/ask.py` — Home of `search_source_chunks(query, db, top_k)`; decide whether your audit tool should return exact grep lines or fuzzy FTS5 chunks.
- [file] `reasons/mcp_server.py` lines 500-600 — Truncated tail containing `status`, `list_gated`, `reject_proposal`, `export_markdown`, `topics`; may set extra conventions.
- [general] `audit-trail-patterns` — How other commands record provenance (`log` command referenced in `README.md:179`, `reasons/network.py:24` propagation log); informs how much metadata should ride on `matches`.

---

## Beliefs

- `mcp-tools-return-json-strings` — Every `@mcp.tool()` in `reasons/mcp_server.py` returns `json.dumps(...)` — never a raw dict or plain string.
- `mcp-tools-catch-errors-as-json` — Tools that can fail (`show`, `explain`, `retract`, `add`) convert exceptions into `{"error": ...}` JSON rather than letting them propagate.
- `audit-tool-is-new-feature` — No existing function in `reasons/api.py`, `reasons/cli.py`, or `reasons/mcp_server.py` accepts `(pattern, paths, rev)` and returns `{pattern, paths, rev, matches}`.
- `search-source-chunks-operates-on-fts5-db` — `search_source_chunks(query, db, top_k)` searches a pre-built FTS5 `chunks` table (per `tests/test_search_sources.py`), not live filesystem paths.
- `_get_db-provides-lazy-db-resolution` — `_find_db()` checks `REASONS_DB`, then walks up from cwd looking for `reasons.db`, then falls back to `api.DEFAULT_DB`; `_get_db()` caches it in `mcp_server._db`.
