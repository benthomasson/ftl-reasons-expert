---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Topic: The `--exhaust` loop in `cmd_derive` treats `0` as saturation, `>0` as progress, and `-1` as fatal — investigate edge cases (e.g. `--dry-run --exhaust`, `--auto` off in a single round, all-proposals-rejected rounds).

## Bottom line

The `--exhaust` loop is using a **three-state sentinel return code** from each derive round:

- `> 0` — the round made progress; keep going
- `0` — saturation/fixed point; stop successfully
- `-1` — fatal error; stop and fail

That contract is clean only if `0` always means “no further derivations are possible.” The edge cases you named are dangerous because each can produce `0` — or fail to produce `0` — for reasons unrelated to true saturation.

> Caveat: the provided `reasons/cli.py` snippet only returns lines 1–500, while `cmd_derive` is at `reasons/cli.py:1858`. The supplied `reasons/derive.py` snippet also stops at line 500, before `validate_proposals` / `apply_proposals`. So I can identify the call sites and the implied contract, but I cannot verify the exact loop body or the exact expression that computes the sentinel. The helper referenced at `reasons/cli.py:1684` is the key missing piece.

## Where the loop lives

Relevant observed call sites:

- `reasons/cli.py:1858` — `def cmd_derive(args):`
- `reasons/cli.py:1926` — `if args.exhaust:` — the branch that chooses looped exhaust mode vs single-round mode
- `reasons/cli.py:1684` — comment: “Used by cmd_derive for both single-round and --exhaust mode.” This is almost certainly the single-round helper whose return code drives the loop.
- `reasons/cli.py:1808` — `if args.auto or args.exhaust:` — exhaust is treated as an auto-apply trigger, at least in this helper branch.
- `reasons/cli.py:1907` — `"exhaust": args.exhaust,` — report state records exhaust mode.
- `reasons/cli.py:1850` — `"exhaust": report_state["exhaust"],` — round helper copies exhaust state into its report.
- `reasons/cli.py:3663` — `--exhaust` is a `store_true` flag.
- `reasons/cli.py:3666` — `--max-rounds` default is 10.
- `reasons/cli.py:3674` — `--focus` rotates one cluster per round in exhaust mode.

The existing exhaust test at `tests/test_derive.py:985` runs `derive --exhaust --report-dir ...`, and `tests/test_derive.py:1013` asserts `report["exhaust"] is True`. That test verifies report shape, not the sentinel loop semantics.

## Edge-case analysis

| Case | What the loop may see | Risk |
|---|---:|---|
| `--dry-run --exhaust` | Likely `> 0` if proposals are counted, but DB state never changes | Repeats same round until `--max-rounds`, duplicates proposals, wastes LLM calls, and may report “exhausted” when it was only bounded |
| `--auto` off, single round | One helper call, probably `0` because nothing was applied | Fine if it exits after one round; bad if the helper uses “valid proposals” as progress |
| `--auto` off with `--exhaust` | `reasons/cli.py:1808` suggests exhaust alone enables auto-apply | Surprising if users expect `--exhaust` to respect `--auto`; if it does respect `--auto`, exhaust stops immediately at `0` |
| all proposals rejected | `validate_proposals` returns zero valid proposals → `0` | Treated as global saturation; may prevent `--focus` rotation from trying another cluster |
| fatal LLM/parse error | `-1` | Must be checked explicitly before truthiness; in Python `-1` is truthy |
| max rounds reached | Loop ends without saturation | Exit/report should distinguish “max rounds” from “saturated”; otherwise users think no more derivations exist |

### 1. `--dry-run --exhaust`

`--dry-run` almost certainly means “validate/print proposals but do not mutate the database.” The sentinel loop assumes a round either changes network state or proves no further change is possible.

If the round helper returns `> 0` because it counted parsed or validated proposals, but dry-run prevents applying them, then every round sees the same input network. The loop will keep producing the same proposals until `--max-rounds` — default 10 at `reasons/cli.py:3666`. That is bounded, but semantically wrong: it is not exhausting the network, it is exhausting the same dry-run round.

If instead the helper returns `0` because no DB writes happened, then `--exhaust --dry-run` stops after one round. That is safer, but also not really “exhaust”: it never explores what successive rounds would discover.

The right behavior is probably one of:

1. `--dry-run --exhaust` should run exactly one round and clearly report “dry-run: not exhausting,” or
2. exhaust should maintain an in-memory proposal overlay so each round sees prior dry-run proposals as if applied, without touching the DB.

The current sentinel contract cannot distinguish “no more derivations” from “not applying anything.”

### 2. `--auto` off in a single round

Without `--exhaust`, `cmd_derive` should not loop. The branch at `reasons/cli.py:1926` only enters exhaust mode when `args.exhaust` is true, so a single round with `--auto` off is structurally safe.

The concern is the helper behavior at `reasons/cli.py:1808`:

```python
if args.auto or args.exhaust:
```

This means `--exhaust` is treated like `--auto` for whatever branch that guards — likely applying proposals. So `--exhaust --auto` off is not a validation-only loop; exhaust itself implies apply behavior. If that is intentional, document it. If users expect `--exhaust` to mean “iterate, but still only write proposals unless `--auto` is set,” this line is a bug.

