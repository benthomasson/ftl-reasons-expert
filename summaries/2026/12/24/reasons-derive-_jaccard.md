---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Function: _jaccard in reasons/derive.py

# `_jaccard`

## 1. Purpose

`_jaccard` computes the Jaccard similarity coefficient between two sets: `|A ∩ B| / |A ∪ B|`. It's a private helper (underscore prefix) with exactly one consumer in this module: `find_similar_out()`, which tokenizes belief IDs into token sets and uses this function to measure how similar a *proposed* belief ID is to an existing *retracted* (OUT) belief.

Its role in the derive pipeline is a safety guard: when the LLM proposes a new derived conclusion, `validate_proposals()` rejects any proposal whose ID is ≥ 50% similar (by token overlap) to a belief that has already been retracted. This prevents the system from re-deriving conclusions that were previously invalidated by retraction cascades — a form of reasoning loop where the LLM sees an OUT belief listed in the prompt (`_build_derived_section` includes OUT derived conclusions with their status) and re-proposes it under a near-identical ID.

## 2. Contract

- **Preconditions**: Both arguments must be set-like objects supporting `&` (intersection), `|` (union), `len()`, and truthiness — i.e., `set` or `frozenset`. Lists, strings, and dicts raise `TypeError` because they don't implement `&`/`|` between operands of those types.
- **Postconditions**: Returns a `float` in `[0.0, 1.0]`. The result is symmetric: `_jaccard(a, b) == _jaccard(b, a)`.
- **Invariants**: The empty-set guard guarantees the denominator `len(a | b)` is always ≥ 1, so a `ZeroDivisionError` is unreachable. When either input is empty, the function returns `0.0` — a convention that treats "empty input" as "no similarity" (mathematically, Jaccard of two empty sets is 0/0, undefined; the function pins it to 0.0).

## 3. Parameters

- **`a`** — first set. In practice, the output of `_tokenize_id(proposal_id)`: `set(node_id.lower().replace(":", "-").split("-"))`, i.e., a set of lowercase tokens from a kebab-case (possibly agent-namespaced) belief ID. Token *multiplicity* is irrelevant because inputs are sets.
- **`b`** — second set, same provenance: `_tokenize_id(nid)` for an existing node ID.

Edge cases:
- Either set empty → early return `0.0` (covers both the one-empty and both-empty cases).
- Identical sets → `1.0`.
- Disjoint non-empty sets → `0.0` via the division path (`len(a & b) == 0`), not the guard.

## 4. Return Value

Always a `float` in `[0.0, 1.0]`:
- `0.0` — either input is empty, or the sets share no elements.
- `1.0` — the sets are identical.
- Intermediate values — proportional overlap.

The caller (`find_similar_out`) compares the result against a threshold with `sim >= threshold` (default `0.5`), so a `0.0` return never triggers a match at any positive threshold. Callers must not interpret `0.0` as "error" — it conflates empty input with genuine disjointness.

## 5. Algorithm

1. **Empty guard**: `if not a or not b` — set falsiness means emptiness. If either is empty, return `0.0` immediately. This is also the division-by-zero guard.
2. **Intersection**: `a & b` — Python iterates the smaller set and probes the larger, ~O(min(|a|, |b|)) average.
3. **Union**: `a | b` — ~O(|a| + |b|) average.
4. **Ratio**: `len(a & b) / len(a | b)` — true division, so the result is a float even when the operands are ints.

Worked example from the actual pipeline:
```
_tokenize_id("payment-timeout-bug")  → {"payment", "timeout", "bug"}
_tokenize_id("payment-timeout")       → {"payment", "timeout"}
_jaccard(...)                         → |{payment,timeout}| / |{payment,timeout,bug}| = 2/3 ≈ 0.667
```
0.667 ≥ 0.5, so `find_similar_out` would flag this pair (if the second were an OUT belief) and `validate_proposals` would skip the proposal as "similar to retracted belief".

Note: both intersection and union are computed independently; a micro-optimization would derive union size as `len(a) + len(b) - len(a & b)` to skip one set construction, but at this scale (IDs yield <10 tokens) that's irrelevant.

## 6. Side Effects

