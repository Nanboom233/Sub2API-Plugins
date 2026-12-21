# Research: v0.2.30 Patch Verification

- Query: Verify the four failing patch contexts and their semantic effects.
- Scope: Public upstream v0.2.29 and v0.2.30 source and all five active plugins.
- Date: 2026-12-17.
- Upstream trees: `<tmp>/sub2api-v0229-probe` and `<tmp>/sub2api-v0230-probe`.

## Decision

Four context adjustments let all five plugin sets apply to v0.2.30 in the tested orders.
Mistral and Quota also apply together in both orders.
The two resulting trees compare equal with `diff -qr --exclude=.git`.
The checks found no additional forward patch conflicts in those orders.

The full reverse check fails under the default upstream Git attributes.
Candy's binary `texmath.js` contains CRLF bytes while upstream marks JavaScript as LF text.
This same failure reproduces on v0.2.29.
A temporary Git attribute override makes the remaining reverse checks pass.
Do not report the default full reverse check as a pass.

These checks used temporary source and patch copies.
They establish patch application, not compilation, runtime behavior, or database behavior.
No manual Go build, vet, or test ran.

## Patch application results

The four temporary adjustments preserve the upstream additions.
They put the upstream video branch before the Mistral hook.
They retain both scheduler projections and both bulk cleanup branches.
They add the new `context` import to the Decisions hunk context.

Each step ran `git apply --check --binary --verbose` before `git apply --binary`.
The patches within each set ran separately in lexical order, as in `scripts/build.py:81-85`.
Each set used its own clean Git-initialized v0.2.30 copy.

| Set | Forward checks | Forward applies | Reverse checks |
| --- | --- | --- | --- |
| Candy, seven patches | 7/7 exit 0 | 7/7 exit 0 | See full-combination result. |
| Gemini Decisions | 1/1 exit 0 | 1/1 exit 0 | See full-combination result. |
| Gemini Signature Rectifier | 1/1 exit 0 | 1/1 exit 0 | See full-combination result. |
| Mistral, six patches | 6/6 exit 0 | 6/6 exit 0 | See the two pair orders. |
| Quota | 1/1 exit 0 | 1/1 exit 0 | See the two pair orders. |
| Mistral then Quota | 7/7 exit 0 | 7/7 exit 0 | 7/7 exit 0. |
| Quota then Mistral | 7/7 exit 0 | 7/7 exit 0 | 7/7 exit 0. |
| Candy, Decisions, Rectifier, Mistral, Quota | 16/16 exit 0 | 16/16 exit 0 | 13 passed. Candy `0003` failed next. |

The combined reverse run checked and reversed each patch in reverse application order.
It stopped at Candy `0003-vendor-assets.patch` with exit 1.
After the temporary attribute override, Candy `0003`, `0002`, and `0001` each passed and reversed.
The restored source tree matched the original with `diff -qr --exclude=.git`.

The forward checks showed offsets, including Decisions gateway offsets of +6, +8, +25, +34, and +34.
The forward application of Candy `0003` reported trailing whitespace at patch lines 238, 290, and 354.
It still returned exit 0.
The previous report's statement that the `--check` commands gave no whitespace warnings remains limited to those check commands.
Actual application emits the three warnings.

## Reverse failure: Candy's binary JavaScript

`plugins/codex-candy-eval/patches/0003-vendor-assets.patch:416-420` adds `backend/internal/codexeval/web/vendor/texmath.js` as a Git binary patch.
The resulting file has 14,071 bytes and 368 CRLF line endings.
Upstream `.gitattributes:10` sets `*.js text eol=lf`.
The attribute file is identical in v0.2.29 and v0.2.30.

Git's normal filtered blob identity differs from the binary patch's raw blob identity.
The reverse check therefore returns exit 1 for `texmath.js`.
Applying Candy `0003` to a clean v0.2.29 tree and checking its reverse reproduced the same error.

The diagnostic added this temporary, local Git attribute:

```text
backend/internal/codexeval/web/vendor/texmath.js -text
```

With that override, `git apply -R --check --binary` and `git apply -R --binary` both returned 0.
The override stayed inside the temporary copy's `.git/info/attributes`.
This result identifies the attribute interaction. It does not change the default failure.

## Semantic interaction

