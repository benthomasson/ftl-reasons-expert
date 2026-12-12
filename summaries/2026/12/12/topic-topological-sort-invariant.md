---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: Why "one node per pass" bounds the loop; useful for writing a worst-case reversed-chain regression test.

# Why "one node per pass" bounds the loop

## Short answer first: the observations do not contain this code

Before explaining the concept, a direct caveat — **none of the gathered evidence contains the phrase or the loop you're asking about:**

| Search | Pattern | Result |
|---|---|---|
| `find_exact_phrase_one_node_per_pass` | `one node per pass` | `total_count: 0` |
| `find_per_pass_comments` | `per pass` | `total_count: 0` |
| `find_reversed_chain_tests` | `reversed` | `total_count: 0` |
| `find_chain_regression_tests` | `chain` | `total_count: 0` |

The two files actually read back are:

- `reasons/derive.py` — **only lines 1–300 of 697** were returned (`lines_returned: 300`), so more than half the file (lines 301–697) was never observed.
- `tests/test_derive_budget.py` — 282 lines, fully returned, but it tests a *budget-counting* bug (`count += len(belief_ids)` inside the per-belief loop), not chain traversal.

The `derive.py` excerpt that was returned contains `_get_depth` (a recursive depth walk with a `memo` dict and an explicit `memo[node_id] = 0  # cycle guard`), `_detect_agents`, `_filter_by_topic`, `_sample_beliefs`, and the beginning of `_build_beliefs_section` — but **no iterative fixpoint loop and no "one node per pass" comment**. The loop you're describing is almost certainly in the unread half of the file, in a different file, or the phrase is a paraphrase rather than verbatim source text (which would explain the zero-match searches).

So the explanation below is the **general invariant** for this pattern. Treat it as the mental model to confirm against the real loop once you locate it — not as a description of verified code.

## The invariant, generically

A traversal or fixpoint loop with the shape:

```python
changed = True
passes = 0
while changed:
    changed = False
    passes += 1
    for node in pending:            # <-- exactly ONE node per pass
        if ready(node):
            process(node)
            pending.remove(node)
            changed = True
            break                   # one node per pass
```

has two properties the phrase is pointing at:

1. **Progress is monotone and measurable.** Each pass that does work removes exactly one node from `pending`. A pass that does nothing sets `changed = False` and terminates the loop. Therefore the number of productive passes is exactly the number of nodes processed, and there is exactly one non-productive pass at the end. In symbols: `passes ≤ |V| + 1` for a finite node set.

2. **This is a worst case, not the common case.** In the happy path (nodes already produced in topological order — parents before children) the `break` never fires, everything resolves in the first pass, and `passes = 2` (one productive, one sentinel). The bound `|V| + 1` only actually gets hit when the dependency order is *exactly inverted* relative to iteration order.

That worst case is the **reversed chain**: node `n` depends on `n-1`, which depends on `n-2`, …, which depends on `n0`, but the pending set yields them in the order `n, n-1, …, n0`. Pass 1 can only resolve `n0`. Pass 2 can only resolve `n1`. … Pass `N+1` resolves `n` and then terminates. Each pass does one unit of work because the `break` forces the loop to restart from the top after every single success.

**Why the bound matters:** it converts an otherwise unanalyzable "keep looping until stable" into a linear bound with a concrete, constructible adversarial input. Without the one-per-pass discipline (e.g. if a pass could process an arbitrary subset, or if nodes could be re-enqueued), the pass count is bounded only by the fixpoint argument `≤ |V|` *with a visited set*, or is unbounded without one. With it, you get a hard `|V| + 1` ceiling that is reached by a specific, writable fixture.

## How to use that to write the regression test

The reversed-chain test is the input that saturates the bound:

1. **Construct input in reverse topological order.** Fill the container (dict insertion order, list, pending queue — whichever the loop iterates) with `n_{k}, n_{k-1}, …, n_0` where `n_i`'s antecedents are `n_{i-1}` only. This is the only ordering that defeats any "iterate the container in order" shortcut. Note that `_get_depth` in `reasons/derive.py` already has the same flavor of hazard: recursion depth is proportional to chain length, and the `memo[node_id] = 0  # cycle guard` line is what stops it from diverging on a cyclic justification graph.

