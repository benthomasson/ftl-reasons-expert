---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Function: extract_smuggled_claim in reasons/repair.py

# `extract_smuggled_claim`

## Purpose

This is **LLM call 1** of the *search-and-link* repair pattern in a Truth Maintenance System (TMS). When the belief reviewer flags a derived belief as invalid because its conclusion asserts a fact its antecedents don't establish (a "smuggled premise"), this function asks an LLM to name that missing fact in a single sentence.

The extracted claim then serves as the search query for step 2: finding an existing premise in the network that supports the claim, so it can be wired in as the missing antecedent (see `find_matching_premises`, LLM call 2).

It exists because identifying *what's missing* between a conclusion and its antecedents is a semantic judgment that can't be computed from the dependency graph alone.

## Contract

**Preconditions:**
- `belief_context` should be a human-readable rendering of the flagged belief (callers produce it via `format_belief_for_review`)
- `review_comment` should be the reviewer's explanation of the invalidity
- `invoke_model` must be functional (network, credentials)
- Nothing enforces that the first two arguments are strings — `None` would silently render as literal `"None"` in the prompt

**Postconditions:**
- Returns a `str` — never `None`, never a dict
- Performs exactly one LLM invocation
- Mutates no state

**Invariants:**
- The parsing half is deterministic given a fixed response; the LLM half is not
- The parser's prefix list is coupled to the prompt's trailing `"Smuggled claim:"` cue — change one without the other and prefixed output leaks through

## Parameters

| Parameter | Type | Default | Notes |
|---|---|---|---|
| `belief_context` | `str` | required | Injected into the prompt's `## Invalid belief` section. An empty string yields a prompt with an empty section — the LLM will likely hallucinate. |
| `review_comment` | `str` | required | Injected into `## Review finding`. May be empty; the LLM then works from the belief text alone. |
| `model` | `str` | `"claude"` | Opaque identifier passed through to `invoke_model`; not validated here. |
| `timeout` | `int` (seconds) | `300` | Bounds the blocking LLM call. |

## Return Value

- **Success:** a single string, e.g. `"Node X revalidates cached entries after schema changes"`
- **Soft failure:** `""` — returned when the response is empty, whitespace-only, or contains only the `"Smuggled claim:"` prefix
- **Quirk:** any *non-empty* response is returned as the claim after cleaning — the parser never enforces the prompt's "one sentence, no preamble" instruction. Multi-sentence rambling passes through as-is. A literal two-character response `""` (two quote chars, `len == 2`) is returned as a truthy garbage claim because the quote-stripper requires `len > 2`.

Callers must handle **both** the `""` sentinel (soft failure) and exceptions from `invoke_model` (hard failure).

## Algorithm

1. **Build the prompt.** `EXTRACT_PROMPT.format(belief_context=..., review_comment=...)`. The template instructs the model to output *only* one concise sentence capturing what the conclusion assumes but the antecedents don't provide, ending with the cue `Smuggled claim:`. (Unlike `MATCH_PROMPT`/`TRIAGE_PROMPT`, this template contains no JSON braces, so plain `.format()` is safe.)
2. **Call the model.** `invoke_model(prompt, model=model, timeout=timeout)` — a blocking network call. Note this call returns plain text, not JSON, which is why the parser does text-cleaning rather than JSON decoding.
3. **Clean the response** via `parse_extract_response`:
   - Strip whitespace; empty → return `""`
   - Strip a leading `"Smuggled claim:"` prefix, case-insensitively (models sometimes echo the cue). Subtle quirk: the loop over two capitalization variants re-checks the already-stripped text, so it can strip the prefix **up to twice**.
   - Strip a matched pair of surrounding quotes (single or double), only if `len(text) > 2` and first char == last char
4. **Return** the cleaned string.

## Side Effects

- One external, blocking LLM call — network I/O, up to `timeout` seconds, monetary cost, nondeterministic output
- No database writes, no shared-state mutation, no logging (the orchestrators print "Extracting smuggled claim..." to stderr themselves)

## Error Handling

- **No try/except here.** Anything `invoke_model` raises (network errors, timeouts, API errors) propagates to the caller.
- Soft failures are signaled by return value, not exception: unusable/empty responses become `""`.
- There is no plausibility validation — a confident, wrong claim is indistinguishable from a correct one at this layer.

## Usage Patterns

Called in exactly two places, both as the first step of search-and-link:

- `_do_search_and_link()` — invoked when the `repair_beliefs` triage orchestrator selects the `search_and_link` pattern. It short-circuits with status `"extraction_failed"` if the claim is empty.
- `repair_smuggled_beliefs()` — the standalone search-and-link orchestrator; same empty-check with `"extraction_failed"` status.

Typical call:

```python
belief_context = format_belief_for_review(belief_id, nodes)
try:
    claim = extract_smuggled_claim(belief_context, comment,
                                   model=model, timeout=timeout)
    if not claim:
        # soft failure — record and move on
except Exception:
    # hard failure — invoke_model blew up
```

The claim is then fed to `search_fn(claim, ...)` as a network search query, so callers implicitly assume the claim works as a search string.

## Dependencies

- `EXTRACT_PROMPT` — module-level template (same file)
- `parse_extract_response` — sibling function (same file)
- `invoke_model` — from `.llm`; this function knows nothing about transport, retries, or auth
- Indirect: `format_belief_for_review` from `.review` produces the standard `belief_context` input

**Assumptions not enforced by the type system:**
- `invoke_model` returns a `str` — a non-string response crashes `parse_extract_response` with `AttributeError` on `.strip()`
- Parameters are strings; `None` renders as `"None"` in the prompt
- The LLM honors the "one sentence" instruction; nothing validates it downstream
- The model identifier (`"claude"`) is meaningful to `invoke_model`

---

## Topics to Explore

- [function] `reasons/repair.py:parse_extract_response` — The defensive cleaner; note the double-prefix-strip quirk and the `len > 2` quote condition
- [function] `reasons/llm.py:invoke_model` — The actual LLM client: its retry behavior, timeout semantics, and exception surface, which this function passes through blindly
- [function] `reasons/repair.py:find_matching_premises` — LLM call 2, which consumes this function's output and matches it against candidate premises as JSON
- [function] `reasons/repair.py:_do_search_and_link` — The full search-and-link flow showing how the claim becomes a search query and (eventually) a new justification
- [file] `tests/test_repair.py` — How the LLM boundary is mocked in tests, which reveals the expected response shapes

## Beliefs

- `search-and-link-requires-extract-smuggled-claim` — The search-and-link repair pattern always runs `extract_smuggled_claim` as its first LLM call before searching for or matching premises.
- `extract-smuggled-claim-produces-claim-or-empty-sentinel` — `extract_smuggled_claim` always returns a `str`; the empty string is the failure sentinel, and callers must check `if not claim` before proceeding.
- `extract-smuggled-claim-propagates-invoke-model-exceptions` — Exceptions from `invoke_model` propagate uncaught through this function; only empty or prefix-only responses are converted to the `""` sentinel.
- `parse-extract-response-requires-str-response` — `parse_extract_response` assumes `invoke_model` returns a `str` and will raise `AttributeError` on `.strip()` if given any other type.
- `parse-extract-response-strips-prompt-cue-and-quotes` — The parser strips a leading "Smuggled claim:" prefix (case-insensitively, up to twice) and a matched pair of surrounding quotes, coupling it to the prompt's trailing cue.
