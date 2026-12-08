---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Topic: Explains how `max_derived` interacts with LLM prompt size and omission messages.

# How `max_derived` Interacts with LLM Prompt Size and Omission Messages

## The parameter and where it comes from

`_build_derived_section` is defined at `reasons/derive.py:351` with a default of `max_derived=300`:

```python
def _build_derived_section(nodes, derived, max_derived=300):
```

It is not called directly by users in the derive flow. Instead, `build_prompt` calls it at `reasons/derive.py:537`:

```python
derived_section = _build_derived_section(nodes, derived, max_derived=budget)
```

**Key consequence:** the `budget` argument (documented in `build_prompt` as "Maximum number of beliefs to include in the prompt") drives **both** section caps — `max_beliefs=budget` for the beliefs list and `max_derived=budget` for the derived list. There is no independent knob; a caller that sets `budget=20` truncates beliefs *and* derived conclusions to 20 items each. The default is 300 for both.

## What `max_derived` actually bounds (and what it doesn't)

The cap is **a count of entries, not a token count**. Inside `_build_derived_section`:

- The loop walks `sorted(derived, key=lambda x: -_get_depth(x, nodes, derived, memo))`, so entries are emitted **deepest-first**.
- `count` increments once per emitted entry (lines 359–370 in the returned content).
- At `reasons/derive.py:357` the guard `if count >= max_derived:` triggers truncation.

This is subtly different from the sibling module `reasons/compact.py`, which uses a real token approximation (`budget` as "Maximum token budget (chars/4 BPE approximation)", `estimate_tokens`, and footer at `reasons/compact.py:164`). `reasons/derive.py` contains **no** token estimation — prompt size is bounded only by item count times the per-item text size.

Per-item size is variable but bounded roughly like this:
- header line `#### [status] depth-N: ``id``
- claim text truncated to 150 chars (beliefs are truncated to 120 chars)
- `- Antecedents: <comma list>` — **unbounded** length
- optional `- Unless: <comma list>` — unbounded length

So a single very wide derivation can cost much more than a narrow one. With `budget=300`, the derived section alone could be tens of KB if many nodes have long antecedent lists — the cap protects against "N derived conclusions" exploding, not against per-entry size.

## Omission message semantics

When truncation happens, `reasons/derive.py:358` appends:

```python
lines.append(f"\n... ({len(derived) - count} more derived conclusions omitted)")
```

Because the branch is only entered when `count >= max_derived`, and `count` was incremented exactly once per emitted entry, `count == max_derived` at that moment. So the parenthetical value equals `len(derived) - max_derived` and the message appears **after** the last included entry, followed by `break`. The loop never emits the header for the first omitted entry — the message is a single line replacing everything else.

Edge cases worth knowing:
- **`derived` empty**: loop body never runs, `lines` stays empty, and the fallback at the end returns the literal `"(No derived conclusions yet)"` — no omission message.
- **Exactly at cap**: no omission message (loop finishes normally). Confirmed by `tests/test_derive.py:477` (`test_build_derived_section_under_cap`), which asserts `"omitted" not in section`.
- **`max_derived=0`** (possible if a caller passes `budget=0`): first iteration sees `0 >= 0`, emits `(len(derived) - 0 more derived conclusions omitted)` and breaks — a header-less section containing only an omission line. This is unlikely in practice because `budget` is user-facing and typically large.

## Ordering, truncation, and prompt value

The sort by `-_get_depth` means that when the budget forces truncation, the **highest-depth** deductions survive and the shallower ones are dropped — which matches the prompt's stated preference ("Prefer combining existing derived beliefs (deeper chains)"). The cost of this is that shallow, thematically-related conclusions get silently cut. The omission message deliberately does not describe *which* were dropped, only how many.

## Tests pinning this behavior

- `tests/test_derive.py:460` (`test_build_derived_section_cap`) — constructs 10 derived nodes, calls `_build_derived_section(..., max_derived=3)`, and asserts `section.count("####") == 3` **and** `"7 more derived conclusions omitted" in section`. This confirms both the entry cap and the exact wording of the omission line.
- `tests/test_derive.py:477` (`test_build_derived_section_under_cap`) — 3 derived, `max_derived=10`, asserts no `"omitted"`.
- `tests/test_derive.py` around `test_build_prompt_with_budget` (`simple_network`, `budget=2` vs `budget=100`) only checks relative prompt length, not the derived-section cap specifically.

## What the observations do *not* show

- There is no test exercising the interaction of `max_derived` with the *beliefs* section under the shared `budget` — i.e. no test that asserts total prompt size is bounded by roughly `2 * budget` entries. `tests/test_derive_budget.py` only tests `_build_beliefs_section`.
- There is no token-level assertion for the derived section, so "prompt size" here means entry count and character volume from the 150-char text + antecedent lists, not a metered budget.
- `stats` returned by `build_prompt` records `stats["budget"]` but does **not** separately surface `max_derived`, so downstream tooling cannot tell how many derived entries were omitted without parsing the section text.

## Topics to Explore

- [file] `reasons/compact.py` — Opposite strategy: token-budgeted omission messages (`... (N more IN nodes omitted)`, footer `Token count: ~X / Y budget`) show what derive.py *could* do if it moved from count-based to token-based caps.
- [function] `reasons/derive.py:build_prompt` — Where `budget` fans out into both `max_beliefs` and `max_derived`; the single point to change if you want independent knobs.
- [function] `reasons/derive.py:_build_beliefs_section` — The parallel budget logic, including agent-proportional allocation and the `max(5, ...)` floor, which has different guarantees than the derived cap.
- [file] `tests/test_derive_budget.py` — Shows the class of bug the derive budget code has already had (N² vs N count), relevant if you add a similar cap for derived entries.
- [general] `count-budget-vs-token-budget` — There are two coexisting budgeting philosophies in this codebase; understanding which commands use which matters for LLM cost predictability.

## Beliefs

- `max-derived-shares-budget-with-beliefs` — `build_prompt` passes the same `budget` value to `_build_beliefs_section(max_beliefs=budget)` and `_build_derived_section(max_derived=budget)` at `reasons/derive.py:537`.
- `derive-budget-is-count-based-not-token-based` — `_build_derived_section` and the rest of `reasons/derive.py` use no token estimation; `budget` caps entry counts, unlike `reasons/compact.py`.
- `derived-section-sorts-by-depth-descending` — Entries are emitted in `-_get_depth` order, so truncation drops shallow conclusions first.
- `omission-message-equals-remaining-count` — The literal "(N more derived conclusions omitted)" string uses `len(derived) - count`, which equals `len(derived) - max_derived` at the break point.
- `empty-derived-returns-placeholder` — When `derived` is empty, `_build_derived_section` returns the literal `"(No derived conclusions yet)"` with no omission line.
- `derived-entry-size-grows-with-antecedent-count` — Each entry appends a comma-joined antecedents list (and optional unless list) with no per-list length cap, so a single wide derivation can far exceed the 150-char text budget.
