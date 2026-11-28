# Sub2API v0.2.26 implementation report

The worker completed implementation sections 1–4. Both full builds exited 0 and published ten executables each.
The final Chromium matrix passed with synthetic API data and the built quota server.
The chief owns Phase 3 review, README changes, and specification updates.

## Source changes

- Rebased the quota patch and extended two existing quota test files.
- Changed the workflow default to `v0.2.26` in the root and all four submodules.
- Changed four Codex manual-fixture artifact names to `v0.2.26`.

All eight Codex and Gemini production patch files match their respective `HEAD` bytes.
The worker made no Codex or Gemini production changes.

### Exactly five quota patch hunks changed

| Measure | Before | After | Delta |
| --- | ---: | ---: | ---: |
| File sections | 32 | 32 | 0 |
| Hunks | 99 | 99 | 0 |
| Added source lines | 1805 | 1812 | +7 |
| Removed source lines | 49 | 56 | +7 |

The patch-file diff itself has `+56/-18` lines. The source counts above describe the patch payload.

| Upstream file | Old hunk header | New hunk header | Change |
| --- | --- | --- | --- |
| `backend/cmd/server/wire_gen.go` | `-208,7 +208,7` | Same | Retain `opsService`. Append `httpUpstream, configConfig`. |
| `backend/internal/service/account_usage_service.go` | `-9,10 +9,12` | `-9,11 +9,13` | Retain `sort`. Add `net/url` and `internal/config`. |
| `backend/internal/service/wire.go` | `-238,6 +238,8` | `-239,6 +239,8` | Retain `opsService`. Append transport and config parameters. |
| `backend/internal/service/wire.go` | `-253,6 +255,8` | `-257,6 +259,8` | Retain conditional `opsMonitoring`. Add transport and config assignments. |
| `frontend/src/utils/accountUsageRefresh.ts` | `-70,7 +73,27` | `-70,37 +73,57` | Retain native bindings. Add `proxy_id`. Share the native snapshot expression. |

A hunk comparison found no changes to the other 94 hunks.
The generated provider call ends with `openAIGatewayService, opsService, httpUpstream, configConfig)`.
`NewAccountUsageService` keeps its signature.

The refresh hunk assigns the native expression to `nativeRefreshKey`. Its field list occurs once.
The API-key snapshot adds `native_usage` for Gemini accounts without a quota script.
Script snapshots omit that field. All existing API-key snapshot fields remain.
The native branches return their pristine values. Stale-result guards remain unchanged.

### Patch checks

- Standalone pristine `git apply --binary --check`: exit 0.
- Standalone merged reverse application check: exit 0.
- Standalone applied-source `git diff --check`: exit 0.
- Combined lexical application, Codex `0001`–`0007`, Gemini, then quota: every application check exited 0.
- Combined applied-source `git diff --check`: exit 0.
- Updated Go test `gofmt -d`: no changes.

Both checks used commit `9494105c7e350937a61bd78b3f913a5a10867f58`.
Combined application retains the three documented vendor-patch whitespace warnings.
The quota patch-text diff has five context-prefix/tab warnings. The applied source passes the whitespace check.

## C2 comparison and focused tests

The Node comparison kept `updated_at` equal for every row.

| Changed field | Quota script | Pristine key changes | Patched key changes |
| --- | --- | --- | --- |
| `tier_id` | No | Yes | Yes |
| `oauth_type` | No | Yes | Yes |
| `project_id` | No | Yes | Yes |
| `last_used_at` | No | Yes | Yes |
| `last_used_at` | Yes | Yes | No |

Five native return-value comparisons also passed: Anthropic OAuth, Anthropic setup-token, Gemini OAuth, OpenAI OAuth, and Grok OAuth.
Evidence: [Node comparison](/tmp/sub2api-v026-implement-refresh-comparison.log).

The worker extended these existing files:

| File | Added test | Result |
| --- | --- | --- |
| `tests/test_upstream_quota_test.go` | `TestUpstreamQuotaProviderDependencies` | Pass. Checks `opsMonitoring`, `upstreamHTTP`, and `upstreamConfig`. |
| `tests/test_usage_cell.test.ts` | `Gemini API-key usage refresh key` | Pass. Equal-`updated_at` changes to `tier_id` and `last_used_at` invalidate the key. |
| Same Vitest group | `keeps script accounts stable when last_used_at changes` | Pass. |

The focused service and repository check exited 0. Package times were 1.351 and 0.884 seconds.

```sh
go test ./internal/service ./internal/repository -run 'Test(QuotaScript|UpstreamQuota|UpdateAPIKeyQuotaState|QuotaObservationMergesLockedSources|QuotaBalanceSourceCacheAndReset|QuotaAccountEditUsesNativeTransaction|UpdateExtraAndBulkUpdateStripNilQuotaKeysAndConditionalPause|AccountUsage.*Upstream|AccountToday.*|Antigravity.*QuotaExhausted|Antigravity.*Retry.*Reset|OpenAI.*Transport|CN.*Frequency)' -count=1
```

The native tagged check exited 0 in 30.415 seconds.

```sh
go test -tags unit ./internal/service -run 'Test(GetTodayStats|GetAccountUsageStats|AntigravityRetryLoop|AntigravityRetrySwitch|HandleSmartRetry_LastRetryInfoControlsCooldown|GeminiQuotaService_QuotaForAccountSkipsThirdPartyAndVertex|QuotaScript|UpstreamQuota)' -count=1
```

The focused existing usage-cell Vitest suite passed 17 tests.
An initial pnpm command stopped at workspace validation. Direct Vitest execution used the same cached dependencies and exited 0.
Both full builds then passed the normal pnpm entry point and all 24 quota frontend tests.

Evidence: [quota Go](/tmp/sub2api-v026-implement-quota-go.log), [native Go](/tmp/sub2api-v026-implement-quota-native.log), [focused Vitest](/tmp/sub2api-v026-implement-quota-vitest-direct.log).

## Workflow and build-kit alignment

All five workflow files contain `default: v0.2.26` at line 11.

| Owner | Workflow SHA-256 |
| --- | --- |
| Root | `f6e102305bd5293a750f8583000252f95d78702fc89eba003bcaf7ca40869ef9` |
| Codex | `f6e102305bd5293a750f8583000252f95d78702fc89eba003bcaf7ca40869ef9` |
| Gemini | `f6e102305bd5293a750f8583000252f95d78702fc89eba003bcaf7ca40869ef9` |
| Quota | `f6e102305bd5293a750f8583000252f95d78702fc89eba003bcaf7ca40869ef9` |
| Template | `f6e102305bd5293a750f8583000252f95d78702fc89eba003bcaf7ca40869ef9` |

All twelve other shared build-kit files match by bytes across all five owners:

```text
scripts/build.py
scripts/installer/apple.go
scripts/installer/executable.go
scripts/installer/main.go
scripts/installer/messages.go
scripts/installer/native.go
scripts/installer/platform_unix.go
scripts/installer/platform_windows.go
scripts/installer/ui.go
tests/support.py
tests/test_build.py
tests/test_installer_test.go
```

## Full build gates

| Build | Command | Tag selection | Exit | Executables |
| --- | --- | --- | ---: | ---: |
| Quota standalone | `UPSTREAM_TAG=v0.2.26 python3 -B scripts/build.py` | Explicit `v0.2.26` | 0 | 10 |
| Root combined | `python3 -B scripts/build.py` | Automatic `v0.2.26` | 0 | 10 |

The combined invocation cleared inherited tag, stage, workspace, and platform variables. It had no command arguments.
Both builds checked out `9494105c7e350937a61bd78b3f913a5a10867f58` from public upstream Git.
Credential helpers, interactive Git prompts, and askpass were disabled.

Both builds passed i18n completeness, `vue-tsc`, Vite, quota Go tests, quota frontend tests, Go vet, and common tests.
The combined build also passed all Codex and Gemini suites. Gemini frontend tests passed 2 cases.
Each common Python suite passed 4 cases. Each common installer suite passed.

