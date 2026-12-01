# Gemini System One Plan Audit

Audit date: 2026-12-01.
Scope: `prd.md` R9/AC8, `design.md` section 5, and `implement.md` section 6.
The current patch implements the native Decisions route. It does not yet implement the proposed System One bridge.

Source baseline: pristine Sub2API `v0.2.26`, commit `9494105c7e350937a61bd78b3f913a5a10867f58`.
The unauthenticated HTTPS clone completed. `git rev-parse HEAD` returned that exact commit.
Upstream citations below use paths relative to that checkout. Patch citations refer to the current plugin patch.
The checkout is retained at `/Users/minami/.Trash/sub2api-v026-planaudit-20261201` after this audit.

## 1. TypeSafe Non-Breakage Verdict

**PASS for existing working native TypeSafe requests. RISK for the plan's unconditional Composite preservation claim.**
An empty Gemini account mapping cannot capture `jev-latest`.
A nonempty exact Gemini account mapping can select Gemini before the model detector runs.
That second configuration already fails native TypeSafe admission. The bridge changes that rejection into Gemini service.
The plan must distinguish these cases before it claims zero traffic capture.

### Route order and selection

`server/routes/gateway.go:199` creates `/v1`.
Lines 206–209 install the allowlist, conflict rejection, Composite resolution, and group-assignment check, in that order.
Line 220 registers the existing native System One handler.
The proposed wrapper changes only this final dispatch.

`getGroupPlatform` reads a resolved platform only for Composite groups at `server/routes/gateway.go:564`.
It returns the actual group platform otherwise, at line 569.
`compositeTargetPlatformMiddleware` resolves the body model at lines 598–601, stores the decision at line 616, and restores the body at line 624.
System One uses endpoint `any`, through `compositeRouteEndpointForPath` at lines 689–710.

Resolution order is explicit route, account ownership, then model detection:

- `service/composite_route_resolver.go:110` checks explicit routes.
- Line 133 checks account ownership. Lines 149–163 return a unique account owner.
- Line 167 calls `DetectModelPlatform` only after those checks.
- `service/composite_platform.go:203` detects `jev-latest` and other `jev-` names as TypeSafe.

The account-owner check does not use unrestricted account admission.
`service/gateway_service.go:1638` loads model-availability candidates.
Lines 1645–1659 count only exact mapping claims.
`explicitModelMappingClaims`, at lines 1668–1673, requires the raw mapping's exact model key and a nonblank target value.
An empty map, a wildcard entry, or an exact entry with an empty value makes no claim.
The constructor installs this resolver at `service/gateway_service.go:980`.

### Scenario results

| Scenario | Existing behavior and proposed effect | Verdict |
| --- | --- | --- |
| Pure TypeSafe group, valid `jev-latest` | The wrapper calls the same native handler. `handler/gateway_systemone.go:66` validates the request. Lines 71–75 admit TypeSafe. | PASS |
| Pure TypeSafe, invalid model or invalid body | The same validator returns HTTP 400 at `handler/gateway_systemone.go:66–69`. `pkg/typesafe/systemone.go:25–49` checks JSON, model, state, and questions. | PASS |
| Pure TypeSafe, `stream:true` | `pkg/typesafe/systemone.go:55–62` returns `ErrStreamingUnsupported`. The unchanged handler returns 400. | PASS |
| Pure TypeSafe, upstream 400 | `service/gateway_systemone.go:151–153` records the error without account-state changes or failover. `handler/gateway_systemone.go:228–235` keeps the status and fixed message. | PASS |
| Pure TypeSafe, upstream 429 or 500 | `service/gateway_systemone.go:156–179` retains policy and failover. `service/gateway_forward.go:47–53` identifies retryable statuses. Exhaustion keeps native status mapping and configured passthrough rules. | PASS |
| Composite, TypeSafe and Gemini accounts, no route, empty Gemini mapping | Gemini makes no ownership claim. The detector selects TypeSafe. The wrapper calls native System One. | PASS |
| Composite, TypeSafe and Gemini accounts, Gemini only claims exact `jev-latest` | A mapping such as `{"jev-latest":"gemini-decision-1"}` selects Gemini through account ownership. The native handler currently rejects this platform at `handler/gateway_systemone.go:72–75`. The wrapper would serve Gemini. | RISK: changed rejection, not capture of a working native request |
| Composite, both platforms claim exact `jev-latest` | `service/gateway_service.go:1658` marks ownership ambiguous. `composite_route_resolver.go:141–148` returns an unmatched decision. Native handler detection then selects TypeSafe at `handler/composite_platform.go:20`. The wrapper initially sees Composite and calls that native handler. | PASS for this TypeSafe/Gemini pair |
| Composite with only TypeSafe accounts, `jev-latest` | Exact TypeSafe ownership or the detector selects TypeSafe. Native dispatch remains. | PASS |
| Composite with an explicit TypeSafe route | Explicit resolution wins at `composite_route_resolver.go:115`. Native handler and validation remain. An upstream-model rewrite can still cause the same existing validation rejection. | PASS |
| Composite, unknown model, no matching route or mapping | Resolution remains unmatched at `composite_route_resolver.go:178`. The wrapper calls native System One. Its exact-model validator returns 400. | PASS |
| Composite, unknown alias explicitly routed to TypeSafe with upstream `jev-latest` | Middleware rewrites the body at `server/routes/gateway.go:617–620`. Native validation sees `jev-latest`, as before. | PASS |
| Composite, unknown alias owned by or routed to Gemini | The new route intentionally enters the bridge. This expands the accepted request set. Preserve the public allowlist before this step. | Intended addition |
| Pure Anthropic, OpenAI, or Antigravity group | The wrapper calls native System One. A valid native body returns 404 at `handler/gateway_systemone.go:72–75`. An invalid body returns its earlier 400. | PASS |

