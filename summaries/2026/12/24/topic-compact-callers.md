---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: Re-run the `compact` usage search (it returned 0 matches, which is almost certainly wrong); the caller is the actual boundary that decides whether `compact`'s exceptions need catching.

# The `compact` re-run: the search was broken, and the exception question lives at the call boundary

## 1. Zero matches was definitively a tooling artifact

Both re-run passes — the broad text search and the symbol-level lookup — now agree: **115 matches** for `compact`, with live call sites in `reasons/api.py`, `reasons/cli.py`, `reasons/mcp_server.py`, and `reasons/pg.py`, plus documentation references in `README.md:191`, `CLAUDE.md:34`, and `.claude/skills/reasons/SKILL.md:161`. A symbol that appears in the README, the skill manifest, and the CLI parser (`cli.py:3916`) could never legitimately return zero matches. The original run was almost certainly against a stale index or wrong scope; we can't diagnose it further because the original search's parameters aren't in the observations, but the re-run plus file reads corroborate the call sites as real, live code.

One clue about how the tooling tripped: `read_core_compact_implementation` initially fetched `reasons_lib/compact.py`, which is a **3-line backwards-compatibility shim** (`from reasons.compact import *`). The real implementation is `reasons/compact.py`, 167 lines. Two module paths, a same-named method on the PG class, a same-named MCP tool, and a format literal all share the token `compact` — a hazard for any search over this name.

Also: most of the 115 matches are **not** call sites. The token has three unrelated meanings in this repo:
- the budget summarizer (`compact.py:18`, `api.py:3036`, `pg.py:1830`),
- an output-format *literal* (`api.py:3391`, `pg.py:3596`, `cli.py:4002`, `ask.py:445`),
- `_format_compact` search-result formatters (`api.py:3794`, `pg.py:3644`) — a completely different function family.

Filter those out and the true caller set is small.

## 2. The actual call graph

```
reasons/cli.py:1351      cmd_compact(args)                        ← CLI boundary
  └─ cli.py:1354           api.compact(...)

reasons/mcp_server.py:251  compact(budget, include_out, ...)      ← MCP tool boundary
  └─ mcp_server.py:260      api.compact(...)

reasons/api.py:3036       compact(budget, truncate, visible_to, …)  ← façade / seam
  ├─ api.py:3065            _pg_dispatch(pg_conninfo, domain_id, "compact", …)   ← PG backend
  │     └─ reasons/pg.py:1830   def compact(self, budget, truncate, visible_to, include_out)
  └─ api.py:3068            from .compact import compact as _compact             ← in-memory backend
        └─ api.py:3082/3083    _compact(filtered | net, budget, truncate)
              └─ reasons/compact.py:18   compact(network, budget=500, truncate=True)  ← pure core

reasons_lib/compact.py   (3-line shim re-exporting reasons.compact)
```

## 3. Why the caller — not `compact` — decides the exception question

**The core function barely has an exception surface.** We have all 167 lines of `reasons/compact.py`: no `raise`, no `try/except`, no I/O, no logging — its imports are `datetime.date` and `Network`. Every operation is iteration, sorting, set membership, and f-string assembly over an in-memory network. The only realistic failures are `AttributeError`/`TypeError` from malformed input (a node missing its `metadata` dict, a `budget` of `None` failing the comparison in `_over_budget`). There is no "empty network" error — `test_empty_network` asserts it succeeds. And `tests/test_compact.py` (161 lines, ~15 tests) contains no `pytest.raises` anywhere. The de facto contract is: *return a string for any well-formed Network; crash on malformed ones.* So "compact's exceptions," in the narrow sense, are mostly a non-issue.

**The façade is where the exception character changes.** No user-facing code calls the pure function — everything routes through `api.compact` (`api.py:3036`), which selects a backend:

- **In-memory path** (`api.py:3082–3083`): inherits the pure function's near-zero failure surface.
- **PG path** (`api.py:3065` → `pg.py:1830`): a database round-trip, so connection failures and query errors — failure modes entirely foreign to `reasons/compact.py` — enter *here*.

So the exceptions that actually matter at a `compact` call site come from the dispatch machinery the caller's configuration activates, not from the summarizer. You cannot decide whether to catch by reading `compact`; you decide per caller, based on which backend runs and what that caller's consumer tolerates:

