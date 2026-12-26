---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Spawn `reasons-mcp`, send one `initialize` line, assert every returned line parses as JSON-RPC and nothing else appears on stdout

# Spawning `reasons-mcp` and the one-line `initialize` handshake

## What this scenario describes

This is a **subprocess-level protocol conformance test** for the MCP server — fundamentally different from the tests currently visible in `tests/test_mcp_server.py`, which import the module and call tool functions (`mcp_server.search()`, `mcp_server.show()`, …) directly, in-process. This test treats the server as a black box over its stdio transport:

1. **Spawn `reasons-mcp`** — launch the real console script as a child process.
2. **Send one `initialize` line** — write a single newline-delimited JSON-RPC request (the mandatory first message of any MCP session) to the child's stdin.
3. **Assert every returned line parses as JSON-RPC** — read stdout line by line; each line must be valid JSON with JSON-RPC shape (`jsonrpc: "2.0"`, `id`, `result`/`error`).
4. **Assert nothing else appears on stdout** — no banners, log lines, or stray `print()` output.

Steps 3–4 are the real point. MCP's stdio transport is newline-delimited JSON-RPC (LSP-style): stdout belongs *exclusively* to the protocol. A single non-JSON byte on stdout corrupts the stream for every client, so this is a stream-hygiene test as much as a handshake test.

## What the observations establish

**The process being spawned.** `pyproject.toml` line 28 (`[project.scripts]`) binds the console script:

```toml
reasons-mcp = "reasons.mcp_server:main"
```

So spawning `reasons-mcp` means a fresh interpreter running `reasons.mcp_server:main`. Two consequences:

- The `reasons_lib/mcp_server.py` shim (`from reasons.mcp_server import *`) is **not** on this path — it exists only so legacy `reasons_lib` imports keep working. Don't confuse the two modules when debugging.
- Spawning catches failures in-process tests can't: interpreter startup, missing optional deps, import-time side effects, logging misconfiguration.

**The test module gates on the `mcp` extra.** `mcp = ["mcp>=1.0"]` is an *optional* dependency (`[project.optional-dependencies]`), and `tests/test_mcp_server.py:8` opens with `pytest.importorskip("mcp")` — the entire module skips without it. That remains correct for a subprocess test, since the *child* needs `mcp` to boot; skipping avoids an `ImportError` leaking onto the child's stdout.

**The child can't see the test's DB fixture.** The `db` fixture configures the server by setting the module global `mcp_server._db` in the **test process** — a spawned child never sees that. From `TestFindDb`/`TestGetDb` we know the child's actual resolution order in `_find_db()`:

1. `REASONS_DB` env var (`test_env_var_takes_precedence`),
2. walk up from cwd looking for `reasons.db` (`test_walks_up_from_cwd`),
3. fall back to `api.DEFAULT_DB` (`test_falls_back_to_default`).

So the spawn test must pin the child's database via `env={"REASONS_DB": ...}` or `cwd=tmp_path` with a `reasons.db` present.

**The conftest makes that mandatory, not optional.** `tests/conftest.py` (`pytest_sessionstart`/`pytest_sessionfinish`, with the `_TOOL_ARTEFACTS` allowlist) snapshots the repo root and forces `ExitCode.TESTS_FAILED` if any new file appears. If the child's `_find_db()` falls back to `api.DEFAULT_DB` inside the checkout and *creates* a DB there, the **entire session** fails. Pinning DB location to `tmp_path` is a hard requirement.

**Crucially: the test itself is not in the retrieved code.** Two repo-wide searches say so:

- `initialize` → matches only `reasons/mcp_client.py:73` (`result = await session.initialize()`) and an unrelated stderr message in `reasons/cli.py:31`.
- `reasons-mcp` → matches only docstring examples in `reasons/mcp_server.py` (lines 4–9) and `pyproject.toml:28`.

Nothing in `tests/` matches either pattern, and the retrieved 200 of 641 lines of `tests/test_mcp_server.py` show only in-process tool tests. A raw-line test would almost certainly contain the literal `"method": "initialize"`, so the greps strongly indicate this test **does not yet exist** — it's something to write. (`reasons/mcp_client.py:73` is the useful reference: the shipped client performs this exact handshake via the `mcp` library; the test must hand-roll the same request.)

## What the test needs to do (mechanics)

