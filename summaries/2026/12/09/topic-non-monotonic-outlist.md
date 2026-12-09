---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: The outlist mechanism (`--unless`) enabling default reasoning and dialectical challenge/defend; inspect `derive.py` + `test_outlist.py` + `test_dialectical.py`.

# The Outlist Mechanism: From Default Reasoning to Dialectical Arguments

The outlist is the RMS's non-monotonic primitive: a Solomonoff-Lefschetz (SL) justification fires only when **all antecedents are IN** *and* **all outlist nodes are OUT**. This is what makes `--unless` a first-class dialectical tool: it lets a belief be "guilty until proven innocent" and automatically retract when its counter-evidence appears.

The repository exposes this single mechanism through two UX layers:

1. **`--unless` / `unless=`** on the CLI and API — the raw outlist.
2. **`net.challenge()` / `net.defend()`** — a dialectical wrapper that drives the same retract/restore propagation by auto-generating challenge and defense nodes.

`reasons/derive.py` sits above both and asks an LLM to *propose* GATE beliefs, which are then materialized via `api.add_node(..., unless=...)`.

## 1. Core semantics (proven by `tests/test_outlist.py`)

Every behavior below is exercised by `tests/test_outlist.py`:

| Behavior | Test | Evidence |
|---|---|---|
| "X unless Y" → X **IN** when Y **OUT** | `test_outlist_valid_when_out` | L19–23 |
| "X unless Y" → X **OUT** when Y **IN** | `test_outlist_invalid_when_in` | L26–33 |
| X requires A **IN** *and* Y **OUT** | `test_outlist_with_inlist` | L36–46 |
| A fails → X fails regardless of Y (conjunctive satisfaction) | `test_outlist_with_inlist_both_fail` | L49–58 |
| Absent outlist node counts as OUT | `test_outlist_node_not_in_network` | L61–67 |
| Asserting an outlist node **cascades** X OUT | `test_assert_outlist_node_retracts_dependent` | L76–89 |
| Retracting an outlist node **cascades** X IN | `test_retract_outlist_node_restores_dependent` | L92–105 |
| Cascades propagate transitively (X→Z) | `test_outlist_cascade_through_chain` | L108–125 |
| Multiple outlist entries are conjunctive (both must be OUT) | `test_multiple_outlist_nodes` | L128–145 |
| An alternate justification survives outlist violation | `test_alternate_justification_survives_outlist` | L148–170 |
| `explain()` reports `outlist` and `violated_outlist` | `TestOutlistExplain` | L163–190 |
| Outlist + label round-trip through SQLite | `test_round_trip` | L193–219 |
| `api.add_node(..., unless=...)` exposes it programmatically | `TestOutlistAPI` | L212–251 |

Two facts from `TestOutlistAPI` worth flagging:

- **`unless` alone (no `--sl`) creates a premise-like default.** `test_unless_only_no_sl` (L241–251) asserts the result has `"type": "SL"` — the node has `Justification(type="SL", antecedents=[], outlist=["y"])`, not a base premise. This is what allows "believe X unless Y" without a positive antecedent.
- **The API is what `derive.py` calls into.** `api.add_node(..., unless="y", db_path=db)` is the same path `derive.py:656–661` uses to create GATE proposals.

## 2. How `derive.py` produces outlist-gated beliefs

`reasons/derive.py` teaches the LLM this same shape through a dedicated third node type and a dedicated output section.

**Prompt teaches the pattern.** The `DERIVE_PROMPT` template (L18–93) declares the three node types (base, derived, outlist-gated); line 35–36 explicitly states:

> "Outlist-gated conclusions: Justified by antecedents UNLESS certain nodes are IN (the conclusion is OUT while the outlist node is IN, and flips IN when it goes OUT)"

Task #3 (L46–48) asks the model to bridge positive/negative chains, and the Rules block (L57–58) constrains the semantics: *antecedents* should be the positive claim, *unless* should be the bug/gap/issue.

**Output format is `### GATE <id>`.** Lines 79–88 in the prompt template define:

```
### GATE <belief-id-in-kebab-case>
<one-line claim text>
- Antecedents: <ids>
- Unless: <ids>
- Mode: ALL or ANY
- Label: <rationale>
```

**Parsing.** `parse_proposals` (L376–433) recognizes two formats:

- New (v0.10+) `### GATE <id>` captured by a regex at L384–393. The `Unless` group is optional but, when present, becomes `p["unless"]` via L402.
- Legacy (v0.9) `### GATE (outlist): \`<id>\`` captured by L414–421; the kind is disambiguated by looking for `"GATE"` in the surrounding header (L424–425).

**Validation and materialization.** The proposals then pass through two gates:

- L628–630 rejects any proposal whose antecedents *or* unless targets are missing from the network (note the specific `missing_unless` list — GATE proposals cannot dangle).
- L656–661 flattens the outlist into `unless=",".join(p["unless"])` and passes it to `api.add_node(...)`. The markdown exporter at L691–692 re-emits `- Unless: ...` so the trace is preserved.

So the derive pipeline is: LLM proposes → `parse_proposals` extracts `kind`, `antecedents`, `unless` → validation drops dangles → `api.add_node(..., unless=...)` materializes. From that point the node is indistinguishable from a handwritten `--unless`, and the propagation engine in `network.py` handles retraction cascades identically.

## 3. Dialectical challenge/defend is outlist under another name

