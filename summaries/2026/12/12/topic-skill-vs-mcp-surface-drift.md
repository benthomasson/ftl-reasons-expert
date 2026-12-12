---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: The skill documents `challenge`, `defend`, `convert-to-premise`, `import-beliefs`, `check-stale`, `propagate`; the MCP server does not. Worth deciding whether the skill should gain an MCP section or the server should grow those tools.

# Skill vs. MCP surface: what the data says, and what to decide

## Short answer

The observations do **not** actually confirm the premise. The premise says the skill documents six operations (`challenge`, `defend`, `convert-to-premise`, `import-beliefs`, `check-stale`, `propagate`) that the MCP server lacks. Two problems:

1. The targeted grep for exactly those tokens — including on the skill — returned **0 matches** (`find_skill_operation_and_mcp_mentions`), which contradicts the premise unless the grep scope excluded `SKILL.md` or the skill uses different wording.
2. A package-wide search for **implementations** of those six operations also returned **0 matches** (`search_package_for_operation_implementations`). So these are not functions anywhere in `reasons/` — not in `reasons/api.py`, not in `reasons/mcp_server.py`, not in `reasons/mind_service.py`, and not on the CLI (`inspect_cli_exposure_of_operations` = 0).

That reframes the decision: the question is less "should the server grow tools?" and more "are these skill concepts workflows composed from existing tools, or first-class operations that need implementation *and* exposure?" Before committing to either branch, you need the actual SKILL.md text (see "What's missing").

## What the observations establish

### The MCP server's current tool surface
`reasons/mcp_server.py` (600 lines; lines 1–500 shown) exposes three tiers:

- **Tier 1 (Core):** `search`, `show`, `explain`, `list_beliefs`, `add`, `retract`, `assert_belief`
- **Tier 2 (Reasoning):** `what_if`, `add_justification`, `nogood`, `trace`, `compact`
- **Tier 3 (Proposals):** `propose_update`, `propose_retract`, `propose_supersede`, `propose_add`, `propose_nogood`, `list_proposals`, `show_proposal`, `accept_proposal`

None of the six named operations appear in that block, and the targeted search (`search_mcp_server_for_missing_operations`) returned 0 matches.

**Caveat:** only 500 of 600 lines were returned. The tests in `tests/test_mcp_server.py` call `mcp_server.status()`, `mcp_server.list_gated()`, `mcp_server.export_markdown()`, and `mcp_server.topics(limit=10)` — none of which appear in the first 500 lines. So lines 501–600 contain at least four more tools. The claim "the server does not have these tools" needs to be re-verified against the full file, not just the excerpt.

### Where the six operations actually live
Nowhere — as code. `search_package_for_operation_implementations` (which searches for `def ...` definitions and the tokens across the package) returned 0. That's the strongest signal in the dataset:

- These are **not** API functions (`reasons/api.py`).
- These are **not** MCP tools.
- These are **not** CLI commands.
- `reasons/mind_service.py` (82 lines) only contains `fetch_export` and `push_belief` — a separate HTTP client to a "mind service," not a ten-operation facade.

### Partial overlap with existing tools (the important part)
Several of the six are *already achievable* by composing existing MCP tools. This strongly suggests the skill is describing **workflows**, not missing primitives:

| Skill operation | Closest existing MCP capability |
|---|---|
| `challenge` | `explain` + `trace` + `show`, then `propose_retract` / `propose_add` counter-evidence / `propose_nogood` |
| `defend` | `add_justification`, `propose_add` (supporting premise), `assert_belief` |
| `convert-to-premise` | no direct tool — approximable via `add` a new premise node + `retract`/`propose_supersede` the derived one |
| `import-beliefs` | `add` in a loop (MCP) **or** `reasons/mind_service.py:push_belief`, which POSTs **one** belief per call |
| `check-stale` | `propose_update(stale_only=True)` — the MCP tool **already exposes a `stale_only` flag** — plus `list_proposals(proposal_status="stale")` |
| `propagate` | `retract`, `assert_belief`, `nogood`, `add_justification` already cascade truth values; `what_if` simulates the cascade |

`check-stale` is the strongest case of "already partially present": the `propose_update` MCP tool signature includes `stale_only: bool = False`, and `list_proposals` accepts `proposal_status="stale"`. Staleness exists as a **proposal-level** concept, not a belief-level tool.

## The decision, framed properly

There are really three options, not two:

**Option A — Skill gains an "MCP section" (recipes / mapping table).**
Cheapest, no code risk. For each of the six operations, document which MCP tools to call: e.g., *"To challenge a belief: `explain` the target, `trace` its premises, then either `propose_nogood` or `propose_retract`."* This works today because the primitives already exist, and it aligns with the fact that **nothing is implemented**. Risk: the skill becomes verbose, and `convert-to-premise` remains an approximation rather than a guaranteed transformation.

**Option B — Server grows first-class tools (with implementations).**
Requires implementing the six in `reasons/api.py` first (currently 0 functions), then wrapping them in `reasons/mcp_server.py` with tests, then updating the skill. This is honest parity but the most work. `check-stale` and `convert-to-premise` are the clearest candidates because they change semantics (bulk staleness audit; premise promotion) that are awkward to compose. `propagate` and `defend` are weak candidates — they're already covered by existing cascades and `add_justification`.

**Option C — Hybrid.**
Implement only the two genuinely missing primitives (`convert-to-premise`, `check-stale`) as tools; document the other four as MCP recipes in the skill.

## Recommendation

Before choosing, resolve the data gap:

- The **grep that found 0 matches** is the top blocker. Either (a) `find_skill_operation_and_mcp_mentions` didn't scope to `SKILL.md`, or (b) the skill describes these behaviors under different headings (e.g., "Attack a belief" instead of "challenge"). Read `.claude/skills/reasons/SKILL.md` directly.
- Read `reasons/mcp_server.py` lines 501–600 to confirm `status`/`list_gated`/`export_markdown`/`topics` and that no other tools were missed.
- Confirm what "stale" means and where it's stored (the `propose_update(stale_only=True)` parameter and the `"stale"` proposal status are the only staleness surfaces visible).

My default recommendation, given zero implementations exist: **Option C**. Document the six as MCP recipes in the skill, and only promote `convert-to-premise` and `check-stale` to real tools because composition is lossy for those. This preserves parity without inventing new API surface for operations the skill describes at the workflow level.

## What's missing from the observations

- **The contents of `.claude/skills/reasons/SKILL.md`** — the single most important missing artifact. Without it, "the skill documents X" cannot be verified, and the 0-match grep is unexplained.
- **`reasons/mcp_server.py` lines 501–600** — the tests prove four tools exist beyond the excerpt.
- **Scope of `find_skill_operation_and_mcp_mentions`** — it has a pattern and matches but no `file` field, so we can't tell whether it read `SKILL.md` at all.
- **`reasons/api.py`** — not shown; the package-wide implementation search returned 0, but confirming "no staleness function" would tighten Option C.
- **Whether the CLI exposes any of these** — `inspect_cli_exposure_of_operations` also returned 0, but it isn't clear which files that covered.

## Topics to Explore

- [file] `.claude/skills/reasons/SKILL.md` — Read the actual wording of the six operations to determine whether they are workflows or required primitives; this resolves the 0-match contradiction.
- [file] `reasons/mcp_server.py` — Read lines 501–600 to enumerate `status`, `list_gated`, `export_markdown`, `topics` and confirm no additional tools match the six names.
- [function] `reasons/mcp_server.py:propose_update` — Inspect `stale_only` and how it interacts with the proposals table to see whether `check-stale` is already half-built.
- [function] `reasons/mind_service.py:push_belief` — The only bulk-ish ingestion path today; pushes one belief per HTTP call, which bounds how "import-beliefs" could be expressed.
- [general] `skill-mcp-parity` — Decide the canonical mapping table from skill workflows to MCP tools so the skill and server cannot drift.

## Beliefs

- `mcp-server-defines-tool-surface-in-first-500-lines` — `reasons/mcp_server.py` lines 1–500 define approximately 20 tools across Core, Reasoning, and Proposals tiers via `@mcp.tool()`.
- `mcp-tests-reference-tools-beyond-line-500` — `tests/test_mcp_server.py` invokes `status`, `list_gated`, `export_markdown`, and `topics`, which do not appear in the first 500 lines of the server.
- `six-skill-operations-have-no-python-implementation` — Package-wide search for `challenge`, `defend`, `convert_to_premise`, `import_beliefs`, `check_stale`, and `propagate` returns 0 function definitions across `reasons/`.
- `propose-update-exposes-stale-only-flag` — `mcp_server.propose_update` accepts `stale_only: bool = False` and filters beliefs by staleness before evaluating them.
- `mind-service-pushes-one-belief-per-call` — `reasons/mind_service.py:push_belief` POSTs a single belief per request, so bulk import requires N calls.
