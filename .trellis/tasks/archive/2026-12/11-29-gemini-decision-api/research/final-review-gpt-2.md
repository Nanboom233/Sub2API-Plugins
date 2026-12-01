# Independent final review, round 2

The runtime patch has no blocking finding. Complete the specification updates before task acceptance.

This review read the complete current patch and all five Decisions test files.
It did not use the implementation report or an earlier review as evidence.
The review used Sub2API commit `9494105c7e350937a61bd78b3f913a5a10867f58`.
Upstream paths below refer to that commit with the current Decisions patch applied.

## Blocking

None found in the reviewed production code.

## Should fix

### S1. Complete the required specification updates

`.trellis/spec/backend/index.md:25` lists the signature rectifier but has no Decisions contract link.
`.trellis/spec/backend/directory-structure.md:99` describes the signature rectifier as the Gemini plugin and omits Decisions.
`.trellis/spec/backend/gemini-decisions.md` does not exist.

R8 and AC7 require these updates at `.trellis/tasks/11-29-gemini-decision-api/prd.md:38` and `:48`.
The coordinator must complete this planned work before closing the task.
This gap does not require a production-code change or another product build.

## Nitpick

### N1. The pricing test does not distinguish requested pricing from mapped pricing

`plugins/gemini-decisions/tests/test_gemini_decisions_handler_test.go:147` configures a mapping only for `upstream` and `response_model`.
The `requested` and `channel_mapped` cases therefore use the same model and price.
They verify prefix handling but cannot detect an accidental switch between those two sources.

Extend that existing test with different requested and mapped prices when this area next changes.
The current production branch correctly selects the original model for `requested`.
Evidence: `plugins/gemini-decisions/patches/gemini-decisions.patch:247` and `:251`.

### N2. The header fixture proves credential preservation, not an effective override

`plugins/gemini-decisions/tests/test_gemini_decisions_service_test.go:130` enables overrides but configures only the blocked `x-goog-api-key` header.
Its assertion at `:124` still passes if the override call disappears.

The native helper also excludes Gemini accounts at `backend/internal/service/account_header_override.go:77`.
The upstream test explicitly verifies that exclusion at `backend/internal/service/account_header_override_test.go:41`.
Thus, the required call exists, but native Gemini overrides remain a no-op.
Evidence: `plugins/gemini-decisions/patches/gemini-decisions.patch:607`.

Describe this assertion as credential preservation. Document the native helper behavior in the new contract.
Expanding override eligibility would change shared behavior and is outside this review's repair recommendation.

### N3. Some event literals compress several fields onto one line

`plugins/gemini-decisions/patches/gemini-decisions.patch:615` and `:661` place several unrelated fields on one line.
The code passes `gofmt`, but one field per line would make event and result review easier.
No new helper or wrapper is necessary.

## Verified clean

### Requirement mapping

| Requirement | Current implementation evidence | Result |
| --- | --- | --- |
| R1 | `.gitmodules:13`, `plugins/gemini-decisions/.github/workflows/build.yml:11`, `scripts/build.py:54` | The local repository uses `main`, has the correct origin, and carries the complete template kit. Production code stays in one patch. |
| R2 | `plugins/gemini-decisions/patches/gemini-decisions.patch:10`, `:18`, `:424`, `:432`, `:441` | Route registration, endpoint metadata, and the narrow Composite body fallback are present. |
| R3 | `plugins/gemini-decisions/patches/gemini-decisions.patch:73`, `:297`, `:313`, `:566`, `:574`, `:578` | The boundary validates only the JSON object and model. Mapping preserves opaque fields and exact JSON numbers. The URL uses the existing base contract. |
| R4 | `plugins/gemini-decisions/patches/gemini-decisions.patch:79`, `:102`, `:111`, `:119`, `:129`, `:146`, `:184`, `:186`, `:199`, `:528`, `:533` | Eligibility, stateless selection, billing admission, balance reservation, profit admission, and slot release follow native owners. |
| R5 | `plugins/gemini-decisions/patches/gemini-decisions.patch:553`, `:590`, `:607`, `:608`, `:626`, `:628`, `:645`, `:653`, `:674`, `:677`, `:687` | Native forwarding, cancellation, status policy, bounded reads, raw success bytes, and accepted-response non-replay are present. |
| R6 | `plugins/gemini-decisions/patches/gemini-decisions.patch:237`, `:245`, `:252`, `:253`, `:456`, `:468` | The exact fallback and lookup branch work. Mandatory usage records retain metadata without response bytes. |
| R7 | `plugins/gemini-decisions/patches/gemini-decisions.patch:347`, `:411`, `:496` | Both text controls use one pure extractor. Media `data` and `uri` fields stay excluded. |
| R8 | `plugins/gemini-decisions/tests/test_gemini_decisions_protocol_test.go:3`, `test_gemini_decisions_service_test.go:3`, `test_gemini_decisions_handler_test.go:3`, `test_gemini_decisions_routes_test.go:1`, `test_gemini_decisions_prompt_audit_test.go:1` | All five suites are flat and identify native packages. Specification work remains under S1. |

