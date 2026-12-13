---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: What exactly distinguishes `CONFIRMED` vs. `PARTIAL` vs. `STALE` vs. `INCONCLUSIVE` in the LLM prompt, and how that maps to retraction.

## What the LLM verdicts mean

The four terms are defined in the `verify.py` LLM prompt, not as TMS truth values:

| Verdict | Prompt definition | Observed effect |
|---|---|---|
| `CONFIRMED` | “the source document clearly supports this claim” — `reasons/verify.py:23` | Stamps `verified_at` on the belief; belief stays `IN`. `reasons/api.py:4616`, `4692` |
| `STALE` | “the source document does not support or contradicts this claim” — `reasons/verify.py:24` | With `retract=True`, the belief is retracted. `reasons/api.py:4616-4617`, `4694` |
| `PARTIAL` | “the source partially supports the claim but key details differ” — `reasons/verify.py:25` | Displayed as `~` in CLI (`reasons/cli.py:2561-2562`, `2585`); no observed retraction branch in `api.py` |
| `INCONCLUSIVE` | “insufficient source material to determine” — `reasons/verify.py:26` | No observed retraction branch. Also the default when the LLM response omits `verdict`: `verdict.get("verdict", "INCONCLUSIVE")` at `reasons/api.py:4690` |

Important nuance: in `verify.py`, `STALE` is a **semantic** verdict. It means the source text does not support or contradicts the claim. This is *not* the same as the hash-based staleness in `reasons/check_stale.py`, which defines a node as stale when “the file it was sourced from has changed since the node was created” (`reasons/check_stale.py:1-5`).

## How verdicts map to retraction

The verification path is explicit in `reasons/api.py`:

- The verify flow “stamps verified_at on CONFIRMED beliefs” and, “if retract=True, retracts STALE beliefs” — `reasons/api.py:4616-4617`.
- It reads `v = verdict.get("verdict", "INCONCLUSIVE")` — `reasons/api.py:4690`.
- It branches on `CONFIRMED` at line `4692` and `STALE` at line `4694`.
- The observed snippet only shows retraction logic for `STALE`. So `CONFIRMED` remains `IN`, while `PARTIAL` and `INCONCLUSIVE` are review signals, not automatic retractions.

There is a separate import/export status path where `STALE` becomes retracted `OUT`:

- `reasons/import_beliefs.py:9` says: `STALE claims → OUT nodes (retracted)`.
- `reasons/import_beliefs.py:75` parses Markdown headings like `[IN|OUT|STALE]`.
- `reasons/import_beliefs.py:270-271` says: `STALE and OUT claims get retracted after adding`, and explicitly retracts if `claim["status"] in ("STALE", "OUT")`.
- `reasons/export_markdown.py:54-55` converts an `OUT` node with a stale/retract reason into `STALE` when exporting Markdown, and `reasons/export_markdown.py:104-105` writes the stale reason for `STALE` or `OUT`.

So there are two related but distinct mappings:

1. **LLM verify verdict**: `CONFIRMED` → keep/stamp; `STALE` → retract if requested; `PARTIAL`/`INCONCLUSIVE` → do not retract based on observed branches.
2. **Imported Markdown status**: `STALE` or `OUT` → retracted `OUT` node.

The CLI also distinguishes the verdicts visually: `CONFIRMED` = `+`, `STALE` = `-`, `PARTIAL` = `~`, `INCONCLUSIVE` = `?` — `reasons/cli.py:2561-2562`.

## What is missing from the observations

The full bodies of `reasons/verify.py` and the verify endpoint in `reasons/api.py` around lines `4616-4700` are not shown. The snippet is enough to establish the prompt definitions and the observed `CONFIRMED`/`STALE` branches, but not whether `PARTIAL` or `INCONCLUSIVE` produce any non-retraction side effects such as review notes or metadata.

## Topics to Explore

- [file] `reasons/verify.py` — See the complete verification prompt, response parsing, and how source text is supplied to the LLM.
- [file] `reasons/api.py` — Inspect the verify endpoint around lines `4616-4700` to confirm exact handling of `CONFIRMED`, `STALE`, `PARTIAL`, and `INCONCLUSIVE`.
- [general] `status-to-retraction-mapping` — Trace every path that converts `STALE` or `OUT` into `network.retract(...)` across verify, import, and markdown export.
- [file] `reasons/check_stale.py` — Understand hash-based source-file staleness and why it is separate from the LLM `STALE` verdict.
- [file] `reasons/import_beliefs.py` — Follow how Markdown `[IN|OUT|STALE]` headings become TMS truth values and retractions.

## Beliefs

- `verify-prompt-defines-stale-as-semantic-contradiction` — In `reasons/verify.py`, `STALE` means the source does not support or contradicts the claim, not that the source file hash changed.
- `verify-prompt-requires-inconclusive-for-missing-source` — `reasons/verify.py:44` requires `INCONCLUSIVE` when the source is unavailable.
- `confirmed-verdict-produces-verified-at-stamp` — `reasons/api.py:4616` and `4692` stamp `verified_at` on `CONFIRMED` beliefs.
- `stale-verdict-maps-to-retraction` — `reasons/api.py:4616-4617` and `4694` retract `STALE` beliefs when `retract=True`; observed branches do not retract `PARTIAL` or `INCONCLUSIVE`.
- `import-beliefs-maps-stale-to-out` — `reasons/import_beliefs.py:9` and `270-271` convert imported `STALE` claims into retracted `OUT` nodes.