### Video routing and Mistral forwarding

Keep the `openaivideo.File(ctx)` branch before the Mistral hook.
Upstream creates that context in `backend/internal/handler/openai_video_files.go:103-150`.
Video requests require `OpenAIEndpointCapabilityCodexVideoRead` at `openai_gateway_handler.go:741-746`.
The capability requires a direct OpenAI OAuth account at `backend/internal/service/account.go:2128-2143`.
The bridge repeats the account check at `backend/internal/service/codex_video_read_bridge.go:529-535`.

The two branches are disjoint for a normally admitted request.
Keeping the video branch first also preserves the upstream rejection path for an invalid video account.
Putting the Mistral hook first would validate history and attach Mistral state before that rejection.
The Mistral hook must still change `Forward` to named results for its deferred finalizer.

### Usage and billing

The new `OpenAIUsage` tier fields are zero for Mistral's named-field ACP usage literals.
See `plugins/sub2api-mistral-provider/patches/0003-runtime-session.patch:2704-2713` and `0004-gateway-forwarding.patch:933-944`.
In the inspected v0.2.30 production code, only the video bridge constructs `TurnUsages`.
That construction is at `backend/internal/service/codex_video_read_bridge.go:637`.

For an empty `TurnUsages` slice, token pricing uses aggregate `result.Usage` and the result-level tier.
See `backend/internal/service/openai_gateway_usage.go:289-304,861-887`.
Account statistics also use aggregate tokens when the slice is empty at `account_stats_pricing.go:312-331`.
Thus zero-valued new tier fields preserve the current Mistral ACP aggregate path.
The conclusion applies to the inspected path and still needs the project's billing tests after implementation.

### Nearby upstream changes

Distances below compare v0.2.29 upstream hunk ranges with the original plugin hunk ranges.
The search included all Mistral and Quota hunks in each requested file and a 20-line window.

| Upstream file | Nearby change | Effect |
| --- | --- | --- |
| `openai_gateway_forward.go` | New import is 3 lines from the Mistral context. The video branch overlaps it. | The adjusted hunk preserves the branch. |
| `account_repo.go` | Video clear helpers overlap Quota's hunk near old line 3162. Video cleanup overlaps old line 3310. | The applied helpers follow both video helpers. The bulk expression retains video, Ollama, probe, and quota cleanup. |
| `scheduler_cache.go` | The new video metadata projection shares Mistral's insertion boundary. | The adjusted hunk keeps both projections. |
| `admin_account.go` | A new invalidation at old line 1093 is 15 lines from a Quota hunk. The new update-and-invalidate block at old line 1165 is 1 line from a Mistral hunk. | The composed source retains the Mistral guard, repository update, and after-commit invalidation. |
| `CreateAccountModal.vue` | The new video reset at old line 5560 is 4 lines from a Mistral hunk. | Both remain after application. |
| `openai_gateway_cc_pipeline.go`, `openai_gateway_messages.go`, `openai_ws_http_bridge.go`, `account_test_service.go`, `EditAccountModal.vue` | No upstream hunk fell within 20 old lines of a Mistral or Quota hunk. | Their other upstream changes still need normal integration validation. |

The current Mistral guard strips only keys in `MistralManagedExtraKeys`.
Its admin integration is at `0005-quota-account-policy.patch:353-446,657-669`.
The proposed Option 2 object has its own `mistral_usage_snapshot` key.
The upstream video keys use `codex_video_read_bridge` names.
There is no key-name collision in the inspected design.
Preserve the upstream video cleanup and invalidation when changing the Mistral snapshot logic.
The Option 2 object and its migration behavior were not implemented or tested here.
The existing design is in `.trellis/tasks/12-17-mistral-plugin-comprehensive-slimming/research/quota-snapshot-and-account-fields.md:70-72,103-115`.

### Gemini Decisions

The `context` import is the only patch-context change needed for the tested v0.2.30 forward application.
It is not proof that the complete plugin needs no semantic or runtime validation.
Upstream adds a video branch within the context of the Decisions System One hunk.
After application, that video branch stays in the Responses path and the System One narrowing stays afterward.
See `backend/internal/server/routes/gateway.go:755-778` and `plugins/gemini-decisions/patches/gemini-decisions.patch:962-975`.

