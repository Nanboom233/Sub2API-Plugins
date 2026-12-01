# Blocking Bugs

**B1 — High: an exact Gemini ownership claim for `jev-latest` cannot complete account selection. R9/AC8 fails.**

Configure a Composite group with one Gemini API-key account and `model_mapping = {"jev-latest":"gemini-decision-1"}`.
Send a valid `jev-latest` System One request.
The production ownership resolver selects Gemini with `CompositeRouteSourceAccount`.
The bridge then returns HTTP 503 without an upstream call.

The bridge canonicalizes the base model at `backend/internal/pkg/geminidecisions/decisions.go:133`.
It passes that concrete model into selection at `backend/internal/handler/gemini_decisions_handler.go:200`.
That call is patch line 230.
The existing scheduler reconstructs the Composite decision with `PublicModel = requestedModel` at `backend/internal/service/composite_platform.go:236`.
The reconstructed public model becomes `gemini-decision-1`, replacing `jev-latest` inside the scheduler context.
The ownership filter then requires an exact claim for that concrete name at `backend/internal/service/gateway_scheduling.go:2632`.
The configured account only claims `jev-latest`, so the filter rejects it.
With load batching enabled, selection also checks account support against the concrete model, which the same mapping does not admit.

The route test uses the real ownership resolver.
`plugins/gemini-decisions/tests/test_gemini_decisions_routes_test.go:195` installs it through the production `GatewayService` constructor.
However, its exact-claim case at line 257 stops at the deliberately invalid `assets` field.
It proves dispatch only.
The successful handler cases at `plugins/gemini-decisions/tests/test_gemini_decisions_handler_test.go:461` use unrestricted accounts and omit the ownership source.
They therefore miss this selection failure.

I reproduced the failure with the existing handler fixture, the real ownership resolver, and the real scheduler.
The temporary test first verifies that the resolver returns a matched Gemini account-ownership decision.
It then passes that decision into the bridge with the exact account mapping above.
Command:

```sh
go test -mod=readonly -tags=unit -count=1 \
  -run TestBridgeReviewExactGeminiOwnershipClaimReachesUpstream -v ./internal/handler
```

Observed result:

```text
sticky.scheduler_entry ... model=gemini-decision-1 load_batch=false
[SelectAccountDetailed] ... model=jev-latest platform=gemini ... eligible=0 ... model_unsupported=1
exact Gemini ownership claim: status=503, calls=[], body={"error":{"message":"Service temporarily unavailable","type":"api_error"},"type":"error"}
FAIL
```

The temporary test file was `backend/internal/handler/bridge_review_exact_claim_test.go`, with the failing assertion at line 43.
No plugin test or production file was changed for this reproduction.

**Required correction:** preserve the public ownership key through selection and account mapping.
Keep the canonical wire model, billing model, and inflight estimate separate from that ownership key.
Do not require administrators to add a second mapping merely to retain an existing exact claim.
Extend the existing exact-claim case through a successful upstream call and usage recording.
Cover both scheduler modes because their filtering paths differ.

# Structural Redundancy / Bloat to Cut

The actual files contain **453 protocol lines** and **393 handler lines**, rather than the task's approximate 432 and 379.
The protocol file contains native metadata/text helpers, request translation, criteria conversion, and response projection.
The handler contains two admission paths, one scheduling core, mandatory billing, and explicit protocol error handling.
Those responsibilities explain most of their size.

| Location in applied upstream source | Concrete cut | Estimated savings |
| --- | --- | --- |
| `backend/internal/pkg/geminidecisions/decisions.go:430` and `:440` | Replace both manual key collection/sort blocks with the existing `sortedKeys` helper at line 397. Preserve sorted traversal. | 10 lines |
| `backend/internal/pkg/geminidecisions/decisions.go:337` | Update the locally decoded `answers` map directly. The second map and complete copy have no separate consumer. Preserve extra answers. | 4 lines and one map allocation |
| `backend/internal/pkg/geminidecisions/decisions.go:141` | Decode a present stream value directly into a zero-valued boolean. `json.Unmarshal(null, &stream)` already preserves false. | About 4 lines |
| `backend/internal/handler/gemini_decisions_handler.go:144` | Remove the unused `reqLog` parameter from `serveDecisions` and its two call sites at lines 82 and 135. | 0 physical lines, 3 unused argument occurrences |

The first three cuts remove about **18 lines** without a new abstraction.
The protocol file would contain about 435 lines.
Do not collapse distinct criteria rules into a generic validator solely to reduce the line count.

The following checks and helpers earn their size:

- `systemOneBaseModel` owns alias admission and concrete model selection. B1 requires a distinct ownership key, not another model-normalization wrapper.
- `systemOneInput` compacts state without a floating-point conversion. Exact number tokens remain intact.
- The three criteria translators implement different null, string, rename, and array rules.
- `projectSystemOneAnswer` validates required value types and synthesizes omitted tags while retaining raw number tokens.
- `decisionsError` preserves explicit Google error classification. `decisionsExhausted` shares two callers and retains the required nil guard.
- `writeSystemOneDecisions` keeps projection and request-scoped safety errors outside the scheduling loop.
- `RecordDecisionsResponseError` shares account/proxy attribution between unreadable accepted responses and projection failures.

I found no duplicate scheduling loop, recursive duplicate-key scanner, endpoint setter, billing-source override, same-account retry, or 503 exclusion reset.

# Nitpicks

- The route table at `plugins/gemini-decisions/tests/test_gemini_decisions_routes_test.go:248` lacks the both-platforms exact-claim case.
  Source inspection shows native dispatch remains correct for this ambiguity.
  Add this case when extending the ownership test for B1.
- The current spec still documents the native Decisions route only at `.trellis/spec/backend/gemini-decisions.md:9` and `:26`.
  It omits the bridge signatures, translation rules, safety-block handling, and bridge billing-source examples.
  Spec synchronization remains a later task step at `.trellis/tasks/11-29-gemini-decision-api/implement.md:53`.
  Update it after B1 passes. This review left the spec untouched.

# Verified Clean

Review date: 2026-12-01, Asia/Shanghai.
All source citations above refer to the applied pristine upstream checkout unless they start with `plugins/` or `.trellis/`.
I read all 1,210 patch lines and every line of the five plugin business suites.
I did not read the two excluded implementation/review reports.

**Pristine source and composition**

- The specified unauthenticated HTTPS clone completed with `credential.helper=`.
  `git rev-parse HEAD` returned `9494105c7e350937a61bd78b3f913a5a10867f58`.
- Standalone `git apply --binary --check`, application, and `git diff --check` all exited 0.
- `gofmt -l` printed no paths for all eight patched/new Go files and all five staged business suites.
- A second pristine worktree accepted all four plugins in lexical order.
  Every plugin's apply check and apply operation exited 0.
  The existing Candy vendor patch emitted three trailing-whitespace warnings. It produced no rejected hunk.
- Decisions touches eight files. Its intersection with Candy's 56 files, rectifier's 10 files, and quota's 32 files is empty.
  Decisions contains zero test-file patch entries.

**Executed checks**

The required check chain exited **0** before the additional B1 reproduction:

```sh
go test -mod=readonly -tags=unit -count=1 \
  -run 'Test(Decisions|GeminiDecisions)' \
  ./internal/pkg/geminidecisions ./internal/service ./internal/handler \
  ./internal/server/routes ./internal/securityaudit

go vet -mod=readonly -tags=unit \
  ./internal/pkg/geminidecisions ./internal/service ./internal/handler \
  ./internal/server/routes ./internal/securityaudit

go test -mod=readonly -tags=unit -count=1 ./internal/pkg/typesafe

go test -mod=readonly -tags=unit -count=1 -run 'SystemOne' \
  ./internal/handler ./internal/service ./internal/server/routes
```

The five focused packages passed in 2.985s, 1.225s, 1.375s, 1.328s, and 0.767s respectively.
Vet produced no diagnostic.
The TypeSafe package passed in 0.542s.
The SystemOne handler, service, and route regressions passed in 0.981s, 1.042s, and 0.863s respectively.
The additional real-ownership reproduction exited **1** in 1.104s. B1 prevents acceptance despite the required suites passing.
No full build script ran during this review.

**TypeSafe preservation**

- `handler/gateway_systemone.go`, `service/gateway_systemone.go`, `pkg/typesafe/*`, and `service/account_test_service_typesafe.go` have no diff against pristine upstream.
  This includes `typesafe.Evaluate` and the native account connection test.
- The wrapper at `backend/internal/server/routes/gateway.go:220` calls the original handler for every effective non-Gemini platform.
  Mixed Composite groups with empty or wildcard Gemini mappings pass the real-resolver dispatch tests.
- Both-platform exact claims produce an unmatched decision at `backend/internal/service/composite_route_resolver.go:141`.
  The wrapper retains native System One dispatch. Its existing platform detection then chooses TypeSafe for `jev-latest`.
- Native absent/null instructions, structured descriptions, and extensions pass admission checks in the plugin handler suite at line 595.
- The TypeSafe price card and exact lookup remain intact at `backend/internal/service/billing_service.go:804` and `:1176`.
  Its endpoint branch remains `/v1/systemone` at `backend/internal/handler/endpoint.go:236`.
  Gemini's price card and endpoint branch are separate additions.

**Translation boundaries**

