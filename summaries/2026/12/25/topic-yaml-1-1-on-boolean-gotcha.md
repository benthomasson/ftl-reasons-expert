---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Why PyYAML turns `on:` into `True` and how that breaks naive schema validators.

# Why PyYAML turns `on:` into `True` — and how that breaks naive schema validators

## First, what the observations actually show

Straight talk before the mechanism: **this codebase cannot currently exhibit this bug.** Every search came back empty:

| Observation | Pattern | Matches |
|---|---|---|
| `find_yaml_usage` | `yaml` | 0 |
| `find_yaml_loader_calls` | `yaml.load` / `SafeLoader` / `BaseLoader` / `FullLoader` | 0 |
| `find_on_key_handling` | `"on"` / `'on'` | 0 |
| `find_schema_validation` | `schema` | 0 |
| `find_frontmatter_handling` | `frontmatter` variants | 0 |
| `find_workflow_on_keys` | `^on:` | 0 |

Reasons (CLAUDE.md:4) is a Doyle-style truth-maintenance system. Its ingestion paths are Markdown (`import_beliefs.py`, CLAUDE.md:29), JSON (`import-json`, tested by `tests/test_import_json.py`, CLAUDE.md:44), and its persistence is SQLite — a deliberate decision (CLAUDE.md:92: "SQLite (not markdown) for ACID transactions during propagation cascades"). There is no YAML parser, no schema validator, and no CI workflow files in the repo. Notably, even the string `schema` appears nowhere in the codebase — there's no validation layer *to* break.

**What's missing to ground this in the repo:** `pyproject.toml` (we can't confirm PyYAML is even a dependency), any `*.yml`/`*.yaml` files, the actual source of `import_beliefs.py` (only its one-line description was captured), and the content of `.claude/skills/reasons/SKILL.md` (listed but never read).

So what follows is the general mechanism — the thing you'll need the day this repo, or any repo you touch, grows a YAML surface.

## The mechanism: YAML 1.1 implicit resolution

PyYAML implements **YAML 1.1**, not 1.2. In YAML 1.1, plain (unquoted) scalars are *type-inferred* by regex, and the boolean type includes the natural-language words `yes`/`no`/`on`/`off` (plus `true`/`false` and case variants). This lives in PyYAML's resolver:

```python
# yaml/resolver.py (PyYAML — not in this repo, quoted for reference)
Resolver.add_implicit_resolver(
    'tag:yaml.org,2002:bool',
    re.compile(r'''^(?:yes|Yes|YES|no|No|NO
                    |true|True|TRUE|false|False|FALSE
                    |on|On|ON|off|Off|OFF)$''', re.X),
    list('yYnNtTfFoO'))
```

The pipeline is: scan → parse → compose a node graph → **resolve** (attach an implicit tag to every plain scalar) → **construct** (tag → Python object). The bool tag `tag:yaml.org,2002:bool` is attached at resolve time; `SafeConstructor.construct_yaml_bool` then maps the truthy word list to `True` and the falsy list to `False`.

Two details worth internalizing:

1. **Implicit resolution applies to mapping *keys*, not just values.** YAML has no "keys are strings" rule — that's a JSON assumption. A key is just another scalar node, so it goes through the same resolver.
2. **Bare `y`/`n` are excluded** (YAML 1.1 marked them deprecated). So `y: n` parses to `{'y': 'n'}` as strings. Amusingly, this repo's CLI uses bare `y` as a node ID (`uv run reasons add NODE "text" --unless y`, CLAUDE.md:56) — the one spelling PyYAML *wouldn't* coerce.

The observable behavior:

```python
>>> import yaml
>>> yaml.safe_load("on: push")
{True: 'push'}
>>> yaml.safe_load("on: off")     # key AND value both coerced
{True: False}
>>> yaml.safe_load('"on": off')   # quoting is the only in-file escape hatch
{'on': False}
>>> yaml.safe_load("y: n")        # bare y/n excluded from the regex
{'y': 'n'}
```

**Why `safe_load` doesn't save you:** the safe loader restricts *object construction* (no arbitrary Python objects via `!!python/object`). Scalar type inference is spec-conformant YAML 1.1 behavior, not a "danger" the safe loader guards against. Switching loaders doesn't help; only changing the *resolver* does.

**Why YAML 1.1 is like this:** early YAML wanted config files to read like natural language (`light: on` was a feature). YAML 1.2 (2009) pared booleans to `true|false` precisely because of this ambiguity class — but PyYAML (and its C core, libyaml) never shipped a 1.2 resolver. That makes PyYAML the outlier: Go's `yaml.v3`, common JS parsers, and `ruamel.yaml` keep `on` as a string, so a file that validates fine under one parser fails under PyYAML.

## How this breaks naive schema validators

A "naive" validator is one that assumes JSON semantics: string keys, values typed as written, no implicit coercion. Five concrete failure modes:

**1. Direct key lookup fails.**
```python
def validate_workflow(wf: dict) -> None:
    if "on" not in wf:
        raise SchemaError("workflow has no 'on' block")  # fires on EVERY file
    triggers = wf["on"]                                   # KeyError if you delete the check
```
The parse succeeds, the file visibly has `on:` on line 1, and the error contradicts reality. That's the signature of this bug: *nonsensical validation errors on well-formed files.*