**Preferred plan correction:** keep the existing Composite resolver semantics.
State that empty Gemini mappings do not capture TypeSafe requests.
State that an exact Gemini ownership claim selects Gemini without a separate Composite route.
Do not add a blanket `jev-latest` detector override. It would ignore existing explicit configuration.

Extend the existing route fixture with the mixed-account empty-map and exact-claim cases.
Use the real ownership resolver for these cases. A detector-only resolver or prefilled target context cannot prove this contract.

### Native validation, billing, moderation, and metadata

Native TypeSafe accepts more shapes than the bridge proposes.
`pkg/typesafe/systemone.go:89–92` permits absent or null instructions.
Lines 136–165 permit structured descriptions. Unknown extension fields remain valid.
Keep these cases on the native handler. Apply the new strict string and unknown-field rules only after Gemini dispatch.

Native forwarding remains `GatewayService.ForwardSystemOne` at `service/gateway_systemone.go:34`.
It requires a TypeSafe API-key account, builds a TypeSafe request, and retains the native response decoder at lines 36–79.
`pkg/typesafe/client.go:50–61` uses `/v1/systemone` and Bearer authentication.
The Gemini bridge must never change this builder or its credentials.

Native usage remains `handler/gateway_systemone.go:247` and `recordSystemOneUsage` at line 252.
Lines 255–281 retain inbound/upstream endpoints, the actual API key, its group, and channel usage fields.
`service/billing_service.go:797–801` retains the `$0.042 / 1M` input fallback for `jev-latest`.
Its exact-name lookup remains at lines 1167–1168.
The current Decisions patch adds a separate model card at patch lines 444–458. It does not replace the TypeSafe card.

Native security audit remains at `handler/gateway_systemone.go:77`.
`service/content_moderation_input.go:49–52` retains the System One extractor.
`securityaudit/prompt_snapshot.go:109` selects `extractSystemOneSegments`, defined at line 131.
The new `gemini_decisions` cases do not replace these existing cases.

The TypeSafe moderation engine calls `typesafe.Evaluate` directly at `service/content_moderation_typesafe.go:69`.
`pkg/typesafe/client.go:132–172` owns that independent HTTP call and answer validation.
It does not call the gateway route or endpoint derivation.
The account connection test similarly calls `typesafe.NewSystemOneRequest` at `service/account_test_service_typesafe.go:65`.
It retains its mapped model, transport, SSE test output, and native response decoder at lines 42–94.

### Endpoint callers

`handler/endpoint.go:233–234` maps TypeSafe to `/v1/systemone` before the Gemini branch.
The proposed Gemini-only addition cannot change that branch or the Anthropic, OpenAI, and Antigravity branches.
The production search found one caller of `DeriveUpstreamEndpoint`: `GetUpstreamEndpoint` at `handler/endpoint.go:351`.
Other production `EndpointSystemOne` references are its declaration, inbound normalization, and the TypeSafe branch in that same file.
The TypeSafe client uses its own `SystemOnePath` constant at `pkg/typesafe/client.go:18`.

## 2. Real Redundancy / Over-Engineering to Cut from the Plan

