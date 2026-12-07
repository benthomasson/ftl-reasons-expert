---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Function: _over_budget in reasons/compact.py

# `_over_budget` in `reasons/compact.py`

`_over_budget` is a nested helper defined inside `compact()`. It is the **look‑ahead budget gate** that every section uses to decide whether a candidate line can still be appended without blowing the token budget. It is the single place where the "would this fit?" decision is made.

```python
def _over_budget(line):
    return _current_tokens() + estimate_tokens(line) + footer_tokens > budget
```

## 1. Purpose

`compact()` emits a token‑budgeted summary of a belief network. Sections are added in priority order (nogoods → OUT → IN). After each line, the function needs to know: *"Can I still afford this next line, while also leaving enough room for the final `Token count: …` trailer?"* `_over_budget` answers that question and nothing else.

When it returns `True`, the caller typically stops the section and emits a `... (N more X omitted)` sentinel instead of the real line. When it returns `False`, the caller commits the line with `_add_line`.

## 2. Contract

- **Preconditions**
  - Called only after `footer_tokens` has been computed and `_char_count` initialized (it reads both through closure).
  - `line` is expected to be `str`.
  - `budget` is expected to be a positive `int` (not enforced).
- **Postconditions**
  - Returns `True` if `current_tokens + estimate_tokens(line) + reserved_footer > budget`; `False` otherwise.
  - Does **not** mutate `_char_count`, `lines`, or any other state. It is a pure read of the closure.
- **Invariants**
  - `_current_tokens()` reflects the token estimate *before* the candidate is added — the caller is expected to call `_over_budget` **before** `_add_line`.
  - The comparison is strict `>`; a candidate that lands exactly on `budget` is accepted.
  - The reserved `footer_tokens` is a **constant** estimate captured once at the start; it does not track how long the actual footer will end up being.
- **Non‑obvious gaps**
  - The `... (N more … omitted)` sentinel lines and the blank `_add_line("")` separators that get added in the "over budget" branch are **not** passed through `_over_budget`. Same for the `(hidden_count nodes hidden by summaries)` line and the initial `# Belief State Summary` header. The output can therefore exceed `budget` by a small margin.

## 3. Parameters

- **`line` (`str`)** — The exact string the caller is about to `_add_line`. Length is measured via `estimate_tokens(line) = max(1, len(line) // 4)`. Edge cases:
  - Empty string `""` → `1` token (the `max(1, …)` floor).
  - Multi‑line strings count embedded `\n` as ordinary characters; callers never pass them.
  - Unicode / RTL / CJK are counted by `len()` in characters; the heuristic is deliberately naive.
- **`budget` (closure `int`)** — Overall token budget from `compact(..., budget=500)`. If `budget <= 0` (degenerate), `_over_budget` is effectively `True` for any line, including section headers.
- **`footer_tokens` (closure `int`)** — Pre‑computed as `estimate_tokens(f"Token count: ~{budget} / {budget} budget")`. This reserves space for the trailer, using `budget` as a proxy for the future `_current_tokens()` value. Because the real footer uses `_current_tokens()` rather than `budget`, `footer_tokens` is *exact* only when the summary exactly saturates the budget; otherwise it is a conservative upper bound (as long as `_current_tokens() ≤ budget`).
- **`_current_tokens()` (closure)** — Returns `max(1, _char_count // 4)`. `_char_count` is a running byte (char) counter updated by `_add_line` and initialized to the length of the header block plus newlines.

## 4. Return Value

A boolean:

- **`False`** — Room remains for the line *and* the reserved footer. The caller should call `_add_line(line)`.
- **`True`** — Committing `line` would (in the chars/4 estimate) push past `budget`. The caller must handle this by either skipping the line or, in the current code, substituting an `... (N more … omitted)` marker and `break`ing the loop.

The caller is responsible for the fallback behavior; `_over_budget` itself does not emit anything or truncate the line.

## 5. Algorithm

1. `_current_tokens()` reads `_char_count` and returns `max(1, _char_count // 4)` — a live estimate of tokens already emitted (header + committed lines, but *not* the trailer).
2. `estimate_tokens(line)` returns `max(1, len(line) // 4)` — the incremental cost of the candidate.
3. Add the reserved `footer_tokens` so the trailer is never "starved" by earlier sections.
4. Compare the sum to `budget` with strict `>`. A return of `False` therefore guarantees `_current_tokens() + line_cost + footer_tokens <= budget` at the moment of the check.

Note that the invariant is *per‑line*, not *per‑section*: after each `_add_line`, `_char_count` moves forward and subsequent `_over_budget` calls use the updated value. This yields a greedy first‑fit‑in‑order fill rather than a bin‑packing optimization.

## 6. Side Effects

**None.** No mutation, no I/O. It only reads `_char_count`, `footer_tokens`, `budget`, and `line`. `_current_tokens()` is also pure but reads mutable state owned by `compact`. Because `_over_budget` is a strict read, it is safe to call multiple times with the same arguments (idempotent).

