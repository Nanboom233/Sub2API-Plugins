# v5 Plan Amendments (Authoritative, User-Approved 2026-12-11)

- **Status**: The user approved all 12 amendments on 2026-12-11.
- **Precedence**: This file overrides any conflicting text in `v5-plan-part1-architecture.md`, `v5-plan-part2-hooks-budgets.md`, `prd.md`, `design.md`, and `implement.md`.
- **Source**: Main-session self-review against a pristine `Wei-Shaw/sub2api v0.2.27` checkout (`4f41f253`) and the live LiteLLM price file. The GPT review did not run (the Codex worker updated itself and exited).

## A1. Pricing: use live LiteLLM `mistral/` keys first

- **Fact**: The live LiteLLM file has 83 entries with `litellm_provider = "mistral"`. All 83 keys use the `mistral/` prefix. Zero keys are bare names (checked 2026-12-10).
- **Fact**: `PricingService.buildModelLookupCandidates` (`pricing_service.go:1377`) tries the raw name, the name without `models/`, and the last path segment. It never adds `mistral/`. Thus `PricingService.GetModelPricing("mistral-large-latest")` always returns `nil`.
- **Wrong claim in the old plan**: "Live PricingService covers Mistral, so a small fallback map is enough." The static map was the only price source.
- **Required design**:
  1. `billing_service.go`: add ONE Mistral hook line inside `getFallbackPricing` (`+3/-0` max, keep `d >= 4` from `gemini-decisions` at `L1152-1157`): `if p := s.mistralFallbackPricing(modelLower); p != nil { return p }`. Do not edit `initFallbackPricing`. Do not edit `isDeepSeekModel`.
  2. `mistral.go`: `mistralFallbackPricing(model)` returns `nil` unless `isMistralModel(model)`. It first calls `s.pricingService.GetModelPricing("mistral/" + model)` and converts input, output, and cache-read token prices to `*ModelPricing`. If that returns `nil`, it uses a compact static family map (about 10 rows).
  3. Third-party models on Mistral accounts (`deepseek-*`, `zai-glm-*`) keep upstream billing behavior. Operators set channel pricing for them. Do not claim these names in global billing or detection.
- **Edit `pricing_service.go`**: no (`0` edits).

## A2. Keep 6 responsibility-scoped patches

The user previously required a split by responsibility because single patches were too large. Do NOT merge install and session runtime.

| Patch | Contents | Target |
| --- | --- | ---: |
| `0001-platform-catalog.patch` | Platform registration, `mistral.go`, 6 upstream Go enumeration fixtures | ~520 L |
| `0002-runtime-install.patch` | `mistral_acp_install.go` (pinned 3.2.0 + slim Alpine GLIBC), `mistral_acp_proc_{unix,windows}.go` | ~700 L |
| `0003-runtime-session.patch` | `mistral_acp_runtime.go`, `mistral_acp_egress.go`, `mistral_acp_mcp.go` | ~2,000 L |
| `0004-gateway-forwarding.patch` | Gateway hooks, `mistral_http.go`, `mistral_acp.go` | ~1,440 L |
| `0005-quota-account-policy.patch` | Repo/service quota hooks, `account_repo_mistral_quota.go`, `mistral_usage.go` | ~680 L |
| `0006-admin-ui.patch` | Frontend hooks, `MistralQuotaCell.vue`, `MistralAccountFields.vue`, `mistralAccount.ts`, 5 upstream Vitest fixtures | ~620 L |
| **Total** | | **~5,960 L** |

- Keep existing file names. Keep the test file name `tests/test_mistral_acp_runtime_test.go` (no rename).

## A3. AC1 wording and the CJK comment gate

- AC1 now reads: upstream non-Mistral tests pass; the only allowed upstream test edits are platform list and platform count updates in the 11 enumeration fixtures.
- The CJK gate must also detect trailing comments (`code // text`, `code /* text */`, `<!-- text -->` after code).
- Exemption: a `+` line in an upstream file whose CJK comment text also appears in a `-` line of the same hunk (an edited upstream line that keeps the upstream comment). Example: `0006:702` `toBe(42) // 14 平台 × 3 窗口`. Update the number in the upstream comment when the count changes; do not translate upstream comments.

## A4. Thinking and reasoning effort: read synced model metadata, no name guessing

- Delete `mistralSupportsThinking` family lists, including the `-24*`/`-25*` date-suffix rule.
- Use upstream `account.GetUpstreamModelMetadata(model)` (`upstream_models.go`). It provides `Reasoning *bool`, `SupportedReasoningLevels []string`, `InputModalities []string`, and `ContextWindow int64` from models.dev (kept `case "api.mistral.ai": providerID = "mistral"`).
- Rules:
  1. `Reasoning != nil && !*Reasoning`: remove `reasoning_effort` and strip thinking chunks.
  2. `len(SupportedReasoningLevels) > 0`: map the requested effort to a supported level (exact match first, then the nearest level in order `none < minimal < low < medium < high < xhigh`).
  3. No metadata for the model: send the request unchanged (user accepted the risk of an upstream rejection).
