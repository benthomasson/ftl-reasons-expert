---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: Decide whether non-model URLs should be rejected, accepted for download only, or fully supported with type-aware create/upload APIs.

# Decision: Reject, Download-Only, or Full Type-Aware Support for Non-Model HF URLs?

**Recommendation: Option B — accept non-model URLs for download, reject them explicitly in `create_repo`/`upload_file`, and leave a parameterized path to full support (Option C) for later.**

The short version: the current code is *accidentally permissive on read and silently broken on write*, which is the worst of all worlds. Read paths fail safely; write paths produce misleading errors or undefined behavior. Below is the evidence.

*(Line numbers are counted from the observation content, which reports `start_line: 0`; treat them as ±1.)*

## Where repo type is (and isn't) handled today

`reasons/hf.py` has exactly four public functions, and repo type is handled inconsistently across them:

| Function | Lines | Repo-type awareness |
|---|---|---|
| `resolve_repo_id` | ~26–45 | **None** — splits on the literal `"huggingface.co/"` (~line 38) and returns whatever follows |
| `download_network` | ~56–88 | **Implicit model** — builds `{HF_BASE}/{parsed_id}/resolve/main/network.json` (~line 67) |
| `create_repo` | ~91–130 | **Hardcoded model** — payload includes `"type": "model"` (~line 103) |
| `upload_file` | ~133–165 | **Hardcoded model** — URL path segment is literally `/api/models/` (~line 144) |

The key architectural fact: **repo type is only knowable from URL-form inputs**. `resolve_repo_id("user/repo")` can't tell you whether that's a model or dataset repo without a network call. But a URL like `https://huggingface.co/datasets/user/repo` *does* carry the type — and the current parser throws it away by naive host-stripping.

## Tracing a non-model URL through each path

**Download — works by accident.** `download_network("https://huggingface.co/datasets/user/repo")` → parsed id `datasets/user/repo` → URL `https://huggingface.co/datasets/user/repo/resolve/main/network.json`. That happens to be the *correct* dataset resolve URL, purely because the prefix passes through. Same for `/spaces/`. Two warts remain:

- The `repo_id` metadata is polluted: `api.import_hf` returns `result["repo_id"]` (pinned by `test_import_hf_with_url`), which would be `"datasets/user/repo"` instead of `"user/repo"` — inconsistent with the model-URL case.
- The asymmetry: repo-id-form inputs (`"user/repo"`) can *only ever* produce model URLs, so datasets are reachable only via full URLs. Undocumented, untested.

**Create — misleading failure or undefined behavior.** `create_repo` does `org, name = parsed_id.split("/", 1)` (~line 97). For `datasets/user/repo` that yields `org="datasets"`, `name="user/repo"`, and it POSTs a request to create a *model* repo named `user/repo` under an org literally called `datasets`. If you don't own that org, you get the 401 branch (~line 121) → `"Authentication failed. Run 'huggingface-cli login'..."` — **misleading, because your token is fine**. The 409 "already exists" swallow (~line 119–120) compounds the confusion.

**Upload — opaque failure.** `upload_file` PUTs to `/api/models/datasets/user/repo/upload/main/network.json` → 404 → generic `"Failed to upload ... HTTP 404"` (~line 163–165). No hint that the problem is repo type.

Adjacent parsing bugs in the same function: `https://hf.co/user/repo` (valid HF short domain) raises `ValueError("Not a HuggingFace URL")` — a factually wrong message. URLs with trailing paths (`.../tree/main`, `.../blob/main/network.json`) parse to garbage repo ids like `user/repo/tree/main`.

## What the tests pin — and what they don't

`tests/test_import_hf.py` (183 lines, fully observed) pins:

- URL-form download is an intended, tested feature (`TestDownloadNetwork.test_url_input`, `TestImportHfApi.test_import_hf_with_url`, ~lines 176–183).
- Non-HF URLs raise `ValueError` (`test_non_hf_url_raises`, ~line 53).
- Every test uses **model-form** URLs. Zero tests exercise `/datasets/` or `/spaces/`.

Critically: **there are no tests for `create_repo` or `upload_file` anywhere in the observed test file**. The entire publish path — half of the module's stated purpose ("Download *and publish* belief networks", line 0) — is unpinned. Whatever we decide, we're free to decide it, but we must add tests.

Note also that `reasons_lib/hf.py` re-exports via `import *`, so `create_repo`/`upload_file` are part of the *public* shim surface (underscore names like `_parse_repo_id` are not). Any signature change is a backwards-compat concern for a project that explicitly maintains a compat shim.

## Weighing the three options

