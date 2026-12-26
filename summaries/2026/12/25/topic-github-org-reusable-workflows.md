---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Understand how `jobs.<id>.uses` at the org level works so you can recognize the pattern

# Understanding `jobs.<id>.uses` — and why this repo has none of it

**Headline finding: this repo contains zero instances of the pattern you're trying to recognize.** Every one of the six `uses:` matches is a *step-level action reference*, not a *job-level reusable-workflow call*. That actually makes it a good teaching case — you can learn the pattern by seeing exactly what it *isn't*.

## The one `uses:` key, two positions

GitHub Actions overloads `uses:` across two YAML positions, and they do fundamentally different things:

| | Step-level `uses:` | Job-level `uses:` (the pattern) |
|---|---|---|
| YAML position | An item inside `jobs.<id>.steps:[]` | A direct child of the job ID |
| What it invokes | An **action** | A **reusable workflow** |
| Value shape | `owner/action@ref`, `./path/to/action`, `docker://image:tag` | `./.github/workflows/x.yml` (local) or `owner/repo/.github/workflows/x.yml@ref` (cross-repo) |
| Allowed siblings | `with:`, `env:`, `run:`, `name:`, `if:` | `with:`, `secrets:`, `needs:`, `strategy:`, `if:`, `permissions:` |
| Forbidden siblings | — | `steps:` and `runs-on:` (mutually exclusive with `uses:`) |

The single most reliable recognition rule: **a `uses:` value containing `.github/workflows/….yml` is, by definition, job-level** — steps *cannot* call workflows, only actions.

## Walking the evidence

All six matches are in `.github/workflows/tests.yml`, the only workflow file in the repo:

- **Line 17**: `- uses: actions/checkout@v4` — the leading `-` marks a list item, i.e., an entry under `steps:`. Value has no `.yml` and no `.github/workflows/` path → an action.
- **Line 20**: `uses: astral-sh/setup-uv@v5` — no dash on this line, but it's a continuation key of a step mapping (a sibling of `with:`), still inside a `steps:` block. Same `owner/action@ref` shape → an action.
- The identical pairs repeat at **lines 46/49** and **lines 63/66**, suggesting three jobs each with the same two-step prologue (checkout + uv setup). That's an inference — we only have grep lines, not the full file.

We can also conclude *deductively* that job-level `uses:` is absent:

1. Any job-level `uses:` would still produce a `uses:` line — the grep found all six, and all six are action refs.
2. Corroboration: the `\.github/workflows/` grep returned **zero matches**. Every job-level value — local (`./.github/workflows/…`) or remote (`org/repo/.github/workflows/…@ref`) — necessarily contains that substring.
3. The other half of the pattern: the `workflow_call` grep returned **zero matches**, so nothing in this repo is even *callable*.

That pair of greps is the audit technique worth remembering: **definitions** (`workflow_call`) and **call sites** (`uses: … .github/workflows/`) must both come up empty before you can claim a repo neither offers nor consumes reusable workflows.

## What the org-level form looks like

```yaml
jobs:
  tests:
    uses: acme/shared-ci/.github/workflows/pytest.yml@v1   # cross-repo, same org
    with:
      python-version: "3.12"
    secrets: inherit
```

Key mechanics to internalize:

- **The target must declare `on: workflow_call`** (with typed `inputs:` and `secrets:`). If it doesn't, the caller fails validation. This is why the zero `workflow_call` matches matter: `tests.yml` could not be invoked this way today.
- **`@ref` is mandatory for cross-repo references** (branch, tag, or SHA) and absent for local `./` references, which resolve from the caller's commit.
- **The org convention**: many orgs centralize workflows in an org-level `.github` repository (or a `shared-ci` repo), then reference them from every member repo — giving the doubled-path idiom `ORG/.github/.github/workflows/ci.yml@main`.
- **Access rules**: for private targets, the workflow-hosting repo must be configured (Settings → Actions → Access) to allow org/enterprise callers, and the calling actor needs read access.
- The called workflow owns its `runs-on:`; the caller can wrap the call in `strategy.matrix`, pass everything via `with:`/`secrets:` (`secrets: inherit` forwards all caller secrets), and read results via called-workflow outputs. Nesting is capped at four levels.
- The `GITHUB_TOKEN` inside the called workflow belongs to the **calling** repo — cross-repo side effects need a PAT or app token.

## What's missing from the observations

- **Full text of `tests.yml`** — job IDs, triggers (`on:`), and any matrix are unknown; the "three jobs" reading is inferred from the three checkout+setup-uv clusters.
- **Org context** — the org name and whether a `.github` or shared-CI repo exists. The org-level half of this pattern lives *outside* any single repo, so its absence from this repo's grep results is expected and uninformative.

One design note if you're tempted to apply the pattern here: the tripled prologue at lines 17–20, 46–49, and 63–66 is *intra-file* duplication. Reusable workflows (`jobs.<id>.uses`) pay off **across repos**; within one repo, a composite action (step-level `uses: ./path`) or a matrix is usually the right dedupe tool.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Read the full file to confirm the three inferred jobs, their IDs and triggers, and that all six `uses:` sit inside `steps:` blocks; the repeated checkout + setup-uv prologue (lines 17–20, 46–49, 63–66) is the natural refactor target.
- [general] `org-shared-workflow-repo` — Check whether your organization maintains a `.github` or shared-CI repo hosting reusable workflows; the org-level call sites (`uses: ORG/repo/.github/workflows/x.yml@ref`) live in *other* repos, never in the repo that defines them.
- [general] `composite-action-vs-reusable-workflow` — When to dedupe with a composite action (step-level `uses: ./path`, intra-repo) versus a reusable workflow (job-level `uses:`, cross-repo); the tests.yml duplication is a candidate for the former.
- [diff] `.github/workflows/tests.yml` — Sketch a diff adding `on: workflow_call` with typed inputs (e.g., `python-version`) so the file becomes callable, and compare that against hoisting it into an org-level repo.
- [general] `reusable-workflow-access-and-secrets` — How private reusable workflows are shared org-wide (target repo's Settings → Actions → Access) and how `secrets: inherit` differs from explicit `secrets:` mapping, including `GITHUB_TOKEN` scoping.

## Beliefs

- `every-uses-references-an-action` — All six `uses:` occurrences in `.github/workflows/tests.yml` (lines 17, 20, 46, 49, 63, 66) are step-level action references; the repo contains no job-level `uses:`.
- `tests-yml-lacks-workflow-call` — `.github/workflows/tests.yml` declares no `workflow_call` trigger, so no caller in this repo or any other can invoke it via `jobs.<id>.uses`.
- `repo-has-zero-reusable-call-sites` — No `uses:` value in the repo contains `.github/workflows/`, so there are no reusable-workflow call sites, local or cross-repo.
- `job-level-uses-excludes-steps-and-runs-on` — A job defined with `uses:` must not define `steps:` or `runs-on:`; runner selection lives entirely in the called workflow.
- `cross-repo-uses-requires-ref-suffix` — A cross-repo job-level `uses:` value must end in `@ref` (branch, tag, or SHA), while a local `./.github/workflows/x.yml` reference must not include one.
