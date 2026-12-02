# v0.2.27 functional conflict audit for the four active plugins

## 1. Method

Reviewed every commit in `v0.2.26..v0.2.27` for semantic, functional, duplicate-feature, and
shadowing conflicts against all four active plugins and the shared build/installer kit.

| Input | Value |
| --- | --- |
| Base tag | `v0.2.26` = `9494105c7e350937a61bd78b3f913a5a10867f58` |
| Target tag | `v0.2.27` = `4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5` |
| Commits in range | 86: 46 non-merge, 40 merge |
| Changed files | 179 |
| Plugin patch files | 10 (`codex-candy-eval` 7, `gemini-decisions` 1, `gemini-signature-rectifier` 1, `sub2api-quota-extension` 1) |
| File diffs in patches | 56 codex, 10 decisions, 10 rectifier, 32 quota |

Public, unauthenticated acquisition only: no `gh`, no GitHub credentials, no repository writes.
The tag trees were obtained from `codeload.github.com` tarballs after the full-history clone
exceeded the fetch deadline; commit enumeration and full SHAs came from the public compare API.
The checked target tree is the pristine `v0.2.27` tag content.

Read in full: all five backend specs (`runtime-installation.md`, `native-inspection.md`,
`gemini-decisions.md`, `gemini-signature-rectifier.md`, `api-key-quota.md`,
`minimal-linux-delivery.md`), and every hunk of every plugin patch. Checked every commit's
subject and the complete base-to-target delta, plus per-commit file lists for all commits that
touch a plugin dependency.

Verification levels:

- **Exact**: `git apply --check` of every plugin patch (and every per-file split) against the
  pristine v0.2.27 tree; source reads, `grep -n`, and `diff -u` at the cited lines.
- **Static**: symbol and control-flow analysis for semantic conflicts.
- **Not completed**: a full `go build`; module downloads did not finish. The two rejected hunks
  and the proposed decisions fix were applied to a temporary tree and `gofmt`-checked, but not
  compiled. Compile-level drift is therefore covered by apply checks and signature inspection,
  not by a green build.

Evidence notation:

- `U` = pristine v0.2.27 file:line.
- `P` = line in the named plugin patch.
- `C1`, `A1`, `A2` are the findings in Section 3.

### Result

- **2 patch-application conflicts**: one in `gemini-decisions`, one in `sub2api-quota-extension`.
- **1 real semantic/security conflict**: `gemini-decisions` bypasses the new v0.2.27 deferred
  account-moderation gate.
- **0 duplicate features**: v0.2.27 adds no native quota probe/script, Gemini Decisions route,
  native signature rectifier, Codex evaluation route, or `apikey_quota_*` owner.
- `codex-candy-eval` and `gemini-signature-rectifier` apply cleanly and need no semantic change.
- Build/installer needs no code change; the VERSION file now matches the tag.

## 2. Per-plugin semantic conflict summary

| Plugin | Apply result on pristine v0.2.27 | Semantic result |
| --- | --- | --- |
| `codex-candy-eval` | 7/7 patches apply; 56/56 file diffs apply | No conflict. All reused senders, model discovery, transport, and account metadata paths are unchanged or additive. |
| `gemini-decisions` | 9/10 file diffs apply; `content_moderation_input.go` fails (**A1**) | One conflict: the bridge and native handlers never adopt the new post-selection moderation gate (**C1**). Pricing, billing restrictions, route registration, prompt snapshot, and failover helpers are intact. |
| `gemini-signature-rectifier` | 10/10 file diffs apply | No conflict. The only upstream edit in `gemini_messages_compat_service.go` is `cleanToolSchema`; rectifier hunks are in `ForwardNative` and the cleaner. The settings handler edit is in an unrelated function. |
| `sub2api-quota-extension` | 31/32 file diffs apply; `CreateAccountModal.vue` fails (**A2**) | No functional conflict. Scheduler projection, dedup writes, account write paths, usage refresh keys, and display components are compatible. The new native account threshold UI is not a duplicate. |
| Build / installer | n/a | No conflict. `VERSION` is now `0.2.27`; our builder injects the selected tag into server and installer. No health/setup/format/dependency break. |

## 3. Detailed conflict table

### A1 — `gemini-decisions` patch does not apply: content-moderation input

| Field | Value |
| --- | --- |
| Commit | `24b70236d5354172444194487d91e8ef61ab25cf` (with refactor origin in `bf88f07f4645a7f955a90105ebbd360ce8c1fe32`) |
| Plugin / area | `gemini-decisions`, moderation text extraction |
| Verdict | **Apply conflict, context only.** No semantic loss once rebased. |
| Evidence | `U backend/internal/service/content_moderation_input.go:31` keeps `extractContentModerationInput` as a wrapper; `:36` adds `extractContentModerationInputFast`; `:46` adds `extractContentModerationInputCore`; the protocol switch is at `:57`. `P plugins/gemini-decisions/patches/gemini-decisions.patch:1032` inserts `case "gemini_decisions"` with context from the old wrapper. `git apply --check` reports `patch failed: backend/internal/service/content_moderation_input.go:35`; the import hunk still applies. |
| Minimal fix | Keep the import hunk. Rebase the case hunk into `extractContentModerationInputCore`, immediately after the `imagesPtr` setup and before `case ContentModerationProtocolAnthropicMessages`:
```go
 	switch protocol {
+	case "gemini_decisions":
+		var root map[string]any
+		if json.Unmarshal(body, &root) == nil {
+			parts = geminidecisions.ExtractText(root)
+		}
 	case ContentModerationProtocolAnthropicMessages:
```
`extractContentModerationInputFast` also calls `Core`, so keyword and semantic extraction both get the protocol. |
| Test | Extend the plugin's protocol/prompt-audit suite: `ExtractContentModerationInput("gemini_decisions", body)` returns question `instructions` and `criteria` text; `extractContentModerationInputFast` retains `<system-reminder>` text in the keyword part while the semantic part filters it. |

