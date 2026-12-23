---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: Trace how `Mode: ANY` in derive proposals maps to `any_mode=True` at `reasons/derive.py:664`.

# Tracing `Mode: ANY` → `any_mode=True` at `reasons/derive.py:664`

## The Big Picture

The derive pipeline converts a human/LLM-readable string (`- Mode: ANY` in a markdown proposal block) into a Python boolean (`any_mode=True`) at exactly one point: `apply_proposals` in `reasons/derive.py`, line 664. From there, the boolean flows into `api.add_node`, which uses it to change the *logical semantics* of the derived node — from conjunctive (AND, all antecedents required) to disjunctive (OR, any single antecedent suffices).

The full pipeline looks like this:

```
LLM/prompt emits "- Mode: ANY"
        │
        ▼
parse regex (derive.py:392) captures "ANY" → normalized to p["mode"] = "any"
        │
        ▼
validate_proposals (derive.py) — mode-agnostic checks
        │
        ▼
write_proposals_file (derive.py:693) — writes "- Mode: ANY" back out for round-trip
        │
        ▼
apply_proposals (derive.py:664) — p.get("mode") == "any" → any_mode=True/False
        │
        ▼
api.add_node (api.py:287, 324) — expands SL into one justification per antecedent
```

## Stage-by-Stage

### 1. The prompt asks for a Mode line

At `reasons/derive.py:77` and `:86`, the prompt templates instruct the model to emit `- Mode: ALL or ANY` for each proposal. This is where the uppercase string originates.

### 2. Parsing captures the mode (derive.py:392)

A regex at line 392 — `r"(?:- Mode: (ALL|ANY)\n)?"` — captures the uppercase mode as an **optional** group. Note the `?`: a proposal with no Mode line parses fine, it just has no mode. The captured `ALL`/`ANY` must be normalized to lowercase `"all"`/`"any"` somewhere in the parser body before being stored in the proposal dict — we know this because line 664 compares against lowercase `"any"` and `write_proposals_file` calls `p.get("mode", "all").upper()`. **The lowercasing code itself is not directly visible in the observations** (the grep for parsing functions in `derive.py` returned zero matches even though the file clearly contains `validate_proposals`/`apply_proposals`, so that grep result is unreliable). The stored contract is: `p["mode"]` ∈ `{"all", "any"}`, lowercase, possibly absent.

### 3. Validation ignores the mode entirely

`validate_proposals` (derive.py) checks that antecedents exist, the ID is new, there are ≥2 antecedents, and the ID isn't similar to a retracted OUT belief. The mode plays no role here — it only affects *how* the node is stored, not *whether* it's valid.

### 4. The file round-trip preserves the mode

`write_proposals_file` (derive.py, near line 693) writes `- Mode: {mode}` where `mode = p.get("mode", "all").upper()`. This is deliberate symmetry: the same format `parse_proposals` reads (via the line-392 regex) is written back out, so `reasons accept proposed-derivations.md` re-parses the file without losing the ANY semantics. Note the default `"all"` here — absent mode renders as `ALL`.

### 5. The mapping point itself (derive.py:664)

Inside `apply_proposals`, each valid proposal becomes an `api.add_node` call:

```python
result = api.add_node(
    node_id=p["id"],
    text=p["text"],
    sl=sl,
    unless=unless,
    label=p["label"],
    source_type="derived",
    any_mode=p.get("mode") == "any",   # line 664
    db_path=db_path,
)
```

This is the string→boolean conversion: `p.get("mode")` returns the stored lowercase string (or `None` if absent), and `== "any"` yields `True` only for the exact value `"any"`. `None`, `"all"`, or a missing key all yield `False` — i.e., the default conjunctive behavior. Note that the antecedents themselves are passed as a comma-joined string (`sl = ",".join(p["antecedents"])`); the mode decides how that string is later interpreted.

### 6. Downstream expansion in `api.add_node` (api.py:324)

Per the docstring at api.py:306 — *"any_mode: If True, expand SL into one justification per antecedent (OR)"* — the expansion happens at api.py:324: `if any_mode and len(antecedents) > 1:`. Instead of one conjunctive SL justification `[a, b, c]`, the node gets three single-premise justifications `SL(a)`, `SL(b)`, `SL(c)`, each carrying the full outlist (per `test_any_preserves_outlist`). Since a node is IN if *any* justification is defeated-defeater-free, this yields OR semantics. Two caveats visible in api.py:

