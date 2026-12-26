---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Understand how quoted keys, inline mappings, and YAML anchors can evade simple trigger-search regexes.

## What the observations actually support

Let me be straight with you: **this codebase contains no trigger-search regex and no YAML handling to dissect.** The observation set ran exactly the right probes and got zeroes back:

- `find_yaml_and_anchor_handling` (`anchor|aliases|yaml|YAML`) — **0 matches**
- `find_regex_evasion_discussion` (`regex|evade|frontmatter|quoted`) — **0 matches**
- `find_trigger_references_in_docs` (`[Tt]rigger`) — **0 matches**

And all 11 code hits for `trigger` are prose about TMS backtracking — `reasons/api.py:6279` ("On accept, calls add_nogood() which triggers dependency-directed…"), `reasons/mcp_server.py:224` and `:426`, `tests/test_outlist.py:70` — not one is a CI/pipeline trigger. This is "reasons," the Doyle-style truth maintenance system described in CLAUDE.md; nothing in it parses workflow files.

So the mechanism has to be explained from YAML semantics themselves. Fortunately, the repo contributes two adjacent case studies and one live false-positive demo, which I'll use below.

## The mechanism: the text layer vs. the parse layer

A "simple trigger-search regex" (`^\s*trigger\s*:`, `grep "trigger:"`) makes two implicit claims: **(1)** the key's *name* appears literally in the text, and **(2)** the key's *association* — which mapping owns it — is the text nearby. YAML breaks both, because the mapping from text to data is many-to-one: unbounded textual forms parse to the same tree. Most "evasion" isn't adversarial; it's just idiomatic YAML (flow style for one-liners, anchors for DRY). The scanner is fragile regardless of intent.

### 1. Quoted keys break claim (1)

```yaml
trigger: push           # matches ^\s*trigger\s*:
"trigger": push         # same parsed key; regex misses
'trigger': push         # same parsed key; regex misses
"trigg\u0065r": push    # double-quoted keys decode escapes → "trigger"
```

Quoting changes nothing semantically for a plain ASCII key — `"trigger"` and `trigger` are the *same key* after parsing, which is exactly why parse-based search catches all four and text-based search must enumerate spellings forever. Widening the regex to allow optional quotes still misses the escaped form, and starts matching things that merely *look* like the key: comments (`# trigger: disabled`), string values (`description: "trigger: push"`).

This is the same ambiguity `reasons/check_quotes.py` is built to manage in its own domain. Its module docstring (the first ~35 lines of the 417-line file) specifies that a straight quote "opens a quotation only where it is preceded by … a character that is not a letter or digit, and followed by a character that is not whitespace" — implemented as the neighbor tests `_can_open`/`_can_close` (within the 200 lines returned) rather than a flat pattern, because "the inch mark in `12" ruler` … is ignored and shifts no other pairing." Whether a `"` is a delimiter or data depends on context the raw text doesn't declare. Identical problem class.

### 2. Inline mappings break claim (2) — and line anchoring

```yaml
# Block style: one key per line; line-anchored patterns work
jobs:
  deploy:
    trigger: push

# Flow style: identical parse tree, one line
jobs: {deploy: {trigger: push}}

# Explicit key indicator: key and value on separate lines
? trigger
: push
```

`^\s*trigger:` assumes block style. In flow style the key sits mid-line inside `{...}`, so an anchored pattern never sees it at a line start, and any "the trigger follows the job name" heuristic fails because the whole document is one line. Even the *value* association can span lines in block style (`trigger:` then the value indented on the next line), defeating `trigger:\s*push` on a single line.

### 3. Anchors and merge keys break locality entirely

```yaml
# "trigger" appears exactly once in the text, but both jobs get one:
.base: &base            # dot-prefixed "hidden" mapping — a classic anchor parking spot
  trigger: push

build:
  <<: *base             # merge: build gains trigger: push
deploy:
  <<: *base
```

```yaml
# Or the key is visible but its value lives elsewhere:
push-cfg: &cfg
  branches: [main]

build:
  trigger: *cfg         # trigger's configuration is defined lines away
```

After `yaml.safe_load` — which resolves `<<` merge keys during construction — `doc["build"]["trigger"]` exists in both files. In the raw text, either the word "trigger" never appears near the job that owns it, or it appears stripped of its value. The regex's implicit model ("a job's trigger is written within a few lines of the job") is not a YAML invariant: anchors can be defined anywhere earlier in the document and merged into any number of mappings.