### A2 — `sub2api-quota-extension` patch does not apply: create-modal reset

| Field | Value |
| --- | --- |
| Commit | `f34df0e313b1a5e3ae8a929aaeca237c9062ee21`, follow-up `0dba88681bd983a64913e2452545743194d28f34` |
| Plugin / area | `sub2api-quota-extension`, `CreateAccountModal.vue` `resetForm()` |
| Verdict | **Apply conflict, context only.** |
| Evidence | `U frontend/src/components/account/CreateAccountModal.vue:5726` starts `resetForm`; `:5749` is `upstreamRequestIdHeader.value = ''`; `:5752-5753` add `createSchedulingThresholdOverrideEnabled/Value` between `upstreamGroupSyncEnabled` and `editQuotaLimit`. `P plugins/sub2api-quota-extension/patches/quota-extension.patch:2262` expects the old three-line tail; `:2266` adds `quotaScript.value = ''`. `git apply --check` reports `patch failed: frontend/src/components/account/CreateAccountModal.vue:5703`. |
| Minimal fix | Rebase the hunk to include the two new upstream reset lines and keep the quota reset:
```diff
   apiKeyValue.value = ''
   upstreamRequestIdHeader.value = ''
+  quotaScript.value = ''
   upstreamBillingAutoProbeEnabled.value = true
   upstreamGroupSyncEnabled.value = false
+  createSchedulingThresholdOverrideEnabled.value = false
+  createSchedulingThresholdOverrideValue.value = 100
   editQuotaLimit.value = null
```
The other five hunks in this file apply; the template insertion point (`:3253` old) and the import block are unaffected. |
| Test | Reuse the existing create-modal quota-editor suite. Add an assertion that `resetForm()` clears a previously entered script while also resetting the new native threshold fields. |

### C1 — `gemini-decisions` bypasses the deferred account-moderation gate (real conflict)

| Field | Value |
| --- | --- |
| Commit | `bf88f07f4645a7f955a90105ebbd360ce8c1fe32` (gate), `24b70236d5354172444194487d91e8ef61ab25cf` (fastpath follow-up) |
| Plugin / area | `gemini-decisions`: `POST /v1beta/decisions` and bridged `POST /v1/systemone` |
| Verdict | **Semantic shadowing / behavior conflict, security-relevant.** The patch applies, but the new upstream contract is not adopted. |
| Evidence — upstream contract | `U backend/internal/handler/security_audit_helper.go:82` calls `deferAccountModerationIfNeeded`; `:109-110` sets `request.AccountID` and `request.SkipLegacy = deferredLegacy`. `U backend/internal/handler/content_moderation_account_gate.go:49` defines the defers; `:129` defines `checkSelectedAccountModeration`; `:144` returns allow for an excluded account; `:208` defines `rejectSelectedAccountIfModerated`. Native handlers call it after selection: `U backend/internal/handler/gateway_systemone.go:164`, `gateway_handler.go:395` and `:734`, `gemini_v1beta_handler.go:640`, `gateway_handler_chat_completions.go:241`, `gateway_handler_responses.go:241`. |
| Evidence — deferral condition | `U backend/internal/service/content_moderation_accounts.go:141` `ShouldDeferForAccountExclusion` returns true only when `input.AccountID == 0`, risk control is enabled, the runtime snapshot has excluded accounts, moderation is enabled and not off, and the group/model are included. `P plugins/gemini-decisions/patches/gemini-decisions.patch:105` and `:159` call `checkSecurityAudit` before scheduling; `P:177` is `serveDecisions`; `P:245` selects; `P:306` sets the selected account. The patch contains **zero** occurrences of `rejectSelectedAccountIfModerated` (verified `grep -c` = 0). |
| Consequence | When a group has excluded accounts and risk control is enabled, `checkSecurityAudit` defers legacy moderation and returns an allow decision. `serveDecisions` then selects an account but never runs the post-selection check. Legacy content moderation is skipped for **all** decisions requests in that group, including requests routed to non-excluded accounts. Without excluded accounts, the old synchronous path still runs and behavior is unchanged. |
| Minimal fix | In `serveDecisions`, after `account = latest` and after the `IsGeminiDecisionsAccount` eligibility block, before `setOpsSelectedAccount`:
```go
writeAuditError := googleSecurityAuditError
if req.systemOne {
	writeAuditError = h.anthropicSecurityAuditError
}
if rejectSelectedAccountIfModerated(c, account.ID, accountRelease, writeAuditError) {
	return
}
```
`googleSecurityAuditError` is `func(*gin.Context, *securityaudit.Decision)` (`U backend/internal/handler/security_audit_errors.go:214`); `anthropicSecurityAuditError` matches (`:148`). The slot-release and error-envelope selection are handled by the shared gate. Add this to the plugin's new handler file, not a native file. |
| Test | New handler test with risk control enabled and one excluded account in the group: (a) selecting the excluded account proceeds without legacy moderation; (b) selecting a non-excluded account runs legacy moderation and can block; (c) native entry writes the Google envelope, bridge writes the Anthropic envelope; (d) the account slot is released exactly once on block. Existing tests without excluded accounts continue to exercise the synchronous path. |

