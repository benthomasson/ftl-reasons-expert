---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: How `store=False` is intended to be used by agents (preview before commit) and whether any other tools support the same flag.

## `store=False`: a dry-run switch on `propose_update` — and only there

### Where the flag lives

`store` exists on exactly one tool: **`propose_update`** in `reasons/mcp_server.py`, the first tool under the `# --- Tier 3: Proposals ---` banner:

```python
def propose_update(belief_ids: list[str] | None = None, model: str = "claude",
                   stale_only: bool = False, namespace: str = "",
                   sample: int = 0, proposer: str = "llm",
                   store: bool = True) -> str:
```

Its arg doc — *"Store proposals in the proposals table (default: true)"* — is the entire prose specification. Since FastMCP turns the docstring + `Args` block into the tool schema the agent sees, that one line is also the only discovery channel. (Minor doc drift: the tool's summary sentence says each change "is stored as a pending proposal... in the proposals table," which is only true for the default.)

### What it actually controls

The tool composes two api calls, and `store` gates the second:

```python
result = api.propose_update(...)   # LLM review — always runs, no DB writes
                                  # note: store is NOT forwarded to the api layer

output = {"reviewed": ..., "llm_proposals": len(result["proposals"]), "timestamp": ...}

if store and result["proposals"]:
    store_result = api.store_llm_proposals(result, proposer=proposer, ...)
    output["stored"] = store_result["stored"]
    output["skipped"] = store_result["skipped"]
    output["stored_count"] = store_result["count"]
else:
    output["proposals"] = result["proposals"]   # full payloads, inline
```

Two things to internalize:

1. **`store` never reaches the api layer.** `api.propose_update` (review) and `api.store_llm_proposals` (persist) are separate functions; the flag only decides whether the MCP wrapper chains them.
2. **The response shape differs by branch.** `store=True` returns *counts only* (`stored`/`skipped`/`stored_count`) — never the payloads. `store=False` returns the full proposal payloads inline. So it isn't just a dry-run; it's the *only* way to inspect what the LLM reviewer actually proposed.

### The intended agent workflow (preview before commit)

1. **Preview**: call `propose_update(..., store=False)`. The agent gets the exact retract/supersede payloads back, can vet them against the network (e.g., via `what_if` or `show`), or surface them to a human — with zero writes.
2. **Commit**, by one of two paths:
   - Re-run with `store=True` (the default) — but note this *re-executes the LLM review*, so the second pass stores what the reviewer produces then, not what you previewed. The `skipped` count hints that `store_llm_proposals` dedups against already-pending proposals, which would blunt double-commit — that logic lives in `reasons/api.py`, which we haven't read, so treat it as unverified.
   - Curated path: use the targeted `propose_retract` / `propose_supersede` tools for the accepted subset. The preview output **cannot** be fed back into storage through the tool interface (preview mode returns no proposal IDs).

Also: "commit" here means *joining the pending-proposals review queue*, not mutating the network. All propose-tier tools are non-mutating by design ("Propose retracting a belief without changing truth values"); application happens later via `accept_proposal` — see `TestProposeNogoodTool.test_accept_nogood` in `tests/test_mcp_server.py`, which calls `mcp_server.accept_proposal(prop["proposal_id"])` and asserts `applied is True`.

Edge case worth knowing: the condition is `if store and result["proposals"]`, so `store=True` with zero proposals also falls into the inline branch and returns `"proposals": []`. Response shape keys off "did anything get stored," not the flag alone.

### Do other tools support the same flag?

**No** — with one caveat about what grep can prove:

- A codebase-wide grep for `store=` found exactly **one** match: `tests/test_mcp_server.py:350` (`belief_ids=["premise-a"], store=False))`). That's the flag's only call site anywhere.
- The visible Tier-3 siblings have no `store` parameter and store unconditionally per their docstrings: `propose_retract` ("stores a pending proposal for review"), `propose_supersede` ("Computes cascade impact"), `propose_add` ("Stores the proposed node configuration for later review and acceptance").
- **Caveat**: the grep pattern `store=` can't match a parameter *definition* (`store: bool = True`), so tools in the unread tail of `mcp_server.py` (lines ~400–600: `propose_nogood`, `accept_proposal`, `show_proposal`, `status`, etc.) aren't strictly ruled out by grep. However, `propose_nogood` is exercised in the visible tests with no `store` argument and immediately returns `status: "pending"` — i.e., it stores unconditionally too.

The nearest **functional analogue** (not a flag) is `what_if` in Tier 2, which simulates retract/assert/supersede "without modifying the database." But they preview different things: `what_if` previews *cascade impact on truth values*; `propose_update(store=False)` previews *proposal content*. Different layers, different mechanisms.

### What the observations can't confirm

- The test body at `tests/test_mcp_server.py:350` — the file was read only to line 300 of 641, so we know the call exists (presumably with the LLM mocked, since the module imports `unittest.mock.patch`) but not what it asserts.
- `reasons/api.py:propose_update` / `store_llm_proposals` — payload shape, `skipped` semantics, idempotency.
- CLI equivalence — `CLAUDE.md`'s command list contains no `propose` commands at all, so this looks MCP-only, but `reasons/cli.py` wasn't read.
- Documentation: the "store" grep over `SKILL.md` + `README.md` (16 hits, e.g. `SKILL.md:79`, `README.md:133`) matched only incidental words ("restored", "stored hash", "vectors are stored"). Neither doc mentions the flag.

## Topics to Explore

- [function] `reasons/api.py:store_llm_proposals` — The "commit" half of the preview/commit pair; its `skipped` output suggests dedup against already-pending proposals, which determines whether preview-then-store double-runs are safe.
- [function] `reasons/api.py:propose_update` — Runs the LLM review and produces the proposal payloads that `store=False` previews; defines what a proposal actually contains.
- [file] `tests/test_mcp_server.py` — Lines 300–641 (unread) hold the `store=False` test at line 350 and the proposal-tool tests; the only executable spec of the preview path.
- [file] `reasons/mcp_server.py` — Lines 400–600 (unread) contain `propose_nogood`, `accept_proposal`, `show_proposal`, etc.; confirm no other `store` parameter and trace the acceptance pipeline the preview feeds.
- [general] `proposal-acceptance-workflow` — How pending proposals flow from storage through `show_proposal`/`accept_proposal` to actual network mutation — the real "commit" that `store=True` only begins.

## Beliefs

- `store-false-returns-proposals-inline` — Calling `propose_update` with `store=False` still runs the LLM review via `api.propose_update` but never calls `api.store_llm_proposals`; the proposals are returned inline in the JSON response and nothing is written to the proposals table.
- `store-true-hides-proposal-payloads` — When `store=True` and proposals exist, the response contains only summary counts (`stored`, `skipped`, `stored_count`); full proposal payloads are only visible via `store=False`.
- `store-decision-lives-in-mcp-wrapper` — The `store` flag is never passed to the api layer; persistence is a separate `api.store_llm_proposals` call composed conditionally inside the MCP tool wrapper.
- `propose-update-is-sole-store-flag-tool` — Among the proposal-tier tools, only `propose_update` exposes `store`; `propose_retract`, `propose_supersede`, and `propose_add` persist their proposals unconditionally.
- `storing-a-proposal-preserves-network` — Recording a proposal never changes belief truth values; network mutation happens only at acceptance via `accept_proposal`, so `store=True` commits to a review queue, not to the network.
