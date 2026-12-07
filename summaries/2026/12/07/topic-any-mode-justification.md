---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: What `--any` actually does in `api.add_justification` and why it's the correct remedy for an over-strong ALL encoding.

`--any` is the CLI/API shorthand for `any_mode=True` in the justification-building path. The observed tests in `tests/test_any_mode.py` are the clearest behavioral spec: `api.add_justification("x", sl="b,c", any_mode=True, db_path=db)` does **not** create one justification requiring both `b` and `c`. It creates separate justifications, one per premise, so either premise can independently support `x`.

### What `--any` does

In this codebase, a justification is an **AND** of its antecedents, and multiple justifications are **OR** alternatives. That is the key semantic:

- Default `sl="a,b,c"` → one `SL` justification with antecedents `["a", "b", "c"]`.
- `any_mode=True` / `--any` with `sl="a,b,c"` → three `SL` justifications: `["a"]`, `["b"]`, `["c"]`.

So `--any` converts a single conjunctive “ALL of these” encoding into a disjunctive “ANY of these” encoding by expanding the SL terms into per-premise justifications.

The observed tests show this directly:

- `tests/test_any_mode.py::TestAnyModeAdd::test_without_any_single_justification` asserts that without `any_mode`, `sl="a,b,c"` produces **one** justification with **three** antecedents.
- `tests/test_any_mode.py::TestAnyModeAdd::test_any_creates_separate_justifications` asserts that with `any_mode=True`, `sl="a,b,c"` produces **three** justifications, each with **one** antecedent.
- `tests/test_any_mode.py::TestAnyModeAdd::test_any_survives_single_retraction` shows that after retracting `a`, `x` remains `IN` because the `b` and `c` alternatives still hold.
- `tests/test_any_mode.py::TestAnyModeAdd::test_any_goes_out_when_all_retracted` shows `x` becomes `OUT` only when all alternatives are gone.

### What it does in `api.add_justification`

`api.add_justification` is defined at `reasons/api.py:406`. The observations do not include its body, but the tests define the behavior:

- `tests/test_any_mode.py::TestAnyModeAddJustification::test_any_expands_add_justification`:
  - `x` starts with `sl="a"` → one justification.
  - Then `api.add_justification("x", sl="b,c", any_mode=True, db_path=db)` adds two more justifications, one for `b` and one for `c`.
  - Final count is 3: original `a`, plus `b`, plus `c`.

- `tests/test_any_mode.py::TestAnyModeAddJustification::test_any_add_justification_restores_out_node`:
  - `x` starts with `sl="a"`.
  - Retract `a` → `x` is `OUT`.
  - `api.add_justification("x", sl="b,c", any_mode=True, db_path=db)` restores `x` to `IN` because `b` and `c` provide alternative support.

So `--any` in `api.add_justification` is an **additive expansion** mechanism: it appends multiple single-premise justifications instead of one multi-premise justification. It does not mutate or “loosen” an existing justification. That matters because `add_justification` is additive: the original over-strong ALL justification remains present unless something else removes it.

### Why it fixes an over-strong ALL encoding

An “over-strong ALL encoding” happens when you write:

```text
x <- a AND b AND c
```

but you actually intended:

```text
x <- a OR b OR c
```

Without `--any`, `sl="a,b,c"` encodes the first form: one justification requiring all three premises. Retracting any one premise kills the only justification, so `x` goes `OUT` even if `b` and `c` are still true.

With `--any`, the same `sl="a,b,c"` becomes three independent justifications:

```text
x <- a
x <- b
x <- c
```

Now retracting `a` still leaves valid justifications through `b` and `c`, so `x` stays `IN`. That is exactly the remedy for an over-strong ALL encoding: use `any_mode=True` / `--any` to expand the intended alternatives into separate single-premise justifications.

Two caveats from the observations:

- `reasons/mcp_server.py:204` shows an `add_justification` wrapper signature without `any_mode`, while the tests call `reasons.api.add_justification(..., any_mode=True, ...)`. The exact `--any` CLI-to-`any_mode` plumbing is not present in the observations.
- The search for `--any|any_mode|...` returned no matches, which conflicts with the test content. The safest interpretation is that the observed grep was incomplete or scoped incorrectly, but the tests themselves are direct evidence of `any_mode=True` behavior.

## Topics to Explore

- [file] `reasons/api.py` — Inspect the body of `add_justification` at line 406 to see exactly how `any_mode` splits `sl` and constructs `Justification` objects.
- [function] `reasons/api.py:add_justification` — Verify argument handling, outlist propagation, and `premise_count` return behavior for `any_mode=True`.
- [file] `tests/test_any_mode.py` — This is the behavioral specification for `--any`/`any_mode` on both `add_node` and `add_justification`.
- [general] `cli-any-flag-plumbing` — Since the observations did not find literal `--any` matches, locate the CLI parser that maps `--any` to `any_mode=True`.
- [general] `justification-removal` — Explore whether an existing over-strong ALL justification can be removed or replaced, because `add_justification` only appends alternatives.

## Beliefs

- `any-mode-splits-sl-into-single-premise-justifications` — With `any_mode=True`, an SL string containing N premises produces N justifications each containing one antecedent.
- `default-sl-encoding-is-conjunctive-all` — Without `any_mode`, multiple SL premises are stored as one justification containing all antecedents.
- `multiple-justifications-encode-disjunction-any` — The engine treats separate justifications as alternative support, so a node remains `IN` if any valid justification exists.
- `any-mode-preserves-outlist-per-expanded-justification` — Each expanded justification receives the same outlist/unless condition.
- `add-justification-is-additive-not-replacing` — `api.add_justification` appends new justifications and does not remove an existing over-strong ALL justification.
