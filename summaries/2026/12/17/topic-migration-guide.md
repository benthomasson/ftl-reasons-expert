---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: Look for a README/docs migration section explaining how users should move from `rms` to `reasons` and `reasons_lib`.

## Finding: no migration section exists

A dedicated README/docs section explaining how users should move from `rms` to `reasons` / `reasons_lib` is **not present** in any of the observed documents. What exists instead is scattered, one-line context.

### What the searches actually show

| Query | Result | Verdict |
|---|---|---|
| `rms` in markdown | 7 matches, only **2 are real** — `CHANGELOG.md:109` and `CLAUDE.md:98`. The rest are substring false positives ("fo**rms**", "te**rms**", "Re**asons**" at `CLAUDE.md:5`). | No dedicated section. |
| `migrat` in markdown | 1 match — `.claude/skills/reasons/SKILL.md:127` | **Different migration**: `beliefs` → `reasons` via `reasons import-beliefs`, not `rms` → `reasons`. |
| `reasons_lib` in markdown | 3 matches — `CHANGELOG.md:136`, `CLAUDE.md:24`, `CLAUDE.md:35` | Internal notes only; **no user-facing guidance**. |

Critically, `README.md` (all 244 lines returned) contains **zero** occurrences of `rms` or `reasons_lib`. Its install section only documents `pip install ftl-reasons` / `uv tool install ftl-reasons` / `uvx ftl-reasons <command>`, with no note that an earlier `rms` name existed or that a `reasons_lib` alias is still supported.

### The only migration-adjacent content

- **`CHANGELOG.md:109`** (under `[0.3.0] - 2026-03-23`, "Changed"): *"Renamed from `rms` to `reasons` (CLI, library, package) based on 5pp LLM accuracy improvement in ablation study"* — a rationale, not upgrade instructions.
- **`CLAUDE.md:24`** — `reasons/` is importable as `import reasons` (*"also aliased as reasons_lib for backwards compat"*).
- **`CLAUDE.md:35`** — `reasons_lib/` is *"backwards-compat shim — re-exports from reasons/"*.
- **`CLAUDE.md:98`** — internal note on the naming rationale ("5pp accuracy improvement in ablation study").
- **`.claude/skills/reasons/SKILL.md:118,127`** — documents `reasons import-beliefs path/to/beliefs.md`, which migrates the **`beliefs` CLI registry format**, not the `rms` package. Line 127 explicitly says *"migrate research registries from `beliefs` to `reasons`"* — this is a common trap for readers looking for `rms` guidance.

### Why this is a real gap (not just a search miss)

1. **Package name changed on PyPI**: users with `pip install rms` can't just upgrade; they need `ftl-reasons`. Nothing documents this.
2. **Library import path**: `reasons_lib` is still a live shim (`CLAUDE.md:35`), yet `README.md` never mentions it, and the `[0.1.0]` changelog entry (`CHANGELOG.md:136`) already references `reasons_lib.api` — implying the shim predates the 0.3.0 rename. The history is only recoverable from changelog archaeology.
3. **CLI invocation**: `SKILL.md:25–27` offers three ways to run (`reasons`, `uv run reasons`, `uvx --from ftl-reasons reasons`), but none orient an existing `rms` CLI user.
4. **No deprecation timeline**: nothing states when/if `reasons_lib` will go away, or whether `rms` entry points still resolve.

### What a proper section would contain (currently absent everywhere)

- PyPI package rename: `rms` → `ftl-reasons` and the new install command.
- CLI binary rename: `rms <cmd>` → `reasons <cmd>`.
- Import path: `from reasons_lib import …` → `import reasons` (shim explanation / timeline).
- Any breaking flags or DB filename changes (e.g. a `rms.db` → `reasons.db` rename is implied by `README.md`'s "reasons init", but never confirmed).

**Bottom line:** the rename is recorded, but a *migration guide* is not. The only "migration" doc in the repo is `SKILL.md:127`, and it is for a different tool (`beliefs`).

## Topics to Explore

- [file] `CHANGELOG.md` — Verify the 0.3.0 entry is the only rename note and confirm whether `rms` was ever a public PyPI release (would determine urgency of a migration doc).
- [file] `reasons_lib/__init__.py` — Confirm the backwards-compat shim actually re-exports the public API, as claimed in `CLAUDE.md:35`.
- [file] `.claude/skills/reasons/SKILL.md` — Read lines 114–130 to see the full `beliefs` → `reasons` migration story, which is often mistaken for the `rms` migration.
- [general] `migration-doc-gap` — Draft a README "Upgrading from `rms`" section covering package, CLI, import path, and DB filename (`rms.db` → `reasons.db`).
- [file] `README.md` — Reconcile install commands: README says `uvx ftl-reasons <command>` while `SKILL.md:27` says `uvx --from ftl-reasons reasons`, a consistency issue worth fixing alongside the migration doc.

## Beliefs

- `no-rms-to-reasons-migration-doc` — Markdown docs contain no section on migrating from `rms` to `reasons`/`reasons_lib`; the rename is recorded only as a one-line `CHANGELOG.md:109` entry under 0.3.0.
- `reasons-lib-is-a-backwards-compat-shim` — `reasons_lib/` re-exports from `reasons/`, so `import reasons_lib` (and `reasons_lib.api`) remains valid against the new package (`CLAUDE.md:35`).
- `import-beliefs-documents-a-beliefs-to-reasons-migration-not-rms-to-reasons` — The only `migrat*` match in markdown (`SKILL.md:127`) covers migrating `beliefs` registries via `reasons import-beliefs`, which is a different concern from the `rms` rename.
- `readme-has-zero-rms-or-reasons-lib-mentions` — All 244 lines of `README.md` were returned and contain no reference to `rms` or `reasons_lib`, so users reading the README alone would never learn an older name existed.
- `rms-rename-rationale-is-5pp-llm-accuracy` — Both `CHANGELOG.md:109` and `CLAUDE.md:98` attribute the `rms` → `reasons` rename to a 5pp LLM accuracy improvement observed in an ablation study.
