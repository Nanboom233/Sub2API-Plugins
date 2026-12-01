# Final independent review: Gemini Decisions

Review date: 2026-11-29.
Decision: fix three blocking defects before acceptance.
The five focused packages pass their Decisions tests and `go vet`.

Repository patch references use `plugins/gemini-decisions/patches/gemini-decisions.patch`.
References under `backend/` identify the applied upstream source.
Existing upstream helper references use pristine commit `9494105c7e350937a61bd78b3f913a5a10867f58`.
New Decisions files have the same line numbers in standalone and combined trees.

## Blocking

### B1. The route still stores raw upstream errors and can log prompt text

Locations: `plugins/gemini-decisions/patches/gemini-decisions.patch:653`, `:667`, and `:701`.
Applied source: `backend/internal/service/gemini_decisions_service.go:160`, `:174`, and `:208`.

The service copies `error.message` into ops context and attempt events.
The sanitizer only masks four query parameter names.
It does not remove a prompt, an arbitrary credential string, or a serialized request inside an error message.
See pristine `backend/internal/service/gemini_messages_compat_service.go:1891` and `:1896`.
For example, `{"error":{"message":"Rejected input: PRIVATE_PROMPT"}}` retains `PRIVATE_PROMPT` in ops diagnostics.

The direct `handle403` call also sends that message to the native account-state logger.
`backend/internal/service/ratelimit_service.go:980` logs the resulting authentication error.
Its Cloudflare exemption logs `upstream_message` at `:1017`.
Thus, bypassing the `raw_body` log removes one leak but does not meet the private-data contract.

There is a second, unconditional body path when ops monitoring is enabled.
The route inherits `opsErrorLogger` at `backend/internal/server/routes/gateway.go:361`.
That middleware captures the native error returned by `c.Data`.
It assigns the captured body to `ErrorBody` at `backend/internal/handler/ops_error_logger.go:1246`.
For ordinary JSON without `data`, `sanitizeOpsSSEDataForPersistence` returns the complete body at `:1994`.
The later queue sanitizer removes credential fields and bounds length, but preserves ordinary error text.
See `backend/internal/service/ops_service.go:400` and `:1116`.

Required change: preserve the client error body while giving Decisions diagnostics a body-free path.
Use fixed diagnostic messages and retain status, account ID, request ID, and event kind.
Cover the full route with an ops sink and a synthetic prompt marker.
Also cover ordinary 401, ordinary 403, and Cloudflare 403 logs.
Keep native account-state decisions intact.

### B2. `upstream` billing selects the requested model price

Locations: `plugins/gemini-decisions/patches/gemini-decisions.patch:245`, `:247`, and `:648`.
Applied source: `backend/internal/handler/gemini_decisions_handler.go:216` and `backend/internal/service/gemini_decisions_service.go:155`.

`ForwardDecisions` always places the canonical requested model in `ForwardResult.Model`.
The handler normalizes `requested` and `channel_mapped` billing fields, but leaves `upstream` unchanged.
The real consumer does not select `Result.UpstreamModel` for that source.
`recordUsageBillingModel` starts with `forwardResultBillingModel(Result.Model, Result.UpstreamModel)`.
It only has explicit overrides for `requested` and `channel_mapped`.
See `backend/internal/service/gateway_usage_billing.go:927` and `backend/internal/service/usage_log_helpers.go:32`.

Concrete source trace:

1. Request `gemini-decision-1` with one million input tokens.
2. Map it to another upstream model through the account.
3. Set channel billing source to `upstream` and configure that upstream model at `$4 / 1M`.
4. The current path finds the requested model's `$0.10` fallback and stops its price fallback search.
5. It charges `$0.10`, although the selected billing source requires `$4`.

The meaning of `upstream` is explicit at `backend/internal/service/channel.go:43`.
The existing handler pricing test omits this source and uses identical requested and priced model names.
See `plugins/gemini-decisions/tests/test_gemini_decisions_handler_test.go:136`.