The local plugin has an unborn `main` branch. The parent has no new gitlink yet.
This matches the current instruction to stop before commits and remote publication.
The existing builder discovers the initialized local path through `.gitmodules` and `.git` at `scripts/build.py:67`.

### Acceptance mapping

| Criterion | Evidence | Result |
| --- | --- | --- |
| AC1 | `plugins/gemini-decisions/patches/gemini-decisions.patch:1`, `:280`, `:419`, `:447`, `:504` | Independent standalone application and lexical composition passed. No Decisions target overlaps another plugin target. No test code enters the production patch. |
| AC2 | `plugins/gemini-decisions/tests/test_gemini_decisions_routes_test.go:54`, `:110`, `:164`, `test_gemini_decisions_handler_test.go:62`, `:71`, `:81` | Google authentication, allowlist order, body restoration, platform rejection, boundary errors, and endpoint metadata passed. |
| AC3 | `plugins/gemini-decisions/tests/test_gemini_decisions_service_test.go:104`, `:118`, `:147`, `:158`, `:181`, `:207`, `:222`, `:248`, `test_gemini_decisions_handler_test.go:81` | Forwarding, exclusions, retries, cancellation, and non-replay passed. The override-test limit is N2. |
| AC4 | `plugins/gemini-decisions/tests/test_gemini_decisions_protocol_test.go:58`, `test_gemini_decisions_service_test.go:285`, `test_gemini_decisions_handler_test.go:81`, `:108`, `:136`, `:250` | Usage math, fallback prices, configured prices, endpoint records, and post-cancellation billing passed. |
| AC5 | `plugins/gemini-decisions/tests/test_gemini_decisions_protocol_test.go:82`, `test_gemini_decisions_service_test.go:496`, `test_gemini_decisions_prompt_audit_test.go:11`, `:43` | Plain text, text blocks, instructions, criteria, and media exclusion passed. |
| AC6 | `.trellis/tasks/11-29-gemini-decision-api/prd.md:47`, `plugins/gemini-decisions/.github/workflows/build.yml:11` | Primary build records `t1wm` and `t1wt` show exit 0. Both output trees contain ten executables. Both Darwin arm64 servers report `0.2.26`. All 13 shared kit files match across six repositories. |
| AC7 | `.trellis/tasks/11-29-gemini-decision-api/prd.md:48`, `.trellis/spec/backend/index.md:25`, `.trellis/spec/backend/directory-structure.md:99` | Specification acceptance remains open under S1. This review changed only its report in the repository. |

### Error handling and native policy

The 400/413/422 guard precedes account-state handling and both retry decisions.
Readable responses retain the exact upstream status and Google error bytes.
The tests also verify that these statuses do not invoke account-state rules.
Evidence: `plugins/gemini-decisions/patches/gemini-decisions.patch:674`, `:676`, `:680`, `:687`, `:709`.
Tests: `plugins/gemini-decisions/tests/test_gemini_decisions_service_test.go:158` and `:321`.

Other HTTP errors use `RateLimitService.HandleUpstreamError` exactly once per response.
This matches `backend/internal/service/gateway_systemone.go:156` and `:160`.
The native service owns pool mode, custom codes, temporary rules, 401, 403, 429, and overload handling.
Native policy can intentionally exempt an account from state changes.
Evidence: `plugins/gemini-decisions/patches/gemini-decisions.patch:677`, `:679`, `:687`.
Tests: `plugins/gemini-decisions/tests/test_gemini_decisions_service_test.go:365`, `:378`, `:393`.

The reviewer read `checkErrorPolicyInLoop` and `finalErrorPolicy` at `backend/internal/service/gemini_messages_compat_service.go:1632` and `:1653`.
Those helpers belong to the generation policy flow.
The current Decisions path correctly follows the chief's System One policy decision instead.
It does not duplicate policy effects through both flows.

The 402 change is correct. Native Gemini API-key handling marks the account and returns `shouldDisable=true`.
System One also fails over when that return value is true, regardless of the normal status list.
Evidence: `backend/internal/service/ratelimit_service.go:548`, `:569`, `backend/internal/service/gateway_systemone.go:160`.
Decisions uses the same condition at `plugins/gemini-decisions/patches/gemini-decisions.patch:687`.
The 402 case passes at `plugins/gemini-decisions/tests/test_gemini_decisions_service_test.go:378`.
Pool and custom-code exemptions still follow native policy.

