---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: The general footgun (`on`/`off`/`yes`/`no` → booleans) that GitHub's loader special-cases but most PyYAML consumers do not.

# The `on`/`off`/`yes`/`no` → Boolean Footgun

## First, what the observations establish (and what they don't)

Let me be upfront: **this repo — Reasons, the Doyle-TMS belief tracker described in `CLAUDE.md` — does not contain this footgun.** Every relevant search came back empty:

- `yaml_load_sites` (`import yaml|yaml\.load|safe_load|add_implicit_resolver|add_constructor|BaseLoader`): **0 matches** — nothing in this codebase loads YAML at all.
- `quoted_on_off_yes_no_handling` (`'on'`/`'off'`/`'yes'`/`'no'` quoted forms): **0 matches** — no quoting workarounds.
- `boolean_true_key_access` (`[True]`, `.get(True)`, `.get("on")`): **0 matches** — no both-key fallbacks, which is what naive PyYAML consumers typically need.
- `footgun_docs`: **0 matches** — it isn't documented here either.

The single YAML artifact is `.github/workflows/tests.yml` (the only entry in `workflows_dir_listing`). It's parsed by **GitHub's own workflow loader** — the one consumer that special-cases the problem — and nothing in this repo ever reads it back. Consistent with that, `CLAUDE.md`'s Commands section (99 lines, ~28 CLI verbs) lists nothing that touches YAML.

Note also: the greps that returned 0 for `github_workflow_code` (`[Gg]it[Hh]ub|[Ww]orkflow`) and `^on:` prove the **search scope excluded `.yml` files** — a file under `.github/workflows/` would otherwise surely match. **We never read the file's contents.** That's the key missing observation, so what follows is the general mechanism plus exactly where it *would* bite this repo.

## The mechanism: YAML 1.1 implicit resolution

PyYAML implements YAML 1.1. Its implicit boolean resolver (in PyYAML's `resolver.py`, registered via `add_implicit_resolver` — the symbol name the observation grepped for) matches these **18 forms**:

```
yes|Yes|YES|no|No|NO|true|True|TRUE|false|False|FALSE|on|On|ON|off|Off|OFF
```

Two properties make this a footgun:

1. **It applies to plain (unquoted) scalars only** — quote it and it's a string forever.
2. **It applies to keys as much as values** — resolution is per-scalar, position-independent.

```python
>>> import yaml
>>> yaml.safe_load("on: push")
{True: 'push'}
>>> yaml.safe_load('"on": push')
{'on': 'push'}
>>> yaml.safe_load("country: NO")   # the "Norway problem"
{'country': False}
```

`safe_load` does **not** save you — it guards against `!!python/object` RCE, not against type resolution. This is a typing footgun, not a security one. (Fun nuance: PyYAML *deviates* from YAML 1.1 here — the spec also lists single-letter `y`/`n`, which PyYAML's regex deliberately omits. The 18 forms above are what you actually get.)

## Why GitHub workflows are the canonical victim

GitHub's workflow schema picked `on:` — a YAML 1.1 boolean — as the **top-level trigger key**. Every GitHub workflow file is therefore a worst-case input for a stock PyYAML consumer:

```python
>>> wf = yaml.safe_load(open(".github/workflows/tests.yml"))
>>> wf["on"]
KeyError: 'on'
>>> wf[True]                 # the key deserialized as Python bool True
{'push': ..., 'workflow_dispatch': ...}
```

- **GitHub's loader special-cases it.** Their pipeline maps the parsed key — whether it surfaces as string `"on"` or boolean `true` — to the triggers section. Famously, `True:` is accepted as a trigger key on github.com; the community JSON schema (schemastore's `github-workflow.json`) carries the same duality. That's the special-casing in your framing.
- **Most PyYAML consumers don't.** The ecosystem-standard workaround is the both-key lookup `wf.get("on") or wf.get(True)` — exactly the `.get(True)` pattern `boolean_true_key_access` searched for. Zero matches here, because there's no consumer to need it.

Second-order damage: **round-trip churn**. `safe_load` → `safe_dump` rewrites `on: push` as `true: push` (Python `True` dumps as `true`), so any tool that load→save→PRs workflow files produces spurious diffs. And there's **cross-loader divergence**: YAML 1.2 parsers (Go's `yaml.v3`, ruamel defaults, JS core schemas) treat only `true`/`false` as booleans, so `on:` stays a string there — the same file means different things depending on which loader family touches it.