### Other commits checked and cleared (summary; full ledger in Section 7)

| Commit | Area | Verdict and evidence |
| --- | --- | --- |
| `e141954afcdbc8279b3024891846cdf8ba8dd07d` | Gemini 4 pricing | No conflict. Rewrites only Argon/Carbon entries (`U backend/internal/service/billing_service.go:536`, `:546`); the exact `jev-latest` branch used by decisions remains at `:1163`; the plugin adds its own `gemini-decision-1` branch. |
| `b089e60895f028dc6d3ec1330c994f8a25f8e37f` | Vertex tool schema | No conflict with rectifier. All upstream hunks are inside `cleanToolSchema` from `U .../gemini_messages_compat_service.go:3909` onward; rectifier hunks are `P gemini-signature-rectifier.patch:101-193` in `ForwardNative` and `:221` in the cleaner. |
| `1e8f5f3c393580e8df2eac6f2b3d9f80549ee46f` | Web search test error | No conflict with rectifier. The upstream edit changes `TestWebSearchEmulation` only (`U backend/internal/handler/admin/setting_handler_runtime.go:547` hunk, `response.ErrorFrom` → `response.BadRequest`); rectifier edits `GetRectifierSettings`/`UpdateRectifierSettings` at `P:5-78`. |
| `c15bfc71cf1f26d7269f48fe024d1a623a4fb3a0`, `50eb7befece23a391fde2547bec24bd2a40e423e` | Scheduler cache | No quota conflict. `filterSchedulerExtra` is byte-identical between tags (`U .../scheduler_cache.go:1664`) and the quota hunk appends keys at `P quota-extension.patch:732` (`@@ -1589`). Dedup (`U:1235`, `:1353`) skips only identical full/meta payloads; quota state lives in `extra` and the full payload, so changed quota state still writes. The Grok `subscription_tier` injection (`U:1533-1574`) touches credentials only. `filterSchedulerCredentials` already carries `account_scheduling_threshold` (`U:1642`). |
| `e40a84edacbb10ad9eebe09ff40863aee29db33f`, `8a1ca956fd52e086e132345242957b9df3ef6fc8` | `apicompat`, Antigravity transformer | No codex-eval conflict. `ResponsesToAnthropicRequest` keeps its signature and only raises `max_tokens` above an enabled thinking budget. The eval Antigravity path builds its own `generateContent` payload (`P 0004-admin-channel.patch:740-800`) and does not call `antigravity.buildContents`, so the system-notice change is not on its path. |
| `56e27df2d7c7f48406da3f62e8ab9d4ccfbb72fd`, `79f84cb2aa64c2362226985250241acb56207dcd`, `385e07ca8568890aa5d27caa8558de62a8b8c59d` | Codex catalog | No codex-eval conflict. `FetchOpenAIModelsList` is unchanged (`U backend/internal/service/openai_models_list.go:19`), and eval consumes `catalog.Body` only. `mergeConfiguredCodexModelsManifest` gains `keepHiddenAutoModes` (`U backend/internal/service/openai_codex_models_service.go:1466-1471`); the default `false` keeps the previous filtering at `:1519`. |
| `ef3649aafe8b7caf293621f0dae366d3a82b34fc` | Usage displays | No quota conflict. Changes `user/KeysView.vue`, `user/UsageView.vue`, and dashboard i18n only; quota owns `admin/AccountsView.vue`, `AccountUsageCell.vue`, `UsageProgressBar.vue`, and `accountUsageRefresh.ts`, all unchanged. |
| `f34df0e313b1a5e3ae8a929aaeca237c9062ee21`, `0dba88681bd983a64913e2452545743194d28f34` | Account threshold UI | Not a duplicate. Adds a create-time `credentials.account_scheduling_threshold` override (`U CreateAccountModal.vue:4507`, `:6294`); quota writes `extra.quota_script` and remote `apikey_quota_*` keys. Different data source, owner, and scheduling path. Only the A2 hunk context conflicts. |
| `ec0e489ab770ea188ef221bd0abf6c8e0e3efb46`, `4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5` | Release/VERSION | No build conflict. `U backend/cmd/server/VERSION:1` is `0.2.27`; `main.go` is byte-identical between tags; our builder injects `-X main.Version=<tag>` for the server and `-X main.buildVersion=<tag>` for the installer. Upstream release-tools changes are upstream CI only. |
| `799aee99fd7a77585c0a3d82d391081904d55bde` | `golang.org/x/image v0.45.0` | No build conflict. No plugin imports the package; the one-line `go.mod` change and `go.sum` update leave all quota dependency hunks applicable. |