### R1: Remove the second duplicate-key walker

**Cut** the new token walker and duplicate-key tracking from `design.md:97–98` and `implement.md:46`.
The route already runs `RejectConflictingRequestFields` before the handler.
`server/middleware/request_field_conflict.go:47–67` reads, restores, checks, and rejects conflicting bodies.
It strips a JSON BOM at lines 55–58.

`pkg/requestmodel/conflict.go:52–65` defines the actual scope: object keys at every depth, including array elements.
It decodes escaped names and normally compares case-folded names.
`questions`, `state`, and `criteria` are not freeform exceptions at lines 246–258.
Therefore duplicate question IDs, duplicate choice IDs, duplicate noul keys, and canonical/case-variant pairs already fail before dispatch.
Some nested freeform fields use exact-name comparison. Their exact duplicates still fail.

The middleware does not reject a lone noncanonical key such as `MODEL`.
It also does not validate the complete JSON document after the first root value.
The translator must retain those two checks.

**Replacement:** decode exact-key `map[string]json.RawMessage` objects with `json.Unmarshal`.
Reject keys outside each fixed field set while translating that object.
This also rejects a lone case variant without case-insensitive struct binding.
`json.Unmarshal` rejects trailing documents and garbage. A separate `io.EOF` check is unnecessary for that approach.
Keep type checks, required fields, state conversion, model admission, and the requested key renames.
Let Google own counts, ID syntax, value ranges, and other upstream limits.

The native `checkSystemOneObjectKeys` is only 28 lines at `pkg/typesafe/systemone.go:175–202`.
That helper is private and supplements native raw passthrough. It does not justify a new recursive bridge parser.
The exact size of unimplemented code is unknown. A duplicate scanner adds a second traversal, key state, and decoder control.
Map decoding needs none of that additional machinery.
Protocol-only tests can cover schema conversion. Route tests should cover the middleware's duplicate rejection.

### R2: Preserve the actual group's billing policy

**Cut** the planned `ChannelHasExplicitModelPricing` API and the handler's hidden billing-source override.
Keep the actual `apiKey`, group, resolver, and channel fields in `RecordUsage`.
The helper does not prevent a group switch. No group switch occurs in the traced billing path.

There is a real `$0.042` outcome under an explicitly configured source.
`service/gateway_usage_billing.go:933–945` selects `OriginalModel` for `requested` and retains any resolvable price.
`jev-latest` has a real fallback price, so `billableModelWithFallback` does not replace it.
This is the actual group's native source policy, not a lookup in a TypeSafe group.

| Billing configuration | Pure Gemini bridge outcome before the proposed override |
| --- | --- |
| No channel | `channel_service.go:619–625` returns no source. Billing starts with `result.Model`, normally `gemini-decision-1`, at `$0.10 / 1M`. |
| `requested` | Uses public `OriginalModel`. For `jev-latest`, explicit group/channel pricing wins. Otherwise its global fallback is `$0.042 / 1M`. |
| `channel_mapped`, actual channel mapping | Uses the mapped channel model through `gateway_usage_billing.go:930–931`. |
| `channel_mapped`, no actual mapping | `channel_service.go:134–143` sets `ChannelMappedModel` to the public request model. `jev-latest` can again select `$0.042`. |
| `upstream` | Starts with `result.Model` through `usage_log_helpers.go:32–36`. The common recorder does not directly prefer `UpstreamModel` when `Model` exists. |
| `response_model` | Starts with the concrete baseline. A real response declaration can replace cost only through `gateway_usage_billing.go:818–832` and its pricing/cost guards. |
| Composite group, alias differs from concrete model | `gateway_usage_billing.go:940–941` calls `compositeBillableModel`. Lines 1108–1116 retain the alias only with explicit group/channel pricing. |

`resolveChannelPricing` already handles both group and channel prices at `gateway_usage_billing.go:1172–1181`.
The actual group enters cost calculation at lines 1301–1315.
Group multipliers remain in `recordUsageMultipliers`, called at line 802.

The proposed override changes native `requested` semantics, and it misses the unmapped `channel_mapped` case.
For 1,000,000 uncached input tokens, those configurations produce `$0.042` rather than `$0.10`, before multipliers.
Choose and document one policy in R9/AC8. The preferred policy is to honor the actual group's existing source setting.
If the requirement instead mandates concrete-model pricing for every bridge alias, revise both source cases explicitly.
A helper added only for `requested` cannot meet that alternate requirement.

