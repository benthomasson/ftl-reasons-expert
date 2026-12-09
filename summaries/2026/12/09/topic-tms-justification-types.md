---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: The SL/CP distinction in the wider Truth Maintenance System literature; helps interpret why `"SL"` is hardcoded here rather than `"CP"`.

## SL vs CP in TMS literature, and why this code hardcodes `"SL"`

In Doyle-style Truth Maintenance Systems, a node’s belief state is justified by justifications. The two justification types that appear in this repo are:

- **`SL` — Support List**: the normal dependency justification. A node is `IN` when all antecedents in its inlist are `IN` and all nodes in its outlist are `OUT`. This is the workhorse justification for “B because A1 and A2, unless C”.
- **`CP` — Conditional Proof**: a different justification used for hypothetical / assumption-based reasoning. The repo’s own doc comment says: `CP (Conditional Proof): node is IN iff assumptions are consistent` (`reasons/__init__.py:13`). This is not the right representation for ordinary “derived from antecedents” support.

The codebase reflects that distinction clearly:

- `reasons/__init__.py:7` defines `Justification`.
- `reasons/__init__.py:11-13` documents `SL` and `CP`.
- `reasons/__init__.py:19` types the field as `"SL" or "CP"`.
- `reasons/network.py:979-982` documents `SL` as “all antecedents must be IN AND all outlist must be OUT” and then handles both `"SL"` and `"CP"` in the same propagation branch.
- `reasons/pg.py:45` constrains persisted justification types to `('SL', 'CP')`.
- `reasons/api.py:326` creates `Justification(type="SL", ...)` for ordinary support-list justifications; `reasons/api.py:331` creates `type="CP"` only when the caller explicitly supplies CP antecedents.
- `reasons/cli.py:3415` and `reasons/cli.py:3433` expose `--cp` as an explicit user option.

So why is `"SL"` hardcoded in so many automated paths?

1. **Those paths are building ordinary support relationships, not conditional proofs.**
   - Imported agent beliefs become `SL` justifications: `reasons/import_agent.py:115`, with missing types defaulting to `"SL"` at `reasons/import_agent.py:147`.
   - `depends_on` relationships are mapped to `SL` justifications: `reasons/import_beliefs.py:4`, `:8`, `:239`.
   - Summary nodes are `SL`-justified because the summary is `IN` only when all summarized nodes are `IN`: `reasons/network.py:777`, `:795`.
   - Challenge / gate nodes use `SL` with an outlist so the challenge defeats the target while the challenge is `IN`: `reasons/network.py:586-588`.
   - `any_mode` expands an `ANY` derivation into multiple single-antecedent `SL` justifications: `reasons/api.py:306`, `:326`.

2. **`SL` is the TMS default; `CP` is special-purpose.**
   The repo is explicitly based on Doyle’s 1979 TMS (`README.md:3`, `README.md:243`, `CLAUDE.md:5`). In that tradition, `SL` is the standard justification form. `CP` is an escape hatch for conditional-proof / assumption-consistency reasoning, not the normal dependency edge. The literal counts in the observations match that: `SL` appears 296 times; `CP` appears only 13 times, mostly in API/CLI/schema/test code.

3. **The automated constructors should not guess `CP`.**
   `CP` is exposed only when a caller explicitly asks for it via `api.add_justification` (`reasons/api.py:406`, `:444`) or the CLI (`reasons/cli.py:3415`, `:3433`). Importers, summaries, and challenge builders are not doing hypothetical reasoning; they are recording support. Hardcoding `"SL"` there is a semantic choice, not an accident.

4. **The rest of the system is SL-shaped.**
   For example, `reasons/review_justifications.py:187-189` scans `SL` justifications for multi-antecedent `ALL` vs `ANY` classification. That review logic assumes derived beliefs are represented as `SL` support lists. Using `CP` for ordinary derivations would make those reviews and propagation assumptions misleading.

### Caveat: the observations do not show full CP evaluation

`reasons/network.py:982` handles `"SL"` and `"CP"` in the same branch, and the observations do not show whether `CP` gets a genuinely different truth-evaluation path elsewhere. So we can confidently say: **this code treats `SL` as the default support-list justification and reserves `CP` for explicit conditional-proof-style use**. To verify whether `CP` is fully implemented as distinct from `SL`, inspect the full propagation code around `reasons/network.py:970-1000` and the CP path in `reasons/api.py:406-450`.

## Topics to Explore

- [file] `reasons/network.py` — Inspect the full truth-value propagation logic around lines 970–1000 to see whether `CP` is evaluated differently from `SL`.
- [function] `reasons/api.py:add_justification` — Shows how callers explicitly choose `SL` vs `CP`, and how `any_mode` expands `SL` into multiple justifications.
- [file] `reasons/__init__.py` — The `Justification` definition and doc comments are the repo’s authoritative summary of `SL` vs `CP`.
- [file] `reasons/pg.py` — The Postgres schema constrains justification type to `('SL', 'CP')`, showing both are intended persisted states.
- [general] `Doyle-1979-TMS-SL-vs-CP` — Read the original TMS literature for formal `SL` / `CP` semantics; the code comments are only a summary.

## Beliefs

- `sl-is-default-justification-type` — `reasons/import_agent.py:147` defaults missing imported justification types to `"SL"`.
- `postgres-schema-allows-only-sl-or-cp` — `reasons/pg.py:45` enforces `CHECK (type IN ('SL', 'CP'))` on justification type.
- `network-propagation-handles-sl-and-cp-together` — `reasons/network.py:982` checks `j.type in ("SL", "CP")` in the same justification-evaluation branch.
- `api-exposes-cp-justifications` — `reasons/api.py:331` appends a `Justification(type="CP", ...)` when CP antecedents are explicitly provided.
- `summary-nodes-use-sl-justifications` — `reasons/network.py:777` and `:795` create summary nodes with `type="SL"` so the summary is `IN` only when all summarized nodes are `IN`.
