---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Where the `<domain>-expert` convention is documented (SKILL.md, README) and whether any tooling enforces it

# Where `<domain>-expert` is documented — and whether tooling enforces it

## Bottom line

The `<domain>-expert` convention is **not documented as a convention** anywhere in this repository, and **no tooling enforces it**. It exists only as an implicit pattern visible in example names, comments, and HuggingFace-repo helper docstrings. Neither the README nor a skill file declares "name your agents/skills `<domain>-expert`".

---

## 1. Documentation surfaces

### README.md — says nothing about the convention

`read_readme_start` returns essentially the whole file (199 total lines, 198 returned). The only "expert" hit is:

- `README.md:105` — `# Retracted: beliefs-improve-accuracy, engineering-intuition-unreliable, beliefs-beat-expert-prompting, ...`

That is a **node ID inside example command output**, not a naming-convention statement. There is no section defining `<domain>-expert`, no rule about which commands consume it, and no worked example of creating a `foo-expert` skill or agent.

### SKILL.md — the repo's only skill file, and it is about `reasons`, not `-expert`

`list_claude_skills` shows `.claude/skills` contains exactly one entry: `reasons/SKILL.md`. There is **no** `<domain>-expert/SKILL.md` anywhere.

The pattern hit at `.claude/skills/reasons/SKILL.md:8` is inconclusive: the excerpt shown is

> "You are managing a dependency network using the `reasons` CLI tool. Unlike `beliefs` (which tracks independent facts for"

— truncated before the matched word, and it is describing the `reasons` skill's role, not the `-expert` naming convention. Even if the full line mentions "expert knowledge", it is a skill description, not a naming spec.

### Where it actually appears — docstrings, comments, tests

The convention is *shown by example* only:

| Location | What it says |
|---|---|
| `reasons/hf.py:30` | Docstring: `` - ``ddia-expert`` → ``EEM-Hub/ddia-expert`` (default org) `` — demonstrates a bare `-expert` name being resolved into an org-qualified repo ID |
| `reasons/import_agent.py:14–17` | Usage docstring examples: `reasons import-agent aap-expert ~/git/aap-expert/beliefs.md`, `reasons import-agent rhel-expert …`, `reasons sync-agent aap-expert …` |
| `reasons/derive.py:316` | Comment: `# Group by prefix (original code-expert behavior)` |
| `reasons/derive.py:511` | String `"Each agent is an expert on a different codebase or domain."` — role semantics, not a naming rule |
| `reasons/check_stale.py:31` | Comment: `db_dir (for expert repos where sources live next …)` |

None of these is a normative statement of the form "names must end in `-expert`." They are all either illustrative examples or implementation commentary.

### Tests use the shape, but prove nothing about enforcement

- `tests/test_hf_default_org.py:40,49,52` — `resolve_repo_id("ddia-expert")`, `"ddia-expert/"`, `"  ddia-expert  "` → `"EEM-Hub/ddia-expert"`
- `tests/test_export_card.py:56,59,237` — project names `my-expert`, `k8s-ops-expert`
- `tests/test_check_stale.py:57,88` — a tmp dir literally named `"expert"`

These exercise *name handling* (whitespace stripping, trailing slash, default org, front-matter round-trip), not suffix validation. No test asserts that a name lacking `-expert` is rejected.

---

## 2. Enforcement — none found

Three independent checks all come back empty or negative:

1. **No code reads `SKILL.md`.** `find_skill_md_references_in_code` (pattern `SKILL\.md`) → `total_count: 0`. So there is no loader, linter, or CI step that inspects skill files — the `<name>/SKILL.md` layout is not consumed by any in-repo tooling.

2. **CI ignores the convention.** `find_expert_in_workflows` → `total_count: 0`, and the only workflow is `.github/workflows/tests.yml`. Nothing in CI greps for `-expert` names or fails on non-conforming ones.

3. **Python code references are documentation/transformation, not validation.** The strongest candidate is `reasons/hf.py` (`resolve_repo_id`), which clearly *operates on* `-expert` names — see `tests/test_hf_default_org.py` where `ddia-expert` → `EEM-Hub/ddia-expert`. But that is **default-org resolution** for bare names, not a suffix rule: the docstring shows a name being *prefixed* with `EEM-Hub/`, and the test inputs all happen to already end in `-expert`. Nothing shown rejects `foo`, `foo-agent`, or `foo_expert`.

The only other candidate, `reasons/derive.py:316` ("original code-expert behavior"), is a prefix-based grouping comment — it groups by prefix, not by `-expert` suffix.

### What's missing to be certain

- The body of `resolve_repo_id` in `reasons/hf.py` is not shown — only its docstring and tests. To definitively rule out suffix enforcement we would need to read the function itself (does it validate `name.endswith("-expert")`? The test coverage suggests not, but confirm).
- Whether `.claude/skills/` is consumed by some *external* harness (not in this repo) that expects `<domain>-expert/SKILL.md` — no evidence in the observations either way.

---

## 3. Summary for your colleague

- **Documented as a convention?** No — not in `README.md` (only incidental `beliefs-beat-expert-prompting` at line 105) and not in `.claude/skills/reasons/SKILL.md`.
- **Demonstrated by example?** Yes — `reasons/import_agent.py:14–17` and `reasons/hf.py:30` show `aap-expert`, `rhel-expert`, `ddia-expert` as the intended shape, and tests exercise those names.
- **Enforced by tooling?** No. Zero `SKILL.md` references in code, zero `expert` hits in workflows, and no validation logic visible in the Python matches (only default-org prefixing in `reasons/hf.py`).
- **Consequence:** the suffix is a social/documentation convention carried by example names. Renaming `aap-expert` to `aap` would not break any test or CI step observed here.

## Topics to Explore

- [function] `reasons/hf.py:resolve_repo_id` — Confirm it only prepends `EEM-Hub/` for bare names and does not validate/reset the `-expert` suffix
- [file] `.claude/skills/reasons/SKILL.md` — Read the full line 8 context (observation was truncated) to see if the skill description states any naming rule
- [file] `reasons/derive.py` — Inspect the strings emitted around lines 316 and 511 to see whether guidance is delivered to users/agents about `<domain>-expert` naming
- [file] `reasons/import_agent.py` — Check whether agent names are parsed/split on the `-expert` suffix or passed through verbatim
- [repo] `ftl-reasons` (external) — The real `-expert` agent repos (e.g. `ddia-expert`, `aap-expert` on HuggingFace) may document the convention that this library only illustrates

## Beliefs

- `claude-skills-dir-has-only-reasons-skill` — `.claude/skills` contains exactly one skill directory, `reasons/SKILL.md`; no `<domain>-expert` skill exists in the repo.
- `no-tooling-reads-skill-md` — A search for `SKILL.md` across Python code returns zero matches, so no in-repo tooling loads or validates skill files.
- `ci-workflows-ignore-expert-naming` — The sole workflow, `.github/workflows/tests.yml`, contains no occurrence of `expert`, so naming is not CI-enforced.
- `hf-default-org-resolves-bare-names` — `reasons/hf.py` maps a bare `ddia-expert` to `EEM-Hub/ddia-expert` (docstring line 30; asserted in `tests/test_hf_default_org.py:40`), i.e. default-org prefixing, not suffix validation.
- `expert-suffix-appears-only-in-examples-and-comments` — Every `-expert` string in Python is a docstring example (`import_agent.py:14–17`, `hf.py:30`), a comment (`derive.py:316`, `check_stale.py:31`), or a test fixture, not a validation rule.
