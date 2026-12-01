# Independent review, round 3: structural refactor

You are a fresh, independent, READ-ONLY reviewer. Do not edit any file except your report.
Do not trust `implementation-report.md` or any earlier review. Verify every claim yourself.

## Read first

1. `.trellis/tasks/11-29-gemini-decision-api/check.jsonl` and every spec file it lists.
2. `prd.md`, `design.md` in the same task directory. They were revised for this refactor. R3, R5, R6, AC3, AC4 and design sections 2 and 3 define the target shape.
3. `research/google-decisions-api-spec.md`.

## Review targets

- Every line of `plugins/gemini-decisions/patches/gemini-decisions.patch`.
- Every line of the five `plugins/gemini-decisions/tests/test_gemini_decisions_*_test.go` files.

Apply the patch to a pristine Sub2API `v0.2.26` tree (`9494105c7e350937a61bd78b3f913a5a10867f58`) in a temporary directory outside this repository.
Compare it with upstream `handler/gateway_systemone.go` and `service/gateway_systemone.go`, which are the structural template.

## Focus

The user rejected incremental patching and asked for structural soundness and zero redundancy. Judge both.

1. Structure: one upstream attempt per account, service never writes `c.Writer`, handler writes all responses, one accepted-response failure path, canonical bare model at the boundary, one post-selection eligibility check. Is each true, and is the result as simple as the systemone template allows?
2. Redundancy: any duplicated logic, leftover code from removed features, single-call helpers, pass-through wrappers, unused fields or parameters, crowded literals, or tests that assert the same behavior twice.
3. Type reuse: the patch reuses `GeminiCachedContentUpstreamError` for terminal Decisions errors and adds `GeminiDecisionsForwardResult`. Judge whether reusing a cached-content type is sound or a misleading coupling, against what systemone does.
4. Failover loop: the handler avoids native 503 exclusion reset and pool replay. Verify this is correct and that no failed account is revisited, and that the switch budget still works.
5. Five `models/` strips remain on independent inputs (boundary, route seam, Composite config, channel config, account mapping). Judge each. Note that without a strip, a prefixed mapping target could miss the bare fallback price and bill zero.
6. Correctness kept from earlier rounds: 400/413/422 never change account state or fail over, real failover body, original transport error, B3 usage after cancellation, cached-token price, no new private-data log fields, ops attribution.
7. Test quality: real assertions, no sleeps, coverage of the new structure.

Running focused `go test -tags=unit` and `go vet -tags=unit` on the five packages is allowed. Do not run the full build scripts.
Move the temporary tree to `~/.Trash` when done.

## Output

Write the report to `.trellis/tasks/11-29-gemini-decision-api/research/final-review-gpt-3.md`.
Group findings as Blocking, Structural or redundancy, Nitpick, and Verified clean. Cite exact file:line for each item.

## Callback

When done or stuck, report only to terminal `t1w2`:

```sh
hc send t1w2 '<two-line Chinese summary and the report path>'
```

Your subagents must never run `hc send`.
