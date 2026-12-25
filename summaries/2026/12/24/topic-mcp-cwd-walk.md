---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: Investigate `tests/test_mcp_server.py:35` to determine whether MCP database discovery uses an upward directory walk.

# Does MCP database discovery walk up the directory tree?

**Short answer: Yes — that's exactly what the test at line 35 specifies.** Line 35 (`db_path = tmp_path / "reasons.db"`) sits inside `test_walks_up_from_cwd` (`tests/test_mcp_server.py:34-43`), which asserts that `mcp_server._find_db()` locates a `reasons.db` sitting **two directory levels above** the (mocked) current working directory. However, an important caveat: I'm inferring this from test behavior, because the actual implementation body was never read — see "What I could not confirm" below.

## What the test actually does

```python
# tests/test_mcp_server.py:34-43
def test_walks_up_from_cwd(self, tmp_path):
    db_path = tmp_path / "reasons.db"     # line 35 — the discovery target filename
    db_path.touch()                       # line 36 — file must exist
    subdir = tmp_path / "sub" / "deep"    # line 37 — two levels below the DB
    subdir.mkdir(parents=True)
    with patch("os.getcwd", return_value=str(subdir)), \
         patch.dict(os.environ, {}, clear=True):
        os.environ.pop("REASONS_DB", None)
        result = mcp_server._find_db()    # line 42 — takes no arguments
        assert result == str(db_path)
```

Why this can only be satisfied by an upward walk:

- `_find_db()` takes **no arguments**. With CWD = `tmp_path/sub/deep` and the only `reasons.db` anywhere being in `tmp_path`, the only way to return `str(tmp_path / "reasons.db")` is to enumerate **ancestor directories** of the CWD and check each for `reasons.db`.
- The two-level depth (`sub/deep`) rules out weaker interpretations — "check CWD only" and "check the immediate parent only" would both fail this test.
- `db_path.touch()` (line 36) combined with the sibling `test_falls_back_to_default` (lines 45–50, which expects `api.DEFAULT_DB` when no `reasons.db` exists) implies the walk only matches files that **actually exist on disk**.
- Patching `os.getcwd` (line 39) pins the mechanism: the implementation must call `os.getcwd()` **at call time** (directly or via `Path.cwd()`). It can't cache the CWD at import time, and it can't read `$PWD` — the environment is emptied at line 40 (making the `pop` on line 41 redundant belt-and-braces).
- The assertion is exact string equality, so the returned path is the ancestor path joined from the mocked `getcwd` string — not a symlink-resolved or re-anchored path.

## The full discovery contract the tests specify

Reading `TestFindDb` (line 27) and `TestGetDb` (~lines 52–68) together, database resolution has three tiers plus a cache:

1. **`REASONS_DB` env var wins** — `test_env_var_takes_precedence` (lines 29–32) sets `REASONS_DB` and asserts `_find_db()` returns it verbatim.
2. **Upward walk** — `test_walks_up_from_cwd` (34–43): from `os.getcwd()`, search ancestors for an existing `reasons.db`.
3. **Fallback** — `test_falls_back_to_default` (45–50): return `api.DEFAULT_DB` if nothing is found.
4. **Caching** — `_get_db()` memoizes the result in the module global `mcp_server._db` and only invokes `_find_db()` when that cache is `None` (`test_lazy_discovery`, `test_uses_cached_value`).

Note the `db` fixture (lines 15–24) short-circuits all of this for the tool tests (`search`, `show`, `explain`, `list_beliefs`) by assigning `mcp_server._db` directly — those tests never exercise discovery.

## What I could not confirm (insufficient observations)

- **The implementation body of `_find_db`.** It must live in `reasons/mcp_server.py` (that module imports `json`, `os`, and `reasons.api`, and the test calls `mcp_server._find_db()` directly), but we only saw its import list. `reasons_lib/mcp_server.py` turned out to be a one-line shim — `from reasons.mcp_server import *  # noqa: F401,F403` — which tells us nothing about the walk.
- **The greps are unreliable and should be disregarded.** `grep_db_location_config_repo_wide` searched for `REASONS_DB|reasons\.db` and found 0 matches — yet those exact strings appear at `tests/test_mcp_server.py:31` and `:35`. Whatever that grep was scoped to, it wasn't the whole repo. The same applies to the walk-mechanism grep (`parents|walk|cwd|...` → 0 matches): it likely hit only the shim. Do **not** conclude from the empty greps that the implementation lacks the walk.
- **Open questions only the implementation can answer:** where the walk terminates (filesystem root?), whether the CWD itself is checked before its parents, `Path.parents` vs. a manual loop, and what `api.DEFAULT_DB` actually points to.
- **The whole spec is conditional:** `pytest.importorskip("mcp")` at line 8 means this entire module — this specification included — is silently skipped wherever the `mcp` package isn't installed.

One flakiness vector worth knowing: `test_falls_back_to_default` walks up through pytest's *real* temp-dir ancestors (e.g., `/tmp`, `/`). A stray `reasons.db` sitting there would break the test.

## Topics to Explore

- [function] `reasons/mcp_server.py:_find_db` — The missing piece: read the actual walk implementation to confirm the mechanism, termination condition, and existence checks that the tests only imply.
- [function] `reasons/mcp_server.py:_get_db` — The caching/lazy-init wrapper around `_find_db`; understand the lifecycle of the module-global `_db` that fixtures set and reset.
- [file] `reasons/api.py` — Defines `DEFAULT_DB` (the walk's terminal fallback) plus `init_db`/`add_node` used by the test fixture; check whether any discovery helpers live here instead.
- [general] `reasons-vs-reasons-lib` — Why the repo has both `reasons/` and `reasons_lib/` (a star-import shim), and which package runtime imports and the installed distribution actually resolve to.
- [general] `discovery-precedence` — Whether the `REASONS_DB` → upward walk → `DEFAULT_DB` precedence is documented (README/docs) and whether other entry points like the CLI share or duplicate this resolver.

## Beliefs

- `find-db-implements-upward-walk` — `mcp_server._find_db()` starts at `os.getcwd()` and searches ancestor directories for an existing `reasons.db`, returning the first match.
- `find-db-prefers-reasons-db-env-var` — When the `REASONS_DB` environment variable is set, `_find_db()` returns its value without consulting the filesystem.
- `find-db-falls-back-to-default-db` — When the upward walk finds no existing `reasons.db`, `_find_db()` returns `api.DEFAULT_DB`.
- `get-db-caches-in-module-global` — `_get_db()` memoizes the resolved database path in the module global `mcp_server._db` and invokes `_find_db()` only when that cache is `None`.
- `reasons-lib-mcp-server-reexports-reasons-mcp-server` — `reasons_lib/mcp_server.py` contains only a star re-export; the implementation under test lives in `reasons/mcp_server.py`.