The unchanged batch-test mocks emit `getAllWithCount is not a function` diagnostics. All four batch tests pass.
The final browser matrix has zero console and page errors.

Both Darwin arm64 server checks exited 0 and reported:

```text
Sub2API 0.2.26 (commit: unknown, built: unknown)
```

The build injects the version. Upstream `backend/cmd/server/VERSION` still contains `0.2.25`.
Evidence: [standalone build](/tmp/sub2api-v026-quota-build.log), [combined build](/tmp/sub2api-v026-combined-build.log).

### Published executables and modification times

Paths are relative to `/Users/minami/Code/S/Sub2API-Plugins`.
All timestamps use `2026-11-29`, UTC+08:00. Every file has execute permission and a positive size.
The latest worker source edit was `03:50:48.035323`. Every executable is newer.

| Standalone quota path | Modification time |
| --- | --- |
| `plugins/sub2api-quota-extension/dist/build/darwin-amd64/sub2api-plugins-installer-v0.2.26-darwin-amd64` | `03:58:05.804058` |
| `plugins/sub2api-quota-extension/dist/build/darwin-amd64/sub2api-plugins-v0.2.26-darwin-amd64` | `03:58:05.780007` |
| `plugins/sub2api-quota-extension/dist/build/darwin-arm64/sub2api-plugins-installer-v0.2.26-darwin-arm64` | `03:58:05.980499` |
| `plugins/sub2api-quota-extension/dist/build/darwin-arm64/sub2api-plugins-v0.2.26-darwin-arm64` | `03:58:05.852466` |
| `plugins/sub2api-quota-extension/dist/build/linux-amd64/sub2api-plugins-installer-v0.2.26-linux-amd64` | `03:58:05.696682` |
| `plugins/sub2api-quota-extension/dist/build/linux-amd64/sub2api-plugins-v0.2.26-linux-amd64` | `03:58:05.680580` |
| `plugins/sub2api-quota-extension/dist/build/linux-arm64/sub2api-plugins-installer-v0.2.26-linux-arm64` | `03:58:05.743387` |
| `plugins/sub2api-quota-extension/dist/build/linux-arm64/sub2api-plugins-v0.2.26-linux-arm64` | `03:58:05.729555` |
| `plugins/sub2api-quota-extension/dist/build/windows-amd64/sub2api-plugins-installer-v0.2.26-windows-amd64.exe` | `03:58:06.038315` |
| `plugins/sub2api-quota-extension/dist/build/windows-amd64/sub2api-plugins-v0.2.26-windows-amd64.exe` | `03:58:06.017188` |

| Root combined path | Modification time |
| --- | --- |
| `dist/build/darwin-amd64/sub2api-plugins-installer-v0.2.26-darwin-amd64` | `04:05:11.442401` |
| `dist/build/darwin-amd64/sub2api-plugins-v0.2.26-darwin-amd64` | `04:05:11.332313` |
| `dist/build/darwin-arm64/sub2api-plugins-installer-v0.2.26-darwin-arm64` | `04:05:11.706029` |
| `dist/build/darwin-arm64/sub2api-plugins-v0.2.26-darwin-arm64` | `04:05:11.604213` |
| `dist/build/linux-amd64/sub2api-plugins-installer-v0.2.26-linux-amd64` | `04:05:11.173955` |
| `dist/build/linux-amd64/sub2api-plugins-v0.2.26-linux-amd64` | `04:05:11.108243` |
| `dist/build/linux-arm64/sub2api-plugins-installer-v0.2.26-linux-arm64` | `04:05:11.262209` |
| `dist/build/linux-arm64/sub2api-plugins-v0.2.26-linux-arm64` | `04:05:11.241101` |
| `dist/build/windows-amd64/sub2api-plugins-installer-v0.2.26-windows-amd64.exe` | `04:05:11.876935` |
| `dist/build/windows-amd64/sub2api-plugins-v0.2.26-windows-amd64.exe` | `04:05:11.860122` |