### R3: Keep endpoint derivation and remove the extra setter

**Keep** `inbound == EndpointSystemOne` under the Gemini branch in `endpoint.go`.
**Cut** `setActualUpstreamEndpoint` from the shared Decisions handler.

`handler/endpoint.go:339–351` first checks an actual-endpoint override, then calls `DeriveUpstreamEndpoint`.
The proposed branch already returns `/v1beta/decisions` for a Gemini System One request.
`handler/ops_error_logger.go:1174–1175` resolves the effective platform before constructing its entry.
`resolveOpsPlatform`, at lines 2108–2113, prefers the Composite target and then the API-key group.
Line 1213 calls `GetUpstreamEndpoint` with that platform even without a selected account.
The recovered-error path does the same at lines 1384–1385.

Therefore derivation covers pure Gemini and resolved Composite-to-Gemini failures before account selection.
It also covers usage after selection. The setter does not add the claimed Composite protection.
The derivation branch covers errors before `serveDecisions` starts, where its setter cannot help.

### R4: Keep one scheduling core with explicit protocol differences

The plain `decisionsRequest` and one `serveDecisions` loop are a sound reuse boundary.
A second bridge handler loop or six callback closures would repeat scheduling and lifetime rules.
Keep protocol conversion in `pkg/geminidecisions/decisions.go`.
A separate `systemone_bridge.go` file is unnecessary for this bounded change.

The claim of only four error-envelope sites in `design.md:90` is inaccurate.
The current patch has common errors for concurrency, billing, reservation, exclusions, selection, waits, profit, forwarding, and exhaustion.
Its entry functions also handle authentication, body validation, platform admission, and security audit.
Use a small local error writer if repeated protocol branches become hard to read.
Keep explicit error types when the existing native branch supplies them.

`googleError` calls `googleClientErrorType` at `handler/gemini_v1beta_handler.go:947–948`.
`googleErrorWithType` records a supplied type at lines 958–966.
Billing and reservation use explicit types at patch lines 120 and 129. Selection uses one at line 157.
Replacing these calls with status-only `googleError` loses billing, concurrency, or model classification.
Preserve `googleConcurrencyError` for native Decisions and `h.handleConcurrencyError` for the bridge.

Keep the native upstream error body's raw passthrough at patch lines 223–225.
Use the bridge's masked error response only for System One.
Keep native success bytes unchanged at patch line 232.
Submit one usage task from copied metadata, as patch lines 234–268 do today.
For the bridge, submit that task before response translation can fail.

The planned inflight change is justified.
Patch line 123 currently estimates with `model`, before channel mapping affects that variable.
`handler/gateway_inflight_reservation.go:27–33` uses the supplied model for the estimate.
Use `effectiveModel` and the forwarded body in the shared core.

### R5: Keep a narrow response projection

`service.MarkOpsRequestScopedError(c, "invalid_request_error")` exists with that exact signature.
Its definition is `service/ops_upstream_context.go:168–173`.
`handler/ops_error_logger.go:2225–2228` uses the mark to exclude upstream context from request-error attribution.
Do not invent a replacement helper or change its signature.

`ParseUsage` already decodes token counts at patch lines 315–332.
`ForwardDecisions` calls it once at patch line 611 and returns those counts at lines 638–642.
The response translator should use those counts rather than parse `usage` again.
Reading `answers` and `prompt_feedback` is new work. It is not duplicate usage parsing.

Use raw JSON for answers and typed projections for requested answer IDs, type tags, and required value fields.
Keep JSON numbers raw. Require actual number tokens rather than numeric strings or null values.
Keep the specified empty-answer safety-block distinction and the missing/mismatched-answer error.
Do not add range, choice-membership, extra-field, or Google schema checks beyond the requested representability contract.
The current plan already cuts full response-schema decoding at `design.md:128`. Retain that limit.

Extracting `RecordDecisionsResponseError` is justified.
It shares the existing event block at patch lines 614–626 with the new translation-failure path.
Keep account/proxy attribution, upstream status, request ID, and a fixed message.
Emit one `response_error` per failed accepted response. Do not mark a deliberate safety block as a response error.

## 3. Plan Defects / Missing Symbols / Edge Cases

### P1: The proposed context call does not compile

`design.md:96` calls `strings.TrimSpace(service.ResolvedUpstreamModelFromContext(c))` as a single string expression.
The real signature returns `(string, bool)` at `service/composite_platform.go:66–75`.
Use the request context and unpack the result:

```go
resolvedModel, _ := service.ResolvedUpstreamModelFromContext(c.Request.Context())
resolvedModel = strings.TrimPrefix(strings.TrimSpace(resolvedModel), "models/")
```

The current native Decisions handler already uses the two-value form at patch lines 95–98.
Remove the design's unresolved `FromBodyCandidates` alternative at line 34 too.
`pkg/requestmodel/requestmodel.go:86–92` confirms that `FromBodyForRoute` already supports this body lookup.

### P1: Failover exhaustion contradicts fixed masking

R9 says statuses other than 400/413/422 become 502 with a fixed message.
`design.md:123` instead calls native `handleFailoverExhausted`.
That helper applies configured passthrough rules at `handler/gateway_handler.go:1970–1990`.
It can expose the extracted upstream message and a configured status.
Its default mapper returns 429 for upstream 429 and 503 for 529 at lines 2016–2019.

This behavior is valid existing TypeSafe behavior. Preserve it for native TypeSafe.
For the bridge's stated fixed-mask contract, use the fixed bridge error on upstream failover exhaustion.
Keep the original upstream details in ops.
Keep native Decisions on `handleGeminiFailoverExhausted` with its Google envelope and configured behavior.
Cover upstream 429 with exhausted switches and an enabled passthrough rule in the existing handler suite.

### Shared-core edge case: retain the Decisions retry boundary

The nil guard for the Anthropic exhaustion helper is necessary because it dereferences its argument at `gateway_handler.go:1962`.
The native Google helper already handles nil at `gemini_v1beta_handler.go:882–885`.
Keep the correct helper for each protocol.

Do not copy the full native System One `HandleSelectionExhausted` loop into Decisions.
The active Decisions spec explicitly excludes 503 exclusion resets at `.trellis/spec/backend/gemini-decisions.md:95–96`.
The current patch goes directly to exhaustion at lines 147–161 and supplies a same-account retry limit of zero at line 209.
Retain this behavior. Only the envelope differs between the two Decisions entry points.

### P2: The local error envelope has an inherited middleware exception

Conflict rejection for `/v1/systemone` uses the default writer at `server/middleware/request_field_conflict.go:90–93`.
It returns `{"error":{"type":"invalid_request_error",...}}` without the Anthropic top-level `"type":"error"`.
The middleware runs before either System One handler.
The new translator cannot change this response.
Describe the bridge envelope guarantee as handler-generated errors, with native middleware behavior retained.
Do not change the shared writer merely to make this new route's documentation universal.

### P2: Complete the billing and native preservation cases

The planned requested-only pricing override misses the unmapped `channel_mapped` case described in section 2.
The existing pricing fixture at `tests/test_gemini_decisions_handler_test.go:222` uses a real channel mapping and explicit price cards.
Extend it for the bridge alias, no channel, and the chosen unmapped-source policy.
Reuse its resolver and usage checks. Do not create a second billing implementation in tests.

The existing Composite route fixture at `tests/test_gemini_decisions_routes_test.go:126` supplies only an explicit-route repository.
It cannot establish mixed-account ownership behavior.
Add the ownership-aware cases to that suite.
Keep native acceptance of absent/null instructions, structured descriptions, and extensions in the native TypeSafe regression cases.

### R6: File overlap and specification compliance

The patch headers define exactly these eight files:

| File | codex-candy-eval | gemini-signature-rectifier | sub2api-quota-extension |
| --- | --- | --- | --- |
| `backend/internal/handler/endpoint.go` | 0 | 0 | 0 |
| `backend/internal/handler/gemini_decisions_handler.go` | 0 | 0 | 0 |
| `backend/internal/pkg/geminidecisions/decisions.go` | 0 | 0 | 0 |
| `backend/internal/securityaudit/prompt_snapshot.go` | 0 | 0 | 0 |
| `backend/internal/server/routes/gateway.go` | 0 | 0 | 0 |
| `backend/internal/service/billing_service.go` | 0 | 0 | 0 |
| `backend/internal/service/content_moderation_input.go` | 0 | 0 | 0 |
| `backend/internal/service/gemini_decisions_service.go` | 0 | 0 | 0 |

A read-only set comparison checked every `diff --git` header in all three other plugins against these eight paths.
Each intersection was empty.
The current Decisions patch also passed `git apply --binary --check` against the verified pristine checkout.
The checkout remained unmodified. New bridge code has not been applied or built in this audit.

