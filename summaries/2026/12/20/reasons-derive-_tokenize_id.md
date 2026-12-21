---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Function: _tokenize_id in reasons/derive.py

# `_tokenize_id`

```python
def _tokenize_id(node_id):
    """Split a belief ID into a set of lowercase tokens."""
    return set(node_id.lower().replace(":", "-").split("-"))
```

## 1. Purpose

This is a normalization utility for fuzzy belief-ID matching. In this module, an LLM proposes new derived conclusions (`parse_proposals`), and the system must reject proposals that look like re-creations of beliefs the reason-maintenance system has already **retracted** (truth value `OUT`). `_tokenize_id` is the first half of that guard: it reduces an ID to a comparable token set so `_jaccard` can compute similarity in `find_similar_out`.

The colon handling exists specifically for **agent-namespaced IDs** (`agent-name:belief-id`, produced by import-agent — see `_detect_agents`). Replacing `:` with `-` before splitting means the agent name contributes tokens to similarity just like the local ID does.

## 2. Contract

**Preconditions** (none enforced):
- `node_id` is a `str`. Anything else (`None`, `int`, …) raises `AttributeError` at `.lower()`.
- Best results when IDs follow the convention the derive prompt enforces: kebab-case, optionally `agent:kebab-id`.

**Postconditions:**
- Returns a fresh `set` of lowercase `str` tokens.
- Tokens are maximal character runs between `-`/`:` boundaries (after lowercasing).
- Pure and deterministic: same input → same output, no shared state.

**Invariants:**
- Case-insensitive: `"API-Error"` ≡ `"api-error"`.
- `-` and `:` are interchangeable separators: `_tokenize_id("a:b") == _tokenize_id("a-b")`.
- Token *presence* only, not frequency — `set()` collapses duplicates.
- Never returns an empty set for string input: `"".split("-")` yields `[""]`, so `_tokenize_id("") == {""}`.

## 3. Parameters

| Parameter | Type | Meaning | Edge cases |
|---|---|---|---|
| `node_id` | `str` (assumed) | A belief ID | `""` → `{""}` (set containing empty string, *not* empty set); `"-a-"` / `"a--b"` → `""` appears as a token; `"foo_bar"`, `"fooBar"`, `"foo.bar"` → single glued token (underscores/camelCase/dots/spaces are **not** separators); non-string → `AttributeError` |

## 4. Return Value

A `set[str]` of lowercase tokens, freshly allocated each call (callers may mutate freely). It is never empty for string inputs — which means `_jaccard`'s `if not a or not b: return 0.0` guard is effectively unreachable when fed `_tokenize_id` output; that guard exists to prevent `ZeroDivisionError` for the general case. Callers need no special error handling.

## 5. Algorithm

A left-to-right string pipeline:

1. **`.lower()`** — normalize case (ASCII lower; no `casefold()`).
2. **`.replace(":", "-")`** — unify the agent-namespace separator with the token separator.
3. **`.split("-")`** — split into a token list (always ≥ 1 element for a `str`).
4. **`set(...)`** — deduplicate; order discarded.

Worked examples:

| Input | Token set |
|---|---|
| `"api-error-handling"` | `{"api", "error", "handling"}` |
| `"agent-bob:auth-flow-v2"` | `{"agent", "bob", "auth", "flow", "v2"}` |
| `"Agent-Bob:Auth-Flow"` | same as above (case-insensitive) |
| `"foo-foo-bar"` | `{"foo", "bar"}` (dedup) |
| `"foo_bar"` | `{"foo_bar"}` (underscore not a separator) |

Downstream effect — a proposal `api-error-handling` vs. an OUT belief `db-error-handling`: intersection `{error, handling}` (2), union `{api, db, error, handling}` (4) → Jaccard 0.5 ≥ default threshold → `validate_proposals` skips it as *"similar to retracted belief"*.

## 6. Side Effects

None. No I/O, no globals, no argument mutation, no external calls. Pure and thread-safe. O(len) time, O(tokens) space.