## Where this could bite this repo

Today: nowhere. The risk materializes the day someone adds code that *reads* `.github/workflows/tests.yml` — a matrix-extraction script, a pre-commit hook, a PyYAML-based schema validator. Defenses, in order of preference:

1. **Both-key lookup**: `triggers = wf.get("on") or wf.get(True)`.
2. **Quote in the YAML**: `"on": push` stays a string under every loader.
3. **Strip the resolver**: subclass `SafeLoader` and remove the `bool` entries from `yaml_implicit_resolvers` — they're indexed by *first character* (`yYnNtTfFoO`), so you must delete one entry per character, not one global entry.
4. **Use a YAML 1.2 loader** (ruamel) or `yaml.BaseLoader` (everything becomes a string — also in the observation's grep set, also 0 matches).

## What the observations can't tell us

- **Contents of `.github/workflows/tests.yml`** — never read; can't confirm the `on:` block, triggers, or quoting style. The `^on:` zero is a scope artifact, not evidence.
- **`pyproject.toml`** — the usage grep can't catch a declared-but-unused PyYAML dependency.
- **Linter config** (actionlint, check-jsonschema) — the tools that embody this special-casing in practice.

---

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Read the actual workflow to confirm the `on:` block, trigger types, and whether any keys are quoted; this is the one place where GitHub's special-casing is load-bearing for this repo.
- [general] `pyyaml-implicit-resolver-internals` — PyYAML's `resolver.py` bool regex and its first-character indexing (`yYnNtTfFoO`); understanding why removing the resolver requires per-character deletion is the key to writing the defensive loader.
- [general] `yaml-1-1-vs-1-2-divergence` — Compare PyYAML (YAML 1.1) against 1.2 parsers (Go `yaml.v3`, ruamel, JS core schemas); the Go `yaml.v2`/`yaml.v3` boolean split has caused this exact bug class in other ecosystems.
- [general] `workflow-schema-validation-ecosystem` — How actionlint, check-jsonschema, and schemastore's `github-workflow.json` handle the `on`/`True` key duality; the best-documented real-world special-cases.
- [file] `pyproject.toml` — Verify PyYAML is absent from declared dependencies; the code-usage grep proves absence of use, not absence of declaration.

## Beliefs

- `reasons-has-no-pyyaml-consumer` — A repo-wide grep for `import yaml|yaml\.load|safe_load|add_implicit_resolver|add_constructor|BaseLoader` returns zero matches, so no code path can deserialize YAML 1.1 booleans.
- `pyyaml-loads-unquoted-on-as-boolean-true` — `yaml.safe_load("on: push")` yields `{True: 'push'}`, so the trigger block is reachable via `wf[True]` but `wf["on"]` raises `KeyError`.
- `quoting-prevents-implicit-boolean-resolution` — PyYAML applies implicit type resolution only to plain unquoted scalars, so `"on":` and `'no'` remain strings under every loader.
- `tests-yml-consumed-only-by-github-loader` — `.github/workflows/tests.yml` is the repo's sole YAML file and is parsed exclusively by GitHub's loader, which normalizes both `"on"` and boolean-`True` keys to the triggers section.
- `workflow-file-contents-unobserved` — `.github/workflows/tests.yml` was listed but never read; the zero matches for `^on:` reflect grep scope (`.yml` files excluded), not the file's actual contents.
