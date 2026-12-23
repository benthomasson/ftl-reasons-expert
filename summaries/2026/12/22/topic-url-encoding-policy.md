---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: Decide whether the project's stance is "encode in client" (fix `mind_service`) or "reject at CLI" (fix `cli.py --agent-id` validation)

# Verdict: encode in client — fix `mind_service.py`

This one is settled by the call graph, not by taste. `agent_id` reaches the wire through exactly **one file** (`mind_service.py`) but enters the system through **three doors**, only one of which is the CLI. Validation pinned to `cli.py --agent-id` would guard one door out of three. And the client is already where the project put its single existing piece of agent-id validation. So the stance should be "encode (and validate) in client."

## The funnel

```
entry points (3 doors)
  cli.py:1046, 1064     agent_id=args.agent_id    (import-agent / sync-agent commands,
                                                    per CHANGELOG.md lines 83, 28)
  api.py:2475, 2512      import_api / export_api   (programmatic callers — CLAUDE.md
                                                    documents api.py as "for CLI + LangGraph")
  mind_service.py:16     MIND_AGENT_ID env fallback
        │
        ▼
mind_service.py:11–29   _resolve_config(url, agent_id, api_key)
  line 16:  agent_id = agent_id or os.environ.get("MIND_AGENT_ID", "")
  line 22:  if not agent_id: → raise
              (pinned by test_missing_agent_id_raises, tests/test_mind_service.py:66)
        │
        ▼
mind_service.py:34      GET  {url}/api/agents/{agent_id}/export     (fetch_export)
mind_service.py:56      POST {url}/api/agents/{agent_id}/beliefs    (push belief)
```

Both endpoint constructions (lines 34 and 56) are raw f-string interpolations — no quoting, no slugification. And the precedent search (`agent_id|agent-id|encode|sanitize|slug|valid`) found **zero matches**, so there is no existing validation/encoding convention anywhere in the repo. Today the project has *no* stance; the question is where to create one.

## Why "reject at CLI" loses

1. **Two of the three doors bypass `cli.py` entirely.** `MIND_AGENT_ID` (mind_service.py:16) is read inside `_resolve_config`, so a CLI validator never sees it. And `api.py` is the documented programmatic surface — LangGraph callers pass `agent_id` straight into `import_api` (api.py:2475) / `export_api` (api.py:2512), which delegate to `_resolve_config` (api.py:2489–2491, 2524–2525) without touching argparse.

2. **There are already two CLI call sites.** cli.py:1046 and cli.py:1064 both forward `args.agent_id`. A CLI validator would either be duplicated or centralized — and once centralized at the resolution layer, you've moved it into `mind_service` anyway.

3. **The existing precedent is client-side.** The only agent-id validation in the codebase lives in `_resolve_config`: the raise at mind_service.py:22, tested at tests/test_mind_service.py:66. The house pattern is already "client resolves and rejects." Adding a second, divergent rejection layer in cli.py creates two contracts that can drift.

4. **Error semantics depend on client-side correctness.** The 404 path reports `f"Agent not found: {agent_id}"` (mind_service.py:46). That message is only truthful if the URL was built correctly. An agent_id containing `/`, `?`, `#`, or spaces silently changes which route the server sees — you get "Agent not found" for an ID that exists, or worse, an agent_id like `../x` rewrites the endpoint path. Quoting at lines 34/56 makes 404s mean what they say and closes the path-manipulation hole.

## What the client-side fix should look like

- `urllib.parse.quote(agent_id, safe="")` at mind_service.py:34 and :56 — one change covers all three entry doors.
- Optionally a format check in `_resolve_config` (mind_service.py:11–29) raising a descriptive error, mirroring the line-22 raise and its test.
- New tests alongside the existing ones — which today only use benign IDs: `"a"` (tests/test_mind_service.py:56, 165, 177) and `"agent-1"` (line 199). No special-character behavior is pinned anywhere.
- **Check `pg.py`.** It mirrors import_agent.py's reconciliation (`local_agent_ids` / `removed_ids` at pg.py:2707, 2895 vs import_agent.py:349, 471). If the Postgres path builds the same endpoints, the fix must land there too.