If someone later “fixes” that line to respect `--auto`, then `--exhaust` with `--auto` off would return `0` immediately because no proposals were applied. The loop would interpret that as saturation and stop after one round. So the semantics of `--exhaust` and `--auto` need to be explicit in the contract.

### 3. All-proposals-rejected rounds

`validate_proposals` in `reasons/derive.py` is tested to return `(valid, skipped)`. For example, the tests around `test_validate_proposals_missing_antecedent`, `test_validate_proposals_min_antecedents`, and `test_validate_proposals_already_exists` in `tests/test_derive.py` show that a round can legitimately produce proposals while zero of them survive validation.

If the round helper returns the count of **valid/applied** proposals, all-rejected means `0`, and the loop stops as saturation. That avoids an infinite loop, because the prompt state did not change and the next round would likely produce the same rejected proposals.

But there is a subtle exhaust-mode problem: `--focus` rotates one cluster per round at `reasons/cli.py:3674`. If round 1 focuses cluster A, all proposals are rejected, and the loop stops at `0`, it never reaches round 2 to rotate to cluster B. The loop is treating a **local zero** as **global saturation**. If the intent is to exhaust across clusters, `0` should probably mean “no progress in this focused round,” not “no progress anywhere.” You would need a separate global saturation signal, or continue until all focused clusters have been tried.

At minimum, the report should distinguish:

- no proposals parsed,
- proposals parsed but all rejected,
- proposals applied but no new nodes.

### 4. Fatal `-1`

The fatal sentinel must be checked explicitly:

```python
if rc == -1:
    print(..., file=sys.stderr)
    sys.exit(1)
elif rc == 0:
    break
elif rc > 0:
    rounds += 1
```

A common bug would be:

```python
while rc:
    ...
```

In Python, `-1` is truthy, so a fatal error would be treated as progress and the loop would continue. The contract only works if the loop branches on `rc < 0`, `rc == 0`, and `rc > 0`, not on truthiness.

Also verify that LLM failures, parse failures, or `apply_proposals` exceptions are normalized to `-1` rather than caught and converted to `0`. If an exception is swallowed and returns `0`, `--exhaust` exits successfully and reports saturation after a failed round.

### 5. Max rounds and report semantics

`--max-rounds` defaults to 10 at `reasons/cli.py:3666`. If the loop exits because it hit 10 rounds, that is not the same as saturation. The report should include a stop reason such as:

- `saturated`
- `max-rounds`
- `dry-run`
- `fatal`
- `all-proposals-rejected`

The observed report state only carries `"exhaust": True` at `reasons/cli.py:1907` and `reasons/cli.py:1850`; it is not clear that it carries enough information to distinguish these cases. The existing test at `tests/test_derive.py:985` only checks that rounds are reported and `exhaust` is true, so none of these edge cases are covered.

## What I would verify next in the actual code

I would inspect the body of the helper around `reasons/cli.py:1684–1856` and `cmd_derive` around `reasons/cli.py:1858–1935`, specifically:

1. What exactly is returned for `0`, positive, and `-1`?
2. Does the positive count include parsed proposals, validated proposals, or applied proposals?
3. Does `--dry-run` alter the return code?
4. Does `--exhaust` imply apply behavior, or does it respect `--auto`?
5. Does the loop use `while rc:` or explicit comparisons?
6. Does the report record why the loop stopped?

Without those sections, the exact bug is unconfirmed, but the edge-case risks are clear from the call sites.

## Topics to Explore

- [function] `reasons/cli.py:cmd_derive` — Contains the `--exhaust` branch at line 1926 and report construction at line 1907; inspect the actual loop and sentinel checks.
- [function] `reasons/cli.py:1684` — The single-round helper used by both single-round and exhaust mode; its return value is the contract the loop depends on.
- [function] `reasons/derive.py:validate_proposals` — Returns `(valid, skipped)` and determines whether an all-rejected round becomes a `0` saturation signal.
- [function] `reasons/derive.py:apply_proposals` — Confirms whether the progress count is based on applied proposals or merely parsed proposals.
- [file] `tests/test_derive.py` — Existing exhaust test at line 985 only checks report shape; add tests for `--dry-run --exhaust`, all-rejected rounds, and fatal sentinels.

## Beliefs

- `cli-exhaust-flag-is-store-true` — `--exhaust` is defined as a boolean `action="store_true"` flag at `reasons/cli.py:3663`.
- `cli-exhaust-report-propagates-flag` — The derive report records `exhaust` from `args.exhaust` at `reasons/cli.py:1907` and copies `report_state["exhaust"]` at `reasons/cli.py:1850`.
- `cli-exhaust-is-treated-as-auto-apply` — The helper branch at `reasons/cli.py:1808` uses `if args.auto or args.exhaust:`, so exhaust mode shares auto-apply behavior in that branch.
- `derive-validation-returns-valid-and-skipped` — `validate_proposals` returns a valid list and a skipped list; tests assert invalid proposals are placed in the skipped list.
- `exhaust-test-only-checks-report-shape` — The observed exhaust test at `tests/test_derive.py:985` asserts report contents such as `exhaust is True` at line 1013, not loop stop semantics.