Required change: resolve the endpoint's billing key for every channel source before `RecordUsage`.
Keep the original requested spelling in `OriginalModel`.
An endpoint-local assignment for the selected billing key is sufficient.
A shared billing refactor is unnecessary.
Add different-price account-mapping and channel-mapping cases for `upstream`.
Check `response_model` fallback when the response declares no model, as required by the Decisions schema.

Rework item 7 is useful for prefixed requested names, but it does not handle every billing source.

### B3. Cancellation can discard a complete, billable 2xx response

Location: `plugins/gemini-decisions/patches/gemini-decisions.patch:614`.
Applied source: `backend/internal/service/gemini_decisions_service.go:119`.

After a successful body read, the service closes the body and checks `ctx.Err()` unconditionally.
If cancellation arrives after the read completes, the service returns before parsing the available usage.
The handler's error branch returns without submitting mandatory usage.
See `backend/internal/handler/gemini_decisions_handler.go:184` and `:198`.

This loses a charge even when the complete 2xx body contains all billing metadata.
It differs from System One, which returns decoded usage after a successful response read.
See `backend/internal/service/gateway_systemone.go:77` and `:94`.
The mandatory task already supports detached execution through `backend/internal/handler/gateway_handler.go:2639`.

The same early return also omits `response_error` for cancellation during an accepted response read.
The 2xx transport-error branch has the same ordering at `gemini_decisions_service.go:104`.

Required change: retain completed 2xx usage even when the client has disconnected.
For an unreadable accepted response, record a fixed `response_error` before returning cancellation.
Never replay either case.
Add a deterministic reader or closer that cancels the context after it delivers a complete usage body.
Assert one upstream call and one mandatory usage record.

## Should fix

### S1. A top-level `null` response becomes a successful zero-usage result

Location: `plugins/gemini-decisions/patches/gemini-decisions.patch:323`.
Applied source: `backend/internal/pkg/geminidecisions/decisions.go:51`.

Go accepts JSON `null` when decoding into this struct and leaves every field at zero.
The service therefore returns HTTP 2xx with `null`, records zero usage, and emits no `response_error`.
See `backend/internal/service/gemini_decisions_service.go:139` and `:153`.
This does not satisfy the malformed accepted-response check.

Reject a non-object response at the metadata boundary.
Keep this check separate from validation of Google's answer schema.
Add `null` to `plugins/gemini-decisions/tests/test_gemini_decisions_service_test.go:238`.
Assert a body-free `response_error` and no replay.

### S2. The cancellation test depends on wall-clock scheduling

Location: `plugins/gemini-decisions/tests/test_gemini_decisions_service_test.go:220` and `:227`.

The test schedules cancellation after 30 milliseconds and requires completion within 500 milliseconds.
A delayed test process can fail without a code defect.
The retry-success test also waits for two real one-second backoffs at `:174`.

Use Go's `testing/synctest` for these timer cases.
The upstream module already requires Go 1.27.4 at `backend/go.mod:3`.
This removes real waits without adding a production timer interface.
The current tests passed, but their timing remains nondeterministic.

### S3. R8 and AC7 documentation remains incomplete

Locations: `.trellis/tasks/11-29-gemini-decision-api/prd.md:38` and `:48`.
Current index: `.trellis/spec/backend/index.md:17`.
Current layout guide: `.trellis/spec/backend/directory-structure.md:108`.

The backend index and directory guide contain no `gemini-decisions` entry.
The required `.trellis/spec/backend/gemini-decisions.md` file does not exist.
The coordinating owner must add these contracts after resolving the code findings.

## Nitpick

### N1. Dense record literals make billing inputs difficult to scan

Location: `plugins/gemini-decisions/patches/gemini-decisions.patch:254`.
Applied source: `backend/internal/handler/gemini_decisions_handler.go:225`.

Several lines combine three or four `RecordUsageInput` fields.
Use one field per line, as System One does at `backend/internal/handler/gateway_systemone.go:267`.
Apply the same layout to the long logging chain at `gemini_decisions_handler.go:231`.

