---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: Use an AST or call-graph search to verify no hidden `retry`, `coerce`, or `safe_` dependencies are reachable from strategy code.

# Verifying No Hidden `retry` / `coerce` / `safe_` Dependencies in Strategy Code

## What this task is actually asking

"Strategy code" in this repo is the merge conflict-resolution path: `merge_networks` in `reasons/api.py` (signature at line 4210, dispatch at lines 4320–4338) plus the CLI merge handler in `reasons/cli.py` (argument declared at 4070–4071, invocation at 2356, interactive handling at 2384).

The verification goal is **reachability**, not co-location: starting from those entry points, compute the transitive closure of called functions and imported modules, and confirm nothing matching `retry`, `coerce`, or `safe_` appears in that closure. These three names are red-flag categories for merge logic — `retry` implies looping/nondeterminism, `coerce` implies silent type conversion that could corrupt merged data, and `safe_` wrappers imply swallowed errors during conflict resolution. All three would break the "same inputs → same resolution" contract that strategies like `newest` (timestamp comparison, per `tests/test_api.py:687`) depend on.

## Why grep isn't sufficient — and the observations prove it

The name searches came back nearly empty:

| Pattern | Hits in `reasons/` + `reasons_lib/` source | Only repo hits |
|---|---|---|
| `retry` | 0 | `tests/test_ask.py:226` — a test *name* |
| `coerce` | 0 | none anywhere |
| `safe_` | 0 | `tests/test_export_card.py:15` — `yaml.safe_load` (PyYAML, test code) |

That's a good prior, but the observations themselves demonstrate **both directions of text-search failure**:

1. **Behavior without the name.** `tests/test_ask.py:226` is named `test_retry_no_results_preserves_initial_beliefs` — retry behavior demonstrably exists in the `ask` feature, yet the token `retry` appears nowhere in `reasons/` source. The behavior is implemented under a different name (likely a plain `while` loop). If `ask` shares any helper with merge paths, that behavior could ride along invisibly.
2. **Names without textual appearance.** `reasons_lib/derive.py` does `from reasons.derive import *`. Every name defined in `reasons/derive.py` is importable via `reasons_lib.derive` without ever appearing textually in `reasons_lib/` source. Only import *resolution* (an AST-level operation) closes this channel.

There's also a scope false-positive worth noting: `reasons/storage.py:255` contains "strategy" ("simple strategy for small networks") — but that's a *storage* strategy comment, not merge-strategy code. Symbol-scoped AST search distinguishes these; textual search conflates them.

## What the observations establish about the strategy surface

The structure is favorable for static analysis:

- **Inputs are validated before dispatch.** `reasons/api.py:4232–4235` checks `strategy` against the closed tuple `("ours", "theirs", "newest", "interactive")` and raises on anything else.
- **Dispatch is static.** `reasons/api.py:4320–4338` is a flat `if strategy == "ours": ... elif "theirs": ... elif "newest": ... elif "interactive":` chain — no registry dicts, no `getattr`, no plugin loading visible. The branch set is closed and enumerable, which is exactly what a call graph needs.
- **One subtle reachability expansion:** `reasons/cli.py:2384` reads `if args.strategy == "interactive" or not result["resolved"]:` — meaning the CLI's interactive handling runs for *every* strategy whenever a merge comes back unresolved. The call-graph root set must therefore include the interactive handler, not just the four strategy branches. Note also that no API-level test for `strategy="interactive"` appears in the observations (`tests/test_api.py` covers ours/theirs/newest only), even though it's the CLI default per `reasons/cli.py:4071`.

## The one live concern: `reasons/derive.py`

`reasons/derive.py` imports `random`, `re`, `subprocess`, `sys`, `defaultdict`, `Path`, and the `api` module. Two immediate flags:

- **`random`** — nondeterminism. If any merge path reaches a derive function, strategy outcomes (especially `newest`) lose their determinism guarantee.
- **`subprocess`** — process spawning reachable from a merge path would be a far more serious hidden dependency than any name-match.

Crucially, **we cannot yet rule this in or out**: the observations don't include `reasons/api.py`'s or `reasons/cli.py`'s import lists, nor the body of `merge_networks`. The fact that `derive.py` isn't even listed in CLAUDE.md's project structure (which also omits the `merge`, `ask`, and `export-card` commands and their test files) means the docs can't serve as the module inventory for this audit — the doc has drifted from the code.

