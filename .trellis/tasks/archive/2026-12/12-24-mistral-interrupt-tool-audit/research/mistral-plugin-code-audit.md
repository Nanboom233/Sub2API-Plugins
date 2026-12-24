# Research: Mistral plugin stream, cancellation, and tool audit

- Query: Find code paths that can explain `interrupt` errors and tool-use failures in Mistral account requests.
- Scope: Internal code audit, with applied upstream context. Includes all six patches, plugin tests, build files, installer files, and artifact names.
- Date: 2026-12-24
- Stage: Research only. This report proposes checks and repair targets. It does not authorize implementation.

## Findings

### Main result and evidence level

The code has two clear terminal-state gaps in the ordinary HTTP Responses conversion path. Clean EOF can produce `response.completed`. A valid JSON error frame can disappear during conversion. The Mistral WebSocket bridge checks both conditions.

ACP adds a second model-controlled tool layer. It translates caller tools into an MCP catalog and asks Vibe to use `run_typescript`. It does not forward caller function tools directly to the model. This distinction matters for custom DeepSeek and GLM models.

ACP also has timeout and error-cause gaps. The shared SSE idle timer starts after the first ACP output. Some worker failures lose their original cause. These gaps can cause long waits or unclear failure reports.

The code does not establish the cause of the reported frequent OMP `interrupt` events. That conclusion requires the deployed version, selected account mode, and matched client/server request records.

Evidence labels in this report:

| Label | Meaning |
| --- | --- |
| Confirmed code behavior | The inspected branches establish the behavior. No runtime reproduction occurred. |
| Suspect | The code permits a failure mechanism. Deployment or runtime evidence must establish its use. |
| Compatibility limit | The adapter changes or rejects a caller feature. The effect depends on the caller contract. |
| Protection found | The code contains a relevant guard or recovery path. Static review does not prove race freedom. |

### Source and citation conventions

`P1` through `P6` mean these repository files. A citation such as `P4:795` identifies the exact patch line.

| Alias | File | Lines | Patched targets |
| --- | --- | ---: | ---: |
| P1 | `plugins/sub2api-mistral-provider/patches/0001-platform-catalog.patch` | 837 | 20 |
| P2 | `plugins/sub2api-mistral-provider/patches/0002-runtime-install.patch` | 1445 | 5 |
| P3 | `plugins/sub2api-mistral-provider/patches/0003-runtime-session.patch` | 2500 | 3 |
| P4 | `plugins/sub2api-mistral-provider/patches/0004-gateway-forwarding.patch` | 2610 | 13 |
| P5 | `plugins/sub2api-mistral-provider/patches/0005-quota-account-policy.patch` | 1908 | 21 |
| P6 | `plugins/sub2api-mistral-provider/patches/0006-admin-ui.patch` | 1813 | 36 |

`U:` means source after all six patches apply to upstream Sub2API `v0.2.32`. Paths after `U:` start at the upstream root. Line numbers refer to that applied source.