- **Single antecedent → no expansion** (line 324's `len(antecedents) > 1` guard; confirmed by `test_any_with_single_premise_no_expansion`).
- **PostgreSQL rejects it**: api.py:313–314 (and 432–433 for `add_justification`) raise `NotImplementedError("any_mode is not supported with PostgreSQL")`.

### Observable consequences (from `tests/test_any_mode.py`)

- A 3-antecedent node with `any_mode=True` survives retraction of any one premise (`test_any_survives_single_retraction`) and only goes OUT when all are retracted (`test_any_goes_out_when_all_retracted`).
- `premise_count` in the return value is 1 (not 3), which also means the CLI's 3+-premise warning is suppressed (`cli.py:37`: `if premise_count >= 3 and not any_mode`).
- Restoration hints on retraction cascades don't fire for any-mode nodes, since each SL has one premise (`test_hint_with_any_flag_no_false_alarm`).

### The parallel CLI path

The interactive CLI converges on the same parameter independently: `cli.py:57` and `:80` pass `any_mode=getattr(args, "any", False)` from the `--any` flag. So `Mode: ANY` in a proposal file and `--any` on the command line are two entry points to the identical expansion logic.

## Gaps in the Observations

1. **The parser body**: We never see the function containing the line-392 regex, so the `ANY` → `"any"` lowercasing step is inferred from the contract at lines 664/693 rather than directly observed.
2. **`api.add_node` expansion loop**: The actual loop between api.py:324 and the end of the function isn't shown.
3. **`test_apply_proposals_any_mode`** (tests/test_derive.py:364): the test body confirming this exact mapping isn't shown.

---

## Topics to Explore

- [function] `reasons/derive.py:parse_proposals` — The function containing the line-392 regex; confirm where "ANY" is lowercased into `p["mode"]` and what happens to malformed Mode lines (name inferred — the parsing-function grep came back empty despite clearly matching content).
- [function] `reasons/api.py:add_node` — The expansion loop behind line 324 (`if any_mode and len(antecedents) > 1`), including how outlists are attached to each generated justification and why PostgreSQL is excluded.
- [file] `reasons/cli.py` — How the `--any` flag (lines 57, 80) and `_warn_multi_premise` (line 35) converge on the same `any_mode` parameter used by the derive pipeline.
- [file] `tests/test_derive.py` — The parsing fixtures at lines 213/241 (`- Mode: ANY`) and `test_apply_proposals_any_mode` at line 364, which pin down the exact parse→apply contract.
- [general] `reason-tms-justification-semantics` — The underlying truth-maintenance model: how multiple justifications give a node OR semantics while a multi-antecedent SL gives AND semantics, and why expansion is the bridge between them.

## Beliefs

- `proposal-mode-any-maps-to-any-mode-true` — `apply_proposals` at derive.py:664 passes `any_mode=p.get("mode") == "any"` to `api.add_node`, so only the exact lowercase string `"any"` triggers OR-expansion; `"all"`, `None`, or a missing key all yield `False`.
- `any-mode-expands-sl-into-single-premise-justifications` — When `any_mode=True` and there is more than one antecedent, `api.add_node` creates one SL justification per antecedent, each carrying the full unless-outlist (api.py:324; `test_any_creates_separate_justifications`, `test_any_preserves_outlist`).
- `any-mode-unsupported-on-postgresql` — `api.add_node` and `api.add_justification` raise `NotImplementedError` when called with `any_mode=True` against a PostgreSQL backend (api.py:313–314, 432–433).
- `missing-mode-defaults-to-conjunctive` — The Mode line is optional in both the line-392 parse regex and the proposal schema; an absent mode is treated as ALL (conjunctive) at apply time and rendered as `ALL` by `write_proposals_file`.
- `write-proposals-file-enables-round-trip-parse` — `write_proposals_file` re-emits `- Mode: {MODE}` in the same format the line-392 regex parses, so a proposal's ANY semantics survive the file-based `reasons accept` review workflow unchanged.
