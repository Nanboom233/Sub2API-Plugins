# Sub2API v0.2.26 Upstream and Patch Audit

Date: 2026-11-29, Asia/Shanghai.

Stage: read-only research for `11-29-adapt-plugins-v0-2-26`.

Recommendation: rebase five quota hunks in four files. Keep the Codex and Gemini production patches unchanged.
Retain native upstream error statistics and Gemini tier refresh behavior during the quota rebase.
The audit found no new upstream replacement that removes a complete plugin behavior hunk under the current specifications.

## Upstream facts

The direct, unauthenticated [latest-release API](https://api.github.com/repos/Wei-Shaw/sub2api/releases/latest) returned `v0.2.26`.
Its publication time is `2026-11-28T08:23:08Z`.
The [release page](https://github.com/Wei-Shaw/sub2api/releases/tag/v0.2.26) identifies the same release.
A cached web fetch returned `v0.2.19`. The direct API response supersedes that stale result.

| Item | Exact value |
| --- | --- |
| Annotated `v0.2.26` tag object | `bb3690b32171c0f6003b55e00ddb66a8026bbcdb` |
| Peeled `v0.2.26` commit | `9494105c7e350937a61bd78b3f913a5a10867f58` |
| Comparison base, `v0.2.25` commit | `348997267d756eab5729bb6b78a275a15d18796a` |
| `git rev-list --count v0.2.25..v0.2.26` | 152 commits, including merges |
| `git diff --name-only v0.2.25 v0.2.26` | 201 changed files |
| Diff size | 10,030 inserted lines and 1,110 deleted lines |
| `backend/go.mod:3` | `go 1.27.4` |
| `backend/go.mod` and `backend/go.sum` | No change from `v0.2.25` |
| `frontend/package.json` | No change from `v0.2.25` |
| `frontend/pnpm-lock.yaml:1` | Unchanged, `lockfileVersion: '9.0'` |
| `backend/cmd/server/VERSION:1` | `0.2.25`, changed from `0.2.24` |

The tag object and commit are different Git objects. Use the peeled commit for source comparisons.
The release still contains an older embedded version. The existing builder supplies `main.Version=0.2.26` through linker flags.
No upstream dependency or toolchain change requires a plugin build-kit change.

### Changes that affect plugin contracts

| Upstream change | Native owner and effect |
| --- | --- |
| [Upstream error statistics](https://github.com/Wei-Shaw/sub2api/commit/8decae97790c4875b07e940819233878262688a7) | `backend/internal/service/wire.go:241` adds `opsService`. Lines 257–259 assign `opsMonitoring`. `backend/cmd/server/wire_gen.go:211` passes it. |
| Same statistics change | `backend/internal/service/account_usage_service.go:12` adds `sort`. Line 165 adds optional `WindowStats.UpstreamErrors`. This import change rejects the quota import hunk. |
| [Gemini tier refresh](https://github.com/Wei-Shaw/sub2api/commit/cc2a2616d84d2d685818a37e784a381474f2e5dc) | `frontend/src/utils/accountUsageRefresh.ts:73` adds `credentials` to the input. Lines 100–103 include OAuth type, project, tier, and base URL. |
| [Precise Antigravity utilization](https://github.com/Wei-Shaw/sub2api/commit/2e8b1ad7fa294f06282903d609db5396a3336a25) | `backend/internal/service/account_usage_service.go:196` changes utilization to `float64`. `UsageProgressBar.vue:184` supports optional precise percentages. |
| [Long quota labels](https://github.com/Wei-Shaw/sub2api/commit/0cceee50e07ba45c24c7e8f62503796df3ff76c2) | `frontend/src/components/account/UsageProgressBar.vue:134` uses minimum width and preserves long labels. The quota tooltip hunks still apply. |
| [Chat stream truncation](https://github.com/Wei-Shaw/sub2api/commit/a0522fae7f3a4ddd48c1f46888c6d2232e396ac7) | `backend/internal/pkg/apicompat/chatcompletions_responses_bridge.go:1909` emits `response.incomplete` for length truncation. |
| [AI Studio history signatures](https://github.com/Wei-Shaw/sub2api/commit/efda6f6fb0f187668cb5fa9b52ff1791f2376d98) | `backend/internal/service/openai_gateway_gemini_thought_signature.go:39` fills missing Chat Completions history signatures for AI Studio. It does not replace native Gemini rectification. |
| [Gemini stream usage](https://github.com/Wei-Shaw/sub2api/commit/52b5d71d607327edff2a9d46566c9519182615e0) | `backend/internal/service/gemini_messages_compat_service.go:3102` retains prior usage when a metadata frame has no counters. Rectifier request and retry hunks remain applicable. |

The Codex adapter already calls `FinalizeChatCompletionsResponsesStream` at `backend/internal/service/account_codex_eval_service.go:680`.
Its parser already accepts `response.incomplete` at `backend/internal/codexeval/model.go:282` and assigns incomplete status at line 293.
The upstream truncation change therefore reaches evaluation without a new stream converter or compatibility branch.

## Per-plugin apply+compile results

### Method and check scope

The audit read the previous adaptation's PRD, design, implementation plan, and audit reports before testing.
It checked each patch against pristine source. It also checked each standalone plugin set and the combined lexical sequence.
The combined order was Codex patches `0001`–`0007`, Gemini, then quota.

Temporary trees used `/tmp/sub2api-v026-audit-{pristine,codex,gemini,quota,combined}`.
`git apply --binary --reject` applied accepted quota hunks for diagnostic checks. The audit made no temporary production-code repair.
Thus quota and combined compile results describe partial application, not a rebased candidate.

The host used Go `1.27.4 darwin/arm64`, Node `v24.21.0`, Corepack `0.36.0`, and `pnpm@12.16.1`.
Go checks used `GOFLAGS=-mod=readonly`.
The compile check was `go build ./cmd/server` on the host architecture.
Vet used `-tags=unit` on affected service, repository, handler, server, route, and web packages.
Codex checks also included `./internal/codexeval`.

Go tests used the build runner's flat-file package markers and its discovered test-name pattern.
The command was `go test -tags=unit -failfast -run '^(<discovered names>)$' .` in each temporary native package.
The test environment supplied `SUB2API_SOURCE` and `SUB2API_ASSETS` as the build does.

Frontend preparation copied the existing pnpm settings into temporary `pnpm-workspace.yaml`, as `scripts/build.py:218` requires.
One frozen-lockfile installation supplied identical dependencies to all four temporary frontend trees.
Codex ran `pnpm run check:i18n` and `pnpm exec vue-tsc --noEmit`.
Other trees ran the same installed executables directly from their own working directories.
Their i18n command was `vitest run src/i18n/__tests__/localeKeyCompleteness.spec.ts`.
Direct execution avoided pnpm's shared-directory installation check. Each command used the target tree's source and configuration.

The core restart interrupted Codex/Gemini checks and frontend installation.
The original temporary files were absent when work resumed. The audit recreated source at the same peeled commit.
It retained completed quota/combined failure evidence and the completed Codex repository test result.
It reran interrupted checks. It also corrected the missing-assets environment for the Codex core test.

### Application matrix

| Patch or set | Pristine individual check | Standalone plugin set | Combined sequence |
| --- | --- | --- | --- |
| Codex `0001-evaluation-core.patch` | Pass | Pass | Pass |
| Codex `0002-evaluation-data.patch` | Pass | Pass | Pass |
| Codex `0003-vendor-assets.patch` | Pass | Pass | Pass |
| Codex `0004-admin-channel.patch` | Pass | Pass | Pass |
| Codex `0005-inspection.patch` | Pass | Pass | Pass |
| Codex `0006-evaluation-ui.patch` | Pass | Pass | Pass |
| Codex `0007-sub2api-integration.patch` | Pass | Pass | Pass |
| `gemini-signature-rectifier.patch` | Pass | Pass | Pass |
| `quota-extension.patch` | Fail | Fail | Fail, same five hunks |

Quota contains 32 file sections and 99 textual hunks. Partial application accepts 94 hunks and rejects five across four files.
The patch adds 1,805 textual lines and removes 49 textual lines before adaptation.
Combined application adds no further rejected hunk.

Codex vendor application reports existing trailing whitespace at patch lines 238, 290, and 354.
These warnings do not reject the patch. They are outside the upstream compatibility failure.

### Every rejected hunk

`Old hunk line` identifies the patch's original source coordinate. `Native line` identifies pristine `v0.2.26` source.
Patch coordinates refer to `plugins/sub2api-quota-extension/patches/quota-extension.patch`.

| File | Old hunk line | Native line | Patch line | Cause and required merge |
| --- | ---: | ---: | ---: | --- |
| `backend/cmd/server/wire_gen.go` | 208 | 211 | 5 | Commit `8decae97790c4875b07e940819233878262688a7` adds `opsService` to `ProvideAccountUsageService`. Keep it and append quota transport/config arguments. |
| `backend/internal/service/account_usage_service.go` | 9 | 12 | 1692 | The same commit inserts `sort` between `net/http` and `strings`. Retain `sort` and add quota's `net/url` and `config` imports. |
| `backend/internal/service/wire.go`, parameter hunk | 238 | 241 | 2016 | The same commit adds `opsService *OpsService`. Keep that parameter and add `HTTPUpstream` and `*config.Config`. |
| `backend/internal/service/wire.go`, assignment hunk | 253 | 257 | 2025 | The same commit adds the conditional `opsMonitoring` assignment. Keep it with quota's two field assignments. |
| `frontend/src/utils/accountUsageRefresh.ts` | 70 | 73 | 2630 | Commit `cc2a2616d84d2d685818a37e784a381474f2e5dc` adds the native `credentials` input. Add only `proxy_id` and restore the API-key branch. |

`git apply --check` first reports four failed file sections.
The diagnostic `--reject` run exposes both failed `wire.go` hunks, for five total failures.

The generated provider call should retain this final argument order:

```go
..., openAIGatewayService, opsService, httpUpstream, configConfig)
```

Keep `NewAccountUsageService` callers under their existing contract.
The production provider remains the owner of additional injected dependencies, as `api-key-quota.md:33` requires.

### Compile and static checks

| Candidate | Host Go build | Unit-tag vet | Staged Go tests | i18n | `vue-tsc --noEmit` |
| --- | --- | --- | --- | --- | --- |
| Codex standalone | Pass | Pass | 44 top-level cases pass | 3 tests pass | Pass |
| Gemini standalone | Pass | Pass | 17 top-level cases pass | 3 tests pass | Pass |
| Quota, accepted hunks only | Fail | Fail | All three package groups fail compilation | 3 tests pass | Pass |
| Combined, accepted hunks only | Fail | Fail | Codex core: 25 cases pass. Other three groups fail compilation. | 3 tests pass | Pass |

Codex's 44 cases comprise repository 1, administrator handler 2, core 25, and service 16.
Gemini's 17 cases comprise service 16 and administrator handler 1.
Quota discovers repository 5, administrator handler 1, and service 16 cases. Compilation prevents those 22 cases from running.
Combined discovery contains repository 6, administrator handler 4, core 25, and service 48 cases.
Only its 25 core cases execute successfully before the service dependency blocks the other 58 cases.

Both partial quota candidates fail at these exact locations:

```text
backend/internal/service/account_usage_service.go:360:27: undefined: config
backend/internal/service/account_usage_service.go:437:22: undefined: url
```

The rejected import hunk causes both errors. Go build, vet, and dependent test packages report the same cause.

The first Codex core attempt omitted `SUB2API_ASSETS` and could not read `lm-detector-golden.json`.
The corrected standalone and combined core runs pass all 25 cases. That initial failure was an audit harness error.

Passing frontend type checks do not restore the rejected refresh branch.
Without that branch, connection/script changes cannot produce the required API-key cache key.
Anthropic API-key accounts can retain an empty native key. Gemini accounts receive only native tier inputs.
This breaks invalidation even though the remaining TypeScript compiles.

The rebase must retain native Gemini tier inputs and quota connection inputs together.
`api-key-quota.md:254` requires stale-result rejection. Line 266 requires passive native Claude/Gemini refreshes.
The existing API-key watcher, single-response guards, and batch guards remain necessary.

This audit did not create release artifacts or run cross-platform installers, Vite release bundling, or browser checks.
The failed partial candidates require a quota rebase before a complete release build can pass.

## Simplification candidates (with contract proof)

### Small refresh-helper reduction

Upstream now owns the `credentials` input at `frontend/src/utils/accountUsageRefresh.ts:73`.
The quota rebase needs to add only `proxy_id` to that input union.
Remove the redundant plan to introduce `credentials` as a plugin-owned type extension.
This saves one type-union member from the plugin delta, but removes no complete line or hunk.

An optional local reduction can share the native `credentials` and `extra` bindings at lines 79–80.
Move those bindings before the API-key branch and remove its two equivalent local declarations.
The final source loses two declarations. The refresh hunk remains.

Both branches read the same saved account object and apply the same `?? {}` defaults.
Keep every API-key snapshot field from patch lines 2639–2653.
Keep every native tier/session input and each branch's original return value.
This preserves the contract in `api-key-quota.md:255` and `frontend/hook-guidelines.md:20`.
The estimated reduction is two source lines, zero eliminated hunks.

### Existing shared owners already remove duplication

The v0.2.25 adaptation already adopted the useful billing and header abstractions.
Do not count these existing reductions as new v0.2.26 work:

| Existing use | Current patch proof | Required contract |
| --- | --- | --- |
| `AccountBillingSettingsUpdate` quota controls | Quota patch lines 1237–1238 and 1860 | Keep locked quota/expiration merges and zero-value caller behavior. |
| Centralized `persistProbeFailure` memoization | Quota patch lines 1992 and 2002 | Memoize only persisted unsupported failures. Keep preview calls free of writes. |
| Direct configured-header redaction | Quota patch line 1174 calls `GetHeaderOverrides()` | Redact static and template-bearing configured secrets. |
| Shared scheduling key list | Quota patch lines 1313, 1639, and 1926 | Keep scheduler, cleanup, and persistence keys consistent. |
| Native edit-form base URL | Quota patch line 2361 uses `billingBaseUrl` | Keep effective draft connection and saved-account overlay behavior. |
| Native Chat stream finalization | Applied Codex service line 680 | Preserve upstream terminal status, including incomplete responses. |

No new upstream helper replaces the quota JavaScript runtime, atomic quota writer, draft overlay, or native signature recovery.
The supported estimate is zero complete behavior hunks deleted for Codex, Gemini, or quota.
Prefer the five-hunk rebase over a broader abstraction change.

## False simplifications

| Tempting replacement | Contract mismatch and code to retain | Rejected deletion estimate |
| --- | --- | --- |
| Replace native Gemini rectification with `ensureGeminiChatThoughtSignatures` | The new helper reads `messages[].tool_calls[]` and only targets AI Studio's OpenAI endpoint. The plugin handles direct Gemini Parts, Vertex/Code Assist envelopes, settings gates, and one policy-ordered recovery resend. See native helper line 39 and `gemini-signature-rectifier.md:51`. | Retain the 368-added-line, 19-hunk rectifier patch. No complete hunk qualifies. |
| Remove the API-key refresh branch because upstream now refreshes usage | Native `accountUsageRefresh.ts:73` handles tier/session snapshots. It lacks script, proxy, header, TLS, adaptive URL, and hidden-key save inputs. See `api-key-quota.md:254` and `frontend/state-management.md:44`. | Retain approximately 20 added branch lines and the API-key union extension. |
| Remove quota response guards or its immediate watcher | Native `AccountUsageCell.vue:1850` retains provider refresh behavior. It does not supply the plugin's account/key/request comparisons or immediate API-key invalidation. | Retain passive single-response, active-response, watcher, and two batch guard hunks. |
| Replace quota limits with `WindowStats.UpstreamErrors` | `account_usage_service.go:165` counts recorded upstream errors. It does not represent remote balance, window limits, expiration, or atomic scheduling state. | Retain the 410-line upstream quota file and its repository/scheduler extensions. |
| Remove reset tooltips because upstream fixes progress labels or adds `precisePercent` | `UsageProgressBar.vue:134` changes width. Line 184 changes optional percentage formatting. Neither exposes the required formatted reset timestamp. See `api-key-quota.md:247`. | Retain both progress-bar patch hunks, approximately 10 net added lines. |
| Use `fetchBilling` for quota requests or script HTTP | Billing fixes the endpoint and response parser. Quota requires `/v1/usage`, arbitrary validated script requests, separate result rules, and shared unsupported memoization. See `api-key-quota.md:92`. | Retain both quota request paths and their response rules. |
| Use group preview for script draft tests | Group preview excludes mixed saved-account and draft inputs. Script tests require those overlays and retained extra/TLS/header settings. See `api-key-quota.md:225`. | Retain the 94-line quota preview handler and editor draft connections. |
| Replace evaluation identity and captured context with native Codex v0.172.0 prompts | The evaluation specification fixes its captured request identity and context. Native gateway prompt updates have a different owner. See `runtime-installation.md:83`. | Zero approved deletion of captured evaluation data. |

The current specifications require the listed behaviors.

## Peripheral version pins

The scan found 34 matching lines in 14 active files across the root and four submodules.
Historical Trellis archives and journals remain historical evidence.

| File | Lines with `v0.2.25` | Count | Meaning |
| --- | --- | ---: | --- |
| `.github/workflows/build.yml` | 11 | 1 | Manual workflow default |
| `plugins/codex-candy-eval/.github/workflows/build.yml` | 11 | 1 | Manual workflow default |
| `plugins/gemini-signature-rectifier/.github/workflows/build.yml` | 11 | 1 | Manual workflow default |
| `plugins/sub2api-plugin-template/.github/workflows/build.yml` | 11 | 1 | Manual workflow default |
| `plugins/sub2api-quota-extension/.github/workflows/build.yml` | 11 | 1 | Manual workflow default |
| `README.md` | 22, 24, 28, 29, 30, 31, 32, 39, 40, 46, 124 | 11 | Default, executable names, and local-build example |
| `plugins/sub2api-plugin-template/README.md` | 17 | 1 | Local-build example |
| `plugins/codex-candy-eval/tests/native_inspection_fixture.py` | 48, 49, 50, 51 | 4 | Manual fixture executable candidates |
| `.trellis/spec/backend/api-key-quota.md` | 5 | 1 | Verified baseline |
| `.trellis/spec/backend/gemini-signature-rectifier.md` | 6 | 1 | Verified baseline |
| `.trellis/spec/backend/index.md` | 6 | 1 | Verified baseline |
| `.trellis/spec/backend/quality-guidelines.md` | 7 | 1 | Verified baseline |
| `.trellis/spec/backend/runtime-installation.md` | 5 | 1 | Verified baseline |
| `.trellis/spec/backend/minimal-linux-delivery.md` | 6, 16, 17, 35, 43, 78, 316, 360 | 8 | Baseline, examples, defaults, and embedded-version fact |

All five workflow files match by direct `diff`.
Keep the existing toolchain pins. Update their default tag together during implementation.
Update the embedded-version statement to record `v0.2.26` source containing `0.2.25`.
Do not replace that factual source version with the linker-supplied release version.

The local build resolves the latest release when `UPSTREAM_TAG` is absent.
The workflow default is an explicit version pin. These two entry points currently select different releases.

### Gitlinks and remote main

Root HEAD is `84f5f44b66e4fdfdf2a4b3f2528e4165e9d5d2e6` on `main`.
Each root gitlink equals the checked-out submodule HEAD and the unauthenticated public `refs/heads/main` result.

| Submodule | Gitlink = worktree HEAD = remote main | Difference |
| --- | --- | --- |
| `plugins/codex-candy-eval` | `e09e7f4b6ac3bebcb0afb88364de0effa53f5984` | None |
| `plugins/gemini-signature-rectifier` | `e774ff7ac12145b16ebfa66c10af96affbf457d2` | None |
| `plugins/sub2api-plugin-template` | `a50d153970b145c2e438f9c279508aa4013b3827` | None |
| `plugins/sub2api-quota-extension` | `e8cc2434e77aee623f9b96923c315dc13b8b5d65` | None |

All four submodule worktrees were clean.
The root had the existing untracked task directory and `.vscode/` before this report.
The audit changed only this report in the repository. It used no commits, pushes, or GitHub credentials.

## Open questions

No user decision blocks this audit's implementation recommendation.

The implementation owner must merge the five quota hunks and verify the resulting standalone and combined candidates.
Retain `opsService`, its monitoring assignment, native Gemini tier inputs, and every quota connection-key field.
Passing checks on accepted hunks cannot establish correctness of a future rebase.

After that rebase, use the normal build entry for complete release verification and version-reference updates.

Temporary audit trees, scripts, binaries, and logs were moved to macOS Trash after this report captured their results.
No audit process remains active. The audit left `.vscode/` untouched.