The source came from [Wei-Shaw/sub2api, tag v0.2.32](https://github.com/Wei-Shaw/sub2api/tree/v0.2.32). The checkout identified commit `998890b2d8841464191cea06a297b27d39adb2f6`. All six patches applied without a weaker-context retry.

The temporary source was `/tmp/mistral-code-audit.DUS9ri/source`. The audit sent the temporary directory to the system Trash after verification. Repository patch citations remain the durable evidence.

### Plugin file inventory

The plugin contains 29 source, test, license, and metadata files outside its Git metadata and generated output.

| Files | Purpose and inspection result |
| --- | --- |
| `patches/0001-platform-catalog.patch` | Platform registration, default models, pricing, account modes, wallet selection, and error classification. |
| `patches/0002-runtime-install.patch` | Managed Vibe installation, private GLIBC support, child process control, and admin runtime endpoints. |
| `patches/0003-runtime-session.patch` | ACP worker pool, session state, local HTTP egress, MCP calls, cancellation, and cleanup. |
| `patches/0004-gateway-forwarding.patch` | Request conversion, ACP output, HTTP output normalization, gateway branches, and WebSocket bridge. |
| `patches/0005-quota-account-policy.patch` | Quota probes, row-locked JSONB merges, scheduler state, account/proxy invalidation, and SQL migration. |
| `patches/0006-admin-ui.patch` | Account modes, runtime install status, quota displays, monitor forms, icons, labels, and translations. |
| `.github/workflows/build.yml` | Build and release workflow. Its default upstream tag is `v0.2.32` at line 11. |
| `.gitignore` | Excludes generated `dist/` output. |
| `scripts/build.py` | Shared build entry point. Applies patches and stages plugin tests into upstream packages. |
| `scripts/installer/main.go`, `apple.go`, `executable.go`, `messages.go`, `native.go`, `platform_unix.go`, `platform_windows.go`, `ui.go` | Shared installation, platform process, executable, prompt, and recovery support. No Mistral request translation occurs here. |
| `tests/support.py` | Stages flat Go and TypeScript suites into native upstream packages. |
| `tests/test_mistral_acp_runtime_test.go` | ACP process, installation, egress, MCP, cancellation, and lifecycle suite. |
| `tests/test_mistral_service_test.go` | HTTP conversion, wallet policy, bridge, pricing, quota, and monitor suite. |
| `tests/test_mistral_handler_test.go` | Model discovery and runtime admin endpoint suite. |
| `tests/test_account_repo_mistral_quota_test.go` | Quota persistence, scheduler metadata, and invalidation suite. |
| `tests/test_mistral_account_ui.test.ts` | Runtime form, polling, quota display, and monitor UI suite. |
| `tests/test_build.py`, `tests/test_installer_test.go` | Common build and installer suites. |
| `LICENSE`, `licenses/GPL-3.0.txt`, `licenses/Sub2API-LGPL-3.0.txt`, `licenses/Sub2API-Plugins-MIT.txt` | License inputs. |

No `assets/` directory or plugin README exists in this checkout. The plugin also has its own `.git/` metadata.

Ignored `dist/build/` output contains ten executables. Their names use `v0.2.29`. Each target has one server and one installer:

| Directory | Server | Installer |
| --- | --- | --- |
| `darwin-amd64` | `sub2api-plugins-v0.2.29-darwin-amd64` | `sub2api-plugins-installer-v0.2.29-darwin-amd64` |
| `darwin-arm64` | `sub2api-plugins-v0.2.29-darwin-arm64` | `sub2api-plugins-installer-v0.2.29-darwin-arm64` |
| `linux-amd64` | `sub2api-plugins-v0.2.29-linux-amd64` | `sub2api-plugins-installer-v0.2.29-linux-amd64` |
| `linux-arm64` | `sub2api-plugins-v0.2.29-linux-arm64` | `sub2api-plugins-installer-v0.2.29-linux-arm64` |
| `windows-amd64` | `sub2api-plugins-v0.2.29-windows-amd64.exe` | `sub2api-plugins-installer-v0.2.29-windows-amd64.exe` |

No executable ran during this audit. Artifact names do not identify the active server version.

### Complete patched upstream inventory

The following lists contain all 98 patch targets. Each parenthesized number is the `diff --git` line in its patch.

#### P1: Platform and catalog

All paths below start at `backend/`.

```text
internal/config/config.go (1)
internal/domain/constants.go (13)
internal/domain/platforms.go (25)
internal/domain/platforms_test.go (37)
internal/handler/admin/account_handler.go (72)
internal/handler/gateway_handler.go (92)
internal/model/error_passthrough_rule_test.go (125)
internal/server/api_contract_test.go (136)
internal/service/account.go (158)
internal/service/billing_service.go (172)
internal/service/channel_service_test.go (209)
internal/service/composite_platform.go (222)
internal/service/composite_platform_test.go (244)
internal/service/domain_constants.go (257)
internal/service/mistral.go (269)
internal/service/ollama_cloud_scheduling_test.go (710)
internal/service/platform_list_test.go (723)
internal/service/provider_profile.go (791)
internal/service/upstream_billing_probe.go (813)
internal/service/upstream_models.go (825)
```

#### P2: Runtime installation

All paths below start at `backend/`.

```text
internal/service/mistral_acp_install.go (1)
internal/service/mistral_acp_proc_unix.go (1151)
internal/service/mistral_acp_proc_windows.go (1221)
internal/server/routes/admin.go (1407)
internal/handler/admin/mistral_acp_handler.go (1422)
```

#### P3: Runtime session

All paths below start at `backend/internal/service/`.

```text
mistral_acp_egress.go (1)
mistral_acp_mcp.go (324)
mistral_acp_runtime.go (739)
```

#### P4: Gateway forwarding

All paths below start at `backend/internal/`.

```text
handler/openai_gateway_handler.go (1)
service/account_test_service.go (14)
service/mistral_acp.go (28)
service/mistral_http.go (1183)
service/openai_gateway_cc_pipeline.go (2424)
service/openai_gateway_chat_completions.go (2438)
service/openai_gateway_forward.go (2456)
service/openai_gateway_messages.go (2481)
service/openai_gateway_service.go (2499)
service/openai_plugin_transport.go (2519)
service/openai_upstream_connection_reset.go (2533)
service/openai_ws_forwarder_ingress.go (2546)
service/openai_ws_http_bridge.go (2559)
```

#### P5: Quota and account policy

All paths below start at `backend/`.

```text
ent/channelmonitor/channelmonitor.go (1)
ent/channelmonitorrequesttemplate/channelmonitorrequesttemplate.go (22)
ent/migrate/schema.go (43)
ent/schema/channel_monitor.go (65)
ent/schema/channel_monitor_request_template.go (78)
internal/domain/channel_monitor_quota.go (91)
internal/handler/admin/channel_monitor_handler.go (130)
internal/repository/account_repo.go (152)
internal/repository/account_repo_mistral_quota.go (199)
internal/repository/proxy_repo.go (506)
internal/repository/scheduler_cache.go (577)
internal/service/admin_account.go (591)
internal/service/channel_monitor_const.go (712)
internal/service/channel_monitor_quota_fetcher.go (737)
internal/service/channel_monitor_validate.go (1098)
internal/service/cn_provider_balance_check_service.go (1122)
internal/service/cn_provider_quota_service.go (1310)
internal/service/mistral_usage.go (1370)
internal/service/model_rate_limit.go (1766)
internal/service/ratelimit_service.go (1816)
migrations/900_mistral_channel_monitor_provider.sql (1838)
```

#### P6: Admin UI

All paths below start at `frontend/src/`.

```text
api/__tests__/settings.authSourceDefaults.spec.ts (1)
api/admin/channelMonitor.ts (14)
api/admin/index.ts (61)
api/admin/mistral.ts (81)
components/account/AccountUsageCell.vue (115)
components/account/CreateAccountModal.vue (135)
components/account/EditAccountModal.vue (340)
components/account/MistralACPRuntimeField.vue (533)
components/account/MistralAccountFields.vue (662)
components/account/MistralHoverTooltip.vue (690)
components/account/MistralQuotaCell.vue (792)
components/account/__tests__/CreateAccountModal.spec.ts (970)
components/account/__tests__/credentialsBuilder.platformCatalog.spec.ts (983)
components/account/credentialsBuilder.ts (1005)
components/admin/monitor/MonitorFiltersBar.vue (1030)
components/admin/monitor/MonitorFormDialog.vue (1050)
components/admin/user/__tests__/UserPlatformQuotaModal.spec.ts (1141)
components/common/ModelIcon.vue (1154)
components/common/MonitorQuotaView.vue (1169)
components/common/PlatformIcon.vue (1277)
components/keys/UseKeyModal.vue (1291)
components/user/monitor/MonitorCard.vue (1311)
components/user/monitor/ProviderIcon.vue (1323)
composables/useChannelMonitorFormat.ts (1339)
composables/useModelWhitelist.ts (1380)
constants/__tests__/platforms.spec.ts (1416)
constants/channelMonitor.ts (1444)
constants/platformCatalog.builtin.json (1469)
i18n/locales/en/admin/accounts.ts (1505)
i18n/locales/en/dashboard.ts (1541)
i18n/locales/zh/admin/accounts.ts (1576)
i18n/locales/zh/dashboard.ts (1612)
types/index.ts (1647)
utils/keyGroupProviders.ts (1660)
utils/platformColors.ts (1672)
views/admin/__tests__/ChannelMonitorView.grok.spec.ts (1796)
```

### Request and response path

#### Account selection and protocol selection

Mistral registers an OpenAI gateway at `U:backend/internal/domain/platforms.go:53`. Account platform and account protocol choose the adapter. The model name alone does not select the Mistral path.

The provider profile declares `vibe_http`, `vibe_acp`, and `payg`. Each mode has a Chat Completions upstream endpoint. The default mode is `vibe_http`. See `P1:791`, `U:backend/internal/service/provider_profile.go:94`, and `U:backend/internal/service/mistral.go:165`.

The gateway registers Chat Completions, Responses, and Messages routes. See `U:backend/internal/server/routes/gateway.go:221`. Mistral rejects a native Anthropic account protocol at `U:backend/internal/service/account.go:1727`.

The handler's composite attempt context adds the selected platform to the original context. It does not detach cancellation. See `U:backend/internal/handler/composite_pool_attempt_policy.go:49`.

| Caller interface | Mistral route | Important condition |
| --- | --- | --- |
| OpenAI Chat Completions | Raw Chat Completions pipeline, then Mistral send branch | `P4:2438`, `U:backend/internal/service/openai_gateway_chat_completions.go:188`. |
| OpenAI Responses over HTTP | Responses-to-Chat conversion, then Chat-to-Responses conversion | Full history is required. Nonempty `previous_response_id` is rejected. See `P4:2456` and `U:backend/internal/service/openai_gateway_forward.go:27`. |
| OpenAI Responses over WebSocket | Forced HTTP bridge, then Chat-to-Responses SSE conversion | This is not a native Mistral WebSocket connection. See `P4:2554` and `P4:2275`. |
| Anthropic Messages | Shared Messages-to-Chat conversion | This differs from a native Anthropic upstream protocol. See `P4:2481` and `U:backend/internal/service/openai_gateway_messages.go:78`. |
| Mistral Chat Completions wire format | The same Chat Completions endpoint, with partial Mistral field normalization | The plugin adds no separate FIM, agent, or general Mistral native API router. |

The common send entry checks the Mistral platform before the normal sender. See `P4:2424` and `U:backend/internal/service/openai_gateway_cc_pipeline.go:241`.

#### Wallet selection and fallback

`mistralLane` combines the configured mode, fallback switch, wallet budgets, and cooldowns. Shared cooldowns block both wallets. See `P1:466` and `U:backend/internal/service/mistral.go:192`.

The sender selects ACP or HTTP at `P4:1893`. It uses ACP only for `vibe_acp`. Both `vibe_http` and `payg` use direct HTTP.

Fallback requires HTTP 402 with provider code 2304. It also requires an eligible API wallet, fallback permission, and no measured ACP usage. The sender permits one wallet switch. See `P4:1945` through `P4:1977`.

Process failure, stream truncation, and tool-use failure do not automatically switch ACP to HTTP. Shared account retry policy can handle some pre-output failures separately.

P5 updates scheduler metadata and wallet state. It does not translate stream chunks. The scheduler can exclude accounts with no eligible lane at `P5:1774`. Quota and connection changes invalidate stale state through the repository helpers at `P5:199` and `P5:506`.

P6 exposes these settings and runtime installation status. It does not generate server stream interrupts. See the account form at `P6:135` and the runtime field at `P6:533`.

#### ACP path

```text
Caller Chat request, or converted Responses/Messages request
  -> buildMistralACPTurn
  -> acquire worker and match a parked session, or create a cold session
  -> vibe-acp session/prompt
  -> local /w/{cap}/v1 model and Chat endpoints
  -> upstream Mistral-compatible HTTP endpoint
  -> ACP session/update text and thought events
  -> caller tool batch through local MCP, when tools exist
  -> synthetic OpenAI Chat chunks
  -> raw Chat response, or shared Responses/Messages conversion
```

The manager starts lazily. Its lifetime uses a service background context. Each request gets separate upstream and output contexts. See `P4:225`, `P3:1780`, and `U:backend/internal/service/mistral_acp_runtime.go:1036`.

The runtime version is `3.2.0`. The installer uses the Mistral Vibe release URL. See `P2:38` and `P2:45`.

Cold setup creates an agent profile, system prompt, session, and session configuration. It then sends `session/prompt`. See `P3:2025` and `U:backend/internal/service/mistral_acp_runtime.go:1281`.

The local egress forwards the runtime's HTTP request through the account proxy and upstream client. It uses the request step context. It also cancels on local HTTP caller loss. See `P3:200` and `U:backend/internal/service/mistral_acp_egress.go:194`.

ACP output uses `agent_message_chunk` and thought events. Tool output comes from complete MCP calls, not model argument deltas. See `P3:1617`, `P3:642`, and `P4:857`.

On successful completion, the adapter writes a finish chunk, optional usage, and `[DONE]`. See `P4:948` and `U:backend/internal/service/mistral_acp.go:915`.

#### Direct HTTP path

The HTTP adapter normalizes model names, messages, reasoning, tools, IDs, sampling, and token limits. It adds Vibe metadata only for `vibe_http`. See `P4:1332`, `P4:1608`, and `P4:1871`.

The sender detaches the upstream context for usage drain. It removes the OpenAI transport profile before the HTTP call. See `P4:2010` and `U:backend/internal/pkg/httputil/upstream_drain.go:21`.

Successful HTTP responses pass through `mistralCCResponseNormalizer`. It restores known IDs and converts Mistral thinking blocks to `reasoning_content`. It changes `stop` to `tool_calls` after a tool delta. It preserves other finish reasons. See `P4:1983`, `P4:2187`, `P4:2202`, and `P4:2240`.

Raw Chat, HTTP Responses, and the WebSocket bridge then use different terminal-state readers. Their behavior is not equivalent.

### Cancellation, timeout, and limit map

| Trigger or stage | Code behavior | Evidence |
| --- | --- | --- |
| Client cancellation before ACP first output | The wait selects the caller context, closes the response body, and returns the context error. | `P4:987`, `U:backend/internal/service/mistral_acp.go:955`. |
| Client cancellation during ACP output | The step context stops egress and output. Closing the synthetic body cancels the turn. | `P4:843`, `P4:976`, `P3:1781`. |
| Internal output cancellation | A pipe callback can report `Mistral ACP stream interrupted`. | `P4:843`, `U:backend/internal/service/mistral_acp.go:810`. |
| ACP upstream EOF without `[DONE]` | Egress records `errACPUpstreamTruncated`, then the request fails. | `P3:310`, `U:backend/internal/service/mistral_acp_egress.go:308`. |
| ACP upstream `[DONE]` with an open socket | Egress ends the attempt immediately. | `P3:277`, `P3:310`. |
| ACP worker EOF or malformed stdout | Pending calls fail and the worker transport closes. Several causes become the same stopped error. | `P3:1540`, `U:backend/internal/service/mistral_acp_runtime.go:796`. |
| Direct HTTP client loss | Upstream drain can continue after client cancellation. This differs from ACP step cancellation. | `P4:2010`, `U:backend/internal/pkg/httputil/upstream_drain.go:21`. |
| Raw Chat upstream truncation | A shared terminal tracker distinguishes truncation from caller cancellation. It fails before output or returns a typed read error after output. | `U:backend/internal/service/openai_gateway_chat_completions_raw.go:490`. |
| Ordinary Responses read error | The service skips finalization and returns a wrapped read error. | `U:backend/internal/service/openai_gateway_responses_chat_fallback.go:281`. |
| Ordinary Responses clean EOF | The service validates tool JSON, then finalizes even without a finish reason or `[DONE]`. | `U:backend/internal/service/openai_gateway_responses_chat_fallback.go:299`. |
| WebSocket bridge truncation or JSON error | The plugin returns an error and does not synthesize completion. | `P4:2348`, `P4:2374`. |
| Handler receives a forward error | Before output, it can write JSON. During Responses SSE, its generic fallback can write `response.failed`. | `U:backend/internal/handler/openai_gateway_handler.go:1270`, `:4507`, `:4585`. |
| Handler sees client cancellation | It stops retry and response fallback work. | `U:backend/internal/handler/openai_gateway_handler.go:1151`, `:4589`. |

The handler can only report errors that the service returns. It cannot repair a clean EOF or JSON error frame that the conversion path treats as success.

| Limit or timer | Value | Evidence and scope |
| --- | ---: | --- |
| ACP worker capacity | `min(4, max(1, memoryLimitGiB))` | `U:backend/internal/service/mistral_acp_runtime.go:309`. Shared runtime pool. |
| Worker capacity wait | 15 seconds | `P3:776`, `U:backend/internal/service/mistral_acp_runtime.go:32`. Does not bound all spawn/setup work. |
| Worker initialization | 90 seconds | `P3:1148`, `U:backend/internal/service/mistral_acp_runtime.go:404`. |
| Physical attempt drain | 2 seconds before forced cancellation | `P3:777`, `U:backend/internal/service/mistral_acp_runtime.go:1494`. Final drain assumes the upstream call honors cancellation. |
| Parked session lifetime | 30 seconds | `P3:778`, `P3:2258`. Pressure can evict a parked session sooner. |
| Session cleanup | 10 seconds | `P3:2202`, `U:backend/internal/service/mistral_acp_runtime.go:1458`. |
| Runtime installation | 10 minutes | `P2:42`. |
| Runtime smoke check | 60 seconds | `U:backend/internal/service/mistral_acp_install.go:1062`. |
| Local HTTP server | 10-second header timeout, 30-second idle timeout | `U:backend/internal/service/mistral_acp_runtime.go:338`. No request-body ReadTimeout or WriteTimeout. |
| Shared upstream header default | 600 seconds | `U:backend/internal/config/config.go:2584`. Mistral explicitly removes the OpenAI profile. |
| Shared stream idle default | 180 seconds | `U:backend/internal/config/config.go:2715`. Starts in shared stream readers, after ACP returns its synthetic response. |
| Shared downstream write default | 120 seconds | `U:backend/internal/config/config.go:2699`. |
| Detached drain default | 180 seconds | `U:backend/internal/pkg/httputil/upstream_drain.go:9`. |
| ACP stdout frame and egress line | 16 MiB | `P3:775`, `P3:290`. The stdout scanner explicitly raises its limit. |
| ACP queued updates | 8 MiB | `P3:779`, `P3:1675`. |
| Required-tool withheld output | 8 MiB | `P4:864`. |
| Cold prompt | 15 MiB | `P4:370`, `P4:544`. Raw body admission also has a 16 MiB check. |
| Egress request body | 32 MiB | `U:backend/internal/service/mistral_acp_egress.go:160`. |
| MCP request body | 4 MiB | `P3:661`. |
| Worker outbound queue | 1024 entries | `U:backend/internal/service/mistral_acp_runtime.go:361`. |
| HTTP non-stream response normalization | 64 MiB | `P4:2075`. |
| Shared SSE line default | 500 MiB | `U:backend/internal/service/gateway_service.go:40`, `U:backend/internal/config/config.go:2721`. |
| Shared SSE event line limit | 4096 lines | `U:backend/internal/config/config.go:2724`. Event-byte default inherits the shared cap. |

These values are source defaults. Actual configuration can differ.

### A. Stream, cancellation, and lifecycle catalog

#### A1. Ordinary HTTP Responses can convert a truncated stream into success

- Classification: Confirmed code behavior. Shared upstream conversion path, exposed through the Mistral branch.
- Trigger: A valid text chunk, then clean EOF. No finish reason and no `[DONE]` arrive.
- Evidence: `scanCCStream` treats EOF as a non-error at `U:backend/internal/service/openai_gateway_cc_pipeline.go:398`.
- Evidence: The caller finalizes at `U:backend/internal/service/openai_gateway_responses_chat_fallback.go:318`. It only logs a missing sentinel at line 330.
- Evidence: The converter defaults to completion at `U:backend/internal/pkg/apicompat/chatcompletions_responses_bridge.go:1956`.
- Effect: The caller can receive `response.completed` and a synthetic `[DONE]` for incomplete text.
- Comparison: `P4:2348` explicitly rejects the same EOF in the WebSocket bridge.
- Repair target: Reuse a terminal-state check in the shared HTTP Responses conversion path. Preserve valid usage-only chunks and normal complete streams.
- Decisive check: Feed one valid text chunk, then EOF, through the actual HTTP Responses gateway path. Require failure and forbid `response.completed`.

This finding concerns direct HTTP upstream streams. ACP egress already rejects upstream EOF without `[DONE]`.

#### A2. Ordinary HTTP Responses can ignore a valid JSON error frame

- Classification: Confirmed code behavior. Shared conversion path with a permissive Mistral normalizer.
- Trigger: An HTTP 200 SSE stream contains `data: {"error":{"message":"failure"}}`.
- Evidence: The Mistral normalizer passes JSON without `choices` unchanged at `P4:2151`.
- Evidence: `scanCCStream` decodes the object into an empty Chat chunk at `U:backend/internal/service/openai_gateway_cc_pipeline.go:366`.
- Evidence: That reader has no top-level error rejection before it calls the converter.
- Effect: The error can disappear. A later sentinel or clean EOF can produce a completion event.
- Comparison: The WebSocket bridge rejects top-level errors at `P4:2374`. Raw Chat transmits the frame to the caller.
- Repair target: Detect stream error objects before Chat chunk conversion. Preserve a redacted cause and emit a protocol-correct failure.
- Decisive check: Test error-only and text-then-error streams through ordinary HTTP Responses. Include `[DONE]` and clean-EOF endings.

Malformed JSON in the Mistral normalizer already returns an error at `P4:2148`. This defect concerns valid JSON error objects.

#### A3. ACP first-output and non-stream work lack the shared idle watchdog

- Classification: Confirmed timeout coverage gap. A cause of observed interruptions remains a suspect.
- Evidence: `forwardViaMistralACP` waits for `startedStream` or caller cancellation at `P4:987`.
- Evidence: It returns the synthetic HTTP response only after that wait. The shared SSE reader starts later.
- Evidence: Required tools withhold text and reasoning at `P4:864`, until a tool call arrives or the turn fails.
- Evidence: Cold setup uses caller cancellation, without a separate setup deadline, at `P3:2027`.
- Evidence: `session/new` and configuration calls use that context at `U:backend/internal/service/mistral_acp_runtime.go:1333`.
- Evidence: Non-stream mode calls `produce` directly at `P4:969`.
- Effect: A silent runtime, setup stall, or tool search loop can outlast the configured stream idle interval.
- Existing limits: Installation, initialization, and physical HTTP headers have separate timers. They do not bound every ACP setup or turn stage.
- Repair target: Define an ACP setup and first-output deadline. Apply the intended timeout contract to non-stream turns too.
- Decisive check: Use a fake agent that accepts setup or prompt RPCs but emits no output. Check the deadline and cleanup path.

#### A4. Raw Chat continues to read after a terminal signal

- Classification: Confirmed shared code behavior. Resource retention is a suspect.
- Evidence: The raw Chat loop reads until EOF or idle failure at `U:backend/internal/service/openai_gateway_chat_completions_raw.go:419`.
- Evidence: After a terminal signal, idle failure becomes success at line 445.
- Evidence: The Mistral normalizer passes `[DONE]` without marking its reader terminal at `P4:2120`.
- Effect: An upstream socket that stays open after `[DONE]` can retain request and connection resources until the idle timer ends.
- Boundary: ACP egress stops on `[DONE]`. The shared Responses scanner also stops on `[DONE]`.
- Decisive check: Send a complete direct-HTTP Chat stream and keep its socket open. Measure handler completion and connection release.

#### A5. An ACP `cancelled` stop reason can map to normal `stop`

- Classification: Confirmed mapping behavior. Runtime occurrence is unverified.
- Evidence: The runtime accepts the final `stopReason` and returns nil at `P3:1863`.
- Evidence: The finish mapper handles tool calls, token limits, and refusal. All other reasons become `stop` at `P4:767`.
- Trigger: Vibe returns `cancelled` while the caller context remains active and no other error exists.
- Effect: The adapter can send a successful finish and `[DONE]` for a runtime cancellation.
- Boundary: Caller context cancellation has separate error paths. This finding does not classify all cancellations as successful.
- Decisive check: Return a final ACP reply with `stopReason: cancelled`, while the caller context remains active.

#### A6. Worker pressure can connect separate failures without persistent session corruption

- Classification: Suspect. Recovery guards exist.
- Evidence: One to four workers serve the runtime. A full pool can return busy after 15 seconds.
- Evidence: Cleanup can retain a worker for 10 seconds. Parked tool sessions can expire after 30 seconds.
- Evidence: New work can evict a parked session at `U:backend/internal/service/mistral_acp_runtime.go:1200`.
- Effect: Slow tools, repeated cancellation, or runtime failures can cause cold restarts and capacity errors on later requests.
- Boundary: This is a capacity and recovery mechanism. The code does not prove that a failed turn contaminates later model state.
- Decisive check: Run cancellation, slow-tool, cleanup-timeout, and immediate-successor cases at a pool capacity of one.

### ACP cleanup and reuse protections

The worker states are starting, idle, active, parked, cleaning, and retiring. See `P3:790`.

Each request owns a separate `acpStep`. Resume requires matching account/configuration, history prefix, and tool IDs, names, and arguments. See `P3:1387` and `P3:1780`.

The code claims `session/cancel` once per unfinished prompt. Cleanup waits for the prompt result, then calls `session/close` and `_session/delete`. See `P3:2207` and `P3:2285`.

Cleanup failure or a closed worker causes retirement. Otherwise, the cleaned worker returns to idle. See `P3:2166`.

The Unix launcher uses a process group. The Windows launcher uses a kill-on-close Job Object. See `P2:1170` and `P2:1283`.

The manager closes admission and stops runtime work during service shutdown. See `P4:2499` and `U:backend/internal/service/mistral_acp_runtime.go:1577`.

No definite lock cycle, persistent-session contamination, or cross-request step reuse defect emerged from static inspection. Runtime stress evidence is still required for those claims.

### B. Tool calling and reasoning catalog

#### B1. ACP substitutes Vibe code-mode and MCP for native function forwarding

- Classification: Confirmed architecture and compatibility limit.
- Evidence: Egress keeps only `run_typescript` and `search_tool_functions` when caller tools exist. See `P3:116`.
- Evidence: The system catalog includes each caller tool name, description, and schema. It instructs the model to use `run_typescript`. See `P3:504`.
- Evidence: The catalog tells the model not to call `search_tool_functions`. Parallel calls use `Promise.all`. See `P3:521`.
- Evidence: The local MCP endpoint accepts complete tool arguments, creates stable IDs, freezes a batch, and waits for caller results. See `P3:642`.
- Evidence: ACP output emits complete `id`, `type`, function name, arguments, and streaming `index`. See `P4:724`.
- Effect: The model must correctly use the Vibe code-mode protocol before the caller can receive an external function call.
- Model risk: An endpoint that supports ordinary function tools can still fail this added protocol. A custom model name supplies no proof of code-mode support.
- Decisive check: Compare the same tools through `vibe_acp` and direct HTTP with the actual configured model and runtime.

ACP permission callbacks permit code-mode tools and the session's declared MCP tools. Other callbacks return an unavailable-capability error. Disallowed permission requests return `cancelled`. See `U:backend/internal/service/mistral_acp_runtime.go:1684` and `P3:2428`.

These callbacks can explain rejected runtime actions. No captured callback proves that they caused the user's failures.

#### B2. Custom models still receive Mistral-specific request rules

- Classification: Confirmed translation behavior. Model incompatibility is a suspect.
- Evidence: Model normalization removes `mistral/` and converts names to lowercase at `P4:1332`.
- Evidence: HTTP history converts scalar reasoning into Mistral thinking content arrays at `P4:1515`.
- Evidence: HTTP output converts thinking arrays back into `reasoning_content` at `P4:2202`.
- Evidence: The adapter deletes top-level `reasoning` and `chat_template_kwargs` at `P4:1221` and `P4:1835`.
- Evidence: ACP reads `reasoning_effort`, maps supported levels, and sets the Vibe thinking mode at `P4:386`.
- Evidence: Unknown model metadata defaults to a 262144-token context and image/reasoning support. See `P3:42`.
- Evidence: Cold ACP history excludes thinking blocks. Standalone assistant reasoning fields do not enter the cold prompt. See `P4:568`.
- Effect: An OpenAI-compatible custom endpoint can receive a request shape that differs from its native model contract.
- Decisive check: Capture redacted post-conversion requests for the actual account mode. Compare them with the provider's accepted reasoning format and model metadata.

No explicit `deepseek-v4-1-flash-1017` or `zai-glm-*` translation branch exists in the plugin patches. The DeepSeek model appears in tests that exclude it from Mistral model and pricing matches. See `plugins/sub2api-mistral-provider/tests/test_mistral_service_test.go:451`, `:473`, and `:553`.

The shared GLM reasoning helper matches `glm-`. It does not match `zai-glm-`. See `U:backend/internal/service/gateway_request.go:1931`.

This mismatch does not prove a reasoning failure. Metadata and the actual endpoint can change the effective behavior.

#### B3. Some request features disappear or fail at the adapter boundary

- Classification: Compatibility limits.
- Legacy `functions` and `function_call` are deleted in HTTP mode. ACP does not convert them into caller tools. See `P4:1224`.
- HTTP preserves a Boolean function `strict` field. ACP's `acpToolDef` has no strict field. See `P4:1634` and `P3:363`.
- ACP explicitly projects model, prompt, tools, temperature, top-p, token limit, parallel calls, and reasoning effort. Fields such as `stop` have no ACP turn field.
- ACP rejects structured `response_format`, logprobs, positive top-logprobs, and `n > 1`. See `P4:359`.
- HTTP prefers a positive `max_completion_tokens`, then writes `max_tokens`. ACP uses the same token-limit helper. See `P4:1336` and `P4:1841`.
- `tool_choice=none` removes the ACP caller tool surface. Forced choice filters the catalog to that tool. Duplicate tool names fail. See `P4:382` and `P4:405`.
- `parallel_tool_calls=false` limits an ACP batch to one call. See `P3:515` and `P3:717`.

These limits need caller-visible documentation or explicit rejection where silent loss changes the caller's result.

#### B4. Resumed ACP work treats required tool choice as already satisfied

- Classification: Confirmed branch. Per-request contract defect candidate.
- Evidence: The `resumed` event sets `toolSeen=true` at `P4:858`.
- Effect: A new HTTP request with `tool_choice=required` can return only text after it resumes a prior tool batch.
- Reason in code: The previous step already satisfied the tool choice.
- Decision needed: Define whether each HTTP request must satisfy required tool choice independently. The current code uses the session continuation interpretation.
- Decisive check: Resume with tool results and `tool_choice=required`. Assert whether the new response must contain a new tool call.

#### B5. Tool ID and delta behavior has protections, but coverage is incomplete

HTTP history maps tool IDs to unique nine-character base62 values. A valid unused ID remains unchanged. The map resolves collisions. See `P4:1668`.

Missing or duplicate historical IDs receive synthetic IDs. Missing results receive `Tool call cancelled by user.` Orphan and duplicate tool-result messages are skipped. See `P4:1708`, `P4:1763`, and `P4:1798`.

The response normalizer reverses IDs that occur in the request's map. New response IDs pass through. See `P4:2187`.

The normalizer does not synthesize missing initial tool identity fields or validate complete argument JSON. Subsequent argument-only deltas can correctly omit `id` and `type`.

The shared Responses converter tracks calls and can resolve missing indices. It also avoids appending the first arguments fragment twice. See `U:backend/internal/pkg/apicompat/chatcompletions_responses_bridge.go:1739` and `:1847`.

Ordinary Responses and the WebSocket bridge validate complete argument JSON. Raw Chat forwards arguments without the same validation. See `U:backend/internal/service/openai_gateway_responses_chat_fallback.go:299` and `P4:2366`.

No definite code path proved unconditional multi-tool merging, dropped final argument fragments, or premature `[DONE]` after ACP tool emission. Fragmented and mixed text/tool streams remain important test gaps.

### C. Error logging and diagnostic catalog

#### C1. Worker reader failures lose the specific cause

- Classification: Confirmed diagnostic defect.
- Evidence: The stdout scanner has a 16 MiB limit at `P3:1542`. The initial 64 KiB buffer is not its maximum.
- Evidence: The loop does not inspect `scanner.Err()` after it stops. Invalid JSON and invalid RPC IDs also exit through the same stopped error. See `P3:1540`.
- Evidence: Process wait errors are discarded at `P3:1269`.
- Effect: EOF, oversized stdout frames, malformed messages, and process failures can become `vibe-acp worker stopped`.
- Repair target: Preserve a typed close cause and safe process exit details at the worker boundary.
- Decisive check: Inject each reader failure and a nonzero child exit. Require distinct safe diagnostic causes.

#### C2. RPC and safe-error conversion remove useful details

- Classification: Confirmed diagnostic defect.
- Evidence: `acpRPCError.Error()` reports the RPC code without Message or Data at `P3:897`.
- Evidence: Pre-output error handling still inspects some RPC fields at `P4:1003`. Thus some classification survives before stream commitment.
- Evidence: `mistralSafeTurnError` preserves selected sentinels, then creates a new error from redacted text. See `P4:1069`.
- Evidence: Context error handling returns a bare context sentinel. Joined drain or transport causes can disappear.
- Evidence: Egress also creates new text errors at `P3:249` and `P3:318`.
- Evidence: After measured usage, failover becomes `Mistral request failed after measured usage` at `P4:1111`.
- Effect: Later `errors.Is` and `errors.As` calls can lose the original classification. Logs can lose the provider's explanation.
- Repair target: Retain the internal cause chain. Use separate redacted messages for client output and logs.

#### C3. A generic pipe error can reach the stream before the detailed turn failure

- Classification: Confirmed ordering mechanism. Actual occurrence is a suspect.
- Evidence: Output cancellation installs an asynchronous pipe close at `P4:843`.
- Evidence: Internal cancellation selects `Mistral ACP stream interrupted`, unless the caller context already failed.
- Evidence: The turn handler later closes the same pipe with its safe detailed error at `P4:923`.
- Effect: The first pipe close can determine the reader's error. Later detail cannot replace that first cause.
- Decisive check: Trigger a buffer failure or transport failure while output blocks. Compare the turn log cause with the caller-visible error.

The plugin contains no general `interrupt` error category. It contains the `Mistral ACP stream interrupted` sentinel at `P4:69`. OMP's `interrupt` label needs a separate client-side mapping.

#### C4. Non-200 egress body-read failures lose their read cause

- Classification: Confirmed diagnostic gap.
- Evidence: The non-200 body read ignores its error at `P3:257`.
- Effect: The observed HTTP status remains available, but incomplete error text can hide a body transport failure.
- Repair target: Preserve the HTTP status and the body-read cause together. Keep all text redacted.

#### C5. Complete inventory of plugin-added log sites

| Site | Recorded data | Assessment |
| --- | --- | --- |
| `P1:681`, `P1:704` | Rate-limit or cooldown persistence failure, account ID, error | Useful state-write failures. They do not identify a model stream interrupt. |
| `P2:73` through `P2:95` | Runtime log helper, version, OS, architecture, source, broad setup reason | Actual calls report installation start and completion. See `U:backend/internal/service/mistral_acp_install.go:528` and `:593`. |
| `P3:248` | Egress transport failure, account ID, redacted text | Does not preserve the original error type. |
| `P3:261` | Egress rejection, account ID, status, upstream request ID, safe text | Useful provider boundary evidence. Can also appear in a later turn failure. |
| `P3:1154` | Worker spawned | No worker/account/request identifier. |
| `P3:1285` | Worker exited unexpectedly | No exit code, retained stderr, account ID, or request ID. |
| `P3:1365` | Worker retired | No retirement cause or stable worker identifier. |
| `P4:276` | Runtime close failure | Includes error, lacks active worker count. |
| `P4:923` | ACP turn failure, account, model, upstream request ID, stop reason, attempt count, duration | Also warns for normal context cancellation. The safe error can lack the original cause. |
| `P4:931` | ACP turn completion and finish reason | Useful paired terminal record. Debug level can hide it. |
| `P4:1920` | Selected lane and account ID | Debug level. It is essential to distinguish ACP from direct HTTP. |
| `P4:1966` | 402 fallback, account ID, upstream request ID | Identifies the wallet switch. |
| `P5:804` | Channel monitor account-load failure | Quota monitor failure, separate from an inference request. |
| `P5:1199` | Background Mistral account-list failure | Background quota worker failure. |
| `P5:1298` | Background quota probe failure, account ID, redacted text | Can repeat independently of an inference request. |

Worker stderr retains only the last 4096 bytes. Startup errors can use that buffer. The generic unexpected-exit log does not. See `P3:1269` and `U:backend/internal/service/mistral_acp_runtime.go:166`.

An egress failure can produce an egress warning, a turn warning, and a shared gateway read or truncation warning. Those records can describe one failed request. Counts must use request and attempt correlation.

`P4:1136` avoids one duplicate Ops event for a final HTTP error already handled by the shared error path. That guard does not remove the separate warning sites above.

### Test inventory and gaps

No build, Go test, Vitest suite, or runtime model call ran during this audit. The following describes source coverage only.

All test paths in this section start at `plugins/sub2api-mistral-provider/tests/`.

| Suite | Top-level declarations | Existing coverage |
| --- | ---: | --- |
| `test_mistral_acp_runtime_test.go` | 23 `Test*` functions, including the fake-agent entry | Pool lifecycle, egress failures, batch/resume, thought shapes, installation, GLIBC, replacement, cancellation, and shutdown. |
| `test_mistral_service_test.go` | 12 `Test*` functions | Payload normalization, wallet policy, model metadata/pricing, bridge behavior, quotas, backoff, and partial usage. |
| `test_mistral_handler_test.go` | 2 `Test*` functions | Model list/retrieve and runtime admin endpoints. |
| `test_account_repo_mistral_quota_test.go` | 5 `Test*` functions | Scheduler projection, locked merges, snapshot persistence, identity changes, proxy invalidation, and cleanup SQL. |
| `test_mistral_account_ui.test.ts` | 20 `it` cases | Account modes, install gate, polling, stale replies, tooltip, quotas, monitor forms, labels, and errors. |

The fake agent re-enters the Go test program through a shell wrapper. Windows skips that fixture. See `test_mistral_acp_runtime_test.go:45`.

The fake agent does not execute the real Vibe code-mode engine. Its MCP path calls the local MCP endpoint directly. See `test_mistral_acp_runtime_test.go:289`.

| Area | Existing source evidence | Missing decisive coverage |
| --- | --- | --- |
| ACP EOF, cancellation, and usage | `test_mistral_acp_runtime_test.go:417` | Large stdout frame cause, malformed RPC cause, nonzero child exit detail, and late-cancel cause precedence. |
| ACP batch and resume | `test_mistral_acp_runtime_test.go:568` | Slow tools beyond parked TTL, eviction, repeated cancel followed by successful turns, and concurrent pool pressure. |
| Thought content shapes | `test_mistral_acp_runtime_test.go:619` | Real custom-model reasoning replay through cold and resumed ACP turns. |
| RPC cancellation | `test_mistral_acp_runtime_test.go:1617` | Full client disconnect through gateway, pipe close, egress drain, cleanup, and immediate successor request. |
| Runtime lazy start and shutdown | `test_mistral_acp_runtime_test.go:1655` | Native Windows runtime lifecycle and real process failure under active load. |
| HTTP tools and normalization | `test_mistral_service_test.go:177` | Interleaved multi-tool argument fragments, split JSON escapes, missing initial identity, and text/tool mixtures. |
| WebSocket bridge truncation | `test_mistral_service_test.go:656` | Equivalent ordinary HTTP Responses cases for missing finish, missing `[DONE]`, and top-level JSON errors. |
| Required/none/forced tools | ACP and service fixtures cover selected cases | Complete choice matrix across cold/resumed turns and direct HTTP. Include the new-request `required` contract. |
| Model compatibility | `test_mistral_service_test.go:444` | Real Vibe 3.2.0 with `deepseek-v4-1-flash-1017`, `zai-glm-*`, and configured Mistral models. |
| ACP pre-output timeout | Setup and cancellation fixtures exist | Silent `session/new`, silent configuration reply, silent prompt, and withheld required-tool output. |

The common Python build suite has four tests. The installer suite declares 15 `Test*` functions, including `TestMain`. These counts are declarations, not executed case counts.

`tests/support.py:1` through line 73 stages flat suites. `scripts/build.py:87` applies patches. Its prepare flow starts at line 213. Use the build entry point for later executable validation.

### Related specs and proposed repair order

| Spec | Relevant contract |
| --- | --- |
| `.trellis/spec/plugins/mistral-provider.md:1` | Isolate Mistral protocols, pricing, runtime shutdown, and plugin test ownership. |
| `.trellis/spec/plugins/persistence-and-runtime.md:1` | Preserve error types, non-200 evidence, SSE terminal boundaries, and shutdown admission rules. |
| `.trellis/spec/plugins/delivery-and-patches.md:1` | Inspect applied patches. Run build and tests through `python3 scripts/build.py`. Keep flat test ownership. |
| `.trellis/spec/engineering/errors-and-logging.md:1` | Preserve causes and safe context. Give each handled failure one logging owner. |
| `.trellis/spec/guides/tool-use.md:1` | Inspect source after patch application. Use file tools for edits. The task dispatch requires temporary source isolation and cleanup. |

First, match each observed client failure to the deployed version, endpoint, account mode, and upstream request ID. This decides which stream reader and tool adapter actually ran.

Note on final task scope: `A1` and `A2` (shared upstream ordinary HTTP `/v1/responses` conversion) are recorded here as factual audit findings and excluded from this task's Mistral-plugin patch scope. Within this task, repairs focus on `vibe_acp` tool consistency, activity-driven keepalive and timeout bounds (`A3`), worker/pipe diagnostic causes (`C1`–`C4`), active-context `cancelled` stop handling (`A5`), resumed `tool_choice=required` (`B4`), and direct HTTP `[DONE]` settlement (`A4` in `mistral_http.go`).

The coordinator owns symptom correlation and the Gate 1 plan. This research assignment made no production, test, or specification changes.

## Caveats / Not Found

- This is static source evidence. No failure reproduced at runtime during this assignment.
- The audit used the workflow's default upstream `v0.2.32`. The active deployment version remains unverified.
- Ignored `v0.2.29` artifacts exist locally. Their filenames do not prove which code the active server runs.
- This code audit did not inspect local OMP logs, active account credentials, effective server configuration, or provider responses.
- The current research directory also contains a separate OMP log/session report. Its conclusions require coordinator synthesis with this report.
- No direct evidence proves that prior cancellation corrupts the next ACP session. The code contains explicit cleanup and resume-match guards.
- No default 64 KiB ACP scanner limit exists. The code sets 16 MiB. The shared gateway default is 500 MiB.
- No plugin-wide model-name route forces DeepSeek or GLM traffic into ACP. Account platform and mode control the path.
- No definite unconditional multi-tool merge, dropped final argument fragment, or early ACP `[DONE]` defect emerged from this review.
- The audit did not inspect the implementation inside the downloaded Vibe 3.2.0 binary. Fake-agent tests do not establish that runtime's tool behavior.
- Temporary upstream source has left `/tmp`. Patch files and this report retain the evidence needed for the next stage.