The caller `_add_line` is where mutation happens (`nonlocal _char_count`), and the `... omitted` sentinel is added directly with `_add_line` **without** a prior `_over_budget` check — a deliberate simplification.

## 7. Error Handling

No explicit error handling. It will raise `TypeError` if `line` is not `str`-like (because `len()` / slicing would fail), or `TypeError` if `budget`/`footer_tokens` are non-numeric. The type hints on `compact` imply `budget: int`, but the nested function cannot enforce this. Negative or zero `budget` do **not** raise; they simply make the predicate return `True` almost always, and `compact` will produce header‑only or header+footer output. `_over_budget` cannot return a sentinel/`None` — the contract is strictly `bool`.

## 8. Usage Patterns

Typical call shape inside each of the three sections:

```python
if network.nogoods and not _over_budget("## Nogoods"):
    _add_line("## Nogoods")
    for ng in network.nogoods:
        line = f"- {ng.id}: {', '.join(ng.nodes)}{res}"
        if _over_budget(line):
            remaining = len(network.nogoods) - added_nogoods
            _add_line(f"  ... ({remaining} more nogoods omitted)")
            break
        _add_line(line)
        added_nogoods += 1
```

Caller obligations:
1. Always invoke `_over_budget(line)` **before** `_add_line(line)` for the same string — otherwise `_current_tokens()` will double‑count the candidate.
2. When it returns `True`, the caller must decide how to recover (skip, break, emit sentinel). The current implementation emits the `... omitted` line without a budget re‑check.
3. The section header itself is also gated by `_over_budget(...)`, but the top‑line `# Belief State Summary` header (initialized into `lines`) is **not** — it is always present.
4. Because the check is strict `>`, callers are allowed to fill to exactly `budget` without triggering the "omitted" branch.

## 9. Dependencies

- `estimate_tokens` (module‑level, same file) — chars/4 heuristic; also used by `compact` for `footer_tokens`.
- `_current_tokens` (sibling nested function inside `compact`) — returns `max(1, _char_count // 4)`.
- `footer_tokens` (closure variable in `compact`) — reserved trailer budget.
- `budget` (parameter of `compact`) — closure.
- `_char_count` (nonlocal updated by `_add_line`) — read indirectly via `_current_tokens`.
- No `Network`, `date`, or external imports are used by `_over_budget` directly; those are used by the surrounding `compact`.

### Assumptions not enforced by the type system

- `line` is a plain `str` (no `None`, no bytes).
- `budget > 0` and `footer_tokens < budget` — otherwise no content section can ever be opened.
- `_char_count` has already been initialized from the header list before `_over_budget` is first called.
- The chars/4 heuristic is assumed uniform for content, sentinels, and the trailer; newlines and non‑ASCII characters count as 1 char.
- The `... omitted` sentinels, blank separators, and the `(N nodes hidden by summaries)` line are exempt from the budget check — a small overlap past `budget` is accepted.
- `footer_tokens` is an upper bound for the real footer only if the final `_current_tokens()` stays `≤ budget` — which is the very property `_over_budget` is trying to enforce.

## Topics to Explore

- [function] `reasons/compact.py:estimate_tokens` — The chars/4 heuristic that `_over_budget` relies on; worth checking its exact floor behavior.
- [function] `reasons/compact.py:compact` — The enclosing function; every `_over_budget` call is gated by this function's section ordering and `_add_line` side effects.
- [file] `tests/test_compact.py` — Behavioral tests for budget saturation, sentinel emission, and truncation; useful to see what "fits" is actually asserted to mean.
- [file] `reasons/network.py` — The `Network` model (`nodes`, `nogoods`, node `metadata`, `dependents`) that drives line lengths fed into `_over_budget`.
- [general] `chars-per-token-heuristic` — Why chars/4 approximates BPE tokens and where it is known to break (code, CJK, emoji).

## Beliefs

- `over-budget-is-look-ahead` — `_over_budget` returns `True` only when the current char/4 estimate plus the candidate line plus the reserved footer strictly exceeds `budget`; a perfect fit (`== budget`) is accepted.
- `estimate-tokens-returns-min-1` — Both `estimate_tokens` and `_current_tokens` clamp to a minimum of 1 token, so empty lines and empty state still cost one token each.
- `footer-tokens-is-a-reservation` — `footer_tokens` is computed once using `budget` in place of the final `_current_tokens()`, so the actual trailer length can differ by a few characters from the reserved amount.
- `omitted-sentinels-not-budgeted` — The `... (N more … omitted)` lines, blank `_add_line("")` separators, and the summary‑hidden line are added without a prior `_over_budget` call, so total output may exceed `budget` slightly.
- `over-budget-has-no-side-effects` — `_over_budget` performs no mutations or I/O; it is a pure read over `_char_count`, `footer_tokens`, `budget`, and `line`.