Upstream adds `/files` to the excluded prompt-audit routes at `prompt_audit_route_coverage_test.go:60`.
The Decisions patch adds `/decisions` to audited routes and adds the Decisions handler to `/systemone`.
Both lists remain in the applied fixture.
The fixture and route behavior were inspected, not executed.

### Scheduler edit distance

On the unpatched v0.2.30 source, the Mistral insertion is between lines 1582 and 1583.
The Quota insertion is between lines 1774 and 1775.
Their insertion coordinates are 1582.5 and 1774.5, so `d = 192` lines.
The source anchors are `scheduler_cache.go:1577-1583,1772-1775`.
The original patch hunks are `0005-quota-account-policy.patch:339-348` and `quota-extension.patch:728-739`.
In the Mistral-then-Quota tree, the projection call is at line 1584 and the quota append is at line 1778.

### Quota section number

The quota patch contains 33 `diff --git` sections.
`backend/internal/repository/account_repo.go` is section **5**, at `quota-extension.patch:181-644`.
The failed `BulkUpdate` hunk is at `:578-602`.
Section 27 starts at `:2521` and is `UsageProgressBar.vue`.
The revised `prd.md` explicitly covers section 5 (`P:578-602`, in-place edit) and section 27 (`P:2521-2643`) for Stage 2 approval.

## Repository state and status bar

The parent `git status --short` showed the untracked active task directory and `.vscode/`.
All six submodules returned empty `git status --short`.
The parent and all six submodules returned no output from `git diff --shortstat`.
The parent's staged shortstat was also empty.
The same parent and submodule state was present at the start and end of this follow-up.

The untracked task directory contains three research documents timestamped 22:09:52.
Their presence and a Git status listing do not establish who wrote them.
Git cannot attribute untracked files to one of the research workers.
Therefore the available evidence confirms no tracked diff and clean submodules, but not a claim about all workers' authorship.
The observed `+812 -438` status-bar count does not match a current tracked Git diff.
Its source cannot be determined from these Git commands.

## Original failing patch hunks

The hunks below are the original repository patch text.
The temporary adjustments were made only to copies.

### Mistral forwarding: `0004-gateway-forwarding.patch:2279-2296`

```diff
@@ -19,7 +19,16 @@ import (
 )
 
 // Forward forwards request to OpenAI API
-func (s *OpenAIGatewayService) Forward(ctx context.Context, c *gin.Context, account *Account, body []byte) (*OpenAIForwardResult, error) {
+func (s *OpenAIGatewayService) Forward(ctx context.Context, c *gin.Context, account *Account, body []byte) (result *OpenAIForwardResult, forwardErr error) {
+	if account != nil && account.Platform == PlatformMistral {
+		if err := validateMistralResponsesHistory(body); err != nil {
+			writeOpenAIResponsesFallbackError(c, http.StatusBadRequest, "invalid_request_error", err.Error())
+			return nil, err
+		}
+		var finishMistral func()
+		ctx, finishMistral = s.beginMistralForward(ctx, c, account, time.Now(), gjson.GetBytes(body, "model").String(), &result, &forwardErr)
+		defer finishMistral()
+	}
 	beginUpstreamResponseModelObservation(c)
 	ClearActualOpenAIUpstreamEndpoint(c)
 	if shouldForwardOpenAIResponsesViaRawChatCompletions(account) {
```

### Mistral scheduler: `0005-quota-account-policy.patch:339-348`

```diff
@@ -1574,6 +1574,9 @@ func buildSchedulerMetadataAccount(account service.Account) service.Account {
 			metadata.Credentials["subscription_tier"] = tier
 		}
 	}
+	if account.Platform == service.PlatformMistral {
+		projectMistralSchedulerMetadata(&metadata, account)
+	}
 	return metadata
 }
 
```

### Quota account repository: `quota-extension.patch:578-602`