No service path writes to `c.Writer` before returning `UpstreamFailoverError`.
The bounded reader receives a nil error writer.
Evidence: `plugins/gemini-decisions/patches/gemini-decisions.patch:628`, `:687`, `:692`.
Tests: `plugins/gemini-decisions/tests/test_gemini_decisions_service_test.go:207`, `:378`, `:393`, `:469`.

Every received body closes before retry waiting or return.
The timer selects on the request context, and cancellation classification uses `errors.Is`.
Transport failures use the native classification helper without a second local transport retry.
Evidence: `plugins/gemini-decisions/patches/gemini-decisions.patch:590`, `:611`, `:621`, `:626`, `:629`, `:666`.
Tests: `plugins/gemini-decisions/tests/test_gemini_decisions_service_test.go:181`, `:222`, `:432`, `:469`.

### Accepted responses and mandatory billing

All accepted 2xx error branches return ordinary errors, never failover errors.
Unreadable, oversized, malformed, null, and response-plus-error cases record `response_error` events without raw response data.
Evidence: `plugins/gemini-decisions/patches/gemini-decisions.patch:613`, `:634`, `:645`.
Tests: `plugins/gemini-decisions/tests/test_gemini_decisions_service_test.go:248` and `:432`.

The B3 fix works. A complete body still produces billing metadata after client cancellation.
The handler submits mandatory usage without another client-cancellation gate on the success path.
The native task wrapper transfers the reservation and uses an independent billing context.
Evidence: `plugins/gemini-decisions/patches/gemini-decisions.patch:645`, `:660`, `:237`, `:252`.
Native owners: `backend/internal/handler/openai_gateway_handler.go:267`, `backend/internal/handler/gateway_handler.go:2639`.
The direct test at `plugins/gemini-decisions/tests/test_gemini_decisions_handler_test.go:250` passed.
It asserts one upstream call, body closure, one usage record, the raw requested name, and a $0.10 charge.

Snake-case usage subtracts cached input once and adds thought tokens once.
The fallback charges uncached and cached input at `0.10 / 1_000_000` dollars per token. Output costs zero.
Thus, 800,000 uncached plus 200,000 cached tokens cost $0.10, not $0.08 or $0.12.
Dynamic pricing remains above fallback pricing. Group and channel cards retain their native precedence.
Evidence: `plugins/gemini-decisions/patches/gemini-decisions.patch:327`, `:342`, `:456`, `:468`.
Native owners: `backend/internal/service/billing_service.go:1572`, `backend/internal/service/model_pricing_resolver.go:74`, `:87`.
Tests: `plugins/gemini-decisions/tests/test_gemini_decisions_service_test.go:285`, `test_gemini_decisions_handler_test.go:136`.

The success path submits one usage task. Retry and failover branches submit none.
Malformed accepted responses retain an operations event for reconciliation because usable token counts are unavailable.
Evidence: `plugins/gemini-decisions/patches/gemini-decisions.patch:213`, `:237`, `:252`, `:649`.
Tests: `plugins/gemini-decisions/tests/test_gemini_decisions_handler_test.go:108`, `:125`, `:250`.

### Billing-source adjustment and minimum scope

The handler adjustment is correct for all native source values.
Evidence: `plugins/gemini-decisions/patches/gemini-decisions.patch:245`.
The consumer selects source overrides at `backend/internal/service/gateway_usage_billing.go:927`.

| Source | Effect |
| --- | --- |
| `requested` | Use the normalized original model as the billing key. Preserve the raw name in `OriginalModel`. |
| `channel_mapped` | Use the normalized channel result, or the normalized original name when no mapping exists. |
| `upstream` | Leave native `ForwardResult` and fallback semantics unchanged. Account mapping does not gain an endpoint-specific billing rule. |
| `response_model` | Preserve native response-model admission. Decisions declares no response model, so native baseline pricing applies. |
| No channel | Native result-model pricing uses the normalized effective model. `OriginalModel` still retains the client spelling. |

Changing only `ForwardResult.Model` cannot fix `requested`, because `OriginalModel` overrides it.
Normalizing `OriginalModel` would lose the required raw requested name.
Changing shared pricing normalization would affect other routes.
The existing local assignment block is the smallest clear change that preserves all three contracts.
No extra billing helper or shared pricing change is necessary.

### Scheduling, controls, and code size

Eligibility exclusions use the scheduler's effective group and remain separate from failed-account IDs.
Stateless selection passes empty session and metadata keys.
Acquired account slots release on veto, refreshed-account rejection, forwarding completion, and cancellation.
User slots and inflight reservations use the native release owners.
Evidence: `plugins/gemini-decisions/patches/gemini-decisions.patch:107`, `:128`, `:139`, `:146`, `:184`, `:189`, `:199`, `:209`, `:534`.
Native comparison: `backend/internal/handler/gateway_systemone.go:91`, `:102`, `:112`, `:129`, `:180`, `:200`.