## 4. Per-plugin detail

### 4.1 `codex-candy-eval`

All seven patches apply on pristine v0.2.27; every changed upstream file applies cleanly.

- The sender relies on `AccountTestService`, `http_upstream.go`, and `HTTPUpstreamRequestError`.
  None of those files changed in the range. `P 0004-admin-channel.patch:156` wraps transport
  errors as before.
- `CodexEvalModels` uses `FetchOpenAIModelsList` (`P:202`); the function and its
  `OpenAIModelsResponse` contract are unchanged. The ETag and hidden-auto-mode work changes the
  manifest body only when a group opts in (`keepHiddenAutoModes=false` by default), so raw model
  suggestions are unchanged.
- `ResponsesToAnthropicRequest` is used for Anthropic conversion (`P:1109`); its signature is
  unchanged and the new `max_tokens` floor is a native fix, not a conflict.
- Antigravity models use the plugin's own Claude→Gemini converter; upstream's
  `request_transformer.go` change is not on that path.
- Inspection uses `UpdateCodexInspectionState` with `jsonb_set(credentials,'{model_mapping}')`
  and an `extra || payload` merge (`P 0005-inspection.patch:1329-1334`). The new
  `credentials.account_scheduling_threshold` key is therefore preserved, and quota keys in
  `extra` are preserved too.
- The integration patch edits `main.go`, `router.go`, `routes/admin.go`, `admin_account.go`,
  `embed_on.go`, sidebar, router, i18n, and `embedded-url.ts`. Only `routes/admin.go` changed
  upstream (one line under content moderation at `U backend/internal/server/routes/admin.go:174`);
  the eval route hunk is in `registerAccountRoutes`, so it applies and no path is shadowed.

### 4.2 `gemini-decisions`

- **A1** and **C1** above.
- Pricing: the fallback price entry and the exact bare-name branch are inserted by the patch and
  apply cleanly. Upstream pricing changes do not touch `jev-latest` or add `gemini-decision-1`.
- Billing restrictions: `gateway_forward.go` is unchanged in the range, so
  `checkChannelPricingRestriction` / `isUpstreamModelRestrictedByChannel` hooks are intact.
- Billing source selection and the four restricted-model sources are unchanged.
- `securityaudit/prompt_snapshot.go` is unchanged; the added `gemini_decisions` protocol case
  still compiles against the same switch. `prompt_types.go` only gained `Request.AccountID` and
  `Request.SkipLegacy` (`U backend/internal/securityaudit/prompt_types.go:71-72`), which the
  shared `runSecurityAudit` now populates.
- Route registration: `routes/gateway.go` and `endpoint.go` are unchanged; no upstream decisions
  route or System One Gemini dispatch exists to duplicate.
- Failover: `handleGeminiFailoverExhausted` (`U backend/internal/handler/gemini_v1beta_handler.go:884`),
  `handleFailoverExhausted`, and `handleFailoverExhaustedSimple` are unchanged. The new
  `Retry-After` work in `no_account_error.go` is inherited through
  `classifyNoAccountErrorFromGin` (`U:149`), so the plugin's no-account path gains the header
  automatically; exhaustion delegates to the native writers and is unchanged.
- `content_moderation_input.go`: after the A1 rebase, both the native protocol case and the new
  keyword fastpath see the decisions text.

### 4.3 `gemini-signature-rectifier`

All ten file diffs apply. The upstream file overlap is safe:

- `gemini_messages_compat_service.go`: the only upstream hunks start at `U:3909` and modify
  `cleanToolSchema`/`appendDroppedSchemaConstraints`. The rectifier edits `ForwardNative`
  (`P:101`, `:120`, `:156`, `:164`, `:172`, `:193`), the cleaner (`P:221`), and the setting
  service (`P:455`). No shared line or invariant.
- The new schema cleaner drops unsupported keywords and appends them to `description`. It runs
  on `tools[].functionDeclarations[].parameters`, not on `contents[].parts[]`, so
  `sanitizeGeminiNativeThoughtSignatures` and the HTTP 400 recovery matcher are unaffected.
- `setting_handler_runtime.go`: upstream changes `TestWebSearchEmulation`; rectifier changes the
  rectifier GET/PUT handlers. No overlap.
- `dto/settings.go`, `setting_features.go`, `settings_view.go`, `SettingsView.vue`, its API
  client, and both locale files are unchanged upstream.
- `CleanGeminiNativeThoughtSignatures`, `estimateGeminiCountTokens`, and
  `ensureGeminiFunctionCallThoughtSignatures` are unchanged.

### 4.4 `sub2api-quota-extension`

- **A2** above; every other hunk applies.
- Account write paths: `account_repo.go`, `account_service.go`, `admin_account.go`,
  `account_test_service.go`, `upstream_billing_probe.go`, `wire.go`, and `wire_gen.go` are
  unchanged upstream. The quota `extra = ... || $n` merge and conditional SQL are not bypassed by
  any new write path.
- Scheduler: `filterSchedulerExtra` is byte-identical; the new dedup writer compares the full and
  metadata payloads, so `apikey_quota_*` changes still propagate. The quota patch's
  `keys = append(keys, service.APIKeyQuotaSchedulingExtraKeys...)` remains the only projection
  change.