1. **CLI — `cmd_compact` (`cli.py:1351`)**: a process boundary. An uncaught exception becomes a traceback and non-zero exit. Whether that's acceptable or should become a one-line error is a CLI convention question — and the single visible line (`cli.py:1354`) can't answer it; we need the function body.
2. **MCP tool — `mcp_server.py:251–260`**: a protocol boundary whose output feeds an LLM client. Depending on the framework, an uncaught exception becomes a transport-level tool error or kills the request; an error string inside the tool result is usually the graceful choice. Again, only line 260 is visible — there may be a decorator or try/except we can't see.
3. **API façade — `api.py:3036`**: the internal seam. Since both outer boundaries route through it, this is the one place where PG errors could be normalized into domain errors and cover CLI *and* MCP at once.

A secondary signal that the façade adds behavior (and therefore failure modes) beyond the core: the core signature is just `(network, budget=500, truncate=True)`, but `api.compact` accepts `visible_to` (line 3036) and documents a `format` parameter (line 3045), and the MCP tool passes `include_out` (`mcp_server.py:260`) — yet the visible in-memory calls forward only `budget` and `truncate` (`api.py:3082–3083`). The parameters appear honored only on the PG path (or in façade code we can't see), which is exactly the kind of backend divergence that shapes *which* exceptions each caller must handle.

## 4. What the observations can't tell us

- The bodies of `cmd_compact` beyond `cli.py:1354`, the MCP wrapper beyond `mcp_server.py:260`, and `api.py:compact` between lines 3036 and 3065 (how `filtered`/`net` are built — the `visible_to` filtering itself could raise).
- The contract of `_pg_dispatch`: does it catch/translate DB exceptions or propagate them raw?
- The body of `pg.py:1830` — the actual DB-side exception surface.
- The parameters of the original 0-match search, so the false zero can be confirmed but not root-caused.

---

## Topics to Explore

- [function] `reasons/api.py:compact` — The dual-backend façade (lines 3036–3083); the seam where pure and I/O failure modes diverge, and the single place where error normalization could cover both outer boundaries.
- [function] `reasons/api.py:_pg_dispatch` — Invoked at `api.py:3065`; determines whether DB exceptions are translated or propagated raw to every `api.compact` caller.
- [function] `reasons/cli.py:cmd_compact` — The CLI boundary around line 1354; check for try/except, error messages, and exit-code behavior.
- [function] `reasons/mcp_server.py:compact` — The MCP tool boundary (lines 251–260) plus any tool-registration decorator; determines whether agent-facing failures become structured tool results or raw exceptions.
- [function] `reasons/pg.py:compact` — The PG-backed implementation at line 1830; the origin of I/O exceptions in the compact chain and the authoritative answer to "what can actually fail in PG mode?"

## Beliefs

- `core-compact-is-pure` — `reasons/compact.py:compact` performs no I/O and contains no `raise` or `try/except`; given a well-formed `Network` it always returns a string, and its only realistic failures are `AttributeError`/`TypeError` from malformed input.
- `api-compact-has-two-backends` — `reasons/api.py:compact` dispatches either to PG via `_pg_dispatch(pg_conninfo, domain_id, "compact", …)` (line 3065, implemented at `pg.py:1830`) or to the in-process `reasons.compact.compact` (lines 3082–3083), so its exception surface depends on which backend is selected.
- `cli-and-mcp-route-through-api-compact` — Both user-facing entry points call `api.compact` (`cli.py:1354` in `cmd_compact`, `mcp_server.py:260` in the MCP tool); neither imports the core `reasons/compact.py` function directly.
- `test-compact-bypasses-api-and-pg-paths` — `tests/test_compact.py` imports `compact` directly from `reasons.compact`, so neither the API façade's PG dispatch nor any error translation around it is covered by these tests.
- `compact-token-is-overloaded` — The token `compact` names three unrelated things in this repo: the budget summarizer, the `"compact"` output-format literal (`api.py:3391`, `ask.py:445`), and the `_format_compact` search formatters (`api.py:3794`, `pg.py:3644`) — so raw text searches over `compact` cannot be read as call sites.