## Verified clean

### Requirement-to-code mapping

| Requirement | Code and test evidence | Result |
| --- | --- | --- |
| R1 | `.gitmodules:13`, patch `:1`, flat suites beginning at each test file's package annotation | Local main repository and origin exist. Build-kit copies match. No tests enter the patch. |
| R2 | `backend/internal/server/routes/gateway.go:369`, `:638`, `backend/internal/handler/endpoint.go:239`, route suite `:57`, `:111`, `:165` | Google auth, body allowlist, Composite body restoration, and endpoint metadata pass. |
| R3 | `backend/internal/pkg/geminidecisions/decisions.go:12`, `:28`, service `gemini_decisions_service.go:57`, `:65`, protocol suite `:13`, `:29` | Object/model validation, exact large numbers, selective rewriting, and fixed URL construction pass. |
| R4 | Service `gemini_decisions_service.go:19`, `:24`, handler `gemini_decisions_handler.go:73`, `:82`, `:90`, `:110`, `:117`, `:155`, `:170`, handler suite `:84` | Eligibility, stateless selection, billing admission, profit veto, and ordinary slot releases match the native pattern. |
| R5 | Service `gemini_decisions_service.go:76`, `:96`, `:119`, `:162`, `:179`, `:186`, service suite `:151`, `:174`, `:198`, `:232` | Retry, client-error, close, and non-replay paths pass their tests. B1, B3, and S1 remain. |
| R6 | `backend/internal/service/billing_service.go:797`, `:1165`, handler `gemini_decisions_handler.go:207`, `:223`, service suite `:268`, handler suite `:84`, `:136` | Token math, fallback price, tested overrides, and ordinary mandatory usage pass. B2 and B3 remain. |
| R7 | Protocol `decisions.go:59`, moderation `content_moderation_input.go:41`, audit `prompt_snapshot.go:89`, protocol suite `:77`, audit suite `:11`, service suite `:388` | Text fields pass both controls. Media `data`, `uri`, and fake media text stay excluded. |
| R8 | Five flat native suites under `plugins/gemini-decisions/tests/`, each starting at `:1` | Focused tests and vet pass. S2 and S3 remain. Full builds were outside this review's allowed commands. |

Test references in the table use the five `test_gemini_decisions_*_test.go` files.
Handler, service, protocol, routes, and audit identify their filename suffixes.

### Acceptance mapping

| Criterion | Evidence | Status |
| --- | --- | --- |
| AC1 | Patch `:1`, `:400`, `:488`, standalone apply check, lexical combined apply | Pass. Eight Decisions paths have zero file overlap with the other active plugins. |
| AC2 | Route suite `:57`, `:111`, `:165`, handler suite `:64`, `:73`, `:84` | Pass for the tested route, platform, model, and metadata contracts. |
| AC3 | Service suite `:97`, `:111`, `:151`, `:174`, `:198`, `:213`, `:232`, handler suite `:81`, `:108`, `:125` | Core paths pass. B1, B3, S1, and S2 prevent complete acceptance. |
| AC4 | Service suite `:268`, handler suite `:81`, `:136`, protocol suite `:58` | Tested arithmetic passes. B2 and B3 prevent acceptance. |
| AC5 | Protocol suite `:77`, service suite `:388`, audit suite `:11`, `:43` | Pass. |
| AC6 | `scripts/build.py:54`, aligned workflow and kit files, both `dist/build/` inventories, Darwin version commands | Partial independent evidence. Both locations contain ten outputs and report `0.2.26` on Darwin arm64. Full build exit status and complete suite execution were not independently established. |
| AC7 | `.gitmodules:13`, backend index `:17`, PRD `:48` | S3 remains. This review changed only its report in the repository. It moved its temporary source tree to Trash. |

### Error policy and native alignment

- `gemini_decisions_service.go:162` excludes 400/413/422 before policy, retry, and failover decisions.
  Tests preserve the original status and body, including when a temporary account rule matches.
  Evidence: service suite `:151` and `:304`.