None. Pure function: no mutation of inputs, no I/O, no module/global state, no external calls. It allocates two transient sets (`a & b`, `a | b`) that are immediately garbage. Thread-safe and safe to call in any context.

## 7. Error Handling

No exceptions are raised intentionally and there is no try/except — this is fail-fast code.

- **`TypeError`** — raised (and propagated uncaught) if either argument doesn't support `&`/`|`/`len`/truthiness (e.g., `list`, `str`, `dict`, or a generator). This is the main unenforced type assumption: the docstring says "two sets" but nothing checks it.
- **`ZeroDivisionError`** — impossible by construction thanks to the empty guard.
- No error values are returned; errors only come back as `0.0` similarity, which callers must already treat as "no match".

## 8. Usage Patterns

There is exactly one call site, inside `find_similar_out`:

```python
p_tokens = _tokenize_id(proposal_id)
...
sim = _jaccard(p_tokens, _tokenize_id(nid))
if sim >= threshold:
    matches.append((nid, sim))
```

Call chain: `validate_proposals(proposals, nodes)` → `find_similar_out(p["id"], nodes)` (with the **default** threshold of 0.5 — the caller doesn't override it) → `_jaccard`. Note the ordering in `validate_proposals`: missing-antecedent checks and the exact `p["id"] in nodes` check run *before* the similarity check, so exact duplicates of OUT beliefs are reported as "already exists", and the Jaccard check only catches *near*-matches.

Caller obligations:
- Pass sets, not other iterables (typically pre-tokenized via `_tokenize_id`).
- Own the threshold semantics; `_jaccard` has no opinion about what counts as "similar".
- Interpret `0.0` as "no similarity", including for degenerate/empty inputs.

Since it's underscore-prefixed, external code should not import it; it's an implementation detail of the similarity trio `_tokenize_id` → `_jaccard` → `find_similar_out`.

## 9. Dependencies

**None.** Pure Python builtins only — no imports, no `reasons.` package dependencies, no I/O. This makes it trivially testable and portable. Its only *conceptual* coupling is that its inputs are expected to be products of `_tokenize_id`, whose lowercasing and hyphen/colon splitting define what "similar" actually means downstream (similarity is case-insensitive at the ID level because tokenization lowercases; agent-namespace prefixes like `agent-name:` contribute tokens to both sides of the comparison).

## Topics to Explore

- [function] `reasons/derive.py:find_similar_out` — The sole consumer of `_jaccard`; shows how the threshold (default 0.5) and OUT-node filtering turn raw similarity into a validation decision.
- [function] `reasons/derive.py:_tokenize_id` — Defines the token vocabulary `_jaccard` operates on; understand how agent prefixes and hyphen splitting shape similarity scores.
- [function] `reasons/derive.py:validate_proposals` — The full validation pipeline that uses this similarity guard to reject re-derivations of retracted beliefs, alongside other rejection reasons.
- [file] `reasons/cluster.py` — Contrast: belief selection uses *semantic* (embedding-based) similarity there, while the retraction guard uses *lexical* (Jaccard) similarity here.
- [general] `truth-maintenance-retraction` — Why OUT beliefs exist at all: how RMS retraction cascades invalidate derived conclusions, which this guard prevents from being silently re-introduced.

## Beliefs

- `jaccard-prevents-zero-division` — The `if not a or not b` guard guarantees `len(a | b) ≥ 1`, making ZeroDivisionError unreachable even when both inputs are empty sets.
- `jaccard-assumes-set-inputs` — Both arguments must support `&`, `|`, `len`, and truthiness; passing lists, strings, or dicts raises an uncaught TypeError, an assumption the type system and docstring don't enforce.
- `jaccard-powers-retraction-guard` — `validate_proposals` skips any proposal whose tokenized ID has Jaccard similarity ≥ 0.5 (via `find_similar_out` with its default threshold) to a retracted OUT belief, preventing re-derivation of invalidated conclusions.
- `jaccard-has-no-side-effects` — The function is pure: no input mutation, no I/O, no imports, and no state changes; it allocates only two transient sets.
- `jaccard-ignores-token-multiplicity` — Because inputs are sets, repeated tokens within a belief ID have no effect on similarity; only distinct-token overlap between the two IDs counts.