Moderation and prompt audit run before scheduling and share the text extractor.
The extractor sorts question and criteria keys. It reads only recognized text values.
It does not traverse media objects for `data`, `uri`, or unrelated `text` properties.
Evidence: `plugins/gemini-decisions/patches/gemini-decisions.patch:84`, `:347`, `:411`, `:496`.
Tests: `plugins/gemini-decisions/tests/test_gemini_decisions_protocol_test.go:82`, `test_gemini_decisions_prompt_audit_test.go:11`.

The patch adds no schema framework, pass-through wrapper, unused API, duplicate billing engine, or alternate URL probe.
The pure helper package serves the handler, forwarding service, moderation service, and audit package.
Its exported functions and endpoint methods have contract comments. New blocks use braces.
Evidence: `plugins/gemini-decisions/patches/gemini-decisions.patch:296`, `:312`, `:326`, `:346`, `:527`, `:532`, `:552`.
Only the crowded literals under N3 merit a style note.

No direct private `handle403` call exists in the Decisions patch or tests.
The shared rate-limit service retains its native 403 handling.
Evidence: `plugins/gemini-decisions/patches/gemini-decisions.patch:677`, `backend/internal/service/ratelimit_service.go:583`.

The new log fields contain component names and numeric account or API-key IDs.
The new operations events add status, request ID, kind, and the native error message.
They add no API key, request body, prompt, or raw response-body field.
Inherited middleware and rate-limit diagnostics retain the chief's accepted native behavior.
Evidence: `plugins/gemini-decisions/patches/gemini-decisions.patch:62`, `:615`, `:638`, `:648`, `:672`, `:682`, `:690`, `:698`, `:270`.

### Tests and execution evidence

`testing/synctest` is valid for the baseline's Go `1.27.4` toolchain.
Each retry test creates its timer inside the test bubble and uses an in-memory transport.
The cancellation test calls `synctest.Wait()` before cancellation, so the worker reaches its timer wait first.
Its second wait establishes completion before shared-state assertions.
The new suites contain no `time.Sleep` calls or live provider dependencies.
Evidence: `plugins/gemini-decisions/tests/test_gemini_decisions_service_test.go:184`, `:223`, `:238`, `:240`.

Independent checks completed in fresh temporary source:

```text
git rev-parse HEAD
9494105c7e350937a61bd78b3f913a5a10867f58

git apply --binary --check <current Decisions patch>   PASS
git apply --binary <current Decisions patch>           PASS
git diff --check                                      PASS
gofmt -l <new production files and five suites>        no output

go test -mod=readonly -tags=unit -count=1 \
  -run 'Test(Decisions|GeminiDecisions)' \
  ./internal/pkg/geminidecisions ./internal/service \
  ./internal/handler ./internal/securityaudit ./internal/server/routes
PASS, all five packages, terminal t1x1, exit 0

go vet -mod=readonly -tags=unit \
  ./internal/pkg/geminidecisions ./internal/service \
  ./internal/handler ./internal/securityaudit ./internal/server/routes
PASS, terminal t1x2, exit 0
```

A second pristine worktree accepted all ten patches in lexical plugin order.
The Decisions target intersection with the other three plugins was empty.
The existing Candy vendor patch emitted three trailing-whitespace warnings. No application failed.
The Decisions patch itself passed the whitespace check.

The reviewer inspected primary build output from `t1wm` and `t1wt`, rather than accepting a worker summary.
Both terminal records show exit 0, native Decisions suite execution, common checks, compilation, and ten published output paths.
The standalone outputs date from 07:33:55. Combined outputs date from 07:45:18 through 07:45:21.
The current patch dates from 07:26:02, after the latest test edit at 07:21:07.
Both existing Darwin arm64 server programs returned version `0.2.26` during this review.
The reviewer did not run either full build script again.

Byte comparisons matched all 13 shared build-kit files across the root and five plugin repositories.
The plugin license, third-party licenses, and ignore file also match the template.
The plugin contains no boilerplate README, nested test tree, or nested Trellis scaffolding.
Evidence: `plugins/gemini-decisions/.github/workflows/build.yml:1`, `plugins/gemini-decisions/scripts/build.py:1`, `plugins/gemini-decisions/tests/support.py:1`.

Both review source trees moved to `~/.Trash` after the checks.
The review retained the existing untracked `.vscode/` directory without changes.
No commit, push, authenticated GitHub operation, or remote repository creation occurred.