## 7. Error Handling

Raises nothing for valid strings. A non-string input fails with `AttributeError` (attribute lookup on `.lower`), not `TypeError`. There is **no format validation** — a malformed ID (empty segments, underscores, stray punctuation) silently produces junk tokens that degrade similarity matching rather than failing loudly. One upstream mitigation: `parse_proposals` strips backticks from IDs, so LLM markdown formatting doesn't leak into tokens.

## 8. Usage Patterns

The sole in-repo caller is `find_similar_out`, which tokenizes the proposal ID once and re-tokenizes **every OUT node's ID on every call**, keeping matches with Jaccard ≥ 0.5. `validate_proposals` then calls it once per proposal and skips any proposal with a match.

Caller obligations and things to note:

- Pass IDs in the same kebab-case convention or similarity silently degrades (an underscore-style ID will never match its hyphenated twin).
- Complexity is O(proposals × OUT-nodes × ID length) — token sets are **not** memoized across calls.
- The guard only compares against **OUT** nodes; exact duplicates of IN nodes are caught separately by the `p["id"] in nodes` check in `validate_proposals`. The design rationale: an RMS retraction cascade flips derived beliefs OUT when antecedents are retracted; a near-identical ID in a later proposal likely means the LLM is re-deriving an already-invalidated conclusion.

## 9. Dependencies

**Zero.** Pure builtins (`str` methods, `set`). It touches none of the module's imports (`random`, `re`, `subprocess`, `sys`, `collections`, `pathlib`, `.api`). Its only collaborator is the sibling `_jaccard`, also dependency-free. Fully unit-testable in isolation.

**Assumptions not enforced by the type system:**
- `node_id` is a `str`.
- IDs are kebab-case and/or colon-namespaced; other conventions degrade matching invisibly.
- IDs contain no empty segments (no leading/trailing/doubled separators).
- Token frequency is irrelevant — only presence matters.

---

## Topics to Explore

- [function] `reasons/derive.py:find_similar_out` — The only caller; shows how token sets feed Jaccard similarity and how the 0.5 threshold gates the retracted-belief guard.
- [function] `reasons/derive.py:validate_proposals` — Orchestrates all proposal checks (missing antecedents, duplicates, min-antecedent count, similar-OUT) and shows where this guard sits in the pipeline.
- [function] `reasons/derive.py:_detect_agents` — Explains why `:` matters: agent-namespaced IDs from import-agent and the special `:active` premise nodes.
- [file] `tests/test_derive.py` — Tests for derive validation, including the similar-to-retracted-belief skip behavior.
- [general] `lexical-vs-semantic-similarity` — This is cheap token Jaccard; contrast with the sentence-transformer embedding clustering used in `_build_beliefs_section` / `reasons/cluster.py` for semantic belief selection.

## Beliefs

- `tokenize-id-normalizes-colon-and-hyphen` — `:` and `-` are treated as equivalent token separators, so `agent-a:auth-flow` and `agent-a-auth-flow` produce identical token sets.
- `tokenize-id-deduplicates-tokens` — The `set()` conversion collapses repeated tokens (`"foo-foo-bar"` → `{"foo","bar"}`), so Jaccard sees presence, not frequency.
- `tokenize-id-only-splits-on-hyphen-and-colon` — Underscores, camelCase, dots, and spaces are not separators; `"api_error"` tokenizes as one token and will never match `"api-error"`.
- `agent-namespace-tokens-affect-similarity` — Because agent prefixes become ordinary tokens, `agent-a:auth-flow` vs `agent-b:auth-flow` scores 3/5 = 0.6 ≥ 0.5, so cross-agent near-duplicate proposals are also blocked.
- `validate-proposals-blocks-similar-out-ids` — Any proposal whose ID reaches ≥ 0.5 Jaccard similarity with an OUT belief is skipped with "similar to retracted belief", preventing re-derivation of retracted conclusions.