```python
import json, os, subprocess

def test_stdio_initialize(tmp_path):
    db = tmp_path / "reasons.db"
    api.init_db(db_path=str(db))

    req = json.dumps({
        "jsonrpc": "2.0", "id": 1, "method": "initialize",
        "params": {"protocolVersion": "2024-11-05",  # match the installed mcp lib
                   "capabilities": {},
                   "clientInfo": {"name": "pytest", "version": "0"}},
    })

    proc = subprocess.Popen(
        ["reasons-mcp"],  # or [sys.executable, "-m", "reasons.mcp_server"]
        stdin=subprocess.PIPE, stdout=subprocess.PIPE, stderr=subprocess.PIPE,
        cwd=tmp_path, env={**os.environ, "REASONS_DB": str(db)},
    )
    proc.stdin.write((req + "\n").encode())
    proc.stdin.flush()  # or the child never sees the request

    # Read line-by-line until the response with id == 1 arrives, then stop:
    # a stdio server does NOT exit after initialize — reading to EOF would hang.
    ...
    for line in lines:
        msg = json.loads(line)          # every line must parse
        assert msg["jsonrpc"] == "2.0"
    proc.terminate()                    # then communicate() to reap
```

Gotchas worth calling out to a colleague:

- **Don't block on EOF.** The server stays alive after answering `initialize`, awaiting the `initialized` notification and further requests. Match on `id`, then `terminate()`.
- **"Nothing else on stdout"** is asserted by draining remaining output (with a timeout) after the response and requiring it empty. stderr is *not* under test — diagnostics there are legal, and `reasons/cli.py:31` shows the codebase already knows to route user messages to stderr.
- **Invocation choice:** `["reasons-mcp"]` requires the package installed on PATH; `[sys.executable, "-m", "reasons.mcp_server"]` is more CI-robust but only works if the module has an `if __name__ == "__main__":` guard — which the observations don't show.

## What's missing

The observations are insufficient to fully explain or implement this test:

1. **The body of `reasons/mcp_server.py`** — only docstring lines 4–9 were retrieved. We don't know how `main()` builds the server (FastMCP vs. a hand-rolled JSON-RPC loop), where logging goes, or whether anything prints at startup — which determines whether the stdout-purity assertion would even pass today.
2. **`tests/test_mcp_server.py` lines 200–641** — 441 unretrieved lines; there may already be subprocess fixtures or transport tests to pattern-match against.
3. **`reasons/mcp_client.py` around line 73** — the exact handshake parameters (and `protocolVersion`) the shipped client sends.
4. **The value of `api.DEFAULT_DB`** — to confirm whether the fallback path can actually write into the repo root and trip the conftest guard.
5. **Confirmation of grep scope** — that the `initialize` search covered all of `tests/`, ruling out a dedicated stdio test module elsewhere.

## Topics to Explore

- [function] `reasons/mcp_server.py:main` — The console-script entry point; read it to see how the stdio loop is wired, where logging is configured, and whether any startup output would land on stdout.
- [file] `tests/test_mcp_server.py` — The unretrieved lines 200–641 may contain existing subprocess helpers, transport fixtures, or the beginnings of this handshake test.
- [file] `reasons/mcp_client.py` — The client-side counterpart (`session.initialize()` at line 73) shows the exact handshake a well-behaved client performs against this server.
- [function] `reasons/mcp_server.py:_find_db` — The env-var → cwd-walk → default resolution chain that dictates how a spawned child locates (or creates) its database.
- [general] `mcp-stdio-protocol` — The newline-delimited JSON-RPC framing and initialize/initialized handshake this test encodes; defines precisely what "parses as JSON-RPC" must check.

## Beliefs

- `reasons-mcp-maps-to-reasons-mcp-server-main` — Spawning the `reasons-mcp` console script (`pyproject.toml:28`) runs `reasons.mcp_server:main` in a fresh process and bypasses the `reasons_lib/mcp_server.py` re-export shim.
- `test-mcp-server-skips-without-mcp-extra` — `tests/test_mcp_server.py` gates the entire module on `pytest.importorskip("mcp")`, so no test in it runs unless the optional `mcp` extra is installed.
- `find-db-prefers-reasons-db-env-var` — `mcp_server._find_db()` resolves the database in strict order: `REASONS_DB` env var, then an upward walk from cwd for `reasons.db`, then `api.DEFAULT_DB`.
- `db-fixture-is-invisible-to-spawned-children` — The `db` fixture configures the server via the `mcp_server._db` module global in the test process, so a spawned `reasons-mcp` child must receive its database through `REASONS_DB` or its cwd instead.
- `conftest-fails-session-on-repo-root-artifacts` — `tests/conftest.py` compares repo-root entries before and after the session and forces `ExitCode.TESTS_FAILED` if a test (or its child processes) leaves new files in the checkout root.
