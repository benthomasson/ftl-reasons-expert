---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: Clarify naming/documentation because both concepts are called “depth” but have different semantics.

# Clarifying the overloaded “depth”

## Current situation

The word **depth** is used for at least two different things in this codebase:

1. **Reasoning-chain depth** in `reasons/derive.py`. This is the distance of a node from base premises in the justification graph:
   - Base premises are `depth-0` (`reasons/derive.py:32`).
   - Derived conclusions are `depth-1+` (`reasons/derive.py:33`).
   - New conclusions can be built from `depth N` to `depth N+1` (`reasons/derive.py:44`).
   - `_get_depth()` explicitly says it computes “the depth of a node in the reasoning chain” (`reasons/derive.py:114-115`).

2. **A separate `depth` argument in `reasons/ask.py:435`**, shown only as:
   ```python
   depth=2)
   ```
   The observations do not include the surrounding call or definition, so we cannot confidently say whether this is recursion depth, search depth, context depth, or something else. This is the main missing piece.

Additionally, the CLI/docs use `--min-depth` and `--max-depth` (`CHANGELOG.md:40`, `CHANGELOG.md:45`) without defining what “depth” means. In `derive.py`, those filters are actually filtering on the reasoning-chain depth computed by `_get_depth()` (`reasons/derive.py:488-491`), but the names do not say that.

So the ambiguity is:

- one “depth” is a **computed graph metric** over justifications;
- another “depth” appears to be a **parameter controlling behavior in `ask`**;
- the CLI flags and stats also use “depth” without always qualifying it as **reasoning depth**.

## How reasoning depth is computed in `derive.py`

`_get_depth()` is the canonical definition (`reasons/derive.py:114`):

- If a node is not in `derived`, its depth is `0` (`reasons/derive.py:120-121`). These are premises.
- If it is derived, it takes the maximum depth of its antecedents and adds `1` (`reasons/derive.py:134`, `reasons/derive.py:138`).
- If `supporting_justification` is set and valid, it uses only that justification; otherwise it uses all justifications (`reasons/derive.py:123-129`). This is important: depth is not always the longest path in the whole graph; it is the depth of the currently selected support when one exists.
- It has a cycle guard by memoizing `0` before recursion (`reasons/derive.py:122`).

That depth is then used for:

- sorting output by depth (`reasons/derive.py:356`),
- labeling sections as `depth-{depth}` (`reasons/derive.py:367`),
- computing `max_depth` statistics (`reasons/derive.py:470`, `reasons/derive.py:500`, `reasons/derive.py:569`),
- filtering with `min_depth` and `max_depth_filter` (`reasons/derive.py:439`, `reasons/derive.py:453-454`, `reasons/derive.py:488-491`).

The `max_depth` stat is computed before filtering, then recomputed after filtering (`reasons/derive.py:466-470`, `reasons/derive.py:500`; also noted in `CHANGELOG.md:45`). That means “max depth” can mean either “max depth of the full graph” or “max depth of the filtered result”, depending on context.

## Why the naming is confusing

- `_get_depth()` is private and its docstring says “reasoning chain”, but callers and CLI flags just say `depth`.
- `min_depth` and `max_depth_filter` (`reasons/derive.py:439`, `453-454`) are not obviously “reasoning depth” filters.
- `max_depth` is both a computed statistic and part of a filter parameter name (`max_depth_filter`).
- `ask.py` has its own `depth=2` at line 435, but the observations do not show what it controls. That is a separate semantic that should not share the same unqualified name.
- The docs only mention `--min-depth` / `--max-depth` in `CHANGELOG.md:40`, not a definition of depth.
- There are 186 Python matches for `depth`, but the sample only shows `derive.py` and one `ask.py` line. A full inventory is needed before renaming broadly.

## Recommended clarification

1. **Rename the reasoning metric explicitly**
   - Rename `_get_depth()` to `_get_reasoning_depth()` or `_get_derivation_depth()`.
   - Rename `min_depth` to `min_reasoning_depth`.
   - Rename `max_depth_filter` to `max_reasoning_depth`.
   - Consider renaming the computed stat `max_depth` to `max_reasoning_depth` in prompt/stat output (`reasons/derive.py:103`, `569`).

2. **Keep CLI flags for compatibility, but document them as reasoning depth**
   - `--min-depth` / `--max-depth` can remain as user-facing flags, but their help text and docs should say “minimum/maximum reasoning-chain depth” and reference `_get_reasoning_depth()`.

3. **Clarify `ask.py` separately**
   - Inspect `reasons/ask.py` around line 435 to determine what `depth=2` means.
   - Rename it to something semantic, e.g. `search_depth`, `recursion_depth`, or `context_depth`, once its meaning is confirmed.
   - Add a docstring or comment at the definition/call site.

4. **Update the derive prompt wording**
   - At `reasons/derive.py:32-33` and `44-45`, replace bare “depth” with “reasoning depth” or “derivation depth” where appropriate.
   - Explicitly state that base premises are reasoning-depth 0 and derived beliefs are reasoning-depth 1+.

5. **Add a short glossary**
   - In `derive.py` module docstring or project docs, define:
     - **reasoning depth**: number of justification edges from base premises, using the selected supporting justification when present.
     - **ask depth**: whatever `ask.py:435` controls, once clarified.

## Topics to Explore

- [file] `reasons/ask.py` — Inspect around line 435 to determine what `depth=2` actually controls and whether it needs a distinct name.
- [function] `reasons/derive.py:_get_depth` — Review the exact depth computation, especially supporting-justification selection and cycle guard, before renaming.
- [file] `CHANGELOG.md` — Check documented `--min-depth` / `--max-depth` behavior and compatibility constraints for CLI renaming.
- [general] `depth-glossary` — Add a short glossary distinguishing reasoning depth from ask/search/recursion depth.
- [file] `reasons/derive.py` — Audit all depth-related prompt text, filters, stats, and output labels for consistent terminology.

## Beliefs

- `derive-depth-is-justification-chain-depth` — `_get_depth` returns `0` for non-derived nodes and otherwise `1 + max(antecedent depth)`, with a cycle guard.
- `derive-depth-uses-supporting-justification` — `_get_depth` uses only the selected `supporting_justification` when it is valid, otherwise it uses all justifications.
- `derive-depth-filters-use-computed-depth` — `min_depth` and `max_depth_filter` include or exclude derived nodes based on `_get_depth`.
- `max-depth-recomputed-after-filters` — `derive.py` recomputes `max_depth` after filtering at line 500 and returns it in stats at line 569.
- `ask-depth-semantics-not-evidenced` — The observations show only `reasons/ask.py:435 depth=2)`; surrounding context is missing, so its semantics are not established.