All active backend and guide specifications were read.
The table below records their effect on this plan.

| Active specification | Audit result |
| --- | --- |
| `backend/index.md` | The baseline, native owners, scoped changes, and English documentation fit. Correct the source-signature defect before implementation. |
| `backend/directory-structure.md` | Eight production files, flat native tests, and existing package ownership fit. Keep tests outside the patch. |
| `backend/gemini-decisions.md` | Retain native passthrough, explicit error types, one attempt per account, no 503 reset, copied usage metadata, and pricing precedence. Add bridge-specific contracts after implementation. |
| `backend/gemini-signature-rectifier.md` | No shared files. The bridge uses `ForwardDecisions`, not `ForwardNative`. Signature cleanup and recovery stay independent. |
| `backend/quality-guidelines.md` | Focused tests, gofmt, five-package vet, and changed-product builds fit. Reuse unchanged build-kit and installer evidence. |
| `backend/minimal-linux-delivery.md` | Existing standalone and combined entry points fit. Keep lexical patches, atomic output publication, normal dependency caches, and public unauthenticated source reads. |
| `backend/error-handling.md` | Preserve cancellation, bounded reads, body closure, actual upstream status in ops, and the established non-replay boundary. Correct exhaustion masking. |
| `backend/logging-guidelines.md` | Fixed response-error messages fit. Add no credential, body, or prompt log fields. Keep native diagnostics and synthetic fixtures. |
| `backend/database-guidelines.md` | No database or persistence owner changes. No new storage work is required. |
| `backend/api-key-quota.md` | No overlap with quota writers, credential changes, account usage, or scheduler-extra ownership. Keep native selection and billing integration. |
| `backend/native-inspection.md` | No inspection, participation, priority, notification, or history changes. No new inspection checks are required. |
| `backend/runtime-installation.md` | No administrator evaluation, account-test adapter, iframe, or manual evaluation admission changes. |
| `guides/index.md` | Trellis report output is in scope. Public cloning used no user GitHub credentials. No commit, push, remote creation, or license change is needed. |
| `guides/code-reuse-thinking-guide.md` | The shared scheduling core and shared response-error event fit. Cut the duplicate scanner and endpoint setter. Preserve native billing policy. |
| `guides/cross-layer-thinking-guide.md` | Keep one conversion owner. Carry public model, concrete model, response model, endpoints, protocol, and actual group consistently across boundaries. |

The available files did not contain the referenced `chief-coordinator` section 3.
The explicit anti-redundancy requirements and the active reuse guide supplied the audit criteria.

`implement.md:52` requires all 20 outputs to be newer than the latest source changes.
Treat this as a bridge-build requirement. Earlier completed builds do not validate unimplemented bridge code.
The read-only audit did not repeat product builds, unrelated suites, installer checks, or build-kit hashes.

## 4. Verified Sound Plan Elements

- Keep the Gemini-only route wrapper after the existing middleware chain. Pure TypeSafe and other platforms keep their native entry point.
- Preserve Composite explicit routes and exact ownership semantics. An empty Gemini mapping does not claim `jev-latest`.
- Keep `clientModel`, canonical bridge model, and forwarded model separate. Preserve the public model for usage and allowlist meaning.
- Canonicalize `jev-latest` to `gemini-decision-1` only inside the Gemini bridge.
- Convert string state verbatim. Compact object/array state without a float conversion before it becomes the Decisions input string.
- Rename noul criteria keys and translate nullable choice descriptions at the conversion boundary.
- Reuse System One moderation and prompt audit on the client-format body. Keep native TypeSafe validation unchanged.
- Share exclusions, selection, concurrency, billing eligibility, profit admission, forwarding, and mandatory usage between both Decisions entry points.
- Keep account eligibility limited to Gemini API-key accounts. Preserve the existing exclusion and hydrated-account checks.
- Submit mandatory usage for a complete accepted response even when bridge projection fails or the client cancels after the read.
- Preserve exact-number answers with `json.RawMessage`. Read token counts from `result.Usage`.
- Use the existing request-scoped ops mark for an upstream safety block with no answers.
- Share the fixed `response_error` event for accepted-response failures. Never replay a completed Decisions response.
- Keep the exact bare-name Gemini pricing card separate from TypeSafe pricing. Preserve actual-group overrides and multipliers.
- Keep changes inside the existing eight production files and the existing flat test suites.

The plan is ready for revision around the findings above.
Implementation acceptance still requires the revised bridge tests and the planned standalone and combined builds.
