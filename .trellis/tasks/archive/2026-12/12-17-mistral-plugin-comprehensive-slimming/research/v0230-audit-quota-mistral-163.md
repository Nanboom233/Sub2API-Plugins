# Research: v0.2.30 Quota and Mistral Audit

- Query: Audit the v0.2.29 to v0.2.30 changes against the current Quota and Mistral patches.
- Scope: Public upstream source and the current plugin working trees.
- Date: 2026-12-18.
- Sources: [v0.2.29](https://github.com/Wei-Shaw/sub2api/releases/tag/v0.2.29) and [v0.2.30](https://github.com/Wei-Shaw/sub2api/releases/tag/v0.2.30).
- Commits: `b0d97176144fddc6e860a011bb43e10397650165` and `bbdd6de93857a7c3c1a678488f9a963ba4406896`, respectively.

## Executive verdict

The static audit found **3 issues**, **2 optional upgrades**, and **1 contract ambiguity**.
The issues concern custom-script refresh, Quota identity cleanup, and Mistral proxy cleanup.
None is established as a new upstream v0.2.30 defect.
The file tables have **48 clean rows** out of 53 audited patch sections and overlaps.
That count is per table row. Shared files occur in both tables.
Clean means that this audit found no additional issue in that section, not that runtime behavior passed.

The upstream comparison has **163 files**: 128 modified, 35 added, and none deleted.
The current Mistral `0001` through `0006` patches and the current Quota patch passed application checks in build order.
The patches also applied to a clean v0.2.30 copy in that order.
The earlier compatibility report used older patch contexts. Its three Mistral and Quota conflicts do not describe these current patches.

The audit uses the following references:

- `U:path:line` means the unpatched v0.2.30 source in `<tmp>/v0230`.
- `A:path:line` means the combined Mistral and Quota source in the temporary applied copy.
- `Q:line` means `plugins/sub2api-quota-extension/patches/quota-extension.patch:line`.
- `M1:line`, `M4:line`, `M5:line`, and `M6:line` mean the corresponding numbered patches in `plugins/sub2api-mistral-provider/patches/`.
- In a file table, `U:line` and `A:line` use the path in that row.
- `F1` through `F3` are issues. `G1` and `G2` are optional upgrades. `C1` is a contract decision.

## Complete upstream file inventory

Each path occurs once. A plus sign marks an added file. All other files changed.
No database migration, database schema file, or dependency manifest changed in this upstream comparison.
The table groups files by their main role. Some files also affect another theme.

| Theme | Files | Exact paths |
| --- | ---: | --- |
| Version and configuration | 5 | `backend/cmd/server/VERSION`<br>`backend/internal/config/config.go`<br>`backend/internal/config/nonstream_client_disconnect_config_test.go` (+)<br>`backend/internal/middleware/rate_limiter_integration_test.go`<br>`deploy/config.example.yaml` |
| Handlers, middleware, and routes | 26 | `backend/internal/handler/composite_generic_pool_messages_test.go`<br>`backend/internal/handler/endpoint.go`<br>`backend/internal/handler/endpoint_test.go`<br>`backend/internal/handler/failover_loop.go`<br>`backend/internal/handler/failover_loop_test.go`<br>`backend/internal/handler/gateway_compat_effort_policy_test.go`<br>`backend/internal/handler/gateway_count_tokens_vertex_service_account_test.go` (+)<br>`backend/internal/handler/gateway_handler.go`<br>`backend/internal/handler/gateway_handler_chat_completions.go`<br>`backend/internal/handler/gateway_handler_responses.go`<br>`backend/internal/handler/gateway_inflight_reservation.go`<br>`backend/internal/handler/gateway_models_test.go`<br>`backend/internal/handler/gateway_nonstream_drain.go` (+)<br>`backend/internal/handler/gateway_nonstream_drain_messages_test.go` (+)<br>`backend/internal/handler/gateway_nonstream_drain_test.go` (+)<br>`backend/internal/handler/gemini_mixed_models_test.go`<br>`backend/internal/handler/gemini_v1beta_handler.go`<br>`backend/internal/handler/openai_gateway_handler.go`<br>`backend/internal/handler/openai_gateway_handler_test.go`<br>`backend/internal/handler/ops_capture_writer_nil_test.go`<br>`backend/internal/handler/ops_error_logger.go`<br>`backend/internal/server/middleware/api_key_auth.go`<br>`backend/internal/server/middleware/group_model_allowlist.go`<br>`backend/internal/server/middleware/request_field_conflict.go`<br>`backend/internal/server/routes/gateway.go`<br>`backend/internal/server/routes/prompt_audit_route_coverage_test.go` |
| Billing and usage | 7 | `backend/internal/handler/gateway_bound_cache_billing_test.go` (+)<br>`backend/internal/service/account_stats_pricing.go`<br>`backend/internal/service/balance_notify_service.go`<br>`backend/internal/service/balance_notify_transition_test.go` (+)<br>`backend/internal/service/billing_inflight_reservation.go`<br>`backend/internal/service/gateway_usage_billing.go`<br>`backend/internal/service/openai_gateway_usage.go` |
| Video bridge | 13 | `backend/internal/handler/openai_video_files.go` (+)<br>`backend/internal/pkg/openaivideo/errors.go` (+)<br>`backend/internal/pkg/openaivideo/errors_test.go` (+)<br>`backend/internal/pkg/openaivideo/files.go` (+)<br>`backend/internal/pkg/openaivideo/files_test.go` (+)<br>`backend/internal/pkg/openaivideo/remote.go` (+)<br>`backend/internal/pkg/openaivideo/remote_test.go` (+)<br>`backend/internal/pkg/openaivideo/turn.go` (+)<br>`backend/internal/pkg/openaivideo/turn_test.go` (+)<br>`backend/internal/server/routes/gateway_video_read_test.go` (+)<br>`backend/internal/service/codex_video_read_bridge.go` (+)<br>`backend/internal/service/codex_video_read_bridge_test.go` (+)<br>`frontend/src/views/admin/__tests__/ChannelsView.videoReadBridge.spec.ts` (+) |
| Anthropic and Gemini compatibility | 23 | `backend/internal/pkg/antigravity/schema_cleaner.go`<br>`backend/internal/pkg/antigravity/schema_cleaner_test.go`<br>`backend/internal/pkg/apicompat/chatcompletions_anthropic_bridge.go`<br>`backend/internal/pkg/apicompat/chatcompletions_anthropic_bridge_test.go`<br>`backend/internal/pkg/apicompat/chatcompletions_responses_bridge.go`<br>`backend/internal/pkg/apicompat/chatcompletions_responses_bridge_test.go`<br>`backend/internal/pkg/apicompat/responses_stream_event_wire.go`<br>`backend/internal/pkg/apicompat/types.go`<br>`backend/internal/service/antigravity_gateway_compat.go`<br>`backend/internal/service/antigravity_gateway_compat_test.go`<br>`backend/internal/service/antigravity_gemini_thinking_variant.go`<br>`backend/internal/service/antigravity_gemini_thinking_variant_test.go`<br>`backend/internal/service/chat_completions_metadata.go`<br>`backend/internal/service/chat_completions_metadata_test.go`<br>`backend/internal/service/gateway_claude_oauth_body.go`<br>`backend/internal/service/gateway_count_tokens.go`<br>`backend/internal/service/gateway_count_tokens_vertex_service_account_test.go` (+)<br>`backend/internal/service/gateway_forward_as_chat_completions.go`<br>`backend/internal/service/gemini_compat_thinking.go`<br>`backend/internal/service/gemini_error_policy_test.go`<br>`backend/internal/service/gemini_messages_compat_service.go`<br>`backend/internal/service/gemini_messages_compat_service_test.go`<br>`backend/internal/service/gemini_models_endpoints.go` |
| Accounts and scheduler | 14 | `backend/internal/repository/account_repo.go`<br>`backend/internal/repository/scheduler_cache.go`<br>`backend/internal/repository/scheduler_cache_test.go`<br>`backend/internal/service/account.go`<br>`backend/internal/service/admin_account.go`<br>`backend/internal/service/admin_service.go`<br>`frontend/src/components/account/BulkEditAccountModal.vue`<br>`frontend/src/components/account/CreateAccountModal.vue`<br>`frontend/src/components/account/EditAccountModal.vue`<br>`frontend/src/components/account/__tests__/BulkEditAccountModal.spec.ts`<br>`frontend/src/components/account/__tests__/CreateAccountModal.spec.ts`<br>`frontend/src/components/account/__tests__/EditAccountModal.spec.ts`<br>`frontend/src/i18n/locales/en/admin/accounts.ts`<br>`frontend/src/i18n/locales/zh/admin/accounts.ts` |
| Shared service behavior | 8 | `backend/internal/service/account_test_service.go`<br>`backend/internal/service/account_test_service_anthropic_standard_test.go` (+)<br>`backend/internal/service/account_test_service_openai_test.go`<br>`backend/internal/service/channel_service.go`<br>`backend/internal/service/gateway_compaction_cache_ttl_test.go`<br>`backend/internal/service/nonstream_client_disconnect.go` (+)<br>`backend/internal/service/nonstream_client_disconnect_test.go` (+)<br>`backend/internal/service/setting_gateway_runtime.go` |
| Provider quotas and catalogs | 9 | `backend/internal/service/cline.go`<br>`backend/internal/service/cn_provider_quota_service.go`<br>`backend/internal/service/cn_provider_zhipu_team_test.go` (+)<br>`backend/internal/service/ratelimit_cn_frequency_429_test.go`<br>`backend/internal/service/ratelimit_cn_providers.go`<br>`backend/internal/service/ratelimit_cn_quota_reset_429_test.go` (+)<br>`backend/internal/service/ratelimit_cn_zhipu_quota_reset.go` (+)<br>`backend/internal/service/upstream_models.go`<br>`backend/internal/service/upstream_models_test.go` |
| OpenAI transport, models, and policy | 36 | `backend/internal/service/openai_account_scheduler.go`<br>`backend/internal/service/openai_codex_models_service.go`<br>`backend/internal/service/openai_codex_models_service_test.go`<br>`backend/internal/service/openai_codex_transform.go`<br>`backend/internal/service/openai_codex_transform_test.go`<br>`backend/internal/service/openai_codex_version_floor_test.go` (+)<br>`backend/internal/service/openai_codex_version_sync_service_test.go`<br>`backend/internal/service/openai_compact_fallback.go`<br>`backend/internal/service/openai_compact_fallback_platform_test.go` (+)<br>`backend/internal/service/openai_compact_fallback_test.go`<br>`backend/internal/service/openai_gateway_cc_pipeline.go`<br>`backend/internal/service/openai_gateway_cc_pipeline_idle_timeout_test.go` (+)<br>`backend/internal/service/openai_gateway_chat_completions_raw.go`<br>`backend/internal/service/openai_gateway_chat_completions_raw_test.go`<br>`backend/internal/service/openai_gateway_chat_completions_test.go`<br>`backend/internal/service/openai_gateway_forward.go`<br>`backend/internal/service/openai_gateway_messages.go`<br>`backend/internal/service/openai_gateway_messages_pre_content_test.go`<br>`backend/internal/service/openai_gateway_passthrough.go`<br>`backend/internal/service/openai_gateway_request_body.go`<br>`backend/internal/service/openai_gateway_responses_chat_fallback.go`<br>`backend/internal/service/openai_gateway_responses_chat_fallback_test.go`<br>`backend/internal/service/openai_gateway_scheduling.go`<br>`backend/internal/service/openai_gateway_service.go`<br>`backend/internal/service/openai_gpt63_test.go`<br>`backend/internal/service/openai_legacy_scheduler_decision_test.go`<br>`backend/internal/service/openai_models_list.go`<br>`backend/internal/service/openai_models_list_test.go`<br>`backend/internal/service/openai_oauth_passthrough_test.go`<br>`backend/internal/service/openai_reasoning_effort_policy.go`<br>`backend/internal/service/openai_reasoning_effort_policy_test.go`<br>`backend/internal/service/openai_stream_failed_temp_unsched_rule_test.go` (+)<br>`backend/internal/service/openai_ws_additional_tools_ids_test.go` (+)<br>`backend/internal/service/openai_ws_http_bridge.go`<br>`backend/internal/service/upstream_response_model.go`<br>`backend/internal/service/upstream_response_model_test.go` |
| Frontend channels and routing | 9 | `frontend/index.html`<br>`frontend/public/manifest.webmanifest` (+)<br>`frontend/src/i18n/locales/en/admin/channels.ts`<br>`frontend/src/i18n/locales/zh/admin/channels.ts`<br>`frontend/src/router/__tests__/payment-result-title.spec.ts` (+)<br>`frontend/src/router/index.ts`<br>`frontend/src/utils/__tests__/ccswitchImport.spec.ts`<br>`frontend/src/utils/ccswitchImport.ts`<br>`frontend/src/views/admin/ChannelsView.vue` |
| Usage and key UI | 13 | `frontend/src/components/admin/usage/UsageCleanupDialog.vue`<br>`frontend/src/components/admin/usage/UsageFilters.vue`<br>`frontend/src/components/admin/usage/UsageTable.vue`<br>`frontend/src/components/admin/usage/__tests__/UsageCleanupDialog.spec.ts`<br>`frontend/src/components/admin/usage/__tests__/UsageCleanupPreview.spec.ts` (+)<br>`frontend/src/components/admin/usage/__tests__/UsageTable.spec.ts`<br>`frontend/src/i18n/locales/en/misc.ts`<br>`frontend/src/i18n/locales/zh/misc.ts`<br>`frontend/src/views/KeyUsageView.vue`<br>`frontend/src/views/__tests__/KeyUsageView.spec.ts`<br>`frontend/src/views/admin/UsageView.vue`<br>`frontend/src/views/user/KeysView.vue`<br>`frontend/src/views/user/__tests__/KeysView.spec.ts` |

### Cross-cutting changes

The video bridge adds `codex_video_read_bridge` and its legacy key at `U:backend/internal/service/codex_video_read_bridge.go:29`.
It also adds file routes at `U:backend/internal/server/routes/gateway.go:240` and `:394`.
The bridge admits direct OpenAI OAuth accounts through `U:backend/internal/service/account.go:2128`.
The combined scheduler keeps the video override, Mistral projection, and Quota keys at `A:backend/internal/repository/scheduler_cache.go:1577` and `:1778`.
Bulk JSONB cleanup keeps all four branches at `A:backend/internal/repository/account_repo.go:3658`.
The combined admin path retains the post-update video cache invalidation at `A:backend/internal/service/admin_account.go:1167`.

Upstream adds per-turn usage and tier fields at `U:backend/internal/service/openai_gateway_service.go:238` and `:256`.
The video bridge supplies turn usage at `U:backend/internal/service/codex_video_read_bridge.go:637`.
For an empty turn list, billing retains aggregate usage at `A:backend/internal/service/openai_gateway_usage.go:874`.
Mistral ACP constructs its aggregate usage with named fields at `A:backend/internal/service/mistral_acp.go:1073`.

The route and prompt-audit files affect the Decisions plugin as well as the bridge.
The Gemini compatibility files affect the Signature Rectifier plugin.
The channel and router files overlap Candy. See the sibling semantic report for that plugin's patch checks.
This audit found no new registry or enum change in the upstream file set that requires a Quota or Mistral patch adjustment.

| Theme | Interaction assessment |
| --- | --- |
| Version and configuration | `U:backend/internal/config/config.go:1123` and `:1179` add video and disconnect settings. Mistral adds its host without replacing them. |
| Handlers, middleware, and routes | `U:backend/internal/handler/failover_loop.go:234` binds cache billing to the account. The new file route is in the video and prompt-audit paths. No Quota hook replaces either path. |
| Billing and usage | The new turn metadata uses aggregate fallback when absent. The Mistral ACP literal uses named fields. See the billing evidence above. |
| Video bridge | The new capability, file routes, scheduler projection, and cleanup remain in the combined source. See the video evidence above. |
| Anthropic and Gemini compatibility | The compatibility changes affect native conversion and the Signature Rectifier overlap. `U:backend/internal/service/gemini_messages_compat_service.go:60` contains the signature marker. No Quota or Mistral hook replaces it. |
| Accounts and scheduler | The new video account keys share merge and projection paths with both plugins. Those paths retain the video branches. F2 and F3 cover separate identity paths. |
| Shared service behavior | `U:backend/internal/service/account_test_service.go:989` changes the official-key test. Its branch remains independent of Quota's script and billing probes. |
| Provider quotas and catalogs | `U:backend/internal/service/cn_provider_quota_service.go:203` normalizes the Zhipu project. `U:backend/internal/service/upstream_models.go:854` appends Cline models. Both remain beside Mistral dispatch. |
| OpenAI transport, models, and policy | `U:backend/internal/service/openai_gateway_forward.go:24` adds the video branch. The combined source retains it before the Mistral hook. The overlap table covers stream and WebSocket changes. |
| Frontend channels and routing | `U:frontend/src/views/admin/ChannelsView.vue:386` adds the video channel control. `U:frontend/src/router/index.ts:824` sets the route title. Neither is a Quota or Mistral account-form field. |
| Usage and key UI | `U:frontend/src/components/admin/usage/UsageCleanupDialog.vue:139` adds model options to cleanup. It does not change the account usage cell contract. |

## Quota: all 33 patch sections

The upstream comparison changes nine of these files. The other 24 files have no v0.2.29 to v0.2.30 diff.
`New` means that the patch creates the file. Patch-created files have no upstream line.

| File | Patch | Upstream and applied evidence | Result |
| --- | --- | --- | --- |
| `backend/cmd/server/wire_gen.go` | `Q:1` | `U:208`, `A:208` | Clean. Adds HTTP and config inputs to existing usage wiring. |
| `backend/go.mod` | `Q:14` | `U:19`, `A:19` | Clean. Quota adds its script runtime. Upstream manifest did not change. |
| `backend/go.sum` | `Q:51` | `U:165`, `A:165` | Clean. Dependency sums match the patch's manifest scope. |
| `backend/internal/handler/admin/account_quota_script_handler.go` | `Q:81` | New, `A:1` | Clean. The preview uses the existing account and error owners. |
| `backend/internal/repository/account_repo.go` | `Q:181` | `U:3166`, `U:3330`, `A:3673` | **F2**. Normal merge and bulk branches coexist. Other identity paths omit Quota cleanup. |
| `backend/internal/repository/account_repo_grok_managed_extra_test.go` | `Q:652` | `U:143`, `A:143` | Clean. Fixture follows the locked merge. |
| `backend/internal/repository/account_repo_opencode_go_usage_test.go` | `Q:666` | `U:77`, `A:77` | Clean. Fixture columns follow the merge. |
| `backend/internal/repository/account_repo_upstream_billing_probe_update_test.go` | `Q:687` | `U:81`, `A:81` | Clean. Existing probe fixtures include the merge inputs. |
| `backend/internal/repository/scheduler_cache.go` | `Q:735` | `U:1577`, `A:1584`, `A:1778` | Clean. Video, Mistral, and Quota projections remain. |
| `backend/internal/server/routes/admin.go` | `Q:747` | `U:409`, `A:409` | Clean. Script preview is an added administrator route. |
| `backend/internal/service/account.go` | `Q:759` | `U:2128`, `A:3295` | Clean. Video capability and Quota exhaustion checks use separate branches. |
| `backend/internal/service/account_quota_script.go` | `Q:812` | New, `A:1` | Clean. Script execution uses the configured account transport. |
| `backend/internal/service/account_scheduling_threshold_eval.go` | `Q:1186` | `U:66`, `A:66` | Clean. Quota windows supply a fallback candidate. |
| `backend/internal/service/account_service.go` | `Q:1236` | `U:142`, `A:142` | Clean. The opt-in merge fields preserve zero-value callers. |
| `backend/internal/service/account_test_service.go` | `Q:1249` | `U:989`, `A:996` | Clean. The URL validator refactor does not change the new official-key branch. |
| `backend/internal/service/account_upstream_quota.go` | `Q:1279` | New, `A:1` | Clean in this section. Its identity cleanup depends on F2. |
| `backend/internal/service/account_usage_service.go` | `Q:1695` | `U:542`, `A:411` | **C1**. Default mode changes the unsupported API-key error to an empty success in some cases. |
| `backend/internal/service/admin_account.go` | `Q:1775` | `U:1099`, `A:1117`, `A:1167` | Clean. Locked merge and video invalidation remain. F2 concerns other repository entry points. |
| `backend/internal/service/upstream_billing_probe.go` | `Q:1966` | `U:399`, `A:399` | Clean. Memoization and the billing probe remain separate from connection tests. |
| `backend/internal/service/wire.go` | `Q:2016` | `U:239`, `A:239` | Clean. Usage service retains the existing monitoring inputs. |
| `frontend/src/api/admin/accounts.ts` | `Q:2038` | `U:644`, `A:644` | Clean. Adds the script preview client. |
| `frontend/src/components/account/AccountUsageCell.vue` | `Q:2071` | `U:873`, `A:893` | **F1**. The script branch unmounts the Mistral quota cell. |
| `frontend/src/components/account/CreateAccountModal.vue` | `Q:2234` | `U:6186`, `A:6319` | Clean. The script payload and video controls remain. |
| `frontend/src/components/account/EditAccountModal.vue` | `Q:2302` | `U:6727`, `A:6924` | Clean. Script, Mistral settings, and video cleanup remain. |
| `frontend/src/components/account/QuotaScriptEditor.vue` | `Q:2373` | New, `A:1` | Clean. The preview is a separate editor action. |
| `frontend/src/components/account/UpstreamQuotaUsage.vue` | `Q:2486` | New, `A:1` | Clean. The component displays mapped usage fields. |
| `frontend/src/components/account/UsageProgressBar.vue` | `Q:2528` | `U:54`, `A:54` | Clean. Reset details use the existing progress bar. |
| `frontend/src/components/account/__tests__/AccountUsageCell.spec.ts` | `Q:2642` | `U:194`, `A:194` | Clean as a fixture change. F1 needs a combined-plugin case. |
| `frontend/src/i18n/locales/en/admin/accounts.ts` | `Q:2674` | `U:3`, `A:6`, `A:808` | Clean. Quota, Mistral, and video keys are separate. |
| `frontend/src/i18n/locales/zh/admin/accounts.ts` | `Q:2698` | `U:3`, `A:6`, `A:929` | Clean. The same key groups exist in Chinese. |
| `frontend/src/types/index.ts` | `Q:2722` | `U:1531`, `A:1531` | Clean. Quota adds optional usage fields. |
| `frontend/src/utils/accountUsageRefresh.ts` | `Q:2737` | `U:29`, `A:29` | Clean. Refresh identity includes script state. |
| `frontend/src/views/admin/AccountsView.vue` | `Q:2801` | `U:534`, `A:534` | Clean. Batch handling keeps account rows and uses the shared refresh key. |

### Quota interaction notes

The official OpenAI API-key connection test uses the `officialAPIKey` branch at `U:backend/internal/service/account_test_service.go:968` and `:989`.
The combined source retains it at `A:backend/internal/service/account_test_service.go:975` and `:996`.
Quota changes the shared URL validation helper at `Q:1249`. It does not replace that test branch.
Quota script execution and billing probe execution have separate entry points at `A:backend/internal/service/account_usage_service.go:415` and `A:backend/internal/service/upstream_billing_probe.go:399`.

The ordinary admin update compares the probe identity and script before it clears quota state at `A:backend/internal/service/admin_account.go:963`.
It passes `MergeAPIKeyQuotaState` and `PreviousExpiresAt` at `:1117`.
The bulk JSONB expression preserves the upstream probe, Ollama, and video cleanup before Quota cleanup at `A:backend/internal/repository/account_repo.go:3658`.
These paths do not cover every proxy or direct credential mutation. See F2.

## Mistral: all 20 upstream overlaps

These rows cover the full upstream diff for each overlapping file, not only the prior 20-line windows.
The extra twentieth file is `openai_gateway_forward.go`.

| File | Patch | Upstream and applied evidence | Result |
| --- | --- | --- | --- |
| `backend/internal/config/config.go` | `M1:1` | `U:1179`, `A:2242` | Clean. Disconnect and video settings remain with the Mistral host entry. |
| `backend/internal/handler/gateway_handler.go` | `M1:92` | `U:357`, `A:1480` | Clean. Bound-account billing state and Mistral routing remain. |
| `backend/internal/handler/openai_gateway_handler.go` | `M4:1` | `U:1027`, `A:1027`, `A:3296` | Clean. Video lease errors retain account and working-lease release paths. |
| `backend/internal/service/account_test_service.go` | `M4:14` | `U:989`, `A:439`, `A:996` | Clean. Mistral test dispatch and official OpenAI key tests remain separate. |
| `backend/internal/service/openai_gateway_cc_pipeline.go` | `M4:2424` | `U:369`, `A:232` | Clean. Mistral send dispatch and upstream stream-idle handling remain. |
| `backend/internal/service/openai_gateway_forward.go` | `M4:2456` | `U:24`, `A:24`, `A:27` | Clean. The video branch stays before the Mistral hook. |
| `backend/internal/service/openai_gateway_messages.go` | `M4:2481` | `U:1303`, `A:36`, `A:1308` | Clean. The interruption writer remains after the Mistral wrapper. |
| `backend/internal/service/openai_gateway_service.go` | `M4:2499` | `U:238`, `U:256`, `A:256` | Clean. New turn fields retain aggregate billing for Mistral. |
| `backend/internal/service/openai_ws_http_bridge.go` | `M4:2559` | `U:555`, `A:613`, `A:1121` | Clean. Tool-ID compaction and Mistral transport branches remain. |
| `backend/internal/service/cn_provider_quota_service.go` | `M5:490` | `U:203`, `A:117`, `A:210` | Clean. Mistral dispatch does not replace Zhipu project normalization. See G1 for channel monitoring. |
| `backend/internal/service/upstream_models.go` | `M1:825` | `U:854`, `A:752`, `A:856` | Clean. Mistral provider detection and Cline recommendations remain. |
| `backend/internal/repository/account_repo.go` | `M5:1` | `U:3330`, `U:4238`, `A:4601` | **F2, F3**. Video cleanup remains. Proxy paths omit one or both plugin cleanups. |
| `backend/internal/repository/scheduler_cache.go` | `M5:355` | `U:1577`, `A:1584`, `A:1778` | Clean. Both plugin projections and the video override remain. |
| `backend/internal/service/account.go` | `M1:158` | `U:2128`, `A:2141`, `A:3295` | Clean. The direct-OpenAI video capability stays separate from Quota. |
| `backend/internal/service/admin_account.go` | `M5:369` | `U:1099`, `A:1167`, `A:2125` | **G2**. Video invalidation remains. Mistral reset deliberately removes all model holds. |
| `frontend/src/components/account/CreateAccountModal.vue` | `M6:88` | `U:6186`, `A:6227`, `A:6712` | Clean. Video and Mistral submission state remain. |
| `frontend/src/components/account/EditAccountModal.vue` | `M6:293` | `U:6727`, `A:6774`, `A:6902` | Clean. Video cleanup and Mistral policy use separate keys. |
| `frontend/src/components/account/__tests__/CreateAccountModal.spec.ts` | `M6:923` | `U:538`, `A:854` | Clean. The upstream video case and Mistral catalog fixture both remain. |
| `frontend/src/i18n/locales/en/admin/accounts.ts` | `M6:1145` | `U:3`, `A:15`, `A:808` | Clean. Mistral and video labels use separate keys. |
| `frontend/src/i18n/locales/zh/admin/accounts.ts` | `M6:1181` | `U:3`, `A:15`, `A:929` | Clean. The matching Chinese key groups remain. |

### F1: A script suppresses the Mistral budget refresh

For a Mistral API-key account with a nonblank script, `Q:2151` makes `showUsageWindows` false.
The combined branch therefore does not mount `MistralQuotaCell` at `A:frontend/src/components/account/AccountUsageCell.vue:543` and `:893`.
That cell owns the visible row's automatic and manual budget requests at `A:frontend/src/components/account/MistralQuotaCell.vue:103` and `:140`.
The script query saves Quota state at `A:backend/internal/service/account_usage_service.go:415`. It does not update the Mistral snapshot.
Mistral scheduling reads that snapshot at `A:backend/internal/service/mistral.go:206`.
A zero budget with PayG disabled can extend its cooldown again at `:222`, even after the prior reset time.
An external call to the quota endpoint or another recovery action can still update the state.

This is a cross-plugin interaction between `Q:2151` and `M6:76`. The two patches already contain these branches.
The Quota spec requires the standard script display and prohibits a second query at `.trellis/spec/backend/api-key-quota.md:249` and `:252`.
The correction must reconcile that rule with the Mistral scheduling dependency. It must not silently add a fallback query after a script failure.

### F2: Some identity changes retain Quota state

An edit to a proxy target calls `invalidateProxyProbeSnapshots` at `A:backend/internal/repository/proxy_repo.go:190`.
That SQL removes native probe snapshots but not Quota managed keys or Quota pauses at `:224`.
Its predicate can also skip an account that has only Quota state.
An expiry fallback changes `proxy_id` at `:766` or `:777` and removes only the native billing snapshot.
Manual fallback reversal likewise omits Quota cleanup at `A:backend/internal/repository/account_repo.go:4601`.
The old `apikey_quota_exhausted` flag or a quota pause can therefore govern the new connection identity.

The Quota spec requires identity and proxy changes to clear this state at `.trellis/spec/backend/api-key-quota.md:124` and `:132`.
The normal administrator and bulk paths contain cleanup, but they do not wrap these repository operations.
The direct `UpdateCredentials` SQL at `A:backend/internal/repository/account_repo.go:923` also omits Quota cleanup.
Its inspected production callers chiefly refresh OAuth credentials. This audit did not establish a current API-key caller for that method.
Treat that direct method as a coverage gap until its applicable caller contract is confirmed.

### F3: Proxy changes retain Mistral state

The proxy target edit and expiry fallback paths in F2 also leave `mistral_usage_snapshot` and Mistral holds in place.
The snapshot identity includes proxy fields at `A:backend/internal/service/mistral.go:59`.
The write path checks the proxy and account identity at `A:backend/internal/repository/account_repo_mistral_quota.go:177`.
That compare-and-swap prevents a stale in-flight write, but it does not remove a snapshot already stored before the proxy change.
Mistral scheduling can continue to use that snapshot until a successful refresh or reset.
Manual fallback reversal already uses `mistralQuotaCleanupSQL` at `A:backend/internal/repository/account_repo.go:4605`.
The same scoped cleanup preserves unrelated model holds at `A:backend/internal/repository/account_repo_mistral_quota.go:48`.

## Prioritized findings and decisions

| Severity | Plugin | Location | Evidence | Impact | Recommended action |
| --- | --- | --- | --- | --- | --- |
| P1 | Quota + Mistral | `Q:2151`, `M6:76` | F1. A script unmounts the budget cell while the lane reads its saved snapshot. | A recovered Mistral account can stay blocked until another action refreshes or clears the snapshot. | Reconcile script display, refresh policy, and lane state. Cover recovery without a second query after script failure. |
| P2 | Quota | `A:backend/internal/repository/proxy_repo.go:190`, `:766`, `A:backend/internal/repository/account_repo.go:4601` | F2. Proxy target edits, fallback, and reversal omit Quota state cleanup. | A new proxy identity can inherit an old quota block or pause. | Clear only Quota-managed state and Quota pauses in each real identity-change transaction. Retain other pauses and scheduler events. |
| P2 | Mistral | `A:backend/internal/repository/proxy_repo.go:224`, `:766` | F3. Proxy mutation keeps a connection-bound Mistral snapshot and holds. | The scheduler can use the previous proxy's budget until a refresh or reset. | Use the scoped Mistral cleanup for proxy target changes and fallback. Preserve non-Mistral holds. |
| Decision | Quota | `Q:1733`, `U:backend/internal/service/account_usage_service.go:542` | C1. A nonempty official base URL can return empty success where upstream returned an unsupported API-key error. | Existing direct usage API clients can observe a changed result. | Decide the API contract. Preserve the documented empty UI placeholder and default-query silence. |
| Optional | Mistral | `A:backend/internal/service/channel_monitor_validate.go:15`, `A:backend/internal/service/channel_monitor_service.go:423` | G1. The monitor provider registry excludes Mistral and requires the provider to match the account. | A Mistral account cannot be linked to a native Mistral quota monitor. | If monitoring is in scope, add a complete provider path and connect it to the Mistral quota probe. |
| Optional | Mistral | `M5:329`, `A:backend/internal/service/admin_account.go:2125` | G2. Reset removes all `model_rate_limits`, including independent model holds. | A reset can permit a model that was held for a separate upstream error. | Reconsider scoped reset only as a contract change. Update the existing test and design if approved. |

### C1: Native error and default-mode silence

For an API-key account without a script, upstream returns an unsupported usage-query error at `U:backend/internal/service/account_usage_service.go:542`.
With a nonempty official base URL, the combined source returns an empty `UsageInfo` at `A:backend/internal/service/account_usage_service.go:423` and `:442`.
The administrator handler returns the resulting success or error at `A:backend/internal/handler/admin/account_handler.go:2583`.
The Quota spec says to retain native errors at `.trellis/spec/backend/api-key-quota.md:10` and `:311`.
It also requires silent default mode and an empty official-target placeholder at `:286` and `:319`.
Those requirements need an explicit API-level interpretation. This report does not count C1 as a confirmed defect.

The monitor fetcher would classify an empty successful usage object as operational at `A:backend/internal/service/channel_monitor_quota_fetcher.go:266` and `:665`.
However, the current monitor registry excludes Mistral, and account-platform matching is required.
The capability validator also rejects OpenAI and Anthropic API-key accounts at `A:backend/internal/service/channel_monitor_validate.go:221`.
The source therefore does not establish a currently creatable Mistral monitor that reports false health.

### G2: Reset scope is an existing decision

Upstream resets account-level cooldown and keeps other scheduler blocks at `U:backend/internal/repository/account_repo.go:4206`.
The Mistral reset removes the complete model-rate-limit map at `A:backend/internal/repository/account_repo_mistral_quota.go:276`.
The model-not-found path can create an independent model hold at `A:backend/internal/service/ratelimit_service.go:2654` and `:2693`.
The current test expects complete removal at `plugins/sub2api-mistral-provider/tests/test_account_repo_mistral_quota_test.go:189`.
The existing research design explicitly retains that behavior at `.trellis/tasks/12-17-mistral-plugin-comprehensive-slimming/research/dataflow-and-abstraction-design.md:649`.
It is therefore an optional contract change, not a v0.2.30 regression or an unapproved fix in this audit.

## Caveats and verification limits

This is a static source and patch-application audit. No Go build, Go test, Go vet, runtime request, database execution, or browser check ran.
The findings describe source paths and conditions. They are not runtime reproductions.
Application success does not prove compilation, database behavior, concurrency, or UI behavior.
The combined copy contains Mistral and Quota only. Other active plugin interactions use the cited sibling research and need combined-build verification.
The public upstream tags and current working-tree patches were the inputs. Later changes can invalidate the line references.