- `gemini_decisions_service.go:119` closes each received body before a retry wait or normal return.
  A response supplied with a transport error closes at `:101`.
  The retry wait uses a context-aware timer at `:81`.
- `gemini_decisions_service.go:186` returns failover before any writer operation.
  The bounded reader receives a nil error writer at `:119`.
  Its size-limit path cannot commit a response.
  Service suite `:198` verifies an empty, unwritten response before failover.
- `finalErrorPolicy` checks the already-read body once per loop iteration at `gemini_decisions_service.go:165`.
  This replaces `checkErrorPolicyInLoop` without repeating its body read or policy side effects.
  Calling both helpers would duplicate work.
- `handle403` is a valid minimal account-state entry for the admitted Gemini API-key account class.
  The preceding policy gate retains custom-code, pool-mode, and temporary-unschedulable decisions.
  The native private helper retains Cloudflare exemption and normal Gemini authentication failure behavior.
  Evidence: service `:164`, `:168`, pristine `ratelimit_service.go:302`, `:1015`, `:1056`.
  B1 explains why this still fails the complete logging requirement.
- Transport errors use the native classification helper at `gemini_decisions_service.go:117`.
  Persistent transport faults receive account cooldown, while transient faults retain native failover behavior.
  Service suite `:361` checks both paths.
- Handler user-slot release, inflight reservation, account waiting, profit admission, and account release have clear owners.
  Evidence: `gemini_decisions_handler.go:78`, `:99`, `:149`, `:157`, `:180`.
  Eligibility rejection also releases the account slot at `:170`.

### Usage arithmetic and scope

`decisions.go:54` computes uncached input as `max(total_input_tokens - total_cached_tokens, 0)`.
It keeps cached input separate and adds thought tokens to output.
At the fallback rate, 800,000 uncached tokens plus 200,000 cached tokens cost `$0.10`.
`billing_service.go:800` gives cached input the same rate, so these tokens are neither omitted nor counted twice.
Output price defaults to zero.
The native pricing resolver retains Group, Channel, dynamic, and fallback precedence.
Evidence: pristine `model_pricing_resolver.go:78` and patched `billing_service.go:1573`.

The handler copies only `ForwardResult` metadata before mandatory submission at `gemini_decisions_handler.go:208`.
That type carries no Decisions response body.
Ordinary success and failed-first-account success record one usage row in handler suite `:81` and `:108`.
B2 and B3 identify the remaining missing or incorrect charge paths.

The patch adds no database fields, frontend code, generation fallback, URL probing, or additional dependency injection.
Its shared protocol helper serves moderation and audit directly.
The review found no unused production helper, pass-through helper layer, or braceless block.
Evidence: patch file inventory at `:1`, `:24`, `:267`, `:378`, `:400`, `:431`, `:458`, and `:488`.

### Executed checks

The temporary clone started clean at the required full commit.
Standalone `git apply --binary --check` and application passed.
Standalone `git diff --check` and `gofmt -l` returned no output.
All four active plugins then applied in lexical order.
Candy's existing vendor patch emitted three trailing-whitespace warnings.
No patch failed.

Focused command:

```sh
go test -mod=readonly -tags=unit \
  ./internal/pkg/geminidecisions ./internal/service ./internal/handler \
  ./internal/server/routes ./internal/securityaudit \
  -run 'Test(GeminiDecisions|Decisions)' -count=1
```

All five packages passed on the standalone candidate.
`go vet -mod=readonly -tags=unit` passed for the same five packages.
No full build script ran during this review.

Byte comparisons passed for all 13 shared build-kit files across root and five plugin/template repositories.
Both existing Darwin arm64 server outputs reported `Sub2API 0.2.26`.
Their modification times follow the patch's modification time.
These checks establish the observed artifacts and alignment, not the unobserved full build history.

The temporary standalone/combined source tree moved to `~/.Trash/gemini-final-review-v026-20261129-t1w3`.
No subagent participated in this review.
