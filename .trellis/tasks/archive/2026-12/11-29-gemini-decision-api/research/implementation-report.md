# Gemini Decisions implementation report

The patch targets Sub2API `v0.2.26`, commit `9494105c7e350937a61bd78b3f913a5a10867f58`.
[Rework 6](#rework-6) is the current candidate. Earlier sections record the previous baselines.
Source references below use paths relative to upstream `backend/`.
Pristine references identify the pinned commit before plugin application.

Each revision's source lines and gate results apply only to that revision.

## Rework 4

The service sends one request per selected account and returns response bytes with billing metadata.
The handler owns all client responses and switches to other accounts after eligible failures.
Requested usage names and billing inputs now use the bare model.

Removed-line counts describe deleted or replaced old lines in whitespace-insensitive comparisons.
Targets 1, 3, and 7 overlap. Targets 4 and 8 also overlap. Do not add these counts.
The net production reduction is **55 lines**, from 632 additions to 577.

| Target | Pristine evidence | Final source | Removed or replaced old lines |
| --- | --- | --- | ---: |
| 1. One account attempt | `service/gateway_systemone.go:66` sends once. `handler/failover_loop.go:213–220` enables pool replay and `:283–310` resets 503 exclusions. | Service `gemini_decisions_service.go:80` has one `Do`. Handler `gemini_decisions_handler.go:114`, `:131`, `:180` preserves exclusions, ends exhaustion, and passes retry limit zero. | 39 |
| 2. Handler owns responses | `service/gateway_systemone.go:99–112` returns response data. `handler/gateway_systemone.go:246` writes it. Existing `service/gemini_cached_content.go:593–601` carries terminal status and body. | Service result `:17`, terminal error `:178`. Handler terminal write `:194–197`, success headers/body `:203–212`, metadata copy `:215`. | 14 |
| 3. One accepted-error branch | `service/gateway_systemone.go:79–108` returns usable metadata after decoding, or records an accepted-response error. | Service `:99–122` handles all accepted failures through one fixed `response_error`. A complete valid body returns at `:123–138` after cancellation. | 32 |
| 4. Canonical boundary and one model extraction | System One handler uses `clientRequestedUsageFields` at `handler/gateway_systemone.go:264`. Pristine `service/billing_service.go:1167` matches the bare `jev-latest` name. | Protocol `decisions.go:12`, handler `:45–49`, usage fields `:223`, billing `billing_service.go:1165`. Service receives the parsed body value at `:49` and compares it at `:56`. | 17 |
| 5. One post-selection check | `handler/gemini_cached_contents_handler.go:181` checks the selected account before forwarding. | Handler `:162–169` retains that check. Service `:51–54` only checks the required credential. Preselection exclusions remain at service `:29–45`. | 3 |
| 6. Reuse selection helpers | `handler/gemini_cached_contents_handler.go:831` defines `mergeAccountIDSets`. System One classifies empty selection at `handler/gateway_systemone.go:139–145`. | Handler `:114` uses the merge helper. Lines `:123–128` classify selection failure and retain model-not-found diagnostics. | 9 |
| 7. Complete ops attribution | System One events include account and proxy attribution at `service/gateway_systemone.go:84–95` and `:137–149`. | Service event literals `:107–117` and `:148–158` contain `AccountName`, `ProxyID`, and `ProxyName`. No event wrapper was added. | 35 |
| 8. Remove repeated normalization | Mapping sources can return independent configured values, as detailed below. | Handler `:223` uses native usage fields. Billing `:1165` matches the bare name. Five input-specific strips remain. | 3 |

The baseline snapshot is `~/.Trash/gemini-decisions-rework-4-before-20261129`.
The following old ranges identify the removal counts above.
`S`, `H`, `P`, and `B` mean the Decisions service, handler, protocol, and billing files.

| Target | Old ranges |
| --- | --- |
| 1 | S74–91, S188–199, S212, S233–234, H130–139, H187 |
| 2 | S14, S155–161, S226–232 |
| 3 | S104–119, S129–154 |
| 4 | S53–56, H216–222, P20–24, B1165 |
| 5 | S46–48 |
| 6 | H110–117, H126–127 |
| 7 | S105–111, S130–137, S145–152, S190–197, S201–208, S215–222 |
| 8 | H222, P20, B1165 |

`GeminiCachedContentUpstreamError` already carries the terminal status and body, so this revision adds no terminal error type.
`GeminiDecisionsForwardResult` embeds the existing `ForwardResult` and adds only status and response bytes.
The mandatory task copies `result.ForwardResult`, so its closure does not retain those response bytes.

The service has no writer operation, same-account loop, backoff timer, retry event, policy-stop retry branch, or exhausted-loop return.
The handler also avoids native 503 exclusion resets and pool replay, which would revisit a failed account.
It keeps the existing account-switch budget and shared failover helpers.

Native transport handling already fills account and proxy attribution at `service/gemini_upstream_transport_error.go:33–42`.
Decisions passes the original transport error to that helper at service line 86.
The required header override call remains at line 79. Native Gemini override eligibility remains unchanged.

Ordinary non-2xx body read errors still pass through HTTP status and account policy at service lines 159–173.
An unreadable 503 therefore causes failover after one request. Cancellation keeps priority at lines 140–145.
The service returns any remaining terminal read error at lines 175–177.

#### Five prefix strips remain at independent input paths

| Final source | Input and pristine evidence |
| --- | --- |
| Handler `:46` | The request boundary normalizes the once-parsed body model. A prefix-only value returns Google HTTP 400. |
| Route `server/routes/gateway.go:647` | Composite middleware runs before the handler. `pkg/requestmodel/requestmodel.go:46–54` and `:86–91` return the body candidate without removing its prefix. |
| Handler `:68` | Composite route configuration supplies another model. `service/composite_route_resolver.go:116` trims spaces only. |
| Handler `:72` | Channel configuration supplies another model. `service/channel_service.go:274` stores the target and `:642` returns it unchanged. |
| Service `:55` | Account configuration supplies another model. `service/account.go:1024–1025` returns the mapped value unchanged. |

Tests exercise prefixed Composite, channel, and account mappings.
Each resulting internal model and requested usage name is bare.
The original body-model argument serves only the exact rewrite comparison. The service does not extract it again.

The inflight estimator receives the canonical requested model at handler line 94.
Its native resolver applies channel mapping and requested-source billing at `service/billing_inflight_reservation.go:471–488`.
The handler compiles response header rules with the native nil-configuration behavior from `service/response_header_filter.go:8–12`.

### Patch and composition checks

The production patch contains **8 files, 13 hunks, 577 additions, and zero deletions** against pristine upstream.
Its physical length changed from **744 to 689 lines**.
It contains no test file.

| Patched upstream file | Before additions | After additions | Net change |
| --- | ---: | ---: | ---: |
| `internal/service/gemini_decisions_service.go` | 235 | 182 | -53 |
| `internal/handler/gemini_decisions_handler.go` | 250 | 251 | +1 |
| `internal/pkg/geminidecisions/decisions.go` | 108 | 105 | -3 |
| `internal/server/routes/gateway.go` | 13 | 13 | 0 |
| `internal/handler/endpoint.go` | 5 | 5 | 0 |
| `internal/service/billing_service.go` | 9 | 9 | 0 |
| `internal/service/content_moderation_input.go` | 8 | 8 | 0 |
| `internal/securityaudit/prompt_snapshot.go` | 4 | 4 | 0 |
| **Total** | **632** | **577** | **-55** |

Standalone `git apply --binary --check` and `git diff --check` passed.
All ten patches passed lexical checks and application in this order:
`codex-candy-eval` → `gemini-decisions` → `gemini-signature-rectifier` → `sub2api-quota-extension`.
The combined `git diff --check` passed. No hunk failed.
Candy's existing vendor patch emitted three whitespace warnings during application.
The Decisions file set has zero overlap with the other plugin sets of 56, 10, and 32 paths.

The patch does not edit the legacy Gemini service/handler, Wire, administrator, or frontend files.
The route still restores the request body and leaves public allowlist checks before Composite routing.
Text controls still share the decoded-map extractor and exclude media data and addresses.

### Test changes and package checks

The focused five-package check passed **34 top-level tests and 38 subtests**, with zero failures or skips.
The previous candidate passed 35 top-level tests and 39 subtests.

```sh
go test -json -tags=unit -run Decisions -count=1 \
  ./internal/pkg/geminidecisions ./internal/service ./internal/handler \
  ./internal/server/routes ./internal/securityaudit
```

`go vet -tags=unit` passed on all five packages.
`gofmt -d` produced no output for all eight production files and all five suites.
The final test and vet terminals are `t20q` and `t20r`.

| Flat suite | Package annotation | Before lines | After lines | Top-level passes | Subtest passes |
| --- | --- | ---: | ---: | ---: | ---: |
| `test_gemini_decisions_protocol_test.go` | `backend/internal/pkg/geminidecisions` | 110 | 110 | 4 | 0 |
| `test_gemini_decisions_service_test.go` | `backend/internal/service` | 504 | 454 | 13 | 17 |
| `test_gemini_decisions_handler_test.go` | `backend/internal/handler` | 295 | 365 | 12 | 14 |
| `test_gemini_decisions_routes_test.go` | `backend/internal/server/routes` | 168 | 168 | 3 | 7 |
| `test_gemini_decisions_prompt_audit_test.go` | `backend/internal/securityaudit` | 50 | 50 | 2 | 0 |
| **Total** | | **1127** | **1147** | **34** | **38** |

The same-account retry, backoff cancellation, and policy-stop retry tests are removed.
The two client-error service tests now form one 400/413/422 policy test.
Raw requested-name preservation assertions now require canonical names. `testing/synctest` is no longer needed.

Handler tests verify one call per account under pool retry configuration for 429, 500, and 503.
The service test at line 204 also checks an unreadable 503 body, one attributed failover event, and zero response writes.
They also verify that single-account 503 exhaustion sends no second request.
The upstream callback asserts that the handler has not committed a response before failover completes.
Terminal 400, 413, 422, and 404 replies retain the exact status and body.
Success replies retain raw bytes, filtered headers, and a default JSON content type.

The accepted-error matrix covers malformed JSON, null, arrays, malformed usage, read errors, size limits, and response-plus-transport-error.
Each case verifies one fixed attributed `response_error`, body closure, an untouched writer, and no failover.
Separate accepted-cancellation cases retain that event before cancellation returns.
The EOF-cancellation handler case records one actual mandatory usage row after a complete valid response.

Canonical prefixed requests record and bill `gemini-decision-1` at $0.10 per million ordinary or cached input tokens.
Configured requested and channel-mapped cards still charge distinct $2 and $4 input rates.
Dynamic pricing remains above the fallback. Output fallback price remains zero.

Complete top-level inventory:

```text
TestDecisionsModelBoundary
TestDecisionsRewritePreservesOpaqueFields
TestDecisionsSnakeCaseUsage
TestDecisionsTextBoundaries
TestGeminiDecisionsEligibility
TestGeminiDecisionsNativeURLHeadersMappingAndUsage
TestGeminiDecisionsUnmappedRequestIsVerbatim
TestGeminiDecisionsClientErrorsNeverFailOver
TestGeminiDecisionsFailoverDoesNotWrite
TestGeminiDecisionsAcceptedResponseNeverReplays
TestGeminiDecisionsPriceFallbackAndDynamicOverride
TestGeminiDecisionsTerminalPolicySkipPreservesError
TestGeminiDecisionsForbiddenBodyPreservesAccountPolicy
TestGeminiDecisionsErrorsUseNativeAccountState
TestGeminiDecisionsUnreadableAcceptedCancellationRecordsError
TestGeminiDecisionsTransportErrorKeepsClassificationWithoutRetry
TestGeminiDecisionsModerationTextOnly
TestGeminiDecisionsHandlerRejectsWrongPlatform
TestGeminiDecisionsHandlerRejectsMalformedModel
TestGeminiDecisionsHandlerSkipsTenIneligibleAndRecordsUsage
TestGeminiDecisionsHandlerFailoverThenUsage
TestGeminiDecisionsHandlerExhaustionNeverReplaysAccount
TestGeminiDecisionsHandlerWritesTerminalUpstreamStatusAndBody
TestGeminiDecisionsHandlerWritesVerbatimSuccessWithFilteredHeaders
TestGeminiDecisionsHandlerMalformedSuccessDoesNotFailOver
TestGeminiDecisionsHandlerPrefixedModelUsesConfiguredPricing
TestGeminiDecisionsHandlerBodyReadFailures
TestGeminiDecisionsHandlerCompositeUsesCanonicalRequestedModel
TestGeminiDecisionsHandlerRecordsCompleteUsageAfterCancellation
TestGeminiDecisionsRegisteredRouteUsesGoogleAuthAndBodyAllowlist
TestGeminiDecisionsCompositeBodyRoutePreservesPublicAllowlistAndBody
TestGeminiDecisionsEndpointMetadata
TestGeminiDecisionsPromptAuditExtractsTextWithoutMedia
TestGeminiDecisionsPromptAuditPlainInputAndEmptyMedia
```

### Shared build kit

Rework 4 changes no shared build-kit file.
The existing 13-file comparison across the parent and all five plugin/template repositories remains valid.
It covers the workflow, build script, eight installer sources, and three common test files.
The required standalone and combined entries use the complete shared kit.

### Standalone build

The final standalone entry ran after the service read-error repair and patch export.
Terminal `t20s`, named `decisions-r4-final-standalone`, exited **0**.

```sh
env -u SUB2API_BUILD_STAGE -u SUB2API_BUILD_PLATFORMS TMPDIR=/tmp \
  GIT_CONFIG_COUNT=1 GIT_CONFIG_KEY_0=credential.helper GIT_CONFIG_VALUE_0= \
  UPSTREAM_TAG=v0.2.26 python3 -B scripts/build.py
```

The working directory was `plugins/gemini-decisions`.
The fresh workspace was `/tmp/sub2api-plugins-cmeh4l57`.
The clone resolved `v0.2.26` to commit `9494105c7e350937a61bd78b3f913a5a10867f58`.
The entry passed the frontend build, five Decisions suites, native vet, shared tests, and installer tests.
It published five servers and five installers to `plugins/gemini-decisions/dist/build`.
The build entry removed its temporary workspace.
The Darwin arm64 server returned `Sub2API 0.2.26 (commit: unknown, built: unknown)` with exit 0.

### Combined build

The final combined entry ran after the standalone entry passed.
Terminal `t20t`, named `decisions-r4-final-combined`, exited **0**.

```sh
env -u UPSTREAM_TAG -u SUB2API_BUILD_STAGE -u SUB2API_BUILD_PLATFORMS \
  TMPDIR=/tmp GIT_CONFIG_COUNT=1 GIT_CONFIG_KEY_0=credential.helper \
  GIT_CONFIG_VALUE_0= python3 -B scripts/build.py
```

The working directory was the parent repository. The build script received no argument.
It resolved the latest release to `v0.2.26`, commit `9494105c7e350937a61bd78b3f913a5a10867f58`.
The fresh workspace was `/tmp/sub2api-plugins-7bzq_7m3`.
All ten patches applied in the required lexical order.
The entry passed the frontend build, all four plugin suites, native vet, shared tests, and installer tests.
It published five servers and five installers to the parent `dist/build`.
The build entry removed its temporary workspace.
The Darwin arm64 server returned `Sub2API 0.2.26 (commit: unknown, built: unknown)` with exit 0.

#### All 20 artifacts follow the final source edit

The latest source input was `plugins/gemini-decisions/patches/gemini-decisions.patch` at **2026-11-29 02:37:50.419045 UTC**.
The check covered `.gitmodules` and each root or plugin `patches/`, `tests/`, and `scripts/` tree.
It excluded bytecode caches.
Each output directory contains exactly ten files. Every file is newer than that input.

The artifact paths below are relative to each output directory.
Both time columns use **2026-11-29 UTC**.

| Artifact | Standalone modification time | Combined modification time |
| --- | --- | --- |
| `darwin-amd64/sub2api-plugins-installer-v0.2.26-darwin-amd64` | 02:44:51.564951 | 02:55:55.062949 |
| `darwin-amd64/sub2api-plugins-v0.2.26-darwin-amd64` | 02:44:49.908034 | 02:55:54.442698 |
| `darwin-arm64/sub2api-plugins-installer-v0.2.26-darwin-arm64` | 02:44:52.345864 | 02:55:55.341996 |
| `darwin-arm64/sub2api-plugins-v0.2.26-darwin-arm64` | 02:44:51.679357 | 02:55:55.297541 |
| `linux-amd64/sub2api-plugins-installer-v0.2.26-linux-amd64` | 02:44:49.415695 | 02:55:53.939261 |
| `linux-amd64/sub2api-plugins-v0.2.26-linux-amd64` | 02:44:49.333660 | 02:55:53.905217 |
| `linux-arm64/sub2api-plugins-installer-v0.2.26-linux-arm64` | 02:44:49.619867 | 02:55:54.113730 |
| `linux-arm64/sub2api-plugins-v0.2.26-linux-arm64` | 02:44:49.572170 | 02:55:54.016899 |
| `windows-amd64/sub2api-plugins-installer-v0.2.26-windows-amd64.exe` | 02:44:52.577710 | 02:55:55.717771 |
| `windows-amd64/sub2api-plugins-v0.2.26-windows-amd64.exe` | 02:44:52.499986 | 02:55:55.474155 |

### Repository state and cleanup

The plugin remains a local repository on unborn branch `main`.
Its configured origin is `https://github.com/Nanboom233/sub2api-gemini-decisions`.
This task made no commit, push, or remote repository.
The plugin status lists only its untracked build kit, licenses, patch, and flat tests.
Its generated `dist/` remains ignored.

The parent status contains `.gitmodules`, the task directory, and the new plugin directory.
It also contains the chief's existing backend spec changes and untracked `.vscode/`.
This worker did not edit those spec files or `.vscode/`.
Parent and plugin `git diff --check` passed.

The final manual records now reside in `~/.Trash`:

- `gemini-decisions-rework-4-source-final-20261129`
- `gemini-decisions-rework-4-compose-final-20261129`
- `gemini-decisions-rework-4-tests-final-20261129.jsonl`

The baseline and superseded candidate records also remain in `~/.Trash`:

- `gemini-decisions-rework-4-before-20261129`
- `gemini-decisions-rework-4-compose-20261129`
- `gemini-decisions-rework-4-tests-20261129.jsonl`
- `gemini-decisions-before-rework-4-report.md`
- `gemini-decisions-rework-4-before-error-read-fix.patch`

The final check found no manual source tree, composition tree, or focused-test JSON file at its old `/tmp` path.
Both final build workspace paths are absent. Both output directories have no temporary publication tree.
All Python entry points used `-B`. This revision created no bytecode cache.

## Rework 5

This revision addresses B1, S1, N1, and the chief's response-header item from `final-review-gpt-3.md`.
The handler must write `application/json` for this JSON-only endpoint and keep upstream status and body bytes.

Pristine `handler/gateway_systemone.go:246` writes only `c.Data(result.StatusCode, result.ContentType, result.Body)` on success.
It does not forward upstream headers or compile a response-header filter.
The Decisions handler follows that success-response shape with the fixed JSON media type.

The successful `UpstreamHeaders` metadata still has a native billing consumer.
`service/gateway_usage_billing.go:1359` calls the request-ID resolver in `service/upstream_request_id.go:45`.
That resolver reads the account's configured response header.
The service therefore keeps its metadata clone. The handler returns none of those upstream headers to the client.
`GeminiDecisionsForwardResult` still adds only status and body to `ForwardResult`.

Pristine `service/gateway_systemone.go:24–32` defines a protocol-specific terminal error and its status-only error text.
Decisions now owns the same small error shape, plus the body required by its terminal response contract.

### Four review items

| Item | Final source and evidence |
| --- | --- |
| B1. Fixed response media type | Handler `gemini_decisions_handler.go:202` always writes `application/json`. The test at `test_gemini_decisions_handler_test.go:183–208` supplies HTML-labelled JSON with script text and checks unchanged HTTP 201 and bytes. |
| Chief. Success response headers | The handler removes the response-header import, filter compilation, header copy, and upstream media-type lookup. Service `gemini_decisions_service.go:135` retains headers only as native metadata for the configured request-ID consumer. The same handler test checks absent upstream headers and a recorded request ID. |
| S1. Decisions terminal error | Service `:23–30` defines `GeminiDecisionsUpstreamError` with status, body, and an `Error` method. Service `:187–190` returns it. Handler `:193–195` writes its status and body. The service test at `:338–344` checks its Decisions identity and preserved body. |
| N1. Switch budget | The handler test at `:138–164` uses three eligible accounts and `maxAccountSwitches = 1`. Repeated 503 replies cause exactly two attempts, on accounts 900 and 901. Account 902 remains unused. The original single-account case still permits only one attempt. |

No new response helper, filter owner, or content-type field was added.
The handler still copies only `result.ForwardResult` before the mandatory usage task at lines 205–214.
The five flat suites retain their original package annotations.

### Before and after counts

Counts compare the final Rework 4 candidate with Rework 5.
The production patch remains **8 files and 13 hunks**, with **576 additions and zero deletions** against pristine upstream.
Its physical size changes from **689 to 688 lines**.

| Patched upstream file | Rework 4 additions | Rework 5 additions | Change |
| --- | ---: | ---: | ---: |
| `internal/service/gemini_decisions_service.go` | 182 | 191 | +9 |
| `internal/handler/gemini_decisions_handler.go` | 251 | 241 | -10 |
| `internal/pkg/geminidecisions/decisions.go` | 105 | 105 | 0 |
| `internal/server/routes/gateway.go` | 13 | 13 | 0 |
| `internal/handler/endpoint.go` | 5 | 5 | 0 |
| `internal/service/billing_service.go` | 9 | 9 | 0 |
| `internal/service/content_moderation_input.go` | 8 | 8 | 0 |
| `internal/securityaudit/prompt_snapshot.go` | 4 | 4 | 0 |
| **Total** | **577** | **576** | **-1** |

| Flat suite | Rework 4 lines | Rework 5 lines | Top-level passes | Subtest passes |
| --- | ---: | ---: | ---: | ---: |
| `test_gemini_decisions_protocol_test.go` | 110 | 110 | 4 | 0 |
| `test_gemini_decisions_service_test.go` | 454 | 455 | 13 | 17 |
| `test_gemini_decisions_handler_test.go` | 365 | 381 | 12 | 16 |
| `test_gemini_decisions_routes_test.go` | 168 | 168 | 3 | 7 |
| `test_gemini_decisions_prompt_audit_test.go` | 50 | 50 | 2 | 0 |
| **Total** | **1147** | **1164** | **34** | **40** |

Top-level tests remain at 34. One success-response test changed its name.
The exhaustion test now has two subtests, so the subtest count changes from 38 to 40.

### Patch and package checks

Standalone `git apply --binary --check`, application, and `git diff --check` passed on pristine commit `9494105c`.
All ten patches also passed lexical checks, application, and the combined whitespace check.
The order was Candy, Decisions, signature rectifier, then quota extension.
The existing Candy vendor patch emitted its three whitespace warnings.
Decisions still has zero overlap with the other plugin file sets of 56, 10, and 32 paths.
The patch contains no test path.

`gofmt -d` produced no output for all eight production files and five suites.
The five-package focused test command from Rework 4 passed with zero failures or skips.
Terminal `t211`, named `decisions-r5-focused`, exited 0.
Terminal `t212`, named `decisions-r5-vet`, passed `go vet -tags=unit` on all five packages and exited 0.
The staged suites match the plugin's flat suite files.
This revision changes no shared build-kit file. The existing 13-file comparison remains valid.

### Standalone build

Terminal `t213`, named `decisions-r5-standalone`, exited **0** after the final patch export.
It ran in `plugins/gemini-decisions` with the required entry:

```sh
env -u SUB2API_BUILD_STAGE -u SUB2API_BUILD_PLATFORMS TMPDIR=/tmp \
  GIT_CONFIG_COUNT=1 GIT_CONFIG_KEY_0=credential.helper GIT_CONFIG_VALUE_0= \
  UPSTREAM_TAG=v0.2.26 python3 -B scripts/build.py
```

The fresh workspace was `/tmp/sub2api-plugins-kahcwppa`.
The clone resolved `v0.2.26` to commit `9494105c7e350937a61bd78b3f913a5a10867f58`.
The frontend, five Decisions suites, native vet, common tests, and installer tests passed.
The entry published ten executables to `plugins/gemini-decisions/dist/build` and removed its temporary workspace.
The Darwin arm64 server returned `Sub2API 0.2.26 (commit: unknown, built: unknown)` with exit 0.

### Combined build

Terminal `t216`, named `decisions-r5-combined`, exited **0** after the standalone entry passed.
It ran in the parent repository with no build-script argument:

```sh
env -u UPSTREAM_TAG -u SUB2API_BUILD_STAGE -u SUB2API_BUILD_PLATFORMS \
  TMPDIR=/tmp GIT_CONFIG_COUNT=1 GIT_CONFIG_KEY_0=credential.helper \
  GIT_CONFIG_VALUE_0= python3 -B scripts/build.py
```

The entry resolved the latest release to `v0.2.26`, commit `9494105c7e350937a61bd78b3f913a5a10867f58`.
Its fresh workspace was `/tmp/sub2api-plugins-152ddjy1`.
All ten patches applied in lexical order.
The frontend, all four plugin suites, native vet, common tests, and installer tests passed.
The entry published ten executables to the parent `dist/build` and removed its temporary workspace.
The Darwin arm64 server returned `Sub2API 0.2.26 (commit: unknown, built: unknown)` with exit 0.

### All 20 artifacts follow the final source edit

The latest source input was `plugins/gemini-decisions/patches/gemini-decisions.patch` at **2026-11-29 03:17:07.962977 UTC**.
The check covered `.gitmodules` and each root or plugin `patches/`, `tests/`, and `scripts/` tree.
It excluded bytecode caches.
Each output directory contains exactly ten files. Every file is newer than that input.
The paths below are relative to each output directory. Both time columns use **2026-11-29 UTC**.

| Artifact | Standalone modification time | Combined modification time |
| --- | --- | --- |
| `darwin-amd64/sub2api-plugins-installer-v0.2.26-darwin-amd64` | 03:24:32.302677 | 03:36:11.692580 |
| `darwin-amd64/sub2api-plugins-v0.2.26-darwin-amd64` | 03:24:31.252070 | 03:36:11.578509 |
| `darwin-arm64/sub2api-plugins-installer-v0.2.26-darwin-arm64` | 03:24:32.761765 | 03:36:11.999990 |
| `darwin-arm64/sub2api-plugins-v0.2.26-darwin-arm64` | 03:24:32.460209 | 03:36:11.850463 |
| `linux-amd64/sub2api-plugins-installer-v0.2.26-linux-amd64` | 03:24:30.744861 | 03:36:11.228038 |
| `linux-amd64/sub2api-plugins-v0.2.26-linux-amd64` | 03:24:30.705303 | 03:36:11.153734 |
| `linux-arm64/sub2api-plugins-installer-v0.2.26-linux-arm64` | 03:24:31.034114 | 03:36:11.446023 |
| `linux-arm64/sub2api-plugins-v0.2.26-linux-arm64` | 03:24:30.964523 | 03:36:11.401964 |
| `windows-amd64/sub2api-plugins-installer-v0.2.26-windows-amd64.exe` | 03:24:33.457612 | 03:36:12.337486 |
| `windows-amd64/sub2api-plugins-v0.2.26-windows-amd64.exe` | 03:24:33.078465 | 03:36:12.207882 |

### Cleanup and spec ownership

The final manual records reside in `~/.Trash`:

- `gemini-decisions-rework-5-source-20261129`
- `gemini-decisions-rework-5-compose-20261129`
- `gemini-decisions-rework-5-tests-20261129.jsonl`
- `gemini-decisions-before-rework-5.patch`
- `gemini-decisions-before-rework-5-report.md`

The Rework 4 source snapshot remains unchanged for the before-and-after comparison.
This worker made no commit, push, or remote repository.
This worker did not edit `.trellis/spec/` or `.vscode/`.
The chief owns the corresponding spec updates for response headers, media type, and terminal error identity.

The final check found all five Trash records above and no old manual record path under `/tmp`.
Both build workspace paths are absent. Neither output directory has a temporary publication tree.
All Python entry points used `-B`. This revision created no bytecode cache.
The final parent and plugin status matches the repository-state baseline above.
Both repositories passed `git diff --check`.

## Rework 6

This revision keeps the existing architecture and applies the five items from `worker-task-rework-6.md`.
The accepted-response reader stays inside the 2xx branch.
Non-2xx responses use the native Gemini error-body reader, then close the body before cancellation or status policy.
Terminal HTTP errors retain their upstream status through `GeminiDecisionsUpstreamError`.

Pristine `service/gemini_messages_compat_service.go:72–82` reads a bounded error body, ignores read errors, and does not close it.
Its default limit is 512 KiB, from `service/gateway_service.go:69`. Configuration can increase that limit.

| Item | Final evidence |
| --- | --- |
| Native error reader | Service `gemini_decisions_service.go:103–110` reserves `ReadUpstreamResponseBody` for 2xx. Lines `:151–157` read non-2xx bytes, close once, and check cancellation before account policy. Lines `:187–190` return the typed terminal status and body. |
| Inline client-status guard | Service `:171` checks 400, 413, and 422 directly. It no longer calls `IsSystemOneRequestErrorStatus`. |
| Test counter cleanup | Service suite removes the unasserted `rateLimitCalls` and `overloadCalls` fields. Their repository methods remain no-ops. The retained `closeCalls` field has an assertion. |
| Consistent unit tags | Route and prompt-audit suites now start with `//go:build unit`. All five suites retain their package annotations. |
| Contract comments | Service `:17` and `:24` document the result and terminal error. Handler `endpoint.go:37` documents the Decisions endpoint constant. |

`TestGeminiDecisionsOversizedClientErrorKeepsStatus` at service-suite line 202 sends a body larger than 600 KiB.
It checks the typed HTTP 400, exact 512 KiB prefix, ops status 400, no response write, and exactly one body close.
The unreadable-503 failover case remains in the passing service suite.
Only the endpoint and service production patch blocks changed.
The protected handler billing blocks, sorted-key loops, and five model-prefix sites remain unchanged.

| Count | Rework 5 | Rework 6 |
| --- | ---: | ---: |
| Production files / hunks | 8 / 13 | 8 / 13 |
| Patch physical lines | 688 | 689 |
| Production additions / deletions | 576 / 0 | 577 / 0 |
| Service production lines | 191 | 191 |
| Endpoint additions | 5 | 6 |
| Service suite lines | 455 | 473 |
| Handler suite lines | 381 | 381 |
| Protocol suite lines | 110 | 110 |
| Route suite lines | 168 | 170 |
| Prompt-audit suite lines | 50 | 52 |
| All five suite lines | 1164 | 1186 |
| Top-level tests / subtests | 34 / 40 | 35 / 40 |

Standalone and four-plugin lexical `git apply --binary --check`, application, and `git diff --check` passed on pristine commit `9494105c`.
All ten patches applied in Candy, Decisions, signature rectifier, and quota extension order.
The existing Candy vendor patch emitted its three whitespace warnings.
The Decisions patch contains no test file and has zero overlap with the other file sets of 56, 10, and 32 paths.

`gofmt -d` produced no output for all eight production files and five suites.
Terminal `t2fq`, named `decisions-r6-focused`, passed all five packages with 35 top-level tests and 40 subtests.
It reported no failure or skip and exited 0.
Terminal `t2fr`, named `decisions-r6-vet`, passed `go vet -tags=unit` on all five packages and exited 0.
The staged suites match the plugin files. The shared build kit remains unchanged.

The standalone build ran `UPSTREAM_TAG=v0.2.26 python3 -B scripts/build.py` in `plugins/gemini-decisions`.
Terminal `t2fs`, named `decisions-r6-standalone`, exited **0**.
The fresh workspace `/tmp/sub2api-plugins-5cpivqcg` resolved the pinned commit, ran the required suites, and published ten executables.
The entry removed that workspace. Its Darwin arm64 server returned `Sub2API 0.2.26 (commit: unknown, built: unknown)` with exit 0.

The parent then ran argument-free `python3 -B scripts/build.py` with `UPSTREAM_TAG` and build-stage/platform overrides unset.
Terminal `t2g4`, named `decisions-r6-combined`, exited **0**.
The fresh workspace `/tmp/sub2api-plugins-jkjuz0pg` resolved `v0.2.26` to commit `9494105c7e350937a61bd78b3f913a5a10867f58`.
It passed frontend, four-plugin, native vet, common, and installer checks, then published ten executables.
The entry removed its workspace. Its Darwin arm64 server also returned `Sub2API 0.2.26 (commit: unknown, built: unknown)` with exit 0.

All 20 executables are strictly newer than the final patch export at **2026-11-29 15:01:47.193022 UTC**.
The source check covered `.gitmodules` and all root/plugin `patches/`, `tests/`, and `scripts/` files, excluding bytecode caches.
Both output directories contain exactly ten files with matching platform/name inventories.

| Output | Earliest modification, UTC | Latest modification, UTC |
| --- | --- | --- |
| `plugins/gemini-decisions/dist/build` | 2026-11-29 15:12:30.313586 | 2026-11-29 15:12:31.641165 |
| Parent `dist/build` | 2026-11-29 15:28:00.164913 | 2026-11-29 15:28:01.583580 |

After the package checks, this worker moved the source, baseline, composition tree, test JSON, and old report to `~/.Trash`.
The previous patch also moved there before export. The final check found those Trash records absent.
Their original `/tmp` paths and both build workspace paths are also absent.
Neither output directory contains a temporary publication tree.
The parent and plugin status retain the previous uncommitted state, and both pass `git diff --check`.
This worker made no commit, push, remote repository, spec edit, root README edit, or `.vscode/` edit.
