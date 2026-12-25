---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: Look for equivalent construction patterns that do not use the literal word “Builder”.

# Builder-Equivalents in This Codebase

The question is: does this repo contain stepwise-construction patterns that just don't call themselves "Builder"? Short answer: **no literal Builder exists, no standard OO substitute exists either, and the construction story is instead carried by four idioms** — dataclasses, a mutable domain model, two isolated fluent methods, and plain functions. The details below show where each lives and where the observations run out.

## The headline: all the usual synonyms are absent

The searches for the classic builder-replacements all came back empty:

- `[Bb]uilder` → **0 matches** — no class, file, method, or even comment uses the word.
- `@classmethod` → **0 matches** — no alternative constructors anywhere.
- `def from_` → **0 matches** — no named constructors (`from_dict`, `from_json`, etc.).
- `def (build|create|make|assemble|compose|draft|new|propose|parse)_` → **0 matches** — no factory-verb methods.

For a system that does lossless JSON round-trips (CLAUDE.md documents `import-json` as "lossless"), the absence of `@classmethod`/`from_*` is meaningful: rehydration cannot go through `Node.from_dict()`. It must go through module-level functions or direct dataclass calls. The construction philosophy is: **dataclasses for values, module functions for graphs, dicts for interchange.**

## Idiom 1: Dataclasses as declarative constructors

`@dataclass` appears exactly four times:

- `reasons/__init__.py:6`, `:26`, `:52` — per CLAUDE.md, these are **Node**, **Justification**, and **Nogood**, the core value objects of the TMS.
- `reasons/pubsub.py:19` — `@dataclass(frozen=True)`, i.e. immutable-after-construction.

A dataclass replaces a builder by generating an `__init__` that takes everything as keyword arguments. The builder's raison d'être — managing a long or stepwise construction — is dissolved into "declare your fields, pass them all at once." The `frozen=True` variant goes further: it makes *post-construction mutation impossible*, so construction must be complete at call time. This is the anti-builder, and it fits the domain — TMS nodes and justifications are record-like values, not things you assemble incrementally.

## Idiom 2: The domain model *is* the stepwise construction

The biggest builder-equivalent isn't a helper class at all — it's the **Network itself**. CLAUDE.md shows the entire system is built stepwise through mutator verbs: `add`, `retract`, `assert`, `challenge`, `defend`, `nogood`. Each `reasons add NODE "text" --sl a,b` is a "build step" applied to a living aggregate. In Builder-pattern terms, the Network is the product-under-construction — except the product is the goal, not a disposable artifact. Stepwise construction of a complex object exists here; it's just the domain model's own API rather than a dedicated builder class.

## Idiom 3: Two fluent candidates hiding among 18 false positives

The `return self` search returned 18 matches, but only **two** return the bare instance — the chaining signature of a fluent builder:

| Site | Line | Returns | Role |
|---|---|---|---|
| `reasons/mcp_client.py` | 128 | `self` | **fluent candidate** |
| `reasons/pg.py` | 119 | `self` | **fluent candidate** |
| `reasons/mcp_client.py` | 95, 98 | `self._tools`, `self._instructions` | property getters |
| `reasons/api.py` | 144 | `self.network` | getter |
| `reasons/network.py` | 427 | `self.retract(victim_id)` | delegation |
| `reasons/check_quotes.py` | 224, 262 | bisect-computed line no., `self._ranges[key]` | computed / lookup |
| `reasons/pg.py` | 796, 3593–3599 | `self._format_results/json/minimal/compact/markdown(...)` | output-format dispatch |
| `tests/test_ask_mcp.py` | 29, 32 | stub properties | test double |
| `tests/test_embeddings.py` | 154, 174, 190 | canned `self._response({...})` | test double |

Two things worth noting:

1. **`pg.py`'s `_format_*` family** (lines 796, 3593–3599) is a sibling of the Builder motivation: *same construction process, different representations*. `_format_json`, `_format_minimal`, `_format_compact`, `_format_markdown` all consume the same `(matched, neighbors)` inputs and produce different output shapes — implemented as plain dispatch methods, not formatter-builder classes.
2. **The two genuine `return self` sites are the whole fluent surface of the repo**, and both live in modules (`pg.py`, `mcp_client.py`) that don't appear in CLAUDE.md's project structure. We cannot see their enclosing method names from these observations, so we can't yet distinguish "configure-and-chain" (a builder in disguise) from an incidental `connect()`-style return.

## Idiom 4: Functional construction — functions returning dicts

CLAUDE.md describes `reasons/api.py` as a "Functional Python API (returns dicts, for CLI + LangGraph)", and construction-from-representation lives in `import_beliefs.py` ("Parse beliefs.md into network") and the JSON import path. The answer to "how do I build something complex without a builder?" here is: **write a function that takes all inputs and returns the finished product as plain data.** Note the factory-verb search's zero is partly a naming artifact — its pattern requires a trailing underscore (`parse_`, `build_`), so `def parse(...)`, `def load(...)`, or `def import_json(...)` are invisible to it. Parsing/construction functions certainly exist (CLAUDE.md documents them); they just don't use `verb_noun` naming.

## Caveats — where the observations are insufficient

1. **The class inventory is broken.** `^class ` returned 0 matches, yet CLAUDE.md documents a `Network` class in `network.py`, and the `@dataclass` hits at `reasons/__init__.py:6/26/52` must be followed by class statements. This looks like a regex anchoring failure (`^` treated as string-start rather than line-start). Consequence: we cannot enumerate classes or `__init__` signatures from these observations. The *unanchored* searches (`[Bb]uilder`, `@classmethod`, `def from_`) are credible zeros; the anchored one is not.
2. **Enclosing methods are unknown** for `mcp_client.py:128` and `pg.py:119` — the fluent-vs-incidental classification needs that context.
3. **CLAUDE.md is stale**: `pg.py`, `mcp_client.py`, `pubsub.py`, and `check_quotes.py` all appear in search results but not in the documented project structure. Conventions in these newer modules may diverge from the documented core.

## Topics to Explore

- [file] `reasons/mcp_client.py` — Identify the method owning the `return self` at line 128; if callers chain it, this is one of only two fluent surfaces in the entire repo, and it's undocumented in CLAUDE.md.
- [file] `reasons/pg.py` — Contains the other `return self` (line 119) plus the `_format_json/_minimal/_compact/_markdown` output-construction family (lines 796, 3593–3599); at ~3600 lines it's the largest module and absent from the documented structure.
- [file] `reasons/__init__.py` — The Node, Justification, and Nogood dataclasses (lines 6, 26, 52); their generated keyword constructors are precisely what a builder would otherwise provide — check field defaults and any `__post_init__` logic.
- [file] `reasons/api.py` — The functional dict-returning API consumed by the CLI and LangGraph; the primary non-OO construction surface and the substitute for builder objects at the interchange boundary.
- [general] `class-inventory-repair` — The `^class ` search returned zero despite documented classes; re-run class and constructor enumeration with correct multiline anchoring before drawing conclusions about `__init__` signatures.

## Beliefs

- `builder-term-appears-nowhere` — A case-insensitive search for "builder" across the repo yields zero matches; no class, function, file, or comment uses the word.
- `dataclasses-replace-builder-methods` — Node, Justification, and Nogood are `@dataclass`-declared (`reasons/__init__.py:6, 26, 52`), so their construction is a single generated keyword-argument call rather than stepwise assembly.
- `alternative-constructors-do-not-exist` — The repo contains zero `@classmethod` and zero `def from_*` definitions, so all rehydration (e.g., the lossless JSON import) must go through generated `__init__` or module-level functions.
- `fluent-chaining-limited-to-two-sites` — Only `reasons/mcp_client.py:128` and `reasons/pg.py:119` return the bare instance; the other 16 `return self…` matches are getters, computed values, or delegation and cannot be chained.
- `api-produces-plain-dicts` — `reasons/api.py` is a functional API that returns dicts for CLI and LangGraph consumers, making plain functions rather than builder objects the construction surface for downstream code.