`tests/test_dialectical.py` exercises a richer API (`net.challenge`, `net.defend`) whose observable behavior is *exactly* the outlist contract:

| Dialectical action | Outlist-equivalent |
|---|---|
| `challenge("a")` → creates `challenge-a` **IN**, `a` → **OUT** | "a unless challenge-a" |
| `retract("challenge-a")` → `a` → **IN** | the outlist entry goes OUT, `a` restored |
| `defend("a", "challenge-a")` → creates `defense-challenge-a` **IN**, `challenge-a` → **OUT**, `a` → **IN** | "challenge-a unless defense-challenge-a" |

Evidence:

- **`test_challenge_premise`** (L17–22): `challenge` returns `{"challenge_id": "challenge-a", "changed": ["a"]}`. This is the same shape as `net.assert_node("y")` returning `changed` in `test_assert_outlist_node_retracts_dependent`.
- **`test_challenge_metadata`** (L63–68): `a.metadata["challenges"] = ["challenge-a"]` — the bookkeeping is explicit, so a caller can list/iterate challenges independent of the outlist mechanics.
- **`test_dismiss_challenge_restores_target`** (L89–98): retracting the challenge restores the target *verbatim*, matching `test_retract_outlist_node_restores_dependent`.
- **`test_defend_restores_target`** (L124–133): after defense, `challenge-a` is OUT and `a` is IN — i.e., the defense node is added as an outlist of the challenge.
- **`test_three_level_chain`** (L196–215): challenge → defense → counter-challenge → counter-defense unwinds the whole stack. Trace: `defense-defense` IN → `challenge-defense` OUT → `defense` IN → `challenge-a` OUT → `a` IN. Every other layer flips because each fork is an outlist of the fork beneath it.
- **`test_round_trip`** (L221–239): persistence works because it's the same outlist data structure; there is no separate "dialectical" table.

The observable contract is therefore: **`challenge` = append an outlist justification to the target keyed on `challenge-<id>`; `defend` = append an outlist justification to the challenge keyed on `defense-<challenge-id>`.** The engine re-evaluates exactly as it does for `--unless`, which is why multi-level chains resolve automatically (no explicit "undo" logic).

Note: the actual `Network.challenge` / `Network.defend` methods live in `reasons/network.py`, which was **not included in the observations** — the mapping above is inferred from the test contract and the fully observed propagation engine in `test_outlist.py`. That inference is strong but the source itself should be confirmed (see Topics below).

## 4. The unifying picture

All three surfaces — `--unless`, `derive.py` GATE proposals, and challenge/defend — collapse to the same RMS semantic: **a justification is valid iff its inlist antecedents are all IN and its outlist nodes are all OUT.** The differences are UX:

```
CLI:  reasons add x "..." --sl a --unless y
API:  api.add_node("x", "...", sl="a", unless="y")
derive:  ### GATE x / Antecedents: a / Unless: y   → api.add_node(..., unless="y")
dialectical: net.challenge("a", ...)     → creates outlist entry on a
             net.defend("a", "challenge-a", ...)  → creates outlist entry on challenge-a
```

Because the propagation engine already retracts transitively on outlist assertion, `derive.py` can hand the model a raw `### GATE` block and trust the created node to behave correctly, and `challenge`/`defend` can build arbitrarily deep argument trees without any special cascade code.

## Topics to Explore

- [file] `reasons/network.py` — Source of `challenge`, `defend`, `assert_node`, `retract`, and the ITMS propagation; the observations show only its test contract, not the implementation of outlist cascade evaluation.
- [function] `reasons/derive.py:parse_proposals` — The two-format regex parser; worth verifying how it handles malformed GATE blocks (e.g., missing `- Unless:` line before `- Label:`) and the fallback to the v0.9 format.
- [function] `reasons/derive.py:build_prompt` — Where the GATE format is injected into the prompt; useful for seeing how custom templates (`prompt_template=`) are expected to preserve the `{beliefs_section}` and `{derived_section}` placeholders.
- [general] `outlist-vs-multiple-justifications` — `test_alternate_justification_survives_outlist` (L148–170) shows one justification can bypassed by another; exploring `Network` state would clarify how the engine picks a `supporting_justification` when several SLs fire.
- [file] `tests/test_outlist.py` — Short and dense; represents the full behavioral spec for the outlist that `derive.py` and `challenge/defend` both rely on.

## Beliefs

- `outlist-requires-conjunctive-satisfaction` — An SL justification is valid iff all antecedents are IN and all outlist nodes are OUT; any single violation retracts the conclusion (test_outlist_with_inlist_both_fail).
- `absence-equals-out` — An outlist node absent from the network is treated as OUT, so "X unless nonexistent" keeps X IN (`test_outlist_node_not_in_network`).
- `outlist-assertion-cascades-transitively` — Asserting an outlist node retracts the gated node and every transitive dependent; retracting restores them (`test_outlist_cascade_through_chain`).
- `derive-gate-proposals-map-to-add-node-unless` — `derive.py` parses `### GATE` blocks (parse_proposals) and materializes them by passing `unless=` into `api.add_node` (L656–661), which is the same code path the CLI `--unless` flag uses.
- `challenge-defend-implements-outlist-semantics` — `net.challenge` creates a node whose presence acts as an outlist on the target, and `net.defend` creates a node whose presence acts as an outlist on the challenge, so retract/defend cascades resolve through the same propagation engine.
