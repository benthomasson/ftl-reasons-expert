---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: Search client repos, API gateway/access logs, shell history, and OpenAPI specs for `only_in=true`, `"only_in": true`, and `--only-in`.

# Searching for `only_in` across surfaces: what the sweep is and what the evidence shows

## Why one option has three (really four) spellings

`only_in` is a boolean filter — "only process beliefs whose status is IN." Each consumption surface spells it differently, which is why the sweep uses three separate patterns:

| Spelling | Surface | Where it would appear |
|---|---|---|
| `--only-in` | CLI flag | shell history, scripts, docs, CI configs |
| `only_in` | Python kwarg | source code, direct library callers |
| `only_in=true` | URL query string | API gateway / access logs |
| `"only_in": true` | JSON body / tool-call args | request logs, MCP & LangGraph tool transcripts, OpenAPI examples |

The bridge between the first two is argparse: `p.add_argument("--only-in", action="store_true")` at `reasons/cli.py:3776` (import-agent) and `reasons/cli.py:3783` (sync-agent) automatically exposes the flag as `args.only_in` — argparse converts hyphens to underscores in the destination attribute. So no single pattern catches everything, and the underscore grep additionally picks up unrelated identifiers (see false positives below). This multi-surface sweep is the standard pre-flight check before renaming an option, flipping its default, or deprecating it: you want every human (shell), programmatic (HTTP/JSON), and documented (OpenAPI) consumer accounted for.

## What the source-code search found

### The CLI surface: two flags, one docstring example

- `reasons/cli.py:3776` — `--only-in` on `import-agent`: "Only import beliefs with status IN"
- `reasons/cli.py:3783` — `--only-in` on `sync-agent`: "Only sync beliefs with status IN"
- `reasons/import_agent.py:16` — the only usage example in the repo: `reasons import-agent rhel-expert ~/git/rhel-expert/beliefs.md --only-in`

Both registrations are `store_true`, so the filter is opt-in (default off) and applies to **two** subcommands — a shell-history search must catch both `import-agent ... --only-in` and `sync-agent ... --only-in`.

### The flow through the API layer

```
--only-in                       cli.py:3776 / 3783    (store_true → args.only_in)
 └─ only_in: bool = False       api.py:2000 / 2092    (import & sync entry points)
     ├─ _normalize_json(data, only_in)              api.py:2027 / 2115
     ├─ _normalize_markdown(beliefs_text, only_in)  api.py:2041 / 2129
     └─ only_in=only_in           api.py:2058 / 2083 / 2146 / 2171   (forwarded)
         └─ only_in: bool = False  import_agent.py:527 / 551 / 569 / 589
             ├─ filter branch:  if only_in:   import_agent.py:98   (markdown)
             └─ filter branch:  if only_in:   import_agent.py:134  (json)
```

Two things worth noticing:

1. **The actual filter lives in the normalizers**, behind `if only_in:` at `reasons/import_agent.py:98` and `:134`. The observations don't include those branch bodies, so the exact predicate (does it drop only OUT nodes, or also UNKNOWN?) is unverified.
2. **Normalization happens at two layers.** `reasons/api.py` normalizes before forwarding (`:2027`/`:2041`, `:2115`/`:2129`), yet `import_agent.py`'s own entry functions also accept raw text/data and normalize again (`:542`, `:559`, `:580`, `:597`). There are therefore two call paths to the filter — via `api.py` and via direct library calls into `import_agent.py` — and both must stay in sync if the flag's semantics ever change.

### False positives: the sync-diff cluster

Eight of the listed `only_in` matches are unrelated to the flag. At `reasons/api.py:4153–4199`, `only_in_db` and `only_in_file` are locals in the DB-vs-file reconciliation path (`_compute_sync_diff`, called at `:4196`) — "nodes that exist only in the database / only on disk." Worse, `only_in_file` survives into that function's return contract (`:4188`: `{"in_sync": bool, "new_in_db": list, "only_in_file": list, "changed": list}`), so serialized sync-check output and logs will contain an `"only_in_file": [...]` key.

Consequences for your greps:
- A bare `only_in` search overstates flag usage by at least 8 matches.
- The anchored patterns are safe: `only_in=true` and `"only_in": true` can't collide with `"only_in_file":` (a list) or the locals — which is exactly why the sweep uses the precise spellings for logs.
- **Counting caveat:** the `only_in` grep reports 47 total matches but lists 30. The unlisted 17 are presumably the `cli.py` command handlers forwarding `args.only_in` into the api layer, plus possibly tests — neither appears in the shown results, so test coverage of the flag is unknown.

## What the other surfaces would show — and what's missing

### API gateway / access logs (`only_in=true`)