| Requirement | Evidence and result |
| --- | --- |
| Exact model variants and Composite body rewrite | `decisions.go:122`, protocol tests at line 123, handler Composite tests at line 461. Passed, subject to B1's ownership failure. |
| String state, compact object/array state, exact numbers | `decisions.go:158`, protocol tests at line 132. Passed, including `9007199254740993`, `1.50`, `-0.0`, and `1e300`. |
| Noul rename, absent/null criteria, empty strings, extra keys | `decisions.go:249`, protocol tests at lines 123, 141, 144, and 234. Passed. |
| Choice null descriptions become empty strings | `decisions.go:280`, protocol tests at line 126. Passed. |
| Non-blank string instructions and score levels | `decisions.go:221` and `:304`, protocol rejection cases at lines 229 and 246. Passed. |
| Stream, assets, unknown/non-canonical keys, trailing JSON | `decisions.go:85`, `:88`, `:141`, and `:207`, protocol rejection table at line 185. Passed. |
| Nested duplicate keys | Inherited middleware, exercised through the registered route at routes-test line 308. Passed. |
| Omitted type synthesis and exact numeric noul/score values | `decisions.go:368`, protocol tests at lines 267 and 306. Passed. The first-token check is sufficient after complete JSON validation. |
| Nonempty choice strings and extra answer keys | `decisions.go:337` and `:387`, protocol tests at lines 272 and 324. Passed. |
| Object prompt feedback versus null feedback | `decisions.go:334`, protocol tests at lines 328 and 344. Object feedback with empty answers blocks. Null feedback yields missing-answer failure. |

**Shared handler, service, billing, and ops**

- `gemini_decisions_handler.go:353` retains `googleErrorWithType` and explicit types.
  Line 179 uses `tokenInflightEstimate(req.baseModel, req.wireBody)`.
  Line 274 passes a same-account retry limit of zero. The loop never resets 503 exclusions.
- Native success at line 346 retains raw response bytes and fixes the content type to `application/json`.
  Handler tests at line 189 verify status, exact bytes, suppressed upstream headers, and request-ID billing metadata.
- Mandatory usage submission at line 317 precedes projection at line 343.
  Line 305 copies `ForwardResult`. The callback retains no response body.
  Line 312 hashes `req.clientBody`.
- Safety blocks use `MarkOpsRequestScopedError` at line 383, with no `response_error` event.
  Projection failures record one shared event at line 388 after mandatory usage submission.
  Handler tests at lines 620 and 637 prove billing, ops classification, and non-replay.
- `gemini_decisions_service.go:57` defines the shared response-error helper.
  Forwarding calls it at line 134. Bridge projection calls it through the handler.
  Service tests at line 267 cover malformed, unreadable, oversized, and response-plus-error accepted responses.
- Terminal bridge errors keep 400/413/422 and mask other terminal statuses at handler line 287.
  Exhaustion uses native mapping/passthrough with a nil guard at line 362.
  Handler tests at lines 513 and 549 pass.
- Billing uses the actual API key, group, channel fields, and quota platform at handler lines 318–333.
  There is no hidden billing override or `setActualUpstreamEndpoint` call.
  The policy tests at handler-test line 697 verify multipliers, group/channel prices, and requested/unmapped-channel alias pricing.
  The configured alias cases retain the native $0.042 fallback. Default concrete-model pricing remains $0.10 per million input tokens.
- New log fields contain identifiers and errors, with no credential, body, or prompt field.
  Accepted-response errors use fixed messages. Existing native diagnostics retain their established upstream-message handling.
  The service and prompt-audit suites verify text extraction without media data or URIs.

**Artifacts and workspace boundaries**

- All 20 binaries exist and are strictly newer than the latest source/test edit across root and plugin build inputs.
  Latest input: `plugins/gemini-decisions/tests/test_gemini_decisions_handler_test.go`, `2026-12-01T04:42:12.918360+08:00`.
  Standalone binary times span 04:49:23–04:49:24. Combined binary times span 04:59:51–04:59:53.
- Both Darwin arm64 server binaries report `Sub2API 0.2.26` with `-version`.
- All 13 shared build-kit files match byte-for-byte across root, template, and all four active plugins.
  These are `build.yml`, `scripts/build.py`, eight installer Go files, and the three common test/support files.
  The parent has its own license and ignore rules. Those files are outside this 13-file shared set.
- Root HEAD stayed `17fd7eda5637ae0563d0a54b15d447055a7ab3a8`. The new plugin remains on unborn `main` with zero commits.
  This review created zero commits and used no authenticated Git operation.
- Root `README.md` has no diff. `.vscode/` and `.trellis/spec/` received no review edits.
  Existing dirty/untracked entries in those directories were already present at review start.
- Both temporary trees now reside in Trash:
  `/Users/minami/.Trash/sub2api-v026-bridge-review-gpt-20261201` and `/Users/minami/.Trash/sub2api-v026-bridge-review-gpt-combined-20261201`.
  The move and worktree-repair command exited 0. Both original `/tmp` paths are absent.
  macOS denied a later Trash-directory read, so I could not verify the retained trees after the move.
