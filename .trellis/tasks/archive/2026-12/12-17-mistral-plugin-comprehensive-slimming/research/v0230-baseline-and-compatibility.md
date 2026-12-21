# Research: Sub2API v0.2.30 Baseline and Patch Compatibility

- Query: Assess the upstream upgrade and the repository-wide version baseline.
- Scope: Parent repository, six plugin submodules, and public upstream source.
- Date: 2026-12-17.
- Source: [Sub2API v0.2.30](https://github.com/Wei-Shaw/sub2api/releases/tag/v0.2.30).
- Old source: `<tmp>/sub2api-v0229-probe`.
- New source: `<tmp>/sub2api-v0230-probe`.

## Decision

The task has been revised to target `v0.2.30` (pending Stage 2 approval of `prd.md`).
The v0.2.30 upgrade needs changes in Mistral, Quota, and Gemini Decisions, all recorded in `prd.md` (14 core + 7 workflow files).

The three failing plugin sets have four distinct failed patch locations.
Mistral fails in `openai_gateway_forward.go` and `scheduler_cache.go`.
Quota fails in `account_repo.go`.
Gemini Decisions fails in `routes/gateway.go`.
Codex Candy and Gemini Signature Rectifier pass their standalone patch checks.

## Upstream tags and build inputs

The unauthenticated command `GIT_TERMINAL_PROMPT=0 git ls-remote --tags https://github.com/Wei-Shaw/sub2api.git 'refs/tags/v0.2.30*' 'refs/tags/v0.2.29*'` returned exit code 0.
The command disabled the system and global Git configuration.

| Tag | Tag object | Dereferenced commit |
| --- | --- | --- |
| `v0.2.29` | `741b541585a3a2f894c62f60d442323a41835584` | `b0d97176144fddc6e860a011bb43e10397650165` |
| `v0.2.30` | `6d6e2ec9b296e036c91f32bcac7a61157e543ec3` | `bbdd6de93857a7c3c1a678488f9a963ba4406896` |

At the time of this research, GitHub marks v0.2.30 as the latest release.
Both source archives came from unauthenticated public GitHub URLs.
The two extracted source trees remain available at the paths above.

The parent build script does not cache upstream tarballs.
`scripts/build.py:191-196` clones the selected Git tag into `<workspace>/source`.
`scripts/build.py:329-331` uses a temporary workspace for a normal local build.
The staged build uses `SUB2API_BUILD_WORKSPACE` at `scripts/build.py:321-327`.
No v0.2.29 or v0.2.30 source archive appeared in the inspected temporary and user cache filename inventory before download.
That observation is not an inventory of every possible user cache.

## Repository-wide version inventory

`scripts/build.py:32-47` uses the explicit `UPSTREAM_TAG` when it is nonempty.
Otherwise it requests the latest GitHub release and reads `tag_name`.
It does not default to a hardcoded v0.2.29 tag.
`diff -q` confirmed that all six plugin copies of `scripts/build.py` match the parent copy.
The seven `tests/test_build.py:25` fixtures use the synthetic tag `v1.2.3-rc.4`.
Their `:207-213` checks cover an unauthenticated latest-release lookup.

All seven `.github/workflows/build.yml:11` files set the dispatch default to `v0.2.29`.
The seven owners are the parent, `codex-candy-eval`, `gemini-decisions`, `gemini-signature-rectifier`, `sub2api-mistral-provider`, `sub2api-plugin-template`, and `sub2api-quota-extension`.
The workflows pass the selected value at `:87` and the resolved value at `:126`.
The parent `README.md:24-48,123-126` gives the workflow default and versioned examples.
The template `README.md:14-17` gives a pinned local-build example.
The other plugin READMEs do not contain a v0.2.29 literal.
`plugins/codex-candy-eval/tests/native_inspection_fixture.py:48-51` hardcodes v0.2.29 fallback binary paths.

The parent specifications name v0.2.29 in `.trellis/spec/backend/index.md:6`, `quality-guidelines.md:7`, `runtime-installation.md:5`, `api-key-quota.md:5`, `gemini-decisions.md:6`, `gemini-signature-rectifier.md:6`, and `minimal-linux-delivery.md:6,15-16,34,42,318`.
The active task `prd.md` and `implement.md` have since been updated to target v0.2.30; the 7 backend specs remain deferred to Stage 3 for explicit spec-edit approval.
The version baseline is repository-wide, not Mistral-only.

## Upstream changes

An exact file comparison found 163 added or modified files.
The following files are byte-identical between the two extracted tags: `backend/go.mod`, `backend/go.sum`, `frontend/package.json`, and `frontend/pnpm-lock.yaml`.
Both Go modules specify Go 1.27.5 at `backend/go.mod:3`.
The upstream workflows use Node 24 and the upstream Dockerfile selects pnpm 9.
The parent workflow instead selects Go 1.27.5 and Node 26.13.0 at `.github/workflows/build.yml:73,78`.
The common build selects pnpm 12.16.1 at `scripts/build.py:22,234-235`.

Upstream adds an OpenAI OAuth video-read bridge and adds account controls for it.
It also adds per-turn usage and service-tier fields at `backend/internal/service/openai_gateway_service.go:225-255`.
The `OpenAIGatewayService` struct adds video-store and opt-in-cache fields at `:467-515`.
Its existing `Forward` signature remains at `backend/internal/service/openai_gateway_forward.go:23`, but a new video branch now runs at `:24-26`.
The new scheduler projection is at `backend/internal/repository/scheduler_cache.go:1577-1582`.
Bulk updates add video-bridge cleanup at `backend/internal/repository/account_repo.go:3329-3335`.
Account creation and editing add video-bridge state and payload rules at `frontend/src/components/account/CreateAccountModal.vue:3773,5073,6186` and `frontend/src/components/account/EditAccountModal.vue:2182,4412,5020,6726`.
The Create and Edit upstream fixture suites add tests for these controls.

There is no new Mistral-provider implementation in the upstream changes.
Existing Mistral model references remain, for example `frontend/src/composables/useModelWhitelist.ts:174-177`.
The snapshot clear context around `ollama_cloud_usage_snapshot` changes because of the new video-bridge cleanup.
The `opencode_go_usage_snapshot` logic and the named snapshots themselves do not change.

The following compared files are unchanged: `backend/internal/server/routes/admin.go`, `backend/internal/service/billing_service.go`, `backend/internal/service/openai_upstream_connection_reset.go`, `backend/cmd/server/wire.go`, and `backend/cmd/server/wire_gen.go`.
Also unchanged are `frontend/src/api/client.ts`, `frontend/src/api/admin/cnProviders.ts`, `frontend/src/constants/platformCatalog.ts`, `HelpTooltip.vue`, `UsageProgressBar.vue`, `AccountUsageCell.vue`, `CNProviderQuotaCell.vue`, `credentialsBuilder.ts`, `platformColors.ts`, `keyGroupProviders.ts`, `UseKeyModal.vue`, and `useModelWhitelist.ts`.
The existing `extractApiErrorMessage` helper is in `frontend/src/utils/apiError.ts:123`, not `api/client.ts`.
The Mistral-touched `credentialsBuilder.platformCatalog.spec.ts` remains unchanged.

## All upstream-changed files touched by plugin patches

All paths in this section are relative to the extracted upstream root.
The Mistral and Quota lists share nine files.

| Plugin patch | Upstream-changed files |
| --- | --- |
| Mistral `0001` | `backend/internal/config/config.go`<br>`backend/internal/handler/gateway_handler.go`<br>`backend/internal/service/account.go`<br>`backend/internal/service/upstream_models.go` |
| Mistral `0004` | `backend/internal/handler/openai_gateway_handler.go`<br>`backend/internal/service/account_test_service.go`<br>`backend/internal/service/openai_gateway_cc_pipeline.go`<br>`backend/internal/service/openai_gateway_forward.go`<br>`backend/internal/service/openai_gateway_messages.go`<br>`backend/internal/service/openai_gateway_service.go`<br>`backend/internal/service/openai_ws_http_bridge.go` |
| Mistral `0005` | `backend/internal/repository/account_repo.go`<br>`backend/internal/repository/scheduler_cache.go`<br>`backend/internal/service/admin_account.go`<br>`backend/internal/service/cn_provider_quota_service.go` |
| Mistral `0006` | `frontend/src/components/account/CreateAccountModal.vue`<br>`frontend/src/components/account/EditAccountModal.vue`<br>`frontend/src/components/account/__tests__/CreateAccountModal.spec.ts`<br>`frontend/src/i18n/locales/en/admin/accounts.ts`<br>`frontend/src/i18n/locales/zh/admin/accounts.ts` |
| Quota | `backend/internal/repository/account_repo.go`<br>`backend/internal/repository/scheduler_cache.go`<br>`backend/internal/service/account.go`<br>`backend/internal/service/account_test_service.go`<br>`backend/internal/service/admin_account.go`<br>`frontend/src/components/account/CreateAccountModal.vue`<br>`frontend/src/components/account/EditAccountModal.vue`<br>`frontend/src/i18n/locales/en/admin/accounts.ts`<br>`frontend/src/i18n/locales/zh/admin/accounts.ts` |
| Codex Candy `0007` | `backend/internal/service/admin_account.go`<br>`frontend/src/router/index.ts` |
| Gemini Decisions | `backend/internal/handler/endpoint.go`<br>`backend/internal/server/routes/gateway.go`<br>`backend/internal/server/routes/prompt_audit_route_coverage_test.go` |
| Gemini Signature Rectifier | `backend/internal/service/gemini_messages_compat_service.go` |
| Template | None. The template has no production patches. |

## Patch checks

The checks used a clean Git-initialized copy of v0.2.30.
Each command used `git apply --check --binary --verbose` and left the copy unchanged.
Patch paths were passed in lexical build order.
For example, the Mistral `0004` check passed `plugins/sub2api-mistral-provider/patches/0004-gateway-forwarding.patch` as the patch argument.
The temporary check copy was moved to Trash after the checks.

| Patch set or order | Exit | Result |
| --- | ---: | --- |
| Mistral `0001` | 0 | Pass, with offsets. |
| Mistral `0002` | 0 | Pass. |
| Mistral `0003` | 0 | Pass. |
| Mistral `0004` | 1 | `backend/internal/service/openai_gateway_forward.go:19`. |
| Mistral `0005` | 1 | `backend/internal/repository/scheduler_cache.go:1574`. |
| Mistral `0006` | 0 | Pass, with offsets. |
| Mistral `0001..0006` | 1 | Stops at `0004` and does not reach `0005` or `0006`. |
| Quota | 1 | `backend/internal/repository/account_repo.go:3310`. |
| Codex Candy `0001..0007` | 0 | Pass, with one offset. |
| Gemini Decisions | 1 | `backend/internal/server/routes/gateway.go:3`. |
| Gemini Signature Rectifier | 0 | Pass. |
| Mistral then Quota | 1 | Stops at Mistral `0004`. |
| Quota then Mistral | 1 | Stops at Quota. |
| All plugins in build order | 1 | Stops at Gemini Decisions. |

These combined checks stop at the first failed patch.
They do not establish whether later patches compose after the failures are repaired.
`scripts/build.py:61-85` discovers plugins and applies each patch in lexical order.
The build order is Candy, Gemini Decisions, Gemini Signature Rectifier, Mistral, then Quota.
No check reported fuzz or whitespace warnings.

The verbose checks reported these offsets in upstream lines.
Each parenthesized list follows the hunk order shown by Git.

- Mistral `0001`: `config.go` +6, `gateway_handler.go` +8/+8/+8, `account.go` +3.
- Mistral `0004`: `openai_gateway_handler.go` +77, `account_test_service.go` +39, `openai_gateway_service.go` +13/+16, `openai_ws_http_bridge.go` +3/+3.
- Mistral `0005`: `account_repo.go` +17/+17, `admin_account.go` +3/+4/+4/+4/+4/+7/+13/+13/+29, `cn_provider_quota_service.go` -1.
- Mistral `0006`: Create modal +22/+22/+22/+22/+22/+29/+30/+31/+40/+40, Edit modal +60/+60/+60/+60/+111/+131/+131/+155, Create fixture +27.
- Quota: `account_repo.go` +10, `scheduler_cache.go` +14, `account.go` +17/+17, `account_test_service.go` -30.
- Quota: `admin_account.go` +3/+4/+4/+4/+4/+7/+13/+13/+13/+16/+16.
- Quota: Create modal +22/+22/+31/+40, Edit modal +60/+60/+111/+155/+155, English locale +12.
- Codex Candy: `admin_account.go` +4.

### Failed context and required preservation

Mistral `0004-gateway-forwarding.patch:2294` expects `Forward` to start with `beginUpstreamResponseModelObservation`.
Upstream inserts the video branch immediately before that call.
An update must preserve both routing paths and choose their order deliberately.

```diff
@@ -14,12 +14,16 @@
 	"github.com/Wei-Shaw/sub2api/internal/pkg/logger"
 	"github.com/Wei-Shaw/sub2api/internal/pkg/openai"
 	"github.com/Wei-Shaw/sub2api/internal/pkg/openai_compat"
+	"github.com/Wei-Shaw/sub2api/internal/pkg/openaivideo"
 	"github.com/gin-gonic/gin"
 	"github.com/tidwall/gjson"
 )
 
 // Forward forwards request to OpenAI API
 func (s *OpenAIGatewayService) Forward(ctx context.Context, c *gin.Context, account *Account, body []byte) (*OpenAIForwardResult, error) {
+	if openaivideo.File(ctx) != nil {
+		return s.forwardOpenAICodexVideoRead(ctx, c, account, body)
+	}
 	beginUpstreamResponseModelObservation(c)
 	ClearActualOpenAIUpstreamEndpoint(c)
 	if shouldForwardOpenAIResponsesViaRawChatCompletions(account) {
```

Mistral `0005-quota-account-policy.patch:339-346` inserts its projection before `return metadata`.
Upstream inserts the video projection at the same boundary.
Both projections must remain in the resulting function.

```diff
@@ -1574,6 +1574,12 @@
 			metadata.Credentials["subscription_tier"] = tier
 		}
 	}
+	if override := account.CodexVideoReadBridgeOverride(); override != nil {
+		if metadata.Extra == nil {
+			metadata.Extra = make(map[string]any)
+		}
+		metadata.Extra[service.CodexVideoReadBridgeExtraKey] = *override
+	}
 	return metadata
 }
 
```

Quota `quota-extension.patch:578-598` edits the Ollama clear block.
Upstream adds the video cleanup before that block ends.
Preserve the probe, Ollama, quota, and video cleanup paths.

```diff
@@ -3315,6 +3325,13 @@
 			}
 			if ollamaCloudUsageSnapshotClearRequested(updates.Extra) {
 				extraExpression = "(" + extraExpression + ") - 'ollama_cloud_usage_snapshot'"
+			}
+			if codexVideoReadBridgeClearRequested(updates.Extra) {
+				extraExpression = "(" + extraExpression + ") - '" + service.CodexVideoReadBridgeExtraKey + "'"
+			}
+			if codexVideoReadBridgeClearRequested(updates.Extra) || codexVideoReadBridgeLegacyClearRequested(updates.Extra) {
+				extraExpression = "(" + extraExpression + ") - '" + service.CodexVideoReadBridgeLegacyExtraKey + "'"
+				extraExpression = "(CASE WHEN jsonb_typeof((" + extraExpression + ") -> 'openai') = 'object' THEN (" + extraExpression + ") || jsonb_build_object('openai', ((" + extraExpression + ") -> 'openai') - '" + service.CodexVideoReadBridgeExtraKey + "' - '" + service.CodexVideoReadBridgeLegacyExtraKey + "') ELSE (" + extraExpression + ") END)"
 			}
 		}
 		eligibleAccount := "platform IN (" + ollamaCloudUsagePlatformsSQL + ") AND type = 'apikey'"
```

Gemini Decisions `gemini-decisions.patch:927-932` expects `fmt` as the first import.
Upstream inserts `context` before it in `routes/gateway.go:4`.
Upstream also changes the composite-route middleware and adds video routes.
Preserve those changes when the owner updates the Decisions patch.

## Patch edit distances

`d` is the distance between the closest changed-line block midpoints on the v0.2.30 preimage.
An insertion between two lines has a half-line coordinate.
The mapping uses unchanged lines between the v0.2.29 and v0.2.30 source trees.
An upstream edit at the same boundary makes that particular mapping unavailable.
These values locate nearby edits. They do not prove that both patches apply.

| Mistral versus | Shared file | Closest d | Mistral / sibling coordinates |
| --- | --- | ---: | --- |
| Quota | `backend/internal/repository/account_repo.go` | 6 | 3410.5 / 3404.5 |
| Quota | `backend/internal/repository/scheduler_cache.go` | unavailable | Mistral shares the new upstream insertion boundary. |
| Quota | `backend/internal/server/routes/admin.go` | 343 | 68.5 / 411.5 |
| Quota | `backend/internal/service/account.go` | 1559 | 1732.5 / 3291.5 |
| Quota | `backend/internal/service/account_test_service.go` | 171.5 | 434.5 / 263 |
| Quota | `backend/internal/service/admin_account.go` | 8 | 158.5 / 166.5 |
| Quota | `backend/internal/service/upstream_billing_probe.go` | 250 | 1137.5 / 887.5 |
| Quota | `frontend/src/components/account/AccountUsageCell.vue` | 7 | 799.5 / 792.5 |
| Quota | `frontend/src/components/account/CreateAccountModal.vue` | 4 | 6018.5 / 6014.5 |
| Quota | `frontend/src/components/account/EditAccountModal.vue` | 6 | 1956.5 / 1962.5 |
| Quota | English and Chinese `admin/accounts.ts` | 4 | 9.5 / 5.5, each locale |
| Quota | `frontend/src/types/index.ts` | 582.5 | 951 / 1533.5 |
| Codex Candy | `backend/internal/server/routes/admin.go` | 19 | 68.5 / 49.5 |
| Codex Candy | `backend/internal/service/admin_account.go` | 5 | 816.5 / 821.5 |
| Gemini Decisions | `backend/internal/service/billing_service.go` | 11 | 1237.5 / 1226.5 |
| Gemini Signature Rectifier | None | N/A | No shared patched file. |

The account-repository value excludes two Quota blocks whose upstream lines changed.
The scheduler distance cannot be calculated from an unchanged boundary.
The Create modal anchors are `0006-admin-ui.patch:267` and `quota-extension.patch:2265`.
In the Edit modal, other Mistral and Quota edit pairs are 6 and 13 lines apart.
The 13-line pair is at `0006-admin-ui.patch:480` and `quota-extension.patch:2343`.

## Effect on the slimming design

The current design's read-only ACP GET, job table, UI state, tooltip, and test reductions concern plugin-owned code.
The upstream diff does not independently supply those simplifications.
The unchanged helper and UI support files remain available for the proposed reuse.
The task scope in `prd.md` now targets v0.2.30 and explicitly covers Quota section #5 (`P:578-602`), Quota section #27 (`P:2521-2643`), and Gemini Decisions `G:931-932` alongside Mistral `0001..0006` (pending Stage 2 approval).

The passing individual checks do not establish compilation, runtime behavior, visual parity, or combined compatibility.
The authorized research did not run Go builds, vet, or tests.
After an approved rebase, the existing build and visual acceptance checks remain necessary.

## Complete upstream diff retrieval

The three failing Mistral and Quota upstream hunks are reproduced above.
The appendix gives one exact zero-context hunk for each of the 20 overlapping files.
To inspect every hunk, use `diff -u <tmp>/sub2api-v0229-probe/<path> <tmp>/sub2api-v0230-probe/<path>`.
The overlap table gives the complete path inventory.

The Mistral ACP patch constructs `OpenAIUsage` with named fields at `0003-runtime-session.patch:2704-2713`.
Upstream added usage metadata fields in v0.2.30.
The owner should verify how the new billing path treats those zero-valued fields.

## Appendix: Exact hunks for overlapping files

These selected hunks use the output of `diff -U0`.
The paths and hunk coordinates refer to the two preserved upstream source trees.

```diff
--- a/backend/internal/config/config.go
+++ b/backend/internal/config/config.go
@@ -2574,0 +2581 @@
+	viper.SetDefault("gateway.codex_video_read_bridge_enabled", false)
--- a/backend/internal/handler/gateway_handler.go
+++ b/backend/internal/handler/gateway_handler.go
@@ -352,0 +357 @@
+		fs.SetBoundAccountID(sessionBoundAccountID)
--- a/backend/internal/handler/openai_gateway_handler.go
+++ b/backend/internal/handler/openai_gateway_handler.go
@@ -982,0 +1027 @@
+		var videoSlotErr error
--- a/backend/internal/repository/account_repo.go
+++ b/backend/internal/repository/account_repo.go
@@ -3161,0 +3162,5 @@
+	return ok && value == nil
+}
+
+func codexVideoReadBridgeClearRequested(extra map[string]any) bool {
+	value, ok := extra[service.CodexVideoReadBridgeExtraKey]
--- a/backend/internal/repository/scheduler_cache.go
+++ b/backend/internal/repository/scheduler_cache.go
@@ -1722,0 +1733,4 @@
+		// OpenAI OAuth video_read 账号级桥接开关必须进投影：候选过滤按
+		// CodexVideoReadBridgeOverride 判断该账号是否显式启用/禁用 video_read。
+		service.CodexVideoReadBridgeExtraKey,
+		service.CodexVideoReadBridgeLegacyExtraKey,
--- a/backend/internal/service/account.go
+++ b/backend/internal/service/account.go
@@ -118,0 +119,3 @@
+	// OpenAIEndpointCapabilityCodexVideoRead 要求直连 OpenAI OAuth 凭据（具备 chatgpt_account_id，
+	// 排除 API Key / PAT / Agent Identity / 透传 / 影子账号）用于服务端 video_read 桥接。
+	OpenAIEndpointCapabilityCodexVideoRead OpenAIEndpointCapability = "codex_video_read"
--- a/backend/internal/service/account_test_service.go
+++ b/backend/internal/service/account_test_service.go
@@ -966 +989 @@
-	if !isOAuth {
+	if !isOAuth && !officialAPIKey {
--- a/backend/internal/service/admin_account.go
+++ b/backend/internal/service/admin_account.go
@@ -653,0 +657 @@
+		s.invalidateOpenAIVideoOptInCache()
--- a/backend/internal/service/cn_provider_quota_service.go
+++ b/backend/internal/service/cn_provider_quota_service.go
@@ -204 +203 @@
-			if project := strings.TrimSpace(account.GetCredential("zhipu_project")); project != "" {
+			if project := normalizeZhipuProjectID(account.GetCredential("zhipu_project")); project != "" {
--- a/backend/internal/service/openai_gateway_cc_pipeline.go
+++ b/backend/internal/service/openai_gateway_cc_pipeline.go
@@ -364,0 +366 @@
+		return false
--- a/backend/internal/service/openai_gateway_forward.go
+++ b/backend/internal/service/openai_gateway_forward.go
@@ -16,0 +17 @@
+	"github.com/Wei-Shaw/sub2api/internal/pkg/openaivideo"
--- a/backend/internal/service/openai_gateway_messages.go
+++ b/backend/internal/service/openai_gateway_messages.go
@@ -1304,0 +1315 @@
+		writeInterruptionError(err)
--- a/backend/internal/service/openai_gateway_service.go
+++ b/backend/internal/service/openai_gateway_service.go
@@ -489,0 +503 @@
+	openaiVideoStoreOnce           sync.Once
--- a/backend/internal/service/openai_ws_http_bridge.go
+++ b/backend/internal/service/openai_ws_http_bridge.go
@@ -554,0 +555,3 @@
+	if body, err = compactOpenAIWSHTTPBridgeAdditionalToolsIDs(account, body); err != nil {
+		return nil, fmt.Errorf("normalize http bridge additional_tools ids: %w", err)
+	}
--- a/backend/internal/service/upstream_models.go
+++ b/backend/internal/service/upstream_models.go
@@ -853,0 +854 @@
+	models = s.appendClineRecommendedModels(req, account, models)
--- a/frontend/src/components/account/CreateAccountModal.vue
+++ b/frontend/src/components/account/CreateAccountModal.vue
@@ -6036,0 +6068 @@
+  codexVideoReadBridgeMode.value = 'inherit'
--- a/frontend/src/components/account/EditAccountModal.vue
+++ b/frontend/src/components/account/EditAccountModal.vue
@@ -4874,0 +4986 @@
+  codexVideoReadBridgeMode.value = 'inherit'
--- a/frontend/src/components/account/__tests__/CreateAccountModal.spec.ts
+++ b/frontend/src/components/account/__tests__/CreateAccountModal.spec.ts
@@ -537,0 +538,27 @@
+  it('shows and submits Codex video_read bridge override only for OpenAI OAuth accounts', async () => {
+    const untouched = await openCodexImportStep()
+    await untouched.get('[data-testid="import-codex-session"]').trigger('click')
+    await flushPromises()
+    expect(importCodexSessionMock.mock.calls[0]?.[0]?.extra).not.toHaveProperty('codex_video_read_bridge')
+    untouched.unmount()
+
+    importCodexSessionMock.mockClear()
+    const wrapper = mountModal()
+    await selectButtonByText(wrapper, 'OpenAI')
+    expect(wrapper.find('[data-testid="create-codex-video-read-bridge-select"]').exists()).toBe(true)
+
+    await wrapper.findComponent('[data-testid="create-codex-video-read-bridge-select"]').vm.$emit('update:modelValue', 'enabled')
+    await wrapper.get('form#create-account-form input[type="text"]').setValue('Codex Video OAuth')
+    await wrapper.get('form#create-account-form').trigger('submit.prevent')
+    await wrapper.get('[data-testid="import-codex-session"]').trigger('click')
+    await flushPromises()
+    expect(importCodexSessionMock.mock.calls[0]?.[0]?.extra?.codex_video_read_bridge).toBe(true)
+    wrapper.unmount()
+
+    const apiKeyWrapper = mountModal()
+    await selectButtonByText(apiKeyWrapper, 'OpenAI')
+    await selectButtonByText(apiKeyWrapper, 'API Key')
+    expect(apiKeyWrapper.find('[data-testid="create-codex-video-read-bridge-select"]').exists()).toBe(false)
+    apiKeyWrapper.unmount()
+  })
+
--- a/frontend/src/i18n/locales/en/admin/accounts.ts
+++ b/frontend/src/i18n/locales/en/admin/accounts.ts
@@ -777,0 +778,12 @@
+        codexVideoReadBridge: 'Codex video_read bridge',
+        codexVideoReadBridgeDesc:
+          'Controls in-memory MP4 staging (/v1/files) and server-side video_read bridging on non-streaming /v1/responses requests for direct OpenAI OAuth accounts. Account policy takes precedence over channel and global settings.',
+        codexVideoReadBridgeInherit: 'Follow channel / global',
+        codexVideoReadBridgeInheritDesc: 'No account override; follows the channel or global bridge setting.',
+        codexVideoReadBridgeEnabled: 'Enable video_read bridge',
+        codexVideoReadBridgeEnabledDesc: 'Explicitly enable /v1/files staging and server-side video_read bridging (also enables its group when global default is off).',
+        codexVideoReadBridgeDisabled: 'Disable video_read bridge',
+        codexVideoReadBridgeDisabledDesc: 'Explicitly exclude this account from video_read bridging even when enabled by channel or global settings.',
+        codexVideoReadBridgeBadgeInherit: 'Channel / global policy',
+        codexVideoReadBridgeBadgeEnabled: 'Video bridge on',
+        codexVideoReadBridgeBadgeDisabled: 'Video bridge off',
--- a/frontend/src/i18n/locales/zh/admin/accounts.ts
+++ b/frontend/src/i18n/locales/zh/admin/accounts.ts
@@ -897,0 +898,12 @@
+        codexVideoReadBridge: 'Codex 视频读取桥接（video_read）',
+        codexVideoReadBridgeDesc:
+          '控制直连 OpenAI OAuth 账号的内存 MP4 暂存（/v1/files）与非流式 /v1/responses 服务端 video_read 桥接。账号级设置优先于渠道和全局配置；仅对直连 OAuth 账号生效。',
+        codexVideoReadBridgeInherit: '跟随渠道 / 全局',
+        codexVideoReadBridgeInheritDesc: '不写入账号覆盖；由所属渠道配置或全局配置决定。',
+        codexVideoReadBridgeEnabled: '启用视频读取桥接',
+        codexVideoReadBridgeEnabledDesc: '显式开启 /v1/files 内存暂存与服务端 video_read 抽帧桥接（全局关闭时也会放行所属分组）。',
+        codexVideoReadBridgeDisabled: '禁用视频读取桥接',
+        codexVideoReadBridgeDisabledDesc: '显式禁止本账号参与 video_read 桥接调度，即使渠道或全局已开启。',
+        codexVideoReadBridgeBadgeInherit: '渠道 / 全局策略',
+        codexVideoReadBridgeBadgeEnabled: '视频桥接已开启',
+        codexVideoReadBridgeBadgeDisabled: '视频桥接已关闭',
```