Nothing in the observations contains an HTTP layer. `reasons/api.py`'s module docstring is explicit: these are "standalone functions that any Python caller can use (CLI, LangGraph tools, scripts) without dealing with Storage lifecycle or argparse." `pyproject.toml` declares exactly two entry points — `reasons = "reasons.cli:main"` and `reasons-mcp = "reasons.mcp_server:main"`. There is no REST server, no gateway code, no request routing in this repo. So `only_in=true` can only appear if someone wrapped `reasons.api` in an HTTP service *outside* this repo (a FastAPI shim would naturally name the query param after the snake_case kwarg). **Missing:** those wrapper repos and the gateway logs themselves.

### JSON payloads (`"only_in": true`)

The plausible in-ecosystem source is tool-call traffic: the api layer is documented for LangGraph tool consumption, and the `mcp` and `langchain-*` optional dependencies in `pyproject.toml` confirm that integration path. If the MCP server's tools expose `only_in`, then `"only_in": true` will show up in MCP client transcripts. **Missing:** `reasons/mcp_server.py` was never read, so we don't know whether its tool schemas declare the parameter. This is the biggest gap in the sweep.

### Shell history (`--only-in`)

Not searched in these observations. The only in-repo evidence of expected human usage is the docstring example at `reasons/import_agent.py:16`. To finish this leg you'd grep `~/.bash_history`, runbooks, and CI job logs for `import-agent`/`sync-agent` invocations containing `--only-in`.

### OpenAPI specs and docs

None exists. The docs grep for `only[-_]in` returned **zero** matches, and no `openapi.yaml`/`swagger.json` appears anywhere. More telling: the repo's own documentation never mentions the flag in *either* spelling — it's discoverable only via `--help`. CHANGELOG.md is likewise silent: it documents `import-agent` (0.7.0) and `sync-agent` (0.17.0) but never the flag. And since the changelog's newest entry is 0.18.0 while `pyproject.toml` declares **0.59.0**, the changelog is stale and cannot date the flag's introduction — `git log -S'--only-in' -- reasons/cli.py` is the way to establish that.

## Bottom line

- In this repo, the option has exactly two spellings and one meaning: `--only-in` (CLI, two subcommands, default off) and `only_in` (Python kwarg threaded from `api.py:2000`/`2092` through the normalizers at `import_agent.py:95`/`131`).
- The wire spellings — `only_in=true` and `"only_in": true` — have **zero in-repo hits and cannot originate here**: there's no HTTP surface and no OpenAPI spec. They would only appear in external artifacts (an HTTP wrapper's logs, MCP/LangGraph tool-call transcripts).
- The flag is undocumented everywhere except `--help`, undated by the changelog, and partially masked in greps by the unrelated `_compute_sync_diff` variables.
- The sweep is therefore incomplete on three of its four legs: client repos (MCP surface unread), gateway logs (no gateway exists in-repo), and shell history (unsearched). Only the code-side leg is solid.

## Topics to Explore

- [file] `reasons/mcp_server.py` — The `reasons-mcp` entry point (pyproject.toml) is the most likely origin of `"only_in": true` JSON payloads; check whether its tool schemas declare the parameter.
- [file] `reasons/import_agent.py` — Read the `if only_in:` bodies at lines 98 and 134 to pin down the exact IN-status filter predicate, and the four entry functions at 527–597 to understand the direct (non-api.py) call path.
- [function] `reasons/api.py:_compute_sync_diff` — Explains the `only_in_db`/`only_in_file` false-positive cluster (lines 4153–4199) that pollutes bare `only_in` greps and leaks an `only_in_file` key into JSON output.
- [general] `git-history-only-in` — Run `git log -S'--only-in'` and `git log -S'only_in'` to date the flag's introduction; CHANGELOG.md (stale at 0.18.0 vs pyproject 0.59.0) can't.
- [general] `external-http-wrapper-audit` — Locate any FastAPI/HTTP shim deployed in front of reasons.api in client repos; its access logs are the only place `only_in=true` query strings could ever appear.

## Beliefs

- `only-in-maps-to-only-in-kwarg` — argparse converts the `--only-in` flag (reasons/cli.py:3776, 3783) into `args.only_in`, making the CLI hyphen spelling and the Python underscore spelling one and the same option.
- `only-in-prevents-non-in-belief-import` — With `only_in` true, the branches at reasons/import_agent.py:98 and :134 restrict import-agent and sync-agent runs to source beliefs whose status is IN.
- `sync-diff-only-in-vars-unrelated-to-import-flag` — The `only_in_db`/`only_in_file` identifiers (reasons/api.py:4153–4199) are DB-vs-file reconciliation results from `_compute_sync_diff`, not the import filter; `only_in_file` also appears as a key in that function's JSON return.
- `only-in-absent-from-docs-changelog-and-ci` — The pattern `only[-_]in` matches nothing in docs or CI workflows, and CHANGELOG.md never mentions the flag despite documenting both subcommands that carry it.
- `repo-lacks-http-and-openapi-surface` — pyproject.toml exposes only the `reasons` CLI and `reasons-mcp` entry points and reasons.api is an in-process Python API, so the wire forms `only_in=true` and `"only_in": true` can only originate from callers outside this repo.