**2. JSON Schema property mismatch.** Schema property names are strings; the parsed key is `True`. `properties: {"on": ...}` never matches, and `required: ["on"]` always fails. Worse, when the dict is serialized, `json.dumps` coerces the key — `json.dumps({True: {}})` → `{"true": {}}` — so errors reference a key that doesn't exist anywhere in the source file (`Additional properties are not allowed ('True' was unexpected)`). The maintainer greps their YAML for `True` and finds nothing.

**3. Value-side breakage (the "Norway problem").** A schema with `"enum": ["yes", "no"]` or `"type": "string"` fails because the parsed value is Python `True`/`False`, not the string. Keys break lookups; values break enums and type checks.

**4. `True == 1` aliasing.** `hash(True) == hash(1)`, so `{True: ...}[1]` works and `1 in {True: ...}` is `True`. "Fix by integer lookup" accidents happen, and dict equality across different YAML parsers is silently wrong.

**5. Round-trip corruption — the nastiest one.** `on:`, `true:`, and `yes:` all collapse to the *same* Python object `True`, so the original key spelling is **unrecoverable after parse**. A load → validate → dump pipeline rewrites `on:` as `'true':` (PyYAML quotes keys it would otherwise coerce), silently editing users' files. Post-parse "repair" can't fix this; the fix must happen at load time.

## Standard mitigations

```python
# 1. Custom loader: strip the YAML 1.1 bool resolver (keeps true/false? No —
#    removing the resolver removes true/false too; replace the regex if you
#    want YAML 1.2-style booleans)
class BoolSafeLoader(yaml.SafeLoader):
    pass

BoolSafeLoader.yaml_implicit_resolvers = {
    first: [(tag, rx) for tag, rx in rules
            if tag != "tag:yaml.org,2002:bool"]
    for first, rules in yaml.SafeLoader.yaml_implicit_resolvers.items()
}
yaml.load(text, Loader=BoolSafeLoader)   # "on: off" -> {'on': 'off'}
```
Caveat: you must rebuild **all** first-character buckets, not just the ones that seem relevant.

```python
# 2. Compatibility shim (what GitHub-workflow validators actually do)
triggers = wf.get("on", wf.get(True))
```

3. `yaml.BaseLoader` — everything becomes a string. Blunt: you also lose int/float/null resolution.
4. Switch libraries: `ruamel.yaml` (YAML 1.2 booleans, round-trip preserving) or `StrictYAML` (no implicit typing at all).
5. Quote the key in the source file (`"on":`) — only works when you control the file, and you rarely do (GitHub owns the Actions schema).

The canonical production case is GitHub Actions workflows, whose top-level key is literally `on:` — Python-based workflow validators in the wild carry preprocessing for exactly this key.

**Tie-back to this repo:** if `import_beliefs.py` ever gains YAML frontmatter for beliefs.md, or this repo adds `.github/workflows/` validated by a Python tool, this becomes live. There's a pleasing irony: Reasons is a belief-revision system, and this bug is a belief-revision failure — the validator believes "YAML keys are strings," the loader falsifies it, and only explicit retraction (of the resolver default or the assumption) resolves the contradiction.

## Topics to Explore

- [file] `reasons/import_beliefs.py` — The repo's only free-text ingestion path (CLAUDE.md:29); the natural landing spot for YAML frontmatter — and this bug — if the beliefs.md format ever grows one.
- [file] `.claude/skills/reasons/SKILL.md` — The only file under `.claude/skills/`, listed but never read; may document ingestion and serialization constraints.
- [general] `pyyaml-implicit-resolvers` — The `add_implicit_resolver` registry in `yaml/resolver.py`: the bool regex, first-character hint buckets, and how to subclass a Loader to strip or replace it.
- [general] `yaml-1-1-vs-1-2` — Why PyYAML/libyaml never adopted the YAML 1.2 core schema (booleans restricted to `true`/`false`), and how ruamel.yaml, StrictYAML, and Go's yaml.v3 differ.
- [general] `github-workflow-schema-validation` — The canonical production case: how Python validators of `.github/workflows/*.yml` handle the `{True: ...}` parse result and the `get("on", get(True))` shim.

## Beliefs

- `reasons-has-no-yaml-surface` — Repo-wide searches for YAML usage, loader calls, `on` keys, schema validation, and frontmatter handling all returned zero matches, so no code path in Reasons can trigger PyYAML's `on:` → `True` coercion today.
- `import-beliefs-parses-markdown-not-yaml` — `reasons/import_beliefs.py` (CLAUDE.md:29) ingests beliefs.md as Markdown, and the repo has no YAML frontmatter parser where the `on:` trap could live.
- `pyyaml-resolves-on-keys-to-true` — Under PyYAML's default resolution, `yaml.safe_load("on: off")` returns `{True: False}` because YAML 1.1 implicit type inference applies to plain-scalar mapping keys as well as values.
- `safe-load-preserves-implicit-coercion` — `yaml.safe_load` restricts object construction only; it performs full YAML 1.1 scalar type inference, so switching to the safe loader does not prevent boolean coercion of `on`/`off`/`yes`/`no`.
- `bool-key-coercion-is-lossy` — After parsing, `on:`, `yes:`, and `true:` all become the identical Python object `True`, so the original key spelling cannot be recovered post-parse and `on:`-aware handling must occur at load time.
