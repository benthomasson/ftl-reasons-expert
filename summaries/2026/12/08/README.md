---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# File: README.md

# README.md — Project Contract and User Manual for `reasons`

## 1. Purpose

`README.md` is the **public specification** of the `reasons` project. It is not documentation *of* the code; it is the contract the code must satisfy. Three distinct audiences are served:

- **New users** — the `Core Ideas` section teaches the Truth Maintenance System (TMS) vocabulary (node, justification, nogood, outlist) before any command is shown.
- **Operators** — the `Usage` walkthrough and `Commands` table are the authoritative reference for CLI behaviour, flags and output conventions.
- **Contributors** — `Tests` and `References` give the test invocation and the academic citation (Doyle 1979) that defines correctness.

A maintainer's rule of thumb: **if you change CLI behaviour, this file must change in the same commit**, because the README is the only place where flags like `--batch-size`, `--upgrade-hashes`, or `--visible-to` are documented. Note that the documented surface is a *subset* of the repository: `reasons/mcp_server.py`, `reasons/mcp_client.py`, `reasons/ask.py`, `reasons/pg.py`, `reasons/pubsub.py` and `reasons/network.py` exist in the tree but receive no mention here (see §4).

---

## 2. Key Components

The file is prose, so "components" are its sections and the behavioural claims each one pins down.

### 2.1 `Core Ideas` — the semantic model

This section defines the vocabulary the rest of the file assumes:

| Term | Contract stated |
|---|---|
| **Node** | A belief with truth value `IN` (believed) / `OUT` (retracted); either a *premise* (IN by default) or *derived* (IN because of justifications). |
| **Justification (SL)** | Valid when **all** antecedents are IN — AND semantics *within* a justification. |
| **Multiple justifications** | A node is IN if **any** justification is valid — OR semantics *across* justifications. |
| **Retraction cascade** | When a node goes OUT, dependents whose justifications become invalid go OUT too. |
| **Restoration** | When a retracted node returns IN, dependents are recomputed automatically — explicitly "without rederivation". |
| **Nogood** | A set of nodes that cannot all be IN simultaneously. |
| **Dependency-directed backtracking** | On nogood detection, trace backwards through the justification graph and retract the responsible **premise** "with minimal disruption — not an arbitrary node." |
| **Outlist** | A justification is valid when all inlist nodes are IN **and** all outlist nodes are OUT — the non-monotonic operator ("believe X unless Y"). |
| **Dialectical argumentation** | Outlist semantics are the substrate for `challenge`/`defend`. |

The CP (conditional proof) justification type appears **only** in the `Commands` table (`--cp a,b`), not in `Core Ideas` — an inconsistency a maintainer should be aware of.

### 2.2 `Install` — distribution identity

Three install paths, all resolving to the same distributed name:

```bash
pip install ftl-reasons
uv tool install ftl-reasons
uvx ftl-reasons <command>
```

**The PyPI/distribution name is `ftl-reasons`; the executable and import package are `reasons`.** Any packaging change in `pyproject.toml` must preserve both names or this section breaks.

### 2.3 `Usage` — executable narrative

The walkthrough is a single continuous scenario that deliberately exercises each mechanism in order, printing the *actual* expected output (`[+]`/`[-]` prefixes, `4/4 IN` tallies, `Retracted: a, b, c` lines). It functions as a **readable integration test**:

1. `init` → premises (`source-uses-langgraph`, `graph-has-cycles`)
2. `--sl` derived nodes and `--label` annotation
3. `status` showing `[+]`/`[-]` and counts
4. `retract` demonstrating the cascade, then `status` showing `1/4 IN`
5. `assert` demonstrating restoration
6. `nogood topology-is-static graph-is-dynamic` → `Retracted: graph-is-dynamic` (backtracking chose the non-premise, non-chain node)
7. `explain`, `show`, `log`, `export`
8. `import-beliefs` with auto-detected `nogoods.md`
9. `search`, `list` filters, `export-markdown`, `check-stale`, `compact`
10. `--unless` default reasoning (`strong-field` asserted → `default-approx` OUT → retracted → restored)
11. `hash-sources`, `trace`, `challenge`/`defend`, `list --challenged`

### 2.4 `Commands` — the flag-level API surface

The table is the densest part of the file. Behaviours worth flagging to a maintainer:

- **`add`** overloads three modes: bare = premise; `--sl a,b` = SL; `--sl a --unless y` = outlist; `--cp a,b` = CP.
- **`search`** — case-insensitive over text *or* ID; **OUT nodes are excluded by default**; `--show-out` opts in; **stderr reports how many matched** (so stdout stays scriptable).
- **`lookup`** — a stricter sibling of `search`: nodes whose ID the query *names* (the ID itself, or a run of its hyphen- or colon-separated parts) are ranked first; OUT-node handling matches `search`.
- **`embed` / `similar`** — embedding lifecycle flags (`--url`, `--model`, `--force`, `--check`, `--status`, `--visible-to`) and query options (`--top N`, `--show-out`, `--format`, `--embed-missing`, `--query-prefix`).
- **`check-stale`** — the single longest cell in the table; it encodes the entire staleness policy: a pinned node is stale **only** when the pinned lines' text changed; matching text found at other lines is reported as **MOVED**; legacy pins (pre-line-hash) fall back to whole-file comparison; `--git` resolves against the pinned commit; `--upgrade-hashes` upgrades from an unchanged file; binary/non-UTF-8 files are always checked whole.
- **`check-quotes`** — validates quotation marks in belief text against source files; **exits 1** on a missing quote; `--strict` and `--format json` for CI.
- **`pin-lines ID START END`** — refused past the end of the file, and stores a hash of the pinned text.
- **`compact`** — `--budget N` (token-budgeted context injection), `--no-truncate`.

Minor doc bug to fix: the `check-quotes` row lists the curly double-quote glyph twice — `` `«…»`, `”…”`, `”…”` `` — presumably one of them was meant to be a different quote family (e.g. `“…”`).

### 2.5 `Semantic search` — the most carefully-worded section

This section is unusual in a README: it documents **failure modes and safety checks**, not just usage.

- Endpoint contract: `POST {url}/v1/embeddings`, any OpenAI-compatible server; **no extra dependency**.
- Configuration via env: `REASONS_EMBED_URL`, `REASONS_EMBED_MODEL`.
- **Batch-safety protocol**: some llama.cpp builds returned altered vectors for multi-input and concurrent requests. Therefore `embed` sends **one text per request, in sequence, by default**. A larger `--batch-size` first verifies that batch and singleton vectors agree, and **stops if they do not**. `--check` runs that verification alone.
- **Normalisation**: vectors are L2-normalised **before storage**.
- **Dimension invariant**: a model returning a different dimension under the same name is an **error in both `embed` and `similar`**; the remedy is to embed under a new `--model` name.
- **Privacy**: embedding sends node text off-machine; OUT and access-tagged nodes are included by default. `--status IN` and `--visible-to TAG,TAG` limit the payload when the endpoint is not local. (Note `--visible-to` also appears on `check-quotes`, implying a shared access-tag concept.)
- **Storage**: per node *and* per model, alongside the hash of the source text. Stale/missing vectors are *reported* but only ranked after `reasons embed` (or `--embed-missing`). **SQLite only.**
- **Epistemic guardrail**: a cosine score "is a hint for a reader" and is "no ground to merge, retract or justify a belief." This is an explicit constraint on how downstream consumers may use `similar` output.

### 2.6 `Tests` and `References`

`uv run --extra test pytest tests/ -v` — tests live behind an optional extra named `test`. The stated count, **2,149 tests**, enumerates the covered mechanisms (propagation, cascades, restoration, diamond dependencies, nogoods, backtracking, outlist, challenge/defend, explain traces, SQLite round-trips, import/export, stale/quote checking, compact, search, list). That enumeration is effectively a checklist for "don't land a change that drops coverage of X."

`References` cites Doyle, J. (1979). *A Truth Maintenance System*. Artificial Intelligence, 12(3), 231–272 — the source of the node/justification/nogood model, and the reason terminology in the codebase is `inlist`/`outlist`/`nogood` rather than more modern phrasing.

---

## 3. Patterns

- **Vocabulary-before-interface**: `Core Ideas` establishes terms before the first command, so the `Usage` examples read as semantics rather than syntax.
- **Narrative-as-integration-test**: the `Usage` block is one coherent scenario with realistic domain content (LangGraph, physics beliefs), each step producing the exact console output a user should see. It is the cheapest end-to-end regression to run by eye.
- **Progressive disclosure**: one-liner install → worked example → dense reference table → deep dive on a single subsystem (`Semantic search`).
- **Documenting the *why* behind a default**: the single-request embedding default is justified by an observed failure, not asserted as taste. This is the pattern to copy when adding new safety defaults.
- **Explicit limitation statements**: "SQLite only", "no ground to merge, retract or justify", "MOVED", "OUT nodes are left out unless `--show-out`" — negative/edge behaviour is stated as prominently as positive behaviour.
- **Naming asymmetry documented, not hidden**: the `ftl-reasons` (distribution) vs `reasons` (executable/import) split is stated plainly rather than papered over.

