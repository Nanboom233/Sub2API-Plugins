# Final independent review: plugins/gemini-decisions

You are a fresh, independent, READ-ONLY reviewer. Do not edit any file except your report.
Do not trust `research/implementation-report.md` or any earlier review. Verify every claim yourself.

## Read first

1. `.trellis/tasks/11-29-gemini-decision-api/check.jsonl` and every spec file it lists.
2. `prd.md`, `design.md`, `implement.md` in the same task directory.
3. `research/google-decisions-api-spec.md`, `research/upstream-v026-and-plugin-architecture.md`, `research/anti-bloat-seam-verification.md`.

## Review targets

- Every line of `plugins/gemini-decisions/patches/gemini-decisions.patch`.
- Every line of the five files under `plugins/gemini-decisions/tests/test_gemini_decisions_*_test.go`.
- Root `.gitmodules` and the `plugins/gemini-decisions/` layout.

Apply the patch to a pristine Sub2API `v0.2.26` tree (`9494105c7e350937a61bd78b3f913a5a10867f58`) in a temporary directory outside this repository.
Read the upstream helpers the patch calls (`finalErrorPolicy`, `checkErrorPolicyInLoop`, retry/failover helpers, `RecordUsage`, `BillingService`, `SelectAccountWithLoadAwareness`, `gateway_systemone.go`) to judge correctness against real code.

## Mandatory checks

1. R1–R8 and AC1–AC7 requirement-to-code mapping, with file:line evidence.
2. Error path: 400/413/422 never retry or fail over, and the client receives the correct Google error. 401/403/429/5xx update account state, record ops errors, and fail over. Zero `c.Writer` writes before `UpstreamFailoverError`.
3. Body close before every retry wait or return. Context-aware timer backoff with `errors.Is` cancellation.
4. Accepted 2xx never replays or fails over. Unreadable, oversized, or malformed 2xx records `response_error` without raw body.
5. Usage and billing math: snake_case `usage`, cached-token handling, `$0.10 / 1M` input fallback, override precedence. Check for double or missing charges.
6. Alignment with `POST /v1/systemone` (`gateway_systemone.go`): eligibility, stateless selection, concurrency slot release on all exits, billing eligibility, profit admission, mandatory usage recording.
7. Text-only moderation and prompt-audit extraction. Media `data` and `uri` excluded.
8. Anti-bloat: single-call helpers, pass-through wrappers, unused code, duplicate fields, crowded lines, braceless blocks, missing contract comments, redundant fallbacks.
9. Test quality: real assertions, no sleeps or flakes, missing edge cases.
10. No secret, request body, prompt, or raw upstream body in logs.
11. Confirm the direct private `handle403` call no longer exists.
12. Judge the remaining handler billing-model adjustment for every channel billing source, and whether a smaller change exists.

Running focused `go test -tags=unit` and `go vet -tags=unit` in the temporary tree is allowed. Do not run the full build scripts.
Move the temporary tree to `~/.Trash` when done.

## Output

Write the report to `.trellis/tasks/11-29-gemini-decision-api/research/final-review-gpt-2.md`.
Group findings as Blocking, Should fix, Nitpick, and Verified clean. Cite exact file:line for each item.

## Callback

When done or stuck, report only to terminal `t1w2`:

```sh
hc send t1w2 '<two-line Chinese summary and the report path>'
```

Your subagents must never run `hc send`.

## Round 2 context

This is the second independent review. Earlier rounds produced `final-review-gpt.md` and two rework passes.
Do not trust those reports. Judge the current files only.

Chief decisions you must respect, unless you find a concrete defect in them:

- Diagnostics follow native behavior. `logging-guidelines.md` requires the actual upstream status and error. The repository has no universal redaction layer. Decisions code must add no log field with the API key, request body, or prompt. Inherited shared ops middleware and helper logs are accepted.
- Account-state handling follows `gateway_systemone.go` (`RateLimitService.HandleUpstreamError`), with 400/413/422 excluded first.
- Billing follows native field semantics. Decisions must not add an endpoint-only rule for account-mapped `upstream` pricing, because native routes share that behavior.

Extra checks:

13. Verify the B3 fix: a complete 2xx body keeps mandatory usage after client cancellation, and nothing replays.
14. Verify the 402 failover change against systemone behavior.
15. Verify `testing/synctest` use is correct and deterministic.
16. Verify the handler prefix adjustment for `requested` and `channel_mapped` pricing is minimal and correct.