- Account threshold: the backend function `EvaluateAccountSchedulingThreshold` and
  `account_scheduling_threshold_eval.go` are unchanged. The v0.2.27 UI exposes the existing
  override on create for whitelisted platforms; the quota fallback for `apikey_quota_*` still
  runs only when native window candidates yield no winner. No double pause, no duplicate owner.
- Dependencies: `go.mod` changes only `x/image`; the quota patch adds Goja and
  `regexp2 v2.8.1`. Both `go.mod` and `go.sum` hunks apply. The upstream tokenizer's
  `regexp2 v2.1.0` line is the line the patch replaces, so the final tree keeps one version.
- Frontend refresh/display: `accountUsageRefresh.ts`, `AccountUsageCell.vue`, and
  `UsageProgressBar.vue` are unchanged. `EditAccountModal.vue` upstream changes only the
  threshold-platform predicate (`U:5343-5347`) and its import; quota's editor, `syncFormFromAccount`,
  and submit hunks are elsewhere. `types/index.ts` and both locale files add keys in separate
  regions.
- A2 is the only needed change; no quota behavior change is implied by v0.2.27.

### 4.5 Build and installer

- `U backend/cmd/server/VERSION:1` = `0.2.27`. Our server build injects
  `-X main.Version=<tag-without-v>`; the installer injects `-X main.buildVersion=<tag-without-v>`.
  The installer's `-version` probe and parser are unchanged, so a v0.2.27 build now reports the
  matching version and no mismatch prompt is expected.
- `backend/cmd/server/main.go` is byte-identical between tags; `-version` output format,
  `/health`, and `/setup/status` are unchanged (no health/setup files in the 179-file delta).
- No `frontend/package.json`, `pnpm-lock.yaml`, Node, or Go directive change. The only Go
  dependency change is `x/image v0.45.0`, unused by the plugins.
- Upstream `.github/release-tools/*` and `.github/workflows/release.yml` changes enforce
  upstream's own tag/VERSION gate and do not affect `scripts/build.py` or our workflows.
- `deploy/*.yml` changes are Compose passthrough; the installer does not read them.

## 5. Duplicate-feature analysis

Grep on the pristine v0.2.27 tree found:

| Plugin feature | Native v0.2.27 implementation |
| --- | --- |
| `quota_script` / `queryQuota` / quota-script preview route | None |
| `apikey_quota_*` extra keys / API-key `GET /v1/usage` probe | None. `backend/ent/migrate/schema.go:85` has an unrelated DB column `apikey_quota_quota_used` for the native API-key quota table. |
| `gemini-decision-1` / `gemini_decisions` protocol / `/v1beta/decisions` route | None |
| `gemini_native_signature_enabled` / native signature rectifier | None |
| `/codex-eval`, codex evaluation state, inspection settings | None |
| System One → Gemini Decisions dispatch | None; `routes/gateway.go` is unchanged |

Adjacent but not duplicate:

- **Native account scheduling threshold** (`f34df0e31`): existing backend feature, now exposed
  for more platforms on create. It reads native usage-window utilization and an optional
  `credentials.account_scheduling_threshold`; the plugin reads remote probe results stored in
  `extra.apikey_quota_*` and only acts when native window candidates are absent. They can both
  pause an account, but on different sources and with different keys; no double-run.
- **Risk-control excluded accounts** (`bf88f07f4`): this is a moderation fast path/exemption, not
  a second moderation implementation. It changes the integration point that the decisions plugin
  must adopt (C1); it does not duplicate the plugin.
- **Codex manifest hidden auto modes** (`79f84cb2a`): opt-in group behavior; default preserves the
  old catalog and does not affect eval's raw suggestions.

## 6. Deep checks

### 6.1 Account write paths

- Quota `UpdateAPIKeyQuotaState` still owns its conditional SQL; `account_repo.go` is unchanged.
  No new create/edit/bulk/duplicate path exists in the delta that could drop `apikey_quota_*` or
  `codex_eval_inspection_*` keys.
- The create-modal threshold commit writes `credentials.account_scheduling_threshold` for
  whitelisted platforms. It does not replace `extra`; quota's `extra.quota_script` and codex
  inspection's `extra.codex_eval_inspection_*` keys are untouched.
- Codex `UpdateCodexInspectionState` merges only `model_mapping` into credentials and two
  inspection keys into extra; the new threshold credential is preserved. Its CAS compares the
  full credentials JSON, so a concurrent credential change correctly rejects the inspection write.
- Quota's locked merge and conditional update remain the only writers of quota scheduling keys.

### 6.2 Scheduler path

- `filterSchedulerExtra` is unchanged upstream; the quota key append is still the sole change.
- New dedup writer: `writeAccountIDs` marshals each account, reads old full/meta payloads, and
  writes only changed entries (`U:1235`, `:1353`). Since quota exhaustion, pause reason, and
  balance flags live in `extra` and the full payload, a quota-driven change is never skipped.
- Platform-revision writes happen only for chunks with writes; an unchanged snapshot does not
  advance the revision. This does not affect quota behavior.
- Grok tier projection adds `subscription_tier` to metadata credentials only (`U:1533-1574`);
  `filterSchedulerExtra` and quota keys are untouched.