2. **Assert the pass count, not just the output.** The regression is about *how many* iterations happened. A correct one-node-per-pass loop gives `passes == N + 1`. If someone "optimizes" the loop to sweep the whole pending set unconditionally, `passes` drops to 1–2 and — critically — a naive sweep can resolve `n_i` before `n_{i-1}` has been processed in the same pass, silently producing a wrong result rather than just a slower one. So assert both `passes == N + 1` (or `== N` if the sentinel pass isn't counted) **and** the resulting truth values / depths for every node in the chain.

3. **Pick a `N` large enough that a quadratic implementation times out.** If the loop holds a lock, re-scans all justifications, or calls out to `subprocess` (and `reasons/derive.py` does import `subprocess` at module level), the reversed chain turns O(N) work into O(N²). `N` in the low thousands is usually enough to trip a CI timeout without being slow when correct.

4. **Use a deterministic seed.** The file already has the tooling: `_sample_beliefs` accepts an `rng`, `_build_beliefs_section` threads `seed` into `random.Random(seed)`, and `TestSampling::test_sample_mode_deterministic` asserts identical output for `seed=99`. A pass-count assertion is worthless if the node ordering isn't reproducible.

5. **Pair it with a forward-chain control.** Build the same N nodes in topological order and assert the same final result with far fewer passes. If the reversed and forward cases report the same pass count, the loop is sweeping rather than stepping, and the "one node per pass" invariant has been lost.

## What's missing / what to look for

To turn this into a real explanation of *this* codebase, the following were not returned and should be gathered:

- The full body of `reasons/derive.py` lines 301–697, specifically any `while` loop, `pending`/`queue` variable, `break`, or `changed` flag.
- The actual definition site of whatever the phrase "one node per pass" paraphrases — a `break` inside a `for`, a `next(iter(pending))`, a `popitem()`, or a `heapq.heappop()`.
- Whether a `visited` set exists independent of the removal-from-pending step (these are not the same guarantee).
- Any existing max-iteration guard or timeout.
- A test file other than `tests/test_derive_budget.py` — the searches for `reversed` and `chain` were scoped and returned nothing, so either the test does not exist yet (which is why you're writing it) or it lives under a name containing neither word.

## Topics to Explore

- [file] `reasons/derive.py` — Lines 301–697 were never returned; the fixpoint/pass loop and any `break` implementing one-node-per-pass must be there or in a sibling module
- [function] `reasons/derive.py:_get_depth` — The recursive analogue of the pass loop: memoized, with `memo[node_id] = 0` as an explicit cycle guard; its recursion depth is the same chain length your pass-count test is targeting
- [function] `reasons/derive.py:_build_beliefs_section` — Contains the `count` accumulator and the `remaining = max(5, max_beliefs - count)` floor that `tests/test_derive_budget.py` pins; the same "budget in, bounded work out" reasoning applies to pass counts
- [file] `tests/test_derive_budget.py` — The existing regression file; `TestCountLinearNotQuadratic` is the closest prior art for "assert the shape of the work, not just the output"
- [general] `reversed-chain-topological-ordering` — Determine which container the loop iterates and whether insertion order is the iteration order; the worst case is only reachable if you can control that ordering

## Beliefs

- `search-for-one-node-per-pass-returns-zero-matches` — Grepping for both `one node per pass` and `per pass` across the searched corpus returns `total_count: 0`, so the phrase is not present verbatim in comments or code
- `derive-py-observation-window-is-partial` — Only lines 1–300 of the 697-line `reasons/derive.py` were returned, leaving 397 lines unobserved
- `get-depth-uses-memo-as-cycle-guard` — `_get_depth` in `reasons/derive.py` sets `memo[node_id] = 0` before recursing into justifications, preventing infinite recursion on cyclic antecedent graphs
- `build-beliefs-section-assumes-budget-proportional-allocation` — `_build_beliefs_section` allocates `agent_budget = max(5, int(max_beliefs * len(agent_beliefs) / total_all))` per agent before spending the remainder on local beliefs
- `derive-budget-tests-pin-linear-count` — `tests/test_derive_budget.py::TestCountLinearNotQuadratic::test_six_beliefs_one_agent` asserts locals shown equals 15 at `max_beliefs=20`, which is only true when `count` accumulates N rather than N²
- `no-reversed-or-chain-tests-exist` — Searches for `reversed` and `chain` both return zero matches, so no worst-case reversed-chain regression test currently exists in the searched scope