## What's missing to complete the verification

1. The full body of `merge_networks` (`reasons/api.py` ~4200–4350) — the callee set is the call graph's first frontier.
2. Import lists for `reasons/api.py`, `reasons/cli.py`, `reasons/storage.py` (storage is almost certainly on the merge write path).
3. The dependency manifest (`pyproject.toml`) — third-party retry machinery (`tenacity`, `backoff`, `urllib3.util.retry`) counts as a hidden retry dependency.
4. Confirmation that no `getattr` with computed strings, `eval`/`exec`, or dynamic `importlib` usage exists on the merge path (observations didn't look for these; any of them would break static analysis).

## How to finish it

**Static pass (stdlib `ast`):** parse every module in `reasons/` and `reasons_lib/`, build a symbol table (resolving `import *` against the origin module's exports — this is where the `reasons_lib/derive.py` shim gets flattened), seed the worklist with `merge_networks` plus the CLI merge handler and interactive handler, expand `ast.Call` edges to fixpoint, then intersect the closure with the three patterns over function names, aliases, and imported module names.

**Runtime cross-check:** run the strategy tests (`tests/test_api.py:644–696`, `tests/test_cli.py:549–558`) under `coverage`. The executed-line set is a sound empirical under-approximation of reachability — if `derive.py` shows zero coverage during merge tests, the `random`/`subprocess` question is answered for those paths.

**Make it continuous:** encode the result as an `import-linter` contract or CI semgrep rule (e.g., "merge paths must not import `reasons.derive`") so the invariant is enforced on every commit rather than audited once.

**Preliminary verdict:** textual evidence is clean — zero banned identifiers in package source, static dispatch, validated inputs. But the audit is incomplete until the transitive closure is built, because derive's reachability from merge is unverified and the `ask` retry behavior's implementation hasn't been inspected for shared helpers.

## Topics to Explore

- [function] `reasons/api.py:merge_networks` — Read the full body (≈4210–4350) to enumerate every callee; this is the root set for the call graph and the biggest missing piece of the audit.
- [file] `reasons/derive.py` — Highest-risk module: imports `random`, `subprocess`, and `api`; determine whether any merge path reaches it, and note that `reasons_lib/derive.py` re-exports all of it via `import *`.
- [file] `tests/test_ask.py` — The `test_retry_no_results_preserves_initial_beliefs` test (line 226) proves retry-flavored behavior exists under another name; find the implementing loop and check whether `ask` shares helpers with merge.
- [file] `reasons/cli.py` — The merge command handler around lines 2356–2399, especially the interactive fallback at 2384 that makes the interactive path reachable from every strategy.
- [general] `call-graph-tooling` — Options for automating this audit: a stdlib `ast` walker, semgrep/CodeQL reachability queries, `pyan3` for visualization, and `import-linter` contracts to enforce the invariant continuously.

## Beliefs

- `strategy-dispatch-is-static-if-elif` — Strategy selection in `reasons/api.py:4320–4338` uses only literal string equality against the four values validated at line 4232, so dispatch introduces no dynamic call edges for static analysis to miss.
- `package-source-has-no-retry-coerce-safe-identifiers` — Repo-wide search finds zero `retry`/`coerce`/`safe_` identifiers in `reasons/` or `reasons_lib/` source; the only hits are a test name (`tests/test_ask.py:226`) and `yaml.safe_load` in a test (`tests/test_export_card.py:15`).
- `ask-exhibits-retry-behavior-without-retry-name` — `tests/test_ask.py:226` exercises retry behavior even though the token `retry` appears nowhere in `reasons/` source, proving name-based search cannot establish behavioral absence.
- `derive-imports-random-subprocess-and-api` — `reasons/derive.py` imports `random`, `subprocess`, and the `api` module, so any strategy path reaching derive would gain nondeterminism and process spawning; that reachability is currently unverified.
- `cli-interactive-fallback-reachable-from-every-strategy` — `reasons/cli.py:2384` enters interactive handling whenever `not result["resolved"]` regardless of chosen strategy, so the interactive code path must be included in the strategy call-graph root set.