CLI validation can still be added later as fail-fast UX (a shared argparse `type=`), but as convenience, not enforcement.

## The sub-question the observations can't settle

Encoding is necessary but maybe not sufficient. `quote(..., safe="")` makes any string a syntactically valid path segment — but if the remote mind service's router chokes on `%2F`, you've just moved the confusion from "malformed URL" to "Agent not found." If the server constrains agent IDs to slugs (the test IDs `"a"` and `"agent-1"` hint that way), a strict format rejection in `_resolve_config` may be the more honest client-side fix, with quoting as defense-in-depth. Also relevant: `import-agent` does "namespace prefixing" (CHANGELOG.md:83), so agent IDs likely become part of node identifiers — a `:` or `/` in an agent ID could break round-tripping at import_agent.py:349/471 independently of URL concerns. Deciding encode-vs-reject *within* the client requires the server's ID contract, which isn't in the observations.

## Data caveats

The scoped searches contradict the flow search: `cli_agent_id_handling`, `mind_service_agent_handling`, `cli_agent_tests`, and `mind_service_agent_tests` all report 0 matches for pattern `agent`, yet `agent_id_flow_across_modules` shows `agent`-containing lines in exactly those files (cli.py:1046/1064; mind_service.py:11–56; tests/test_mind_service.py:56–199). The search scopes weren't recorded, so the only safe reading is "no dedicated validation/encoding logic was found" — treat the flow data (which has concrete line numbers) as ground truth. We also never see the argparse declaration for `--agent-id`, and CLAUDE.md's file/command lists omit `mind_service.py`, `import_agent.py`, `pg.py`, and the agent-sync commands entirely — the conventions doc predates this feature, so whatever stance is chosen should be written into CLAUDE.md.

## Topics to Explore

- [function] `reasons/mind_service.py:_resolve_config` — The convergence point (lines 11–29) where all three agent_id sources meet; the natural home for any format check, and where the existing missing-ID raise lives.
- [file] `reasons/cli.py` — The argparse declarations for the subcommands behind lines 1046/1064; confirm whether `--agent-id` is required and whether any `type=` validator exists today.
- [file] `reasons/import_agent.py` — The namespace-prefixing logic (CHANGELOG.md:83) that folds agent IDs into node identifiers; lines 349/471 reconcile local vs remote sets and may constrain legal ID characters.
- [file] `reasons/pg.py` — Parallel sync implementation mirroring import_agent.py (lines 2707/2895); determine whether it constructs the same `/api/agents/{id}/...` endpoints and needs the same encoding fix.
- [general] `server-agent-id-contract` — What characters the remote mind service accepts in agent IDs; decides whether client-side quoting suffices or a strict slug rejection in `_resolve_config` is required.

## Beliefs

- `agent-id-enters-via-cli-api-and-env-var` — agent_id reaches the network through three paths — CLI args (cli.py:1046/1064), api.py parameters (api.py:2475/2512), and the `MIND_AGENT_ID` env var (mind_service.py:16) — and only the first passes through cli.py.
- `mind-service-owns-agent-endpoint-construction` — The only places agent_id is interpolated into URLs are mind_service.py:34 (GET `.../export`) and mind_service.py:56 (POST `.../beliefs`); no other observed module builds these endpoints.
- `agent-id-is-interpolated-into-urls-unencoded` — `fetch_export` and the push-belief function build endpoints via raw f-strings with no urllib quoting, slugification, or format validation anywhere in the observed flow.
- `mind-service-rejects-missing-agent-id` — `_resolve_config` raises when agent_id is empty after the env fallback (mind_service.py:22), behavior pinned by `test_missing_agent_id_raises` at tests/test_mind_service.py:66.
- `claude-md-omits-agent-sync-surface` — CLAUDE.md's file and command lists exclude mind_service.py, import_agent.py, pg.py, and the import-agent/sync-agent commands documented in CHANGELOG.md (lines 28, 83), so no written convention governs agent-id handling.