### 6.3 Routing and billing

- `gateway_forward.go` is unchanged; the decisions bridge restriction hooks remain valid for all
  four billing sources.
- `billing_service.go`: Argon/Carbon prices and priority multipliers change, but the exact
  `jev-latest` branch remains (`U:1163`) and the decisions fallback entry is additive. Group,
  channel, and dynamic pricing precedence is unchanged.
- `content_moderation_input.go`: the only routing-relevant refactor. After A1, the decisions
  protocol is handled in `Core`, which both semantic and keyword callers use.
- Moderation gate: C1 is the only routing-level shadow. All other gateway entries gained the gate;
  decisions is the exception.
- `no_account_error.go` adds `Retry-After`; decisions inherits it via
  `classifyNoAccountErrorFromGin`. Exhaustion writers are unchanged.
- `securityaudit/prompt_types.go` adds `AccountID`/`SkipLegacy`; the shared `runSecurityAudit`
  populates them, so the plugin's prompt snapshot still records the decisions protocol and body.

### 6.4 Frontend refresh and display

- Quota's refresh key and caches depend on `accountUsageRefresh.ts`, `AccountUsageCell.vue`, and
  `UsageProgressBar.vue`; none changed upstream.
- Upstream's usage-display fix changes user `KeysView`/`UsageView` and dashboard i18n only.
- The create modal's new threshold block is above the account-mode section; the quota editor is
  inserted before the concurrency grid. Their only interaction is the A2 reset context.
- The edit modal's threshold predicate is widened; the quota editor and its connection snapshot
  are independent.
- `types/index.ts` and locale additions are in separate regions; both patch hunks apply.

### 6.5 Installer

- Version metadata is aligned: source VERSION `0.2.27`, server `main.Version` injected from the
  tag, installer `main.buildVersion` injected from the tag. No hardcoded v0.2.26 assumption in the
  builder.
- Health/setup readiness endpoints are unchanged. Native/container/Darwin/Apple paths are
  unaffected because no installer-owned source changed.
- No new dependency or frontend toolchain change; the existing pnpm/Go path remains valid.

## 7. Commit ledger (all 86 commits)

`A1`/`A2`/`C1` reference Section 3. Merge commits contain no independent target content; their
combined delta is covered by the source commits and the complete base-to-target review.

