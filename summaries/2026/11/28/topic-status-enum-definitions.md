---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: Find shared enums/constants for verification, import, and staleness statuses to determine whether the three `STALE` concepts are aliases or distinct states.

## Short answer

There is **no shared enum or constant** for these `STALE` values in the observed code. `"STALE"` is repeated as a string literal in several separate state machines. The three concepts are therefore **not aliases of one global state**; they are **distinct states at different layers** that happen to use the same token.

The one alias-like relationship is at the markdown import/export boundary: `[STALE]` is effectively a serialized/presentation alias for an **OUT/retracted node with a stale/retract reason**. Import treats `[STALE]` and `[OUT]` equivalently for retraction, and export can synthesize `[STALE]` from an `OUT` node carrying `stale_reason` or `retract_reason`.

| Concept | Where it lives | What it means | Persisted node status? |
|---|---|---|---|
| Verification `STALE` | `reasons/verify.py` | LLM verdict: source does not support or contradicts the claim | No, it is a verification verdict; it can drive retraction |
| Markdown/import `[STALE]` | `reasons/import_beliefs.py`, `reasons/export_markdown.py` | Serialized status for a retracted claim; imported as `OUT`/retracted | It maps to `OUT`/retracted, not a separate truth value |
| Source staleness | `reasons/check_stale.py` | Source file hash changed since the node was created | No, it is a diagnostic result for `IN` nodes |
| Proposal `stale` | `reasons/mcp_server.py`, `reasons/cli.py` | Proposal was not applied and is marked stale | Separate proposal lifecycle state |

## Evidence

### 1. No shared status enum/constant

The metadata module only defines `SCHEMA_VERSION`; it does not define status enums:

- `reasons/metadata.py:7` — `SCHEMA_VERSION = "1.0"`

The searches for `VerificationStatus`, `ImportStatus`, `IMPORT_STATUS`, etc. did not reveal shared enum definitions. The matches are mostly display text such as `**Status:**` or test class names:

- `reasons/ask.py:193` — checks `"**Status:**"`
- `reasons/build_wiki.py:57` — prints `**Status:** {node_detail['truth_value']}`
- `tests/test_api.py:1225` — uses a node id like `"ts-ver"`, not a status enum

`verify.py` defines the verification verdicts only inside the prompt and parser logic, not as a shared enum:

- `reasons/verify.py:4` — documents `CONFIRMED/STALE/PARTIAL/INCONCLUSIVE`
- `reasons/verify.py:24` — defines `**STALE**` as “source does not support or contradicts this claim”
- `reasons/verify.py:parse_verify_response` — uppercases the LLM’s raw verdict but does not map it to a shared status type

`import_beliefs.py` accepts markdown statuses via a regex literal:

- `reasons/import_beliefs.py:75` — `r"^### (\S+) \[(IN|OUT|STALE)\]\s*(.*)"`

`export_markdown.py` also writes the literal directly:

- `reasons/export_markdown.py:55` — `status = "STALE"`

So the codebase relies on repeated magic strings rather than a shared `Status` enum.

### 2. Verification `STALE` is an LLM verdict

Verification `STALE` is produced by the verification subsystem:

- `reasons/verify.py:4` — returns `CONFIRMED/STALE/PARTIAL/INCONCLUSIVE`
- `reasons/verify.py:24` — `STALE` means the source does not support or contradicts the claim
- `reasons/api.py:4231` — `retract=True, retracts STALE beliefs`
- `reasons/api.py:4308` — `elif v == "STALE":`
- `reasons/cli.py:2383` — maps `"CONFIRMED": "+", "STALE": "-"`
- `reasons/cli.py:2405` — `elif verdict == "STALE":`
- `reasons/cli.py:3850` — help text: `"Retract beliefs with STALE verdicts"`

This `STALE` is a **verification result**, not a persistent node truth value. It can cause a belief to be retracted, but the verdict itself is an input to that retraction path.

### 3. Markdown/import `[STALE]` is an alias for `OUT`/retracted with a reason

`import_beliefs.py` documents and implements the mapping:

- `reasons/import_beliefs.py:9` — `- STALE claims → OUT nodes (retracted)`
- `reasons/import_beliefs.py:75` — parses `[IN|OUT|STALE]`
- `reasons/import_beliefs.py:270-271` — `# STALE and OUT claims get retracted after adding`; `if claim["status"] in ("STALE", "OUT"):`

Other import paths also treat `STALE` and `OUT` together:

- `reasons/import_agent.py:105` — `is_out = c["status"] in ("STALE", "OUT")`
- `reasons/pg.py:2479` — `if claim["status"] in ("STALE", "OUT"):`

Export creates `[STALE]` from an `OUT` node if it has a stale/retract reason:

- `reasons/export_markdown.py:54` — checks `status == "OUT"` and `stale_reason`/`retract_reason`
- `reasons/export_markdown.py:55` — sets `status = "STALE"`
- `reasons/export_markdown.py:104` — writes the stale reason for `("STALE", "OUT")`

Tests confirm this round-trip/sync behavior:

- `tests/test_import_beliefs.py:80` — parsed claim retains `"status" == "STALE"`
- `tests/test_roundtrip.py:202` — expects `"[STALE]"` in markdown
- `tests/test_sync_agent.py:149` — “Remote changes a belief from STALE to IN (un-retract)”

Thus, in the markdown/import world, `[STALE]` is not a separate node truth value; it is a **serialized alias** for a retracted/`OUT` belief with a reason.

### 4. Source staleness is a hash comparison diagnostic, not a node status

`check_stale.py` detects source-file changes:

- `reasons/check_stale.py:1-3` — “Detect stale nodes by comparing source file hashes. A node is stale when the file it was sourced from has changed...”
- `reasons/check_stale.py:62` — `def check_stale(...)`
- `reasons/check_stale.py:69` — “Check all IN nodes for source staleness.”
- `reasons/check_stale.py:77` — returns `(stale_results, upgraded_count, sha_bumped_count)`

This subsystem returns stale results with reasons such as `source_deleted`, `content_changed`, or `truncated_hash`. It does **not** set a node’s status to `"STALE"`; it reports that an `IN` node’s `source_hash` no longer matches the current source file.

- `reasons/cli.py:1157` — prints `STALE  {item['node_id']}` for check-stale results

So source staleness is a **diagnostic state** between a node’s stored `source_hash` and the current file hash. It is distinct from both verification verdicts and markdown retraction status.

### 5. There is an additional proposal `stale` status

There is also a proposal lifecycle status:

- `reasons/mcp_server.py:454` — proposal status filter includes `"stale"`
- `reasons/mcp_server.py:489` — “marked stale instead of applied”
- `reasons/cli.py:2036` — “Proposal ... marked STALE (not applied)”

This is another distinct state machine using the same word. It further supports the conclusion that `STALE` is an overloaded literal, not a globally shared enum.

## Conclusion

The three main `STALE` concepts are **distinct states**, not aliases of a single shared state:

1. **Verification `STALE`** = LLM verdict that the source does not support/contradicts the claim. It can trigger retraction.
2. **Import/export `[STALE]`** = markdown serialization alias for an `OUT`/retracted node with a stale/retract reason. Import maps both `[STALE]` and `[OUT]` to retracted nodes.
3. **Source staleness** = hash-based diagnostic that an `IN` node’s source file changed. It does not set a node status to `STALE`.

What is missing from these observations is a full inspection of the core node model and storage schema, e.g. whether `node.truth_value` is strictly `IN`/`OUT`, and whether any status enum exists outside the observed modules. The observed modules strongly suggest there is no shared status enum.

## Topics to Explore

- [file] `reasons/network.py` — Inspect `Node.truth_value` and confirm whether `IN`/`OUT` are the only persisted belief states.
- [file] `reasons/api.py` — Read the verify/retract path around lines 4231 and 4308 to see exactly how a verification `STALE` verdict becomes a retraction.
- [file] `reasons/import_beliefs.py` — Trace how parsed `[STALE]` claims are converted into `OUT`/retracted network nodes.
- [file] `reasons/export_markdown.py` — Confirm how `OUT` nodes with `stale_reason` or `retract_reason` are rendered back as `[STALE]`.
- [file] `reasons/check_stale.py` — Follow how hash-staleness results are consumed elsewhere and whether they feed into verification or retraction.

## Beliefs

- `stale-is-not-a-shared-enum` — `"STALE"` is repeated as string literals across verification, import/export, source-hash, and proposal contexts rather than defined in a shared status enum or constant.
- `markdown-stale-is-an-alias-for-out-retracted` — `import_beliefs.py` treats `[STALE]` and `[OUT]` as retracted `OUT` nodes, and `export_markdown.py` emits `[STALE]` for `OUT` nodes carrying `stale_reason` or `retract_reason`.
- `verification-stale-enables-retraction` — A verification verdict of `STALE` is handled by `api.py` as a retraction trigger, not as a persisted node truth value.
- `source-staleness-check-does-not-set-stale-status` — `check_stale.py` returns stale hash-comparison results for `IN` nodes but does not set a node status to `"STALE"`.
- `proposal-stale-is-distinct-from-belief-stale` — Proposal status `"stale"` in `mcp_server.py`/`cli.py` is a separate proposal-lifecycle state for proposals that are not applied.