---

## 4. Dependencies

**Imports:** None — this is Markdown. Its "dependencies" are the implementation modules whose behaviour it promises:

| README section | Backing module(s) in the tree |
|---|---|
| Core Ideas, `retract`/`assert`/`propagate`/`log` | `reasons/storage.py`, `reasons/derive.py` |
| `nogood`, dependency-directed backtracking | `reasons/contradictions.py` |
| `explain`, `trace` | `reasons/derive.py`, `reasons/network.py` |
| `challenge` / `defend` | `reasons/propose_update.py`, `reasons/review*.py` |
| `import-beliefs`, `export`, `export-markdown` | `reasons/import_beliefs.py`, `reasons/export_markdown.py` |
| `check-stale`, `pin-lines`, `hash-sources` | `reasons/check_stale.py`, `reasons/metadata.py` |
| `check-quotes` | `reasons/check_quotes.py` (present in `reasons/`, **absent from `reasons_lib/`**) |
| `embed`, `similar` | `reasons/embeddings.py` |
| `compact` | `reasons/compact.py` |
| `search`, `lookup`, `list` | `reasons/storage.py`, `reasons/cli.py` |
| `init`, top-level dispatch | `reasons/cli.py`, `reasons_lib/cli.py`, `pyproject.toml` (entry point) |

**Imported by / consumed by:** end users, `pyproject.toml` (`readme = "README.md"` for package metadata, typically), `CLAUDE.md`, `CONTRIBUTING.md`, and the GitHub workflow under `.github/workflows/`.

**Notable gap:** the tree contains `reasons/pg.py`, `reasons/mcp_server.py`, `reasons/mcp_client.py`, `reasons/ask.py`, and `reasons/pubsub.py`, with matching tests (`test_pg.py`, `test_mcp_server.py`, `test_ask_mcp.py`, `test_pubsub.py`). The README's "SQLite only" line and its silence on MCP/Postgres imply either those are experimental, or the README is behind the code. A maintainer should confirm which. The `reasons/` vs `reasons_lib/` mirror is also asymmetric — `check_quotes.py`, `merkle.py`, `repair_premises.py`, `review_justifications.py`, and `review_premises.py` exist only under `reasons/`.

---

## 5. Flow

The README describes a **stateful CLI lifecycle** around a single SQLite file (`reasons.db`), created by `reasons init`:

1. **Ingest** — `add` (premise), `add --sl/--unless/--cp` (derived), `import-beliefs` (bulk + auto-detected `nogoods.md`).
2. **Evaluate** — the system computes IN/OUT from justifications; `propagate` forces full recomputation; `status` / `list` / `search` / `lookup` / `similar` read the result.
3. **Mutate** — `retract` / `assert` toggle a node and cascade; `nogood` triggers dependency-directed backtracking to a responsible premise; `challenge` / `defend` implement the dialectical layer.
4. **Explain** — `explain` walks justification chains upward; `trace` walks downward to the premise set a conclusion rests on; `show` prints a node's justifications and dependents; `log` replays the propagation audit trail.
5. **Validate** — `check-stale` (source drift), `check-quotes` (quotations exist in sources), `hash-sources` / `pin-lines` (maintain the hashes those checks depend on).
6. **Project** — `compact` (token-budgeted digest for context injection), `export` (JSON), `export-markdown` (beliefs.md-compatible, round-trips with `import-beliefs`), `embed` (vector sidecar).

The data transformation central to everything is **justification validity → node truth value → dependent re-evaluation**, repeated until a fixpoint within one command; `log` exposes each step of that fixpoint iteration.

---

## 6. Invariants

Rules the implementation must never violate without a README change:

1. **Justification semantics**: SL valid iff *all* inlist antecedents IN; a node is IN iff *any* of its justifications is valid. Outlist nodes must all be OUT.
2. **Cascade completeness**: `retract` retracts *every* dependent whose justifications become invalid, and `assert` restores them — restoration must not require rederivation.
3. **Backtracking target**: a nogood must be resolved by retracting a **premise**, chosen for minimal disruption — never an arbitrary node.
4. **Idempotent bootstrap**: `init` creates `reasons.db`; no command may require a pre-existing database beyond that.
5. **Search visibility**: OUT nodes are hidden from `search`/`lookup` unless `--show-out`; the match count that was suppressed goes to **stderr**, not stdout.
6. **Embedding storage**: vectors are L2-normalised *before* storage and stored per (node, model) with the hash of the text they were computed from.
7. **Embedding identity**: a dimension change under an unchanged `--model` name is a hard error in both `embed` and `similar`.
8. **Embedding batching**: default is one text per request in sequence; a batch is only used after verifying batch output equals singleton output.
9. **Line pinning**: `pin-lines` refuses a range past the end of the file and stores a hash of the pinned lines' text.
10. **Staleness**: a pinned node is stale only if the pinned lines' text changed; identical text at a different location is **MOVED**, not stale; binary/non-UTF-8 sources are always compared whole.
11. **Quote validation**: `check-quotes` exits **1** when a quotation is absent from its source — the CI contract.
12. **Round-tripping**: `export-markdown` output must be consumable by `import-beliefs` (the two are documented as one pair).
13. **SQLite-only embeddings**: `embed`/`similar` must not be advertised on other backends.
14. **Epistemic ceiling**: similarity scores may not be used to merge, retract, or justify beliefs — justification requires a reader or the justification/nogood network.

---

## 7. Error Handling

Because this is a README, "error handling" means **the error behaviour it promises**:

- **Non-zero exit**: `check-quotes` "exits 1 on a missing one" — the only explicitly documented exit code; everything else is expected to succeed or print a diagnostic.
- **Refusal with a message**: `pin-lines` is "refused past the file's end" — validation happens before mutation.
- **Refuse rather than corrupt**: `embed` with a larger `--batch-size` "stops if not" when the batch/singleton equivalence check fails. This is a *fail-fast* design: silently storing subtly wrong vectors is judged worse than aborting.
- **Hard error on model drift**: a changed embedding dimension under the same model name "is an error in both `embed` and `similar`" — it is not silently truncated or padded, and `similar` refuses to rank against incompatible vectors.
- **Deferred, reported rather than fatal**: `similar` "reports nodes whose vector is missing or stale and ranks them only after `reasons embed`" — stale embeddings are a warning path, not a crash.
- **Suppressed-count reporting**: `search` writes the hidden-OUT match count to stderr so piping stdout is safe while information is not lost.
- **Diagnostic, not silent, drift**: `check-stale` distinguishes **STALE** from **MOVED** in its output (`5 fresh, 14 STALE (of 19 checked)`), including the legacy-pin fallback rule, so an operator can tell *content changed* from *content relocated*.

---

## Topics to Explore

- [file] `reasons/cli.py` — The argparse/dispatch layer that must implement every row of the `Commands` table; verify that flags like `--upgrade-hashes`, `--query-prefix`, and `--embed-missing` actually exist.
- [file] `reasons/embeddings.py` — Source of the batch-equivalence check, L2 normalisation, dimension-change error, and the text-hash staleness rule described in `Semantic search`.
- [file] `reasons/check_stale.py` — Implements the most intricate documented policy: pin hashes, MOVED vs STALE, `--git` commit resolution, binary-file fallback.
- [diff] `reasons/` vs `reasons_lib/` — Confirm the role of the duplicated package tree and why `check_quotes.py`, `merkle.py`, and the `review_*`/`repair_premises` modules exist only under `reasons/`.
- [general] `undocumented-surfaces` — `mcp_server.py`, `ask.py`, `pg.py`, and `pubsub.py` have tests but no README coverage; determine whether the README or the code is behind.

## Beliefs

- `readme-defines-node-truth-values-as-in-or-out` — The README specifies exactly two node truth values, `IN` (believed) and `OUT` (retracted), and classifies every node as either a premise or derived.
- `readme-specifies-sl-justifications-are-conjunctive` — An SL justification is valid only when *all* inlist antecedents are IN, while a node is IN if *any* of its justifications is valid (AND within, OR across).
- `readme-distribution-name-is-ftl-reasons-and-cli-name-is-reasons` — The package installs as `ftl-reasons` but exposes the `reasons` executable and import name.
- `embedding-vectors-are-l2-normalized-before-storage` — The README states vectors are L2-normalised before being written to the database.
- `embedding-dimension-change-under-same-model-is-an-error` — Both `embed` and `similar` must fail when a model returns a different vector dimension under an unchanged `--model` name.
- `similar-requires-sqlite-backend` — The README states vector storage for `embed`/`similar` is SQLite only.