## Chromium UI gate

The standalone quota Darwin arm64 executable served its embedded production frontend at `127.0.0.1:18226`.
It ran in setup mode from an isolated data directory. The Docker daemon was unavailable.
Browser routes supplied synthetic admin, account, and usage responses. The Go checks cover backend behavior.
This check covers production frontend rendering and reset hover behavior. It does not test a live database deployment.

Each run used a 1440×900 viewport, device scale 2, and the `Asia/Shanghai` timezone.
Screenshots have 2880×1800 pixels. The worker inspected all four screenshots.

| Locale | Theme | `scrollWidth / innerWidth` | Console / page errors | Reset tooltip | Screenshot |
| --- | --- | --- | --- | --- | --- |
| en | Light | `1440 / 1440` | `0 / 0` | `Resets 11/29/2026, 07:00` | [en light](/tmp/sub2api-v026-ui-en-light.png) |
| en | Dark | `1440 / 1440` | `0 / 0` | `Resets 11/29/2026, 07:00` | [en dark](/tmp/sub2api-v026-ui-en-dark.png) |
| zh | Light | `1440 / 1440` | `0 / 0` | `2026/11/29 07:00 重置` | [zh light](/tmp/sub2api-v026-ui-zh-light.png) |
| zh | Dark | `1440 / 1440` | `0 / 0` | `2026/11/29 07:00 重置` | [zh dark](/tmp/sub2api-v026-ui-zh-dark.png) |

Both synthetic accounts displayed quota windows. The API-key row showed local daily, weekly, and total bars.
The upstream rows showed 5h, 1d, 7d, 30d, and total bars, plus balances of USD 83.75 and USD 42.50.
Hover displayed the exact reset minute for `2026-11-28T23:00:23.045Z`. Tooltip opacity reached 1 in every run.
There were no unknown API routes in the final matrix.
The table keeps its native internal scroll area. The page has no horizontal overflow.

The first fixture run exposed missing web-search and key-list responses. The completed fixture resolved those requests.
Evidence: [final UI result and fixture](/tmp/sub2api-v026-ui-check-final.log).

## Git status at handoff

Root:

```text
 M .github/workflows/build.yml
 M README.md
 m plugins/codex-candy-eval
 m plugins/gemini-signature-rectifier
 m plugins/sub2api-plugin-template
 m plugins/sub2api-quota-extension
?? .trellis/tasks/11-29-adapt-plugins-v0-2-26/
?? .vscode/
```

Codex:

```text
 M .github/workflows/build.yml
 M tests/native_inspection_fixture.py
```

Gemini:

```text
 M .github/workflows/build.yml
```

Template:

```text
 M .github/workflows/build.yml
 M README.md
```

Quota:

```text
 M .github/workflows/build.yml
 M patches/quota-extension.patch
 M tests/test_upstream_quota_test.go
 M tests/test_usage_cell.test.ts
```

The chief owns the README changes. The worker preserved `.vscode/` and made no specification changes.
The worker created no branch or commit and made no push.

## Cleanup and chief continuation

The named Chromium session closed. Browser PID `21949` and server PIDs `23775` and `23776` no longer exist.
Port 18226 has no listener. All worker and child test/build terminal records were removed.

The worker moved these owned temporary trees to macOS Trash. Their original paths no longer exist:

```text
/tmp/sub2api-v026-implement-quota
/tmp/sub2api-v026-implementation-combined-check
/tmp/sub2api-v026-implementation-ui
```

Both full builds removed their temporary workspaces:

```text
/var/folders/md/v0dh5x2n7t17w1j31yp4kkhh0000gn/T/sub2api-plugins-x23x9byu
/var/folders/md/v0dh5x2n7t17w1j31yp4kkhh0000gn/T/sub2api-plugins-ayd6lwt9
```

Evidence logs and screenshots remain as individual `/tmp` files linked above.
The worker retained published binaries and the existing shared dependency caches.
The chief can now run the Phase 3 cross-check and update the six backend specifications.