| # | Commit | Subject | Verdict |
| --- | --- | --- | --- |
| 1 | `f34df0e313b1` | feat(accounts): per-account auto-pause threshold for all platforms | **A2** apply conflict in create-modal reset; not a duplicate. |
| 2 | `80ba2fca9a90` | fix(websearch): Tavily Bearer auth | No conflict: web search client only. |
| 3 | `1e8f5f3c3935` | fix(websearch): show admin test failure | No conflict: same file as rectifier, different function. |
| 4 | `e40a84edacbb` | fix(apicompat): max_tokens above thinking budget | No conflict: signature unchanged; codex-eval conversion benefits. |
| 5 | `f53641e53c8d` | chore: sync VERSION to 0.2.26 | No conflict: intermediate version commit; final tag carries 0.2.27. |
| 6 | `a622eca4f935` | fix(openai): strip safety review details | No conflict: OpenAI SSE/WS events only. |
| 7 | `df3c428142fc` | fix(openai): alpha search API-key failover | No conflict. |
| 8 | `cd73d7975e1f` | fix(accounts): preserve Antigravity import options | No conflict: create-modal template region differs from quota hunk; patch applies. |
| 9 | `bc1a71708343` | fix(openai): browser tabs context | No conflict. |
| 10 | `ef3649aafe8b` | fix(frontend): usage display request state | No conflict: user views/i18n only. |
| 11 | `527c37ac26cf` | fix(channels): Antigravity Gemini pricing sync | No conflict: decisions fallback branch unaffected. |
| 12 | `50eb7befece2` | fix(scheduler): preserve Grok subscription_tier | No conflict: credential-only metadata projection. |
| 13 | `b089e60895f0` | fix(gemini): Vertex Schema tool fields | No conflict: rectifier hunks are in `ForwardNative`, upstream is `cleanToolSchema`. |
| 14 | `5620cd6bacd2` | fix(frontend): drop removed Codex config keys | No conflict. |
| 15 | `0e35d49c99f7` | fix(openai): Codex WS string input | No conflict. |
| 16 | `7e563855f07d` | test(openai): WS string input assertions | No conflict. |
| 17 | `2c09c5cc29da` | fix(usage): Excel image cost breakdowns | No conflict. |
| 18 | `8a1ca956fd52` | fix(antigravity): keep system notices in place | No conflict: codex-eval uses its own converter. |
| 19 | `e141954afcdb` | fix(billing): Gemini 4 Argon/Carbon pricing | No conflict: `jev-latest` branch and plugin fallback unchanged. |
| 20 | `854b16dfe80b` | fix(content-moderation): worker Stop | No conflict: coordinator API used by decisions unchanged. |
| 21 | `ed3317d02bb2` | feat(openai): Chat Completions session ID | No conflict. |
| 22 | `bf88f07f4645` | feat(risk-control): excluded-account moderation fastpath | **C1** semantic conflict; source of the deferral contract. |
| 23 | `638b48c876fd` | fix(codex): agent context outputs | No conflict. |
| 24 | `c15bfc71cf1f` | perf(scheduler): skip unchanged cache writes | No conflict: dedup compares full/meta payloads; quota keys still write. |
| 25 | `e7f32da0a80d` | fix(gateway): Retry-After on limits | No conflict: decisions inherits no-account header; exhaustion writers unchanged. |
| 26 | `cbde784ed0d2` | fix(gateway): retry pre-output reset | No conflict: OpenAI gateway path only. |
| 27 | `56e27df2d7c7` | fix(openai): Codex catalog ETag metadata | No conflict: model-list function unchanged. |
| 28 | `79f84cb2aa64` | feat(groups): keep hidden Codex auto modes | No conflict: default false preserves catalog filtering. |
| 29 | `799aee99fd7a` | fix(deps): x/image v0.45.0 | No conflict: unused by plugins; dependency hunks apply. |
| 30 | `7d32ba27f70a` | Merge #9152 (browser tabs) | Merge. |
| 31 | `c5b12503bbd3` | fix(openai): bound WS bridge replay | No conflict. |
| 32 | `b20c5d0e78e3` | Merge origin/main into #9194 | Merge. |
| 33 | `f84d1d3eb2e2` | fix(codex): browser_tabs/unknown context | No conflict. |
| 34 | `6ddd0fe8d4e1` | Merge #9194 | Merge. |
| 35 | `9f6e0f76ba29` | fix(deploy): Antigravity env passthrough | No conflict: installer does not read Compose. |
| 36 | `7613baf97c31` | fix(openai): earliest-expiring reset credit | No conflict. |
| 37 | `8aa5c2a4ba36` | fix: Retry-After audit follow-up | No conflict. |
| 38 | `385e07ca8568` | fix: Codex ETag TTL/short-lived mapping | No conflict: catalog body unchanged for eval. |
| 39 | `0dba88681bd9` | fix: create threshold reset/hide | **A2** same reset hunk. |
| 40 | `d6f167622dd7` | fix: WS safety-review detail stripping | No conflict. |
| 41 | `9e63d8b986d5` | fix: WS history bounds | No conflict. |
| 42 | `71436d44cc67` | fix: alpha-search 400 classification | No conflict. |
| 43 | `1a55e8297368` | fix: SSE safety-review stripping | No conflict. |
| 44 | `293428484457` | fix: WS bridge history on resize | No conflict. |
| 45 | `8ff16c5cc0d4` | Merge #9073 (Grok tier) | Merge. |
| 46 | `a4d580691f7f` | Merge #9137 (Tavily) | Merge. |
| 47 | `1d746382e9f6` | Merge #9138 (web search test) | Merge. |
| 48 | `6c55134201f7` | Merge #9140 (thinking budget) | Merge. |
| 49 | `9e7647ec90fc` | Merge #9150 (Antigravity import) | Merge. |
| 50 | `35eaa252b336` | Merge #9154 (usage display) | Merge. |
| 51 | `8a8f1c135e75` | Merge #9160 (pricing sync) | Merge. |
| 52 | `e7bf40dedf5f` | Merge #9167 (Vertex schema) | Merge. |
| 53 | `988569acdef0` | Merge #9171 (Codex config keys) | Merge. |
| 54 | `ade6442b5874` | Merge #9173 (WS string input) | Merge. |
| 55 | `0e8cb9113757` | Merge #9176 (Excel costs) | Merge. |
| 56 | `a07fa27e2948` | Merge #9179 (Antigravity notices) | Merge. |
| 57 | `5e68375f0c53` | Merge #9181 (Gemini pricing) | Merge. |
| 58 | `120f4eeac8ab` | Merge #9187 (moderation Stop) | Merge. |
| 59 | `cdbfa172e371` | Merge #9190 (session ID) | Merge. |
| 60 | `252e394f5ce2` | Merge #9195 (scheduler cache write) | Merge. |
| 61 | `2d597faf6056` | Merge #9198 (HTTP/2 stream limit) | Merge. |
| 62 | `b7b5321a6a85` | Merge #9200 (hidden auto modes) | Merge. |
| 63 | `d036368c8ee7` | Merge #9201 (x/image) | Merge. |
| 64 | `debe9e3e2113` | Merge #9204 (Compose env) | Merge. |
| 65 | `4c953d925236` | Merge #9205 (manual reset credit) | Merge. |
| 66 | `b88a4f4cf940` | Merge origin/main into #9147 | Merge. |
| 67 | `9f1ec1f69e77` | Merge origin/main into #9203 | Merge. |
| 68 | `a08eb02ff8c0` | Merge origin/main into #9197 | Merge. |
| 69 | `15aec090c2d3` | Merge origin/main into #9149 | Merge. |
| 70 | `63cfafbac35a` | Merge origin/main into #9135 | Merge. |
| 71 | `c101515d0a54` | Merge origin/main into #9199 | Merge. |
| 72 | `4cfeeb2396ca` | Merge #9135 (threshold UI) | Merge. |
| 73 | `4bd5fa64807e` | Merge #9149 (alpha search) | Merge. |
| 74 | `51455623cee5` | Merge #9197 (Retry-After) | Merge. |
| 75 | `6bc40957cf76` | Merge #9199 (Codex ETag) | Merge. |
| 76 | `97b70cca2a80` | Merge #9203 (WS history) | Merge. |
| 77 | `ea2df1442b97` | Merge origin/main into #9147 | Merge. |
| 78 | `a64db2860beb` | test: replay collector argument | No conflict. |
| 79 | `ce3a27912e00` | Merge #9147 (safety review) | Merge. |
| 80 | `ec0e489ab770` | fix(release): tagged commit carries VERSION | No build conflict: upstream CI only; our builder uses the tag. |
| 81 | `edba3eb7eb29` | Merge #9211 (release VERSION) | Merge. |
| 82 | `aa25d2069030` | Merge origin/main into #9191 | Merge. |
| 83 | `24b70236d535` | fix(risk-control): audit follow-up | **A1** apply conflict + **C1**; refactors moderation input/fastpath. |
| 84 | `380ab13810c6` | Merge #9191 (risk-control) | Merge. |
| 85 | `ce7940a9007f` | chore: update sponsors | No conflict. |
| 86 | `4f41f253f442` | chore: release v0.2.27 | No conflict: VERSION only; no code change. |