```diff
@@ -3310,12 +3635,22 @@ func (r *accountRepository) BulkUpdate(ctx context.Context, ids []int64, updates
 			extraExpression += " || $" + itoa(idx) + "::jsonb"
 			args = append(args, payload)
 			idx++
-			if upstreamBillingProbeExplicitlyDisabled(updates.Extra) || upstreamBillingProbeSnapshotClearRequested(updates.Extra) {
+			clearProbe := upstreamBillingProbeExplicitlyDisabled(updates.Extra) || upstreamBillingProbeSnapshotClearRequested(updates.Extra)
+			if clearProbe {
 				extraExpression = "(" + extraExpression + ") - 'upstream_billing_probe'"
 			}
-			if ollamaCloudUsageSnapshotClearRequested(updates.Extra) {
+			clearOllama := ollamaCloudUsageSnapshotClearRequested(updates.Extra)
+			if clearOllama {
 				extraExpression = "(" + extraExpression + ") - 'ollama_cloud_usage_snapshot'"
 			}
+			if quotaClearKeys := apiKeyQuotaClearKeys(updates.Extra); len(quotaClearKeys) > 0 {
+				if !clearProbe && !clearOllama {
+					extraExpression = "(" + extraExpression + ")"
+				}
+				for _, key := range quotaClearKeys {
+					extraExpression += " - '" + key + "'"
+				}
+			}
 		}
 		eligibleAccount := "platform IN (" + ollamaCloudUsagePlatformsSQL + ") AND type = 'apikey'"
 		groupIdentityChanged := ""
```

### Gemini Decisions routes: `gemini-decisions.patch:927-1024`

```diff
diff --git a/backend/internal/server/routes/gateway.go b/backend/internal/server/routes/gateway.go
index 48e4b1a..6202afd 100644
--- a/backend/internal/server/routes/gateway.go
+++ b/backend/internal/server/routes/gateway.go
@@ -3,6 +3,7 @@ package routes
 import (
 	"fmt"
 	"net/http"
+	"slices"
 	"strings"
 
 	"github.com/Wei-Shaw/sub2api/internal/config"
@@ -217,7 +218,13 @@ func RegisterGatewayRoutes(
 			dispatchOpenAICompatibleGateway(c, h.OpenAIGateway.Messages, h.Gateway.Messages)
 		})
 		// System One carries only JSON text; groupBodyLimit applies the text body limit.
-		gateway.POST("/systemone", h.Gateway.SystemOne)
+		gateway.POST("/systemone", func(c *gin.Context) {
+			if getGroupPlatform(c) == service.PlatformGemini {
+				h.Gateway.SystemOneDecisions(c)
+				return
+			}
+			h.Gateway.SystemOne(c)
+		})
 		// /v1/messages/count_tokens: OpenAI bridges upstream, Grok estimates
 		// locally, and Anthropic-compatible platforms retain their existing path.
 		gateway.POST("/messages/count_tokens", countTokensHandler)
@@ -355,6 +362,7 @@ func RegisterGatewayRoutes(
 	gemini.Use(compositeGeminiTarget)
 	gemini.Use(requireGroupGoogle)
 	{
+		gemini.POST("/decisions", h.Gateway.GeminiV1BetaDecisions)
 		gemini.GET("/models", h.Gateway.GeminiV1BetaListModels)
 		gemini.GET("/models/:model", h.Gateway.GeminiV1BetaGetModel)
 		// Gin treats ":" as a param marker, but Gemini uses "{model}:{action}" in the same segment.
@@ -739,6 +747,14 @@ func compositeTargetPlatformMiddleware(resolver *service.CompositeRouteResolver)
 					return
 				}
 			}
+			if routePath == handler.EndpointSystemOne {
+				var ok bool
+				if decision, ok = narrowCompositeDecisionForSystemOne(decision); !ok {
+					requestmodel.ResetRequestBody(c.Request, body)
+					c.Next()
+					return
+				}
+			}
 			c.Request = c.Request.WithContext(service.WithCompositeRouteDecision(c.Request.Context(), decision))
 			if upstreamModel := strings.TrimSpace(decision.UpstreamModel); upstreamModel != "" && upstreamModel != model && gjson.ValidBytes(body) {
 				if _, modelPath := requestmodel.JSONModelPathForRoute(routePath, body); modelPath != "" {
@@ -759,6 +775,18 @@ func compositeGeminiTargetPlatformMiddleware(resolver *service.CompositeRouteRes
 		apiKey, ok := middleware.GetAPIKeyFromContext(c)
 		if ok && apiKey != nil && apiKey.Group != nil && apiKey.Group.Platform == service.PlatformComposite {
 			model := compositeGeminiModelFromParams(c)
+			if model == "" && c.Request.Method == http.MethodPost && c.FullPath() == handler.EndpointGeminiV1BetaDecisions {
+				body, err := pkghttputil.ReadRequestBodyWithPrealloc(c.Request)
+				if err != nil {
+					if middleware.RejectRequestBodyReadError(c, "middleware.composite_route", err) {
+						return
+					}
+					middleware.AbortWithRequestBodyReadFailure(c, "middleware.composite_route", err)
+					return
+				}
+				model = strings.TrimPrefix(requestmodel.FromBodyForRoute(c.FullPath(), c.GetHeader("Content-Type"), body), "models/")
+				requestmodel.ResetRequestBody(c.Request, body)
+			}
 			if model != "" {
 				decision, err := resolver.Resolve(c.Request.Context(), apiKey.Group.ID, model, service.CompositeRouteEndpointGemini)
 				if err != nil {
@@ -819,6 +847,28 @@ func narrowCompositeDecisionForGeminiEndpoint(decision service.CompositeRouteDec
 	return decision, true
 }
 
+// narrowCompositeDecisionForSystemOne keeps System One on a single platform and rejects wildcard Gemini claims.
+func narrowCompositeDecisionForSystemOne(decision service.CompositeRouteDecision) (service.CompositeRouteDecision, bool) {
+	switch decision.Source {
+	case service.CompositeRouteSourceAccount:
+		if decision.RequiredClaimStrength == service.CompositeClaimWildcard && decision.TargetPlatform == service.PlatformGemini {
+			if platform, ok := service.DetectModelPlatform(decision.PublicModel); !ok || platform != service.PlatformGemini {
+				return service.CompositeRouteDecision{}, false
+			}
+		}
+	case service.CompositeRouteSourceAccountPool:
+		if slices.Contains(decision.CandidatePlatforms, service.PlatformTypeSafe) {
+			decision.Source = service.CompositeRouteSourceAccount
+			decision.TargetPlatform = service.PlatformTypeSafe
+			decision.CandidatePlatforms = nil
+			if strings.TrimSpace(decision.UpstreamModel) == "" {
+				decision.UpstreamModel = decision.PublicModel
+			}
+		}
+	}
+	return decision, true
+}
+
 // grokCustomVoiceEndpoint derives the upstream Voice endpoint for the
 // /custom-voices/:voice_id[/audio] routes.
 //
```