**The fix is always the same:** parse, then traverse. Quoting, flow style, and anchors exist only at the text layer and vanish in the loaded tree. (Parse-layer searching has its own famous quirk worth knowing: under YAML 1.1 rules as implemented by PyYAML, GitHub Actions' `on:` key loads as the boolean `True`.)

## What this repo does contribute

1. **`reasons/check_quotes.py` is the same lesson in another alphabet.** Extraction of structured spans from text cannot be done with flat patterns because delimiter meaning is context-dependent, nesting exists, and marks can be inert. Where `check_quotes.py` responds with a hand-rolled state machine (`_typographic_spans`, `_straight_spans`, `_can_open`/`_can_close`), the YAML answer is "use a real parser."
2. **`reasons/check_stale.py` shows the parse-layer philosophy.** Staleness is never detected by pattern-matching content: `hash_file`/`hash_lines` compare SHA-256s, and `locate_pinned_lines` re-finds moved pinned text by hashing *every* window of the file — content identity independent of textual position. Same robustness as tree-walking instead of grepping: representation changes, meaning doesn't.
3. **The 11 trigger hits are a false-positive demo.** Run a trigger-search regex over this repo expecting pipeline config and you get 11 confident answers — `reasons/pubsub.py:24` is a docstring sentence about snapshots. A repo with zero CI config yields 11 hits. Text-layer search isn't just evadable; it's happily wrong in this direction too.

## What's missing

- **The YAML files themselves.** No glob for `*.yml`/`*.yaml`, no `.github/workflows/` listing. Content searches returning zero don't rule files out — they were never enumerated.
- **`.claude/skills/reasons/SKILL.md`** — the only file under `.claude/skills/` (2 entries). SKILL.md files conventionally carry YAML frontmatter; if YAML lives anywhere in this repo, this is the likeliest spot, and it was never read.
- **`reasons/import_beliefs.py`** — per CLAUDE.md it "parses beliefs.md into network." If beliefs.md carries frontmatter, this is where the repo would touch a text/structure boundary. Not read.
- **The trigger-search regex itself.** The question presupposes a scanner somewhere (policy check, hook, agent guardrail). The actual pattern to be evaded never appears in the observations.
- **`reasons/check_quotes.py` lines 200–417** — the read cut off inside `CollapsedText`, at its `find` method, so the matching machinery most worth comparing against regex approaches is unseen.

## Topics to Explore

- [file] `.claude/skills/reasons/SKILL.md` — The only skill file in the repo; SKILL.md files conventionally open with YAML frontmatter, making this the likeliest place quoted keys or anchors actually appear — read it to confirm whether any YAML exists here at all.
- [file] `reasons/import_beliefs.py` — CLAUDE.md says it parses beliefs.md into the network; check whether it consumes frontmatter or locates constructs with regexes — this repo's own text-vs-structure boundary.
- [function] `reasons/check_quotes.py:extract_quotations` — The stateful pairing logic (`_typographic_spans`, `_straight_spans`, `_can_open`, `_can_close`) is a working case study in delimiter ambiguity; work through what a flat regex would mis-pair.
- [function] `reasons/check_stale.py:locate_pinned_lines` — Finds moved pinned text by hashing every line window of the file — a concrete demo of content-identity search that survives reformatting, the parse-layer alternative to pattern matching.
- [general] `yaml-parse-then-traverse` — The remediation pattern: `yaml.safe_load` (which resolves `<<` merge keys), tree-walking for keys, and parse-layer quirks like YAML 1.1's `on:` → `True`.

## Beliefs

- `repo-lacks-yaml-handling` — A codebase-wide search for `anchor|aliases|yaml|YAML` returns zero matches, so no module in reasons/ parses YAML, quoted keys, or merge keys.
- `trigger-matches-are-backtracking-only` — All 11 code matches for "trigger" (reasons/api.py:6279, reasons/mcp_server.py:224, tests/test_outlist.py:70, …) refer to TMS propagation or dependency-directed backtracking, and a docs search for `[Tt]rigger` returns zero matches.
- `check-quotes-implements-context-sensitive-pairing` — extract_quotations pairs straight quotes via the `_can_open`/`_can_close` neighbor rules, so an inert mark like the inch character in `12" ruler` is ignored and shifts no other pairing.
- `check-stale-detects-staleness-by-hash` — reasons/check_stale.py decides staleness only by SHA-256 comparison (hash_file, hash_lines), and locate_pinned_lines relocates moved pins by hash equality across every line window, never by regex over content.
- `resolve-source-path-tries-ordered-roots` — resolve_source_path resolves a source string by trying the agent's repo first, then db_dir, then the repos dict keyed by the first path component, then ~/git/&lt;repo_name&gt;/&lt;rel_path&gt; as fallback.