## 8. Required plan changes and residual risks

### Required changes

1. **Rebase A1** in `plugins/gemini-decisions/patches/gemini-decisions.patch`: move the
   `gemini_decisions` case into `extractContentModerationInputCore`; keep the import hunk.
2. **Implement C1** in the plugin's `serveDecisions`: add the post-selection
   `rejectSelectedAccountIfModerated` call with the native/bridge error-envelope selection.
   Add the matching contract and error-matrix rows to `.trellis/spec/backend/gemini-decisions.md`.
3. **Rebase A2** in `plugins/sub2api-quota-extension/patches/quota-extension.patch`: add the two
   upstream threshold reset lines to the hunk context; keep `quotaScript.value = ''`.
4. **Update the decisions spec** to state that moderation may be deferred by the upstream
   excluded-account fastpath and that both entries must run the post-selection gate exactly once
   per selected account, releasing the slot on block.
5. **No duplicate-feature removals or replacements** are needed. Do not delete the quota probe,
   the decisions route, the rectifier toggle, or the eval runtime.
6. **Optional spec note**: `.trellis/spec/backend/minimal-linux-delivery.md` says the v0.2.26
   source retains `0.2.25` in VERSION. For a v0.2.27 baseline, `VERSION` is `0.2.27` and matches
   the tag; the builder still injects the tag, so no behavior change.

### Residual risks

- **Compile not run.** The two rebased hunks and the C1 fix were applied to a temporary tree and
  `gofmt`-checked, but module downloads prevented a full `go build`. Run
  `go build ./...` / plugin tests after applying the patch changes.
- **C1 envelope correctness.** The fix chooses `googleSecurityAuditError` for the native
  `/v1beta/decisions` entry and `h.anthropicSecurityAuditError` for the bridge. A handler test
  must assert both status and body shapes, plus single slot release.
- **Moderation semantics may still evolve.** The excluded-account fastpath is new in v0.2.27;
  pin the behavior with the C1 test rather than relying on future upstream stability.
- **Merge-imported topic content.** Merge commits import branch history; the review used the
  combined base→target delta and the source commits. This matches the v0.2.26 audit method.
- **Hidden auto modes.** Default off. If a group opts in, eval's raw Codex suggestions may
  include `codex-auto-*` entries; this is a UI/catalog change, not a sender conflict.
- **Account threshold UI.** The new create-time `credentials.account_scheduling_threshold` is
  preserved by both plugins' merge paths, but it is a new credential key worth covering in the
  existing write-path tests.
- **Retry-After.** Decisions inherits the header only through
  `classifyNoAccountErrorFromGin`; the exhaustion path uses native writers and should be checked
  if upstream later adds the header there.

## 9. Verification performed

- `git apply --check` against pristine v0.2.27 for every patch and every per-file split:
  - `codex-candy-eval`: 7 patches, 56/56 file diffs pass.
  - `gemini-decisions`: 10 file diffs, only `content_moderation_input.go` fails (A1).
  - `gemini-signature-rectifier`: 10/10 file diffs pass.
  - `sub2api-quota-extension`: 32 file diffs, only `CreateAccountModal.vue` fails (A2).
- Combined build-order application: all codex patches apply; the decisions patch stops at A1;
  the quota patch fails independently at A2; the rectifier patch applies.
- Line and function checks on the pristine v0.2.27 tree for every cited `U` location, including
  the moderation gate, the deferral helper, the protocol switch, the scheduler filter, the
  billing branch, the prompt request fields, and the create/edit modals.
- `filterSchedulerExtra` extracted from both tags and compared: byte-identical.
- `backend/cmd/server/main.go` compared between tags: byte-identical.
- Grep for duplicate feature names on v0.2.27: no `quota_script`, no `apikey_quota_*` owner, no
  `gemini-decision-1`, no `gemini_decisions`, no `/decisions` route, no
  `gemini_native_signature_enabled`, no `/codex-eval` route.
- The temporary tree with A1/A2/C1 applied passed `gofmt`; no full compile was completed.
- No repository file was modified except this report.
