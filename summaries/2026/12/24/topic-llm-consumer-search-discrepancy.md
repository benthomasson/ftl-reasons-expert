---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: Investigate why `llm_consumers` returned 0 matches despite `reasons/ask.py` importing `invoke_model` from `.llm`.

# Why `llm_consumers` Returned 0 Matches

**Short answer: `llm_consumers` is a phantom identifier. It doesn't exist anywhere in this codebase — no variable, function, list, file, or doc heading uses that name. The 0-match result is a true negative, not a search failure. The premise of the investigation conflates two unrelated things: the *import* in `ask.py` is real, but `llm_consumers` was an invented label for the *group* of modules that import it.**

## 1. The name simply doesn't exist

Two independent greps — one over code, one over docs — for the pattern `llm_consumers` both returned `total_count: 0`. Combined with the import analysis, the conclusion is that whoever (or whatever) planned this search coined `llm_consumers` as a descriptive shorthand for "the set of modules that consume the LLM," then searched for it literally. That's a classic grep failure mode: plausible-sounding identifiers that were never written down.

## 2. What the LLM layer actually looks like

The codebase has no central consumer registry. Instead, it uses a **decentralized, import-based coupling pattern**:

- An implied module `reasons/llm.py` exports `invoke_model`.
- Every consumer declares itself by writing `from .llm import invoke_model`.

The visible consumer set (from the match list) spans **13 files**: `contradictions.py`, `propose_update.py`, `repair.py`, `repair_premises.py`, `report_belief.py`, `report_gated.py`, `review.py`, `review_justifications.py`, `review_premises.py`, `verify.py`, `build_wiki.py`, `cli.py`, and `pg.py` — plus `ask.py`, confirmed via its import list.

There are two distinct import styles worth noting:

- **Top-of-file imports**: `contradictions.py:11`, `propose_update.py:11`, `repair.py:16`, `repair_premises.py:12`, `review.py:11`, `review_justifications.py:11`, `review_premises.py:12`
- **Function-local (lazy) imports**: `report_belief.py:173`, `report_gated.py:155`, `verify.py:129`, `build_wiki.py:338`, and `cli.py:1756` all show the import immediately adjacent to the call (e.g., `report_belief.py:173` imports, `report_belief.py:176` returns the call) — the fingerprint of a deferred import, likely to avoid loading the LLM stack (or a circular import) until a code path actually needs it. `pg.py:1129` follows the same deep-line-number pattern.

## 3. The `ask.py` wrinkle: truncation, not absence

`get_ask_imports` confirms `ask.py` contains `from .llm import invoke_model` (recorded as module `llm` with the relative dot normalized away — same reason the sibling `from . import api` shows up as `module: ""`).

Yet `ask.py` doesn't appear in the displayed `find_invoke_model_usages` matches. That's an **artifact of result truncation**: the tool reports `total_count: 124` but displays only 30 matches. `ask.py`'s hits (and `pg.py`'s call site, and presumably tests) live in the unshown 94. So if part of the confusion was "ask.py imports it but the usage search didn't list ask.py" — that's pagination, not evidence.

## 4. Why the phantom name was plausible

The docs actively mislead here. CLAUDE.md's "Project Structure" section lists only **10 files** under `reasons/` — `__init__.py`, `network.py`, `api.py`, `storage.py`, `cli.py`, `import_beliefs.py`, `export_markdown.py`, `check_stale.py`, `merkle.py`, `compact.py`. Not a single LLM-related module (`llm.py`, `ask.py`, `contradictions.py`, any `review*`/`repair*`/`report*` file, `verify.py`, `build_wiki.py`, `propose_update.py`, `pg.py`) is mentioned. An investigator armed only with CLAUDE.md finds *no description of the LLM layer at all* and has to guess at names — a registry-style name like `llm_consumers` is exactly the kind of guess that results. The one skill doc, `.claude/skills/reasons/SKILL.md`, also contains no mention (the docs grep returned 0). And `reasons_lib/ask.py` is a pure re-export shim (`from reasons.ask import *`), so it doesn't define the name either.

## 5. What the observations can't tell us

- **We never opened `reasons/llm.py` directly.** We can infer it exports `invoke_model` (imports succeed), but we can't see what it does — which backend, how `model`/`timeout` are handled — or definitively rule out any registry-like structure inside it (though 0 matches strongly suggests none).
- **The full 124-match list is unavailable**, so we can't enumerate every consumer or call site, including `ask.py`'s.
- **Git history is unexamined.** `git log -S llm_consumers --all` would rule out a rename or deleted doc — the concept may have existed under a different name.
- **The origin of the search term is unknown.** If it came from a prior agent summary or plan, it was an inferred label, not a quote from the code.

**Bottom line:** the correct search was `invoke_model` or `from .llm import` — that yields 124 matches across 14+ modules. Searching for `llm_consumers` was searching for a name the codebase never gave to that group.

---

## Topics to Explore

- [file] `reasons/llm.py` — The provider module we never opened; confirm what `invoke_model` actually does (backend, model defaults, timeout semantics) and verify no consumer registry exists there.
- [file] `reasons/ask.py` — The module that triggered the investigation; its `invoke_model` call sites are among the 94 unshown matches, and its top-level `subprocess`/`sqlite3`/`re` imports suggest it does far more than call the LLM.
- [diff] `git log -S llm_consumers --all` — Rule out that the name ever existed under a rename, in a deleted doc, or on another branch before concluding it was purely hypothetical.
- [general] `lazy-import-pattern` — Why `report_belief.py:173`, `report_gated.py:155`, `verify.py:129`, `build_wiki.py:338`, and `cli.py:1756` import `invoke_model` inside function bodies rather than at module top — circular-import avoidance vs. deferred SDK cost.
- [file] `.claude/skills/reasons/SKILL.md` — The only skill doc in the repo; check whether it documents the LLM layer that CLAUDE.md's structure section omits entirely.

## Beliefs

- `llm-consumers-never-existed-in-repo` — The string `llm_consumers` appears nowhere in the codebase's code or documentation; the 0-match result is a true negative, not a tooling failure.
- `invoke-model-is-the-llm-entry-point` — Every LLM call flows through `invoke_model` imported from `reasons/llm.py`, invoked as `invoke_model(prompt, model=model, timeout=timeout)` across 124 textual occurrences.
- `llm-consumer-set-defined-by-import-statements` — No central registry of LLM consumers exists; a module belongs to the consumer set iff it contains `from .llm import invoke_model` (currently at least 14 modules).
- `search-truncation-masks-ask-py-usage` — `find_invoke_model_usages` reports 124 total matches but displays only 30, so `ask.py`'s absence from the displayed list is a truncation artifact contradicted by its confirmed import.
- `claude-md-structure-omits-llm-layer` — CLAUDE.md's project-structure section lists only 10 files under `reasons/` and omits `llm.py`, `ask.py`, and every review/repair/verify/report module, meaning the docs predate the LLM integration.
