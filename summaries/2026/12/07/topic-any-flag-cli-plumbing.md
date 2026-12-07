---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: Trace how the CLI `--any` flag maps to `any_mode=True`; that mapping is absent from the observations.

## Trace: CLI `--any` → `any_mode=True`

The visible chain has **four links**, all of which are confirmed in the observations except the **argparse registration** — which is exactly the missing piece.

### 1. `args.any` is read defensively in the CLI command handlers

Both command handlers extract the flag from the argparse namespace using the idiomatic `getattr(args, "any", False)` pattern:

- `reasons/cli.py:57` inside `cmd_add`:
  ```python
  any_mode=getattr(args, "any", False),
  ```
  passed into `api.add_node(...)`.

- `reasons/cli.py:80` inside `cmd_add_justification`:
  ```python
  any_mode=getattr(args, "any", False),
  ```
  passed into `api.add_justification(...)`.

The same flag is re-read for the tip helper — see `_warn_multi_premise` at `reasons/cli.py:35-37`:
```python
def _warn_multi_premise(premise_count, any_mode):
    if premise_count >= 3 and not any_mode:
```
which is invoked at the end of both handlers (`reasons/cli.py:57` region for `cmd_add`, `reasons/cli.py:80` region for `cmd_add_justification`).

Argparse's convention is that a registered `--any` (or `--foo-bar`) becomes `args.any` (resp. `args.foo_bar`). So **if** the parser registers `--any`, then `args.any` is a `bool` and the mapping `--any → any_mode=True` follows immediately from these two call sites.

### 2. The API accepts and honors `any_mode`

- `reasons/api.py:287` — `any_mode: bool = False,` on `add_node`.
- `reasons/api.py:413` — `any_mode: bool = False,` on `add_justification`.
- Behavior is implemented at `reasons/api.py:324` and `reasons/api.py:457`:
  ```python
  if any_mode and len(antecedents) > 1:            # add_node
  if any_mode and jtype == "SL" and len(antecedents) > 1:  # add_justification
  ```
  which expand the SL into one single-antecedent justification per premise (verified by `tests/test_any_mode.py` — e.g. `test_any_creates_separate_justifications`).
- PostgreSQL backends reject the flag — `reasons/api.py:313-314` and `reasons/api.py:432-433` raise `NotImplementedError("any_mode is not supported with PostgreSQL")`.

So the semantic half of the mapping (`any_mode=True → expanded justifications`) is fully evidenced.

### 3. The `--any` flag is *assumed* to exist by user-facing text

- `reasons/cli.py` inside `_print_restoration_hints` (visible in the `read_reasons_cli` excerpt) prints:
  ```
  reasons add-justification <node> --sl <surviving> --any
  ```
  as a recommended remediation command — implying `--any` is a real CLI option.
- `_warn_multi_premise` (`reasons/cli.py:37-41`) prints a tip ending "…use `--any` to create separate justifications."

### 4. **The missing link — the parser registration**

None of the observations show the `add_argument("--any", ...)` call:

- `find_cli_any_flag` returned **0 matches** for `--any`.
- `read_reasons_cli` only returned lines **1–900 of 4,259**, and ends at `cmd_repos` — well before `main()` and the argparse/`add_subparsers` construction (which is where `--any` must live).
- `pyproject.toml` shows the entry point is `reasons = "reasons.cli:main"`, i.e. `main()` is the parser builder; that function is not in the excerpt.

Consequently we **cannot yet prove**:

1. That `--any` is registered at all (vs. only suggested in help text).
2. Whether the argparse action is `store_true` (the only sane choice for a boolean), its `dest` (defaults to `args.any`, but could be overridden), and which subparser(s) (`add`, `add-justification`, or both) it is attached to.
3. Whether any `default=` is set (argparse would default to `None` unless overridden; `getattr(args, "any", False)` would then yield `None`, which is falsy but not `False` — harmless for the conditionals but technically a soft bug).

The defensive `getattr(args, "any", False)` at `cli.py:57` and `cli.py:80` is consistent with either a properly registered flag **or** a silently missing one — which is exactly why the observations cannot distinguish the two cases.

### Summary of the (partial) mapping

```
--any            →  args.any          (argparse convention; registration NOT observed)
args.any         →  any_mode=...      (cli.py:57, cli.py:80 — observed)
any_mode         →  SL expansion      (api.py:324, 457 — observed)
```

The first arrow is the **only** step not backed by a citation. To close it, you must read the parser construction in `reasons/cli.py:main` (lines > 900).

## Topics to Explore

- [function] `reasons/cli.py:main` — Where argparse builds the parser; must contain the `add_argument("--any", ...)` that closes the loop. Not included in the 1–900 excerpt of the 4,259-line file.
- [file] `reasons/cli.py` — Lines 900–4259 hold `main()` and all subparser definitions, including the `--any` registration and its `dest`/`action`/help text.
- [function] `reasons/api.py:add_node` — The receiving endpoint: shows how `any_mode=True` drives the per-antecedent expansion at `api.py:324` and the PostgreSQL guard at `api.py:313`.
- [function] `reasons/api.py:add_justification` — The parallel endpoint at `api.py:413/457`; confirms the expansion semantics are duplicated for justifications.
- [general] `argparse-any-registration` — Verify whether `--any` uses `action="store_true"`, whether `dest` is customized, whether a `default=` is set, and whether it is attached to both `add` and `add-justification` subparsers.

## Beliefs

- `cli-any-maps-to-any-mode` — Both `cmd_add` (`cli.py:57`) and `cmd_add_justification` (`cli.py:80`) forward `any_mode=getattr(args, "any", False)` into `api.add_node` / `api.add_justification`.
- `any-mode-enables-sl-expansion` — When `any_mode=True` and an SL has more than one antecedent, the API expands it into one single-antecedent justification per premise (`api.py:324` for `add_node`, `api.py:457` for `add_justification`).
- `any-mode-rejected-by-postgres` — Passing `any_mode=True` to `add_node` or `add_justification` on a PostgreSQL backend raises `NotImplementedError("any_mode is not supported with PostgreSQL")` (`api.py:313-314`, `api.py:432-433`).
- `getattr-any-defaults-false` — `getattr(args, "any", False)` silently returns `False` when the `any` attribute is absent, so an unregistered `--any` flag would no-op rather than raise — masking a missing argparse registration.
- `premise-count-tip-gated-on-any` — The multi-premise tip in `_warn_multi_premise` fires only when `premise_count >= 3 and not any_mode` (`cli.py:35-37`), keyed off the same `args.any` value used to build justifications.
