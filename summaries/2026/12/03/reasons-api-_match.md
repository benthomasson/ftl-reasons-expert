---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Function: _match in reasons/api.py

## `_match` (nested in `reasons/api.py:lookup`)

### Purpose

`_match` is a local closure defined inside `lookup()`. It is the "exact AND" predicate used to find nodes that match **all** of a set of query terms against a pre-built, in-memory search corpus. It exists primarily so the same matching logic can be reused during **progressive relaxation**: when the strict all-terms query returns nothing, `lookup` calls `_match` again on progressively smaller combinations of terms until at least one match is found (up to a 50-query budget).

### Contract

- **Precondition (unenforced):** `blocks` (captured by closure) is a list of `(node, block_text)` tuples already built earlier in `lookup()`. Each `block_text` is a whitespace-joined, **lowercased** string composed of the node's ID, text, source, source_hash, date, every justification antecedent, and every dependent ID.
- **Precondition (unenforced):** every element of `terms` is a **lowercase string**. `t in block` is a case-sensitive substring test, so a term with uppercase letters would silently fail to match.
- **Postcondition:** returns a list of `Node` objects (not IDs, not tuples) whose block text contains every supplied term as a substring. Because each node appears exactly once in `blocks`, no deduplication is needed.
- **Invariant:** result order is preserved from `blocks`, which is iterated in `sorted(net.nodes.items())` order — i.e., result order is lexicographic by node ID.

### Parameters

- `terms: list[str]` — substring needles, already lowercased and (typically) already stripped of stop words by the caller. Each is tested with `in`, so `"net"` would match `"network"`, `"networking"`, and `"net-neutral"`. A term can be any substring, not a whole word.
- **Edge case — empty list:** `all([])` evaluates to `True`, so `_match([])` returns **every** node in `blocks`. The caller guards against this in the main path (`if not query_terms: query_terms = [...]`), but there is no guard inside `_match` itself.
- **Edge case — non-string term:** `t in block` raises `TypeError`, not caught.

### Return Value

A plain `list[Node]` (the `node` half of each tuple). The caller immediately reads `.id`, `.truth_value`, `.text`, `.source`, `.source_hash`, `.date`, and `.justifications` from returned nodes, and uses `.id` for `format == "names-only"`. The function never returns early and never returns `None`; "no matches" is represented as `[]`.

### Algorithm

1. Iterate `blocks` in its stored (ID-sorted) order.
2. For each `(node, block)`, evaluate `all(t in block for t in terms)` — a short-circuiting conjunction of substring checks.
3. Emit `node` for every tuple that passes.
4. Return the collected list.

The comprehension is lazily short-circuited by `all(...)`: as soon as one term misses, the remaining terms are not checked.

### Side Effects

None. Pure filter over an already-materialized list — no DB access, no logging, no mutation of `node` or `block`, no captured-state writes. `blocks` is only read.

### Error Handling

No `try/except`, no return-value-based error signaling. The only possible exceptions are `TypeError` if `terms` or a block element is not a string, and those are not expected from the caller. It is a "happy path only" predicate.

### Usage Patterns

Two call sites, both inside `lookup()`:

1. **Exact match:** `matches = _match(query_terms)` — the strict all-terms search over the in-memory corpus.
2. **Relaxation loop:** inside a `for n in range(...)` / `for combo in combinations(query_terms, n)` block, `matches = _match(list(combo))` retries with subsets of size `n` (down to `max(1, len(query_terms)//2)`). The same `budget = _MAX_RELAXATION = 50` throttle counts relaxation attempts; when `matches` is non-empty or budget is exhausted, it breaks.

Caller obligations:
- Build and pass a lowercased `blocks` list before defining `_match` (it reads the enclosing `blocks` name at call time, not definition time — so it must not be rebound between definition and call).
- Guarantee `terms` is lowercase if ordinary case-insensitive matching is intended.
- Not depend on `_match` for word-boundary or ranking behavior — that is the FTS path in `_fts_search`; `_match` is the substring fallback/relaxation path.

### Dependencies

- Only Python builtins: list-comprehension scoping, `all`, and the `in` operator.
- Implicit dependency on the `blocks` local variable built a few lines above in `lookup()` (and hence on `net.nodes`, `_is_visible`, justification `antecedents`, and `dependents` — but only through the pre-built blocks).
- No imports, no module-level symbols.

### Assumptions Not Enforced by Types

- **Lowercasing is a convention, not a type constraint.** Both the needles and haystack must be lowercase or matching silently fails.
- **`terms` is non-empty.** Otherwise `_match` returns the whole corpus.
- **Terms are substrings, not tokens.** There is no boundary check, so `"in"` will match inside `"running"`, `"single"`, etc.
- **`blocks` is stable.** The closure captures the name `blocks` by reference; a caller rebinding `blocks` between definition and call would change behavior.

## Topics to Explore

- [function] `reasons/api.py:lookup` — The full search pipeline: block construction, stop-word filtering, `_match`, relaxation, formatting, and result truncation.
- [file] `reasons/api.py` — The `search` function immediately below `lookup` shows the FTS5-based alternative path (ranking, `_or_search`, regex, tag/namespace filters).
- [general] `progressive-relaxation-strategy` — Both `lookup` and `_fts_search` implement the same "drop terms and retry via `combinations`" idea; comparing them reveals the shared design and the 50-query budget throttle.
- [function] `reasons/api.py:_is_visible` — Governs which nodes enter `blocks` in the first place; access-tag filtering happens before `_match`.
- [file] `tests/test_api.py` — Confirms expected `lookup`-related behavior (matches, formats, pagination) and can validate edge cases like empty-term behavior.

## Beliefs

- `lookup-match-is-substring-and` — `_match` returns a node only if every term in `terms` appears as a (case-sensitive) substring of that node's pre-built block text.
- `lookup-match-returns-node-objects` — `_match` returns a `list[Node]`, not IDs, blocks, or dicts; callers depend on `.id`, `.truth_value`, `.text`, etc.
- `lookup-match-empty-terms-matches-all` — Because `all([]) == True`, calling `_match` with an empty `terms` list returns every node in `blocks`.
- `lookup-match-relies-on-lowercased-blocks` — Correctness requires the caller to have lowercased both `blocks` text and each needle; the type system does not enforce this.
- `lookup-match-preserves-blocks-order` — Results appear in the pre-built `blocks` order (lexicographic by node ID), since the comprehension preserves iteration order.
