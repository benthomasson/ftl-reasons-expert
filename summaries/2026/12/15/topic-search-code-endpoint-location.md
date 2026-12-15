---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: Locate any module defining the GitHub API base URL, `/search/code` path, and request query construction.

# Locating the GitHub API Base URL, `/search/code` Path, and Query Construction

## Short answer

**Based on these observations, no module in the scanned scope defines a GitHub API base URL, a `/search/code` path, or a GitHub request query builder.** The search patterns returned zero matches for both `api\.github\.com` and `/search/code`, and the two `GITHUB.*URL` hits are unrelated string manipulations.

## What the observations actually show

### 1. No GitHub API base URL constant
The `github_api_base_url_refs` scan for `api\.github\.com` returned **`total_count: 0`**. Similarly, the broader `GITHUB_API|GITHUB.*URL|github.*url|GITHUB.*BASE` scan only surfaced:

- `reasons/check_stale.py:577` — a regex that matches `https://github.com/<owner>/<repo>/blob/...` URLs. This is a **web URL parser**, not an API base URL.
- `tests/test_pin_sources.py:100` — a test named `test_preserves_non_github_url`, i.e., asserting non-GitHub URLs are left alone. No API base URL involved.

There is no `GITHUB_API_BASE`, `GITHUB_API_URL`, or literal `https://api.github.com` in the scanned files.

### 2. No `/search/code` path
The `search_code_path_refs` scan returned **`total_count: 0`**. There is no code constructing the GitHub code-search endpoint.

### 3. The only "search" surface is local, not GitHub
The `search_code|code_search|search_sources` scan found 8 hits, all clustered around a single CLI command:

- **`reasons/cli.py:1529`** — `def cmd_search_sources(args):` (definition)
- **`reasons/cli.py:4442`** — `"search-sources": cmd_search_sources` (subcommand registration)
- **`tests/test_search_sources.py:112, 119, 126, 133, 141, 148`** — import + invocation tests for that command

The name `search_sources` and the CLI subcommand key `search-sources` are unrelated to GitHub's `/search/code` endpoint by name alone. Nothing in the observations ties `cmd_search_sources` to GitHub — the function body is **not included** in the returned excerpts, so we cannot rule it out entirely, but there is no corroborating evidence (no base URL constant, no endpoint path, no `requests`/`httpx`/`urllib` call appearing in the scanned scope).

### 4. `reasons/network.py` is not a network client
The module named `network.py` is a **red herring**: it implements Doyle's (1979) Truth Maintenance System — nodes, justifications, retraction cascades, dependents rebuilding (`_rebuild_dependents`, `verify_dependents`, `add_node`, `retract`, `assert_node`, `_inherit_access_tags`). It is a dependency graph, not an HTTP transport layer. It has no `requests`, no `urlopen`, no `api.github.com`.

`reasons_lib/network.py` is a 3-line shim: `from reasons.network import *` — it re-exports the same TMS code.

### 5. What we can conclude about `cmd_search_sources`
The CLI command exists and is wired up (`cli.py:4442`), and it is tested in `tests/test_search_sources.py`. However:

- The **implementation body** of `cmd_search_sources` (lines 1529–~1600) is **not in the observations**.
- If it *does* call GitHub, it would be surprising given the complete absence of a base URL const and `/search/code` string anywhere in the scanned scope — but it could be building the URL inline with f-strings that don't contain the literal `api.github.com` substring (e.g., `f"{host}/search/code"` where `host` is loaded from config).
- To verify, read `reasons/cli.py` around lines 1529–1620.

## What is missing

To answer the original question conclusively, we need:

1. **The body of `cmd_search_sources`** (`reasons/cli.py:1529` onward) — does it call HTTP at all?
2. **Any HTTP client usage** — a grep for `requests.get`, `httpx`, `urllib.request`, or `aiohttp` would identify whether this codebase makes outbound API calls.
3. **Config/settings modules** — a base URL often lives in `config.py`, `settings.py`, or an env-var loader that was not part of the scan.
4. **The whole `reasons/` package tree** — the scan seems to have only sample-scanned two files, so other modules (e.g., an `api.py` or `client.py`) may exist but weren't included.

**Best current conclusion:** there is no evidence in the scanned code of a GitHub API client; the `search-sources` CLI command is the closest candidate and should be inspected directly to confirm whether it performs remote calls.

## Topics to Explore

- [function] `reasons/cli.py:cmd_search_sources` — The only likely candidate; read its body to see whether it hits a remote API or searches local sources.
- [file] `tests/test_search_sources.py` — Mocking of `requests`/`httpx` in these tests would reveal the real HTTP endpoint and request shape, if any.
- [general] `outbound-http-audit` — Grep the repo for `requests.`, `httpx.`, `urlopen`, and `aiohttp` to determine whether the project performs any network I/O at all.
- [general] `config-and-settings-modules` — Look for `config.py` / `settings.py` / env-var loaders; a GitHub base URL would typically live there rather than as a literal in the caller.
- [file] `reasons/check_stale.py` — The only file with a real GitHub URL construction (line 577, a `blob/` URL parser); it shows the project's existing GitHub-URL convention.

## Beliefs

- `search-sources-is-a-cli-subcommand` — `"search-sources"` is registered to `cmd_search_sources` at `reasons/cli.py:4442`.
- `no-github-api-base-url-in-scanned-scope` — No string or constant matching `api\.github\.com` appears in the scanned code; the only GitHub-URL logic is `reasons/check_stale.py:577`'s `github.com/.../blob/` regex.
- `search-code-path-absent` — The literal `/search/code` does not appear anywhere in the scanned files.
- `reasons-network-is-a-tms-not-an-http-layer` — `reasons/network.py` implements Doyle's (1979) Truth Maintenance System over `Node`/`Justification` primitives and contains no HTTP client code.
- `reasons-lib-network-re-exports-reasons-network` — `reasons_lib/network.py` is a single-line `from reasons.network import *` shim, so both import paths resolve to the same TMS implementation.