- `/v1/models/{id}` ACP card: `max_context_length` from `ContextWindow` (default `262144`), `vision` from `InputModalities` contains `image` (default `true`), `reasoning` from `Reasoning` (default `true`).
- Call `GetUpstreamModelMetadata` at most once per request (it decodes the full snapshot).

## A5. Quota cell visibility: do not edit `AccountUsageCell.vue` L879

- `MistralQuotaCell` mounts before `<div v-else>`, so Mistral accounts never render `CNProviderQuotaCell`.
- Leave `showUsageWindows` (L879) untouched. `AccountUsageCell.vue` gets only the mount line and the import line (pure additions).
- `credentialsBuilder.ts`: keep `+4` mode labels in `providerModeLabel` and a `+3` Mistral branch in exported `cnQuotaCellVisible` that calls the existing private `officialAccountAPISupported(account, mode)`.
- `MistralQuotaCell.vue` calls `cnQuotaCellVisible(account)`. When it is `false`, render the upstream `-` placeholder (same as upstream CN providers without an endpoint) and do not probe.

## A6. One model-ID helper and one Go prefix list

- Keep only `DefaultMistralModelIDs()`. Delete `MistralChatModels`, `MistralChatModelsForIDs`, and `MistralAvailableModels` as separate exports.
- `gateway_handler.go`: add `case service.PlatformMistral: return service.DefaultMistralModelIDs()` in `defaultModelIDsForPlatform`; in `Models`, use the TypeSafe pattern `writeModelsList(c, platform, defaultModelIDsForPlatform(platform))`; keep the Mistral term in the `compositeAvailableModels` condition. Do not add a Mistral branch in `writeModelsList`.
- `account_handler.go`: use `DefaultMistralModelIDs()` through the smallest hook.
- Go uses ONE Mistral name-prefix list in `isMistralModel`, shared by `composite_platform.go` and `mistralFallbackPricing`.

## A7. Smaller upstream hooks

1. `openai_gateway_service.go`: add ONE struct field (for example `mistral *mistralRuntimeState`) instead of 5, plus the 1-line `closeMistralRuntime()` call.
2. `openai_upstream_connection_reset.go`: insert only (`+4/-0` target). Put `type openAIUpstreamRetryKey struct{}` in `mistral.go`. Insert before the final `return`:
   `if retry, ok := req.Context().Value(openAIUpstreamRetryKey{}).(*atomic.Bool); ok && retry != nil && OpenAICompactKeepaliveAdjustedWrittenSize(c) == outputSizeBefore { return retry.CompareAndSwap(false, true) }`.
   Write in the implementation report why the cap is necessary (one connection-reset retry per Mistral forward across wallet-fallback re-entry). If the implementer finds no real need, delete the hook and the key.
3. `openai_gateway_chat_completions.go`: `ForwardAsChatCompletions` only returns one call. Use a guarded Mistral branch that calls a helper in `mistral_acp.go`/`mistral_http.go`; do not change the upstream return list to named results. `Forward` and `ForwardAsAnthropic` may keep named results.

## A8. URL allowlist

- `config.go`: add exactly `"api.mistral.ai"`. Do not add `"*.mistral.ai"`.

## A9. ReverseProxy failure recording

- When the upstream stream ends early, `httputil.ReverseProxy` calls `panic(http.ErrAbortHandler)`. Code after `ServeHTTP` does not run.
- Record the step failure and wake the session inside `mistralEgressTapReader` at the moment it returns the error. Do not depend on code after `ServeHTTP` or on deferred handler code for this record.

## A10. `applyMistralExtra` location

- `<script setup>` cannot export functions. Put `applyMistralExtra` in a new `frontend/src/components/account/mistralAccount.ts`. `MistralAccountFields.vue` stays a component only.

## A11. Task document size

- The plan and audit files exceeded the 32 KiB `max_file_bytes` injection limit. They are split into files below 32 KiB (`v5-plan-part{1,2}-*.md`, `sub2api-breaking-changes-audit-part{1,2}.md`). The old Section 5 (task-doc cleanup) was removed because it is complete.

## A12. Whitelist list side effect

- Appending Mistral IDs to upstream `mistralModels` in `useModelWhitelist.ts` also adds them to `allModels` (the whitelist dropdown for every platform). This is an accepted additive UI change. Keep all 10 upstream entries, including `'codestral-mamba'`. Do not add `zai-glm-*` or `deepseek-*` IDs.