### Gemini Decisions audit coverage: `gemini-decisions.patch:1025-1045`

```diff
diff --git a/backend/internal/server/routes/prompt_audit_route_coverage_test.go b/backend/internal/server/routes/prompt_audit_route_coverage_test.go
index 5912b09..b7dc1ad 100644
--- a/backend/internal/server/routes/prompt_audit_route_coverage_test.go
+++ b/backend/internal/server/routes/prompt_audit_route_coverage_test.go
@@ -29,7 +29,7 @@ func TestEveryGatewayPOSTRouteIsClassifiedForPromptAuditCoverage(t *testing.T) {
 
 	audited := map[string][]string{
 		"/messages":                 {"gateway_handler.go", "openai_gateway_handler.go"},
-		"/systemone":                {"gateway_systemone.go"},
+		"/systemone":                {"gateway_systemone.go", "gemini_decisions_handler.go"},
 		"/responses":                {"gateway_handler_responses.go", "openai_gateway_handler.go"},
 		"/responses/*subpath":       {"gateway_handler_responses.go", "openai_gateway_handler.go"},
 		"/chat/completions":         {"gateway_handler_chat_completions.go", "openai_chat_completions.go"},
@@ -48,6 +48,7 @@ func TestEveryGatewayPOSTRouteIsClassifiedForPromptAuditCoverage(t *testing.T) {
 		"/videos/extensions":        {"grok_media.go"},
 		"/models/*modelAction":      {"gemini_v1beta_handler.go"},
 		"/cachedContents":           {"gemini_cached_contents_handler.go"},
+		"/decisions":                {"gemini_decisions_handler.go"},
 		"/tts":                      {"grok_audio.go"},
 		"/web_search":               {"gateway_web_search.go"},
 		"/x_search":                 {"gateway_web_search.go"},
```