**A — Reject everywhere.** Forbids a download that already works, fails safely (404 → clear `RuntimeError` from `download_network`'s handler at ~line 84), and is tested behavior. Rejection can only be enforced on URL-form inputs anyway (repo-id form carries no type). Strictest contract, but it sacrifices capability for no safety gain.

**B — Download-only (recommended).** Read paths stay liberal; write paths become strict. `create_repo`/`upload_file` raise an early `ValueError` — *before any HTTP call* — when the resolved id carries a `datasets/` or `spaces/` prefix, naming the input and stating that only model repos are supported for publish. Converts today's misleading 401 / opaque 404 into a deterministic local error. Cheap, non-breaking for all model-repo users, testable without network mocks beyond what exists.

**C — Full type-aware support.** Genuinely cheap mechanically: parameterize `"type": "model"` (~line 103) and `/api/models/` (~line 144) with a `repo_type: str = "model"` argument — HF's API namespaces mirror each other (`/api/datasets/`, `/api/spaces/`). The real costs are (a) `resolve_repo_id` returns a bare `str` and every consumer plus the shim and tests depend on that, so surfacing type means a new function or breaking change; (b) writing test coverage for flows with zero evidence of demand. The module's design signals model-repos-as-the-model: `DEFAULT_HF_ORG = "EEM-Hub"` (~line 10), the `ddia-expert` docstring example, `network.json` as the single artifact. YAGNI applies — but design so C is a small diff later.

Note that **all three options share the same first step**: teach the parser to recognize `/datasets/` and `/spaces/` prefixes (and ideally `hf.co` and trailing path segments). The options differ only in what happens *after* parsing. The clean decomposition is: **`resolve_repo_id` surfaces type; `download_network` ignores it; `create_repo`/`upload_file` enforce model-only** (or accept `repo_type`). Parse ≠ enforce.

## What the observations can't tell us

Two of the gathered observations are demonstrably unreliable: `hf_url_parsing_sites` (`huggingface\.co|hf\.co`) and `create_upload_and_repo_type_references` (`create_repo|upload|...`) both report **0 matches**, yet `reasons/hf.py` in the same observation set contains `HF_BASE = "https://huggingface.co"` (~line 9) and defines `create_repo`/`upload_file`. Treat those searches as broken (stale index or wrong scope). Consequently we have **no visibility into the callers** of `create_repo`/`upload_file`. Missing:

1. **`reasons/api.py`** — `api.import_hf` exists (per tests), but is there a `publish_hf` counterpart? That determines the blast radius of adding validation or parameters.
2. **`reasons/cli.py`** — CLAUDE.md's command list includes *no* HF commands, and its project structure omits `reasons/hf.py` entirely. Either HF is API/LangGraph-only or the docs are stale.
3. **Publish-path tests** — none observed; if a `tests/test_publish_hf.py` exists, it wasn't surfaced.
4. **Requirements for non-model repos** — nothing observed indicates anyone wants to publish to datasets/spaces.

The recommendation is robust to these gaps: Option B's changes are additive and non-breaking for every model-repo user, and the missing caller information only affects *how much* test coverage we need to add, not *which* option to pick.

---

## Topics to Explore

- [file] `reasons/api.py` — Find `import_hf` and any publish counterpart; this determines whether `create_repo`/`upload_file` have callers whose behavior would change under new validation
- [function] `reasons/hf.py:resolve_repo_id` — The single choke point all three options must modify; audit its handling of `hf.co`, `/datasets/`, `/spaces/`, and trailing paths like `/tree/main`
- [file] `reasons/cli.py` — Confirm whether import/publish are CLI-exposed or API-only, which shapes how error messages should read
- [repo] `huggingface/huggingface_hub` — Compare the endpoints used here (`/api/repos/create`, PUT `.../upload/main/...`) against the reference client to validate the type-scoped API paths for datasets and spaces
- [general] `repo-type-detection-strategy` — Decide whether repo type comes only from URL prefixes or requires an API probe; this sets how strict any rejection can be for repo-id-form inputs

## Beliefs

- `create-repo-hardcodes-model-type` — `create_repo` posts `"type": "model"` to `/api/repos/create` (reasons/hf.py ~line 103), so it cannot create dataset or space repos regardless of input
- `upload-file-hardcodes-model-endpoint` — `upload_file` PUTs to `/api/models/{repo_id}/upload/main/{path}` (reasons/hf.py ~line 144), so any dataset/space repo id yields a generic 404 RuntimeError
- `host-split-parsing-enables-non-model-download` — Dataset and space URLs download successfully only because their `/datasets/` or `/spaces/` prefix passes through the naive host-split into the resolve URL; repo-id-form inputs can only ever produce model-repo URLs
- `resolve-repo-id-rejects-hf-co-urls` — `https://hf.co/user/repo` raises `ValueError("Not a HuggingFace URL: ...")` because `resolve_repo_id` splits only on the literal `"huggingface.co/"`, despite hf.co being a valid HF domain
- `publish-path-lacks-test-coverage` — `tests/test_import_hf.py` (183 lines, fully observed) contains no test for `create_repo` or `upload_file`; every publish-path behavior is currently unpinned
