# Sub2API v0.2.27 Upstream and Patch Audit

Audit dates: December 2–3, 2026, Asia/Shanghai.
Scope: repository reads and isolated temporary candidates. Repository production files remain unchanged.

Recommendation: rebase one Decisions hunk and one quota hunk. Also adapt Decisions to upstream deferred moderation and keyword extraction.
Keep the Codex and native Gemini signature patches unless later behavioral evidence requires a change.
No complete plugin behavior has a new equivalent upstream owner that permits deletion under every current contract.

The host restarted twice and removed the first two temporary candidates and logs.
The audit retained observed results and restarted incomplete checks in a third temporary tree.
The final recovery uses serial checks, one Go build worker, and two Go runtime threads.

## 1. Upstream facts and toolchain/dependency diff

Both unauthenticated release endpoints returned `v0.2.27`:
[latest release](https://api.github.com/repos/Wei-Shaw/sub2api/releases/latest) and [tag release](https://api.github.com/repos/Wei-Shaw/sub2api/releases/tags/v0.2.27).
The tag-release endpoint returned HTTP 200.

| Item | Verified value |
| --- | --- |
| Release publication time | `2026-12-02T08:35:24Z` |
| Annotated tag object | `bf6ede462a9d8c4a499a45df7340625b80571756` |
| Peeled tag commit | `4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5` |
| Comparison base | `9494105c7e350937a61bd78b3f913a5a10867f58`, `v0.2.26` |
| Commits, including merges | 86 |
| Changed files | 179 |
| Text delta | 9,946 insertions, 716 deletions |
| `backend/go.mod:3` | Unchanged `go 1.27.4` |
| Direct dependency change | `golang.org/x/image v0.41.0` → `v0.45.0` |
| `backend/go.sum` | Two new `x/image v0.45.0` checksum lines. The old two lines remain. |
| `frontend/package.json` | Unchanged |
| `frontend/pnpm-lock.yaml` | Unchanged, lockfile version `9.0` |
| `backend/cmd/server/VERSION:1` | `0.2.25` → `0.2.27` |

Source comparisons used the peeled commit, rather than the annotated tag object.
Git commands disabled credential helpers and extra HTTP headers. The audit used no `gh` command or GitHub credentials.

Upstream does not add Goja. Its `regexp2/v2` requirement remains `v2.1.0` at `backend/go.mod:109`.
Its protobuf requirement remains `v1.36.11` at line 64. `protowire` comes from that module.
The quota patch still supplies Goja `v0.0.0-20261024144015-2a9269b6b6de` and selects `regexp2/v2 v2.8.1`.
Its dependency hunks apply to `v0.2.27` without a conflict.

[Dependency commit](https://github.com/Wei-Shaw/sub2api/commit/799aee99fd7a77585c0a3d82d391081904d55bde) changes only the upstream image dependency and sums.
The host used Go `1.27.4 darwin/arm64`, Node `v24.21.0`, Corepack `0.36.0`, and `pnpm@12.16.1`.

### Build, embed, release, and installer effects

[Release commit](https://github.com/Wei-Shaw/sub2api/commit/ec0e489ab770ea188ef221bd0abf6c8e0e3efb46) requires a tagged commit to contain its matching VERSION.
`.github/release-tools/release_matrix.py:66` adds the version comparison and an explicit older-tag override.
`.github/workflows/release.yml` adds `allow_version_mismatch` and removes the post-release `sync-version-file` job.
The plugin builder does not call that release planner. It already passes the selected version through linker flags.
The source VERSION now agrees with the release, so the old stale-VERSION documentation needs an update.

No Dockerfile, upstream install script, Makefile, or production embed-owner change introduces a new plugin build-kit prerequisite.
The changed `openai_embeddings.go` file serves the API endpoint. It is unrelated to frontend embedding.
The build continues to prepare pnpm 12 settings from upstream `package.json`, then uses the unchanged lockfile.

### Changes relevant to plugin behavior

| Upstream change | Consequence |
| --- | --- |
| `bf88f07f4645a7f955a90105ebbd360ce8c1fe32`, account exclusions and moderation fast path | Rejects the Decisions extraction hunk. Deferred moderation also requires a new call after account selection. |
| `24b70236d5354172444194487d91e8ef61ab25cf`, moderation follow-up | Splits extraction into the shared core. The Decisions rebase must feed the keyword output too. |
| `0dba88681bd983a64913e2452545743194d28f34`, create-form threshold reset | Rejects the quota reset hunk. Retain both native threshold resets and the quota-script reset. |
| `b089e60895f028dc6d3ec1330c994f8a25f8e37f`, Vertex tool schemas | Changes tool schema cleanup, not direct Part signature normalization or recovery. |
| `c15bfc71cf1f26d7269f48fe024d1a623a4fb3a0`, scheduler cache writes | Skips unchanged Redis payload writes. Quota projection and atomic database mutation remain separate requirements. |
| `cbde784ed0d20fc796e410745963a5f0c88898ee`, OpenAI connection resets | Adds one pre-output OpenAI gateway retry. It does not replace the evaluation runner or Decisions non-replay policy. |
| Native retry headers | Adds bounded `Retry-After` helpers. It does not create a quota query, expiration update, or script runtime. |

## 2. Standalone and combined apply, compile, and test results

### Inventory and patch size

`.gitmodules` and the working directories contain four active plugins and one empty template.
There is no additional active plugin directory at this snapshot.

Counts below measure textual `+` and `-` lines, excluding diff headers and binary payload encoding.
File sections include binary sections. A binary section does not have a textual hunk.

| Plugin / patch | Patch files | File sections | Hunks | Added | Removed |
| --- | ---: | ---: | ---: | ---: | ---: |
| Codex `0001-evaluation-core.patch` | 1 | 9 | 9 | 2,349 | 0 |
| Codex `0002-evaluation-data.patch` | 1 | 6 | 5 | 1,240 | 0 |
| Codex `0003-vendor-assets.patch` | 1 | 5 | 4 | 393 | 0 |
| Codex `0004-admin-channel.patch` | 1 | 4 | 4 | 1,123 | 1 |
| Codex `0005-inspection.patch` | 1 | 7 | 7 | 1,508 | 0 |
| Codex `0006-evaluation-ui.patch` | 1 | 15 | 15 | 2,890 | 0 |
| Codex `0007-sub2api-integration.patch` | 1 | 10 | 14 | 45 | 1 |
| Codex total | 7 | 56 | 58 | 9,548 | 2 |
| `gemini-decisions.patch` | 1 | 10 | 18 | 1,200 | 2 |
| `gemini-signature-rectifier.patch` | 1 | 10 | 19 | 368 | 33 |
| `quota-extension.patch` | 1 | 32 | 99 | 1,812 | 56 |
| Template | 0 | 0 | 0 | 0 | 0 |
| All active plugins | 10 | 108 | 194 | 12,928 | 93 |

### Application matrix

Every patch received an individual pristine `git apply --binary --check`.
The audit also checked each plugin set in lexical filename order.
Combined order was Codex → Decisions → native Gemini signature rectifier → quota.
Diagnostic application used `git apply --binary --reject` to expose every rejected hunk.

| Patch set | Individual pristine checks | Standalone sequence | Combined sequence |
| --- | --- | --- | --- |
| Codex `0001`–`0007` | All pass | Pass | Pass |
| Decisions | Fail, one hunk | Same failure | Same failure |
| Native Gemini signature rectifier | Pass | Pass | Pass |
| Quota | Fail, one hunk | Same failure | Same failure |

Combined application introduces no additional rejection.
Decisions accepts 17 of 18 hunks. Quota accepts 98 of 99 hunks.
The combined candidate accepts 192 of 194 textual hunks before temporary repairs.

Only Codex and quota share patch target files:

- `backend/internal/server/routes/admin.go`
- `backend/internal/service/admin_account.go`

Their lexical application preserves both plugins without an extra rejection.
No other plugin pair shares a patch target file.

`git diff --check` passes on each applied source candidate, excluding generated `.rej` diagnostic files.
The rejected Go hunk's diagnostic file contains diff indentation that fails whitespace checks when treated as source.
That diagnostic-file result does not describe production Go whitespace.
The unchanged repository patch files also pass `git diff --check` against their current Git versions.

Codex vendor application retains three existing trailing-whitespace warnings at `0003-vendor-assets.patch:238`, `:290`, and `:354`.
They do not reject application. The applied-tree diff check respects the upstream attributes for those vendor assets.

### Every rejected hunk

Patch paths below are relative to `plugins/`. Native coordinates refer to pristine peeled `v0.2.27`.

| Patch and line | Old hunk coordinate | Native target | Exact cause |
| --- | --- | --- | --- |
| `gemini-decisions/patches/gemini-decisions.patch:1032` | `@@ -35,6 +38,11 @@` | `backend/internal/service/content_moderation_input.go:51`, switch at line 57 | `bf88f07f4645a7f955a90105ebbd360ce8c1fe32` inserts `imagesPtr` and changes collector arguments. `24b70236d5354172444194487d91e8ef61ab25cf` moves this switch into the shared core. |
| `sub2api-quota-extension/patches/quota-extension.patch:2262` | `@@ -5703,6 +5712,7 @@` | `frontend/src/components/account/CreateAccountModal.vue:5747` | `0dba88681bd983a64913e2452545743194d28f34` inserts two threshold resets before `editQuotaLimit`. |

The Decisions hunk expects this contiguous native context:

```go
var parts []string
var images []string
switch protocol {
case ContentModerationProtocolAnthropicMessages:
    collector.collectLastAnthropicUserMessage(gjson.GetBytes(body, "messages"), &parts, &images)
```

The new native context has `var imagesPtr *[]string` and its conditional assignment before the switch.
The collector call now takes `imagesPtr`. The new core also receives `keywordParts`.

The quota hunk expects:

```typescript
upstreamRequestIdHeader.value = ''
upstreamBillingAutoProbeEnabled.value = true
upstreamGroupSyncEnabled.value = false
editQuotaLimit.value = null
```

Upstream inserts these lines before `editQuotaLimit`:

```typescript
createSchedulingThresholdOverrideEnabled.value = false
createSchedulingThresholdOverrideValue.value = 100
```

Retain both new lines. Add `quotaScript.value = ''` after the header reset as before.
Without that reset, a script can survive modal closure and enter a later account draft.
This breaks the modal-state boundary described in `.trellis/spec/backend/api-key-quota.md:237`.
The existing patch explicitly owns the script reset, alongside the native form resets.

### Partial application and temporary repair candidates

Partial Decisions and combined builds fail with these exact compiler errors:

```text
backend/internal/service/content_moderation_input.go:5:2: "encoding/json" imported and not used
backend/internal/service/content_moderation_input.go:10:2: "github.com/Wei-Shaw/sub2api/internal/pkg/geminidecisions" imported and not used
```

The import hunk applies, but its only consumers are in the rejected protocol branch.
Vet and dependent tests cannot compile that partial package for the same reason.
Quota's rejected frontend reset has no backend compile dependency.

The initial audit candidate contains two temporary source repairs outside the repository:

1. Insert the original five-line Decisions protocol case into the new shared-core switch.
2. Restore the quota-script reset while retaining the two native threshold resets.

This deliberately tests the obvious textual rebase. It does not repair the additional moderation defects below.

| Candidate | Backend compile before frontend embed | Unit-tag vet | Staged plugin Go tests | Unfiltered Decisions packages |
| --- | --- | --- | --- | --- |
| Codex unchanged | Pass | Pass | Pass, 44 cases | Not applicable |
| Decisions with temporary protocol-case rebase | Pass | Pass | Pass, 63 cases | Pass, all 5 packages |
| Native Gemini signature rectifier unchanged | Pass | Pass | Pass, 17 cases | Not applicable |
| Quota with temporary reset rebase | Pass | Pass | Pass, 23 cases | Not applicable |
| Combined with both temporary rebases | Pass | Pass | Pass, 147 cases | Pass, all 5 packages |

These compile results use `go build -mod=readonly -o <temporary binary> ./cmd/server` on Darwin arm64.
This is the task's permitted backend compile check before frontend embed.
The audit does not claim an embedded release build, installer build, or cross-platform release pass.

Vet commands use `-mod=readonly -tags=unit` and every package declared by the plugin test markers.
They also include `internal/server`, `internal/server/routes`, and `internal/web`.
Go commands use a private module-cache copy and private build cache under `/tmp`.
The original module and pnpm caches serve as read sources only.

The staged tests preserve the build runner's native package markers and discovered top-level test names.
The counts exclude nested subtests. Their package distribution is:

| Candidate | Top-level cases by backend package |
| --- | --- |
| Codex | `internal/codexeval`: 25, `internal/handler/admin`: 2, `internal/repository`: 1, `internal/service`: 16 |
| Decisions | `internal/handler`: 28, `internal/pkg/geminidecisions`: 9, `internal/securityaudit`: 2, `internal/server/routes`: 9, `internal/service`: 15 |
| Native Gemini signature rectifier | `internal/handler/admin`: 1, `internal/service`: 16 |
| Quota | `internal/handler/admin`: 1, `internal/repository`: 5, `internal/service`: 17 |
| Combined | `internal/codexeval`: 25, `internal/handler`: 28, `internal/handler/admin`: 4, `internal/pkg/geminidecisions`: 9, `internal/repository`: 6, `internal/securityaudit`: 2, `internal/server/routes`: 9, `internal/service`: 64 |

Decisions also runs unfiltered tests on `internal/pkg/geminidecisions`, `internal/service`, `internal/handler`, `internal/server/routes`, and `internal/securityaudit`.
Its dedicated `TestEveryGatewayPOSTRouteIsClassifiedForPromptAuditCoverage` check remains explicit.
The Decisions unfiltered run passes all five packages. Service tests took 274.562 seconds, and handler tests took 67.946 seconds.
The combined unfiltered run also passes all five packages. Service tests took 279.889 seconds, and handler tests took 67.880 seconds.
The explicit route-coverage test passes in both standalone Decisions and combined candidates.
The original business tests therefore do not detect D1 and D2.

### Frontend checks and harness recovery

Frozen-lockfile installation completed in the temporary Codex tree after each recovery.
It used the build runner's pnpm 12 workspace-setting conversion.
Its `pnpm run check:i18n` passed all three locale-completeness tests.

Other temporary trees shared that temporary dependency installation through a link.
Their pnpm commands stopped with `ERR_PNPM_VERIFY_DEPS_BEFORE_RUN` because pnpm validates installation ownership.
The audit then invoked the same installed Vitest and vue-tsc executables directly from each target source directory.
The final serial recovery completed the checks below.
An initial 1,536 MiB Node heap cap stopped vue-tsc with a V8 heap-allocation failure and signal 6.
All five type checks passed when the audit raised that cap to 4,096 MiB and retained serial execution.
Those initial resource failures supplied no TypeScript source diagnostic.

| Candidate | i18n | `vue-tsc --noEmit` | Plugin Vitest / Node suites |
| --- | --- | --- | --- |
| Codex | Pass, 3 tests | Pass | Node UI suite passes |
| Decisions | Pass, 3 tests | Pass | No frontend plugin suite |
| Native Gemini signature rectifier | Pass, 3 tests | Pass | 2 tests pass |
| Quota | Pass, 3 tests | Pass | 24 tests pass across 3 suites |
| Combined | Pass, 3 tests | Pass | Node UI suite and all 26 plugin Vitest tests pass |

Quota standalone and combined also pass 63 native create/edit scheduling-threshold tests.
These tests check that plugin form additions preserve the upstream modal behavior.
The audit ran no browser or Vite release-build acceptance gate.

### Functional defects beyond rejected hunks

**D1: Missing selected-account moderation gate.**
Upstream `handler/security_audit_helper.go:82` can defer legacy moderation when any excluded account is configured.
`handler/content_moderation_account_gate.go:49` defines deferral. Its selected-account check starts at line 129.
Native `handler/gateway_systemone.go:164` now calls `rejectSelectedAccountIfModerated` immediately after selection.
The plugin's `handler/gemini_decisions_handler.go:234` proceeds from `selection.Account` directly to account-slot handling.
It never calls the selected-account gate.

Both native Decisions and the System One bridge can therefore forward a non-excluded account request without deferred legacy moderation.
Prompt audit retains its separate coordinator path. It does not replace the missing legacy check.
The plugin contract requires moderation in `gemini-decisions.md:95` and preserves original bridge text controls at line 117.
Its old unconditional before-scheduling statement also needs clarification for upstream's account-exclusion behavior.
Use the native gate with the route's Google or Anthropic error writer.
The proof candidate calls it after profit revalidation and eligibility, with the current `accountRelease`.
Section 8 recommends the native call order for the final adaptation, before account-slot waits and profit revalidation.

**D2: A literal extraction rebase omits keyword text.**
The new fast path returns semantic text and keyword text through separate outputs.
`service/content_moderation.go:991` uses that fast path and checks its keyword result for synchronous keyword blocking.
The old Decisions case assigns only `parts = geminidecisions.ExtractText(root)`.
Moving it unchanged into the new switch leaves `keywordParts` empty for native Decisions requests.
Semantic moderation and prompt snapshots can still see text, which makes the omission easy to miss.
Populate the keyword output from the same text-only extraction without collecting media data or URIs.
Retain the native protocol boundaries and the original System One bridge protocol.

The existing Decisions extraction test at `tests/test_gemini_decisions_service_test.go:466` checks `ExtractContentModerationInput`.
It does not assert the new fast-path keyword output.
Passing that test alone cannot establish the new keyword contract.

### Executed counterexamples for D1 and D2

Two temporary audit tests use an additional `audit` build tag, so they do not change the required unfiltered `unit` suite.
The command is:

```sh
go test -mod=readonly -tags=unit,audit -count=1 -v -run '^TestV0227Audit' ./internal/service ./internal/handler
```

Both tests fail on the obvious textual-rebase candidate:

```text
internal/service/v0227_audit_test.go:17:
keyword text missing: semantic="risky-secret classify allowed" keywords=""
internal/handler/v0227_audit_test.go:38:
expected: 403
actual  : 200
non-excluded selected account must execute deferred moderation
```

D1 uses the existing Decisions handler fixture with account 900.
Its moderation config enables all groups and excludes account 101, while a local moderation server returns a flagged response.
The request uses native `/v1beta/decisions` with `input: "risky-secret"`. Account 900 is not excluded.
The handler returns 200 instead of the expected 403.

D2 calls `extractContentModerationInputFast("gemini_decisions", body, true, false)`.
Its body includes input text, one question instruction, and one criterion description.
Semantic output contains all three fields. Keyword output is empty.

The companion [functional conflict audit](v0-2-27-functional-conflict-audit.md), Section 3 A1, assumes the unchanged branch also supplies keyword text.
The D2 counterexample disproves that assumption. The adaptation plan must include the keyword-output update as well as the selected-account gate.

The audit then made a separate proof candidate in the temporary Decisions tree.
It added the seven-line selected-account gate after eligibility and before forwarding, using the current account-release function.
It also appended the extracted `parts` to non-nil `keywordParts`, adding three lines.
Both counterexample tests then passed. D1 returned 403 and recorded the expected moderation block.
The unchanged full-suite results above describe the earlier textual-rebase candidate, not this proof candidate.

The proof candidate uses this handler integration before `setOpsSelectedAccount`:

```go
writeAuditError := googleSecurityAuditError
if req.systemOne {
    writeAuditError = h.anthropicSecurityAuditError
}
if rejectSelectedAccountIfModerated(c, account.ID, accountRelease, writeAuditError) {
    return
}
```

Its extraction case uses:

```go
parts = geminidecisions.ExtractText(root)
if keywordParts != nil {
    *keywordParts = append(*keywordParts, parts...)
}
```

## 3. Simplification candidates with contract proof

The supported deletion estimate is **zero complete behavior hunks and zero production behavior lines**.
The 86-commit delta adds no replacement for the evaluation runtime, Decisions translation, signature recovery, or quota runtime.
Do not combine an upstream adaptation with an unproved rewrite.

Upstream's selected-account moderation helper is useful new shared code.
Adopt it for D1 instead of copying its mutex, exclusion lookup, decision cache, error mapping, and slot-release behavior.
This adds one seven-line call block to the shared Decisions handler. It deletes no existing plugin hunk.
The existing shared `serveDecisions` owner serves both routes, so it needs only one integration point.

The new moderation core also gives Decisions one extraction branch for slow and fast paths.
Keep the plugin case there and supply both text outputs. No duplicate protocol branch is necessary.
Appending the extracted fields to non-nil `keywordParts` adds three lines to that hunk, with zero eliminated hunks.

## 4. False simplifications with contract proof

| Tempting replacement | Contract mismatch | Required patch scope |
| --- | --- | --- |
| Replace native signature normalization with Vertex schema cleanup | `service/gemini_messages_compat_service.go:3913` defines allowed Schema fields. It does not validate direct Part signatures, target envelopes, or one recovery resend. See `gemini-signature-rectifier.md:17` and `:89`. | Retain the 19-hunk rectifier patch, 368 additions and 33 removals. |
| Remove quota atomic writes because Redis skips identical snapshots | `repository/scheduler_cache.go:1237` compares Redis payloads. It does not lock the database row, compare request identity, merge quota observations, or preserve expiration. See `api-key-quota.md:114` and `:126`. | Retain quota repository, scheduling projection, and merge hunks. |
| Use native quota reset cards instead of remote quota synchronization | `service/openai_quota_manual_reset.go:17` selects native OpenAI reset cards. It does not query `/v1/usage`, parse scripts, or update custom upstream expiration. See `api-key-quota.md:25` and `:149`. | Retain default detection and custom runtime paths. |
| Use OpenAI connection-reset retry for Decisions | `service/openai_upstream_connection_reset.go:112` gates an OpenAI pre-output retry. Decisions sends once per selected account and forbids same-account replay. See `gemini-decisions.md:154` and its failure matrix. | Retain Decisions forwarding and handler failover rules. |
| Replace evaluation retries or SIWC admission with the new gateway retry | The native retry belongs to the OpenAI gateway. Evaluation uses `AccountTestService`, captured context, native protocol conversion, and task-specific retry rules. SIWC is a single probe. See `runtime-installation.md:46` and `:67`. | Retain evaluation adapters and task retry owners. |
| Replace arbitrary quota HTTP with `Retry-After` parsing | `service/retry_after.go:38` parses rate-limit hints. It does not implement URL policy, JavaScript deadlines, proxy identity, result validation, or atomic persistence. See `api-key-quota.md:205`. | Retain both quota request paths and their limits. |
| Replace Decisions `ExtractText` with the default generic extractor | `service/content_moderation_input.go:73` scans known generic protocol fields. It does not cover Decisions question instructions and criteria with the required media exclusions. See `gemini-decisions.md:225`. | Retain the protocol case and shared text-only extractor. |
| Treat the restored five-line Decisions case as a complete moderation adaptation | It restores compilation but omits keyword output and the selected-account gate. D1 and D2 provide the exact native call sites. | Add both integrations and focused tests. |
| Remove quota reset or native threshold reset to resolve context overlap | The two controls have separate state. `CreateAccountModal.vue:5752` resets native thresholds. The quota patch resets its script, and `api-key-quota.md:237` covers obsolete modal output. | Keep all three resets in one merged hunk. |

No listed replacement preserves every documented contract, so none authorizes a behavior deletion.

## 5. Peripheral version pins and shared build-kit alignment

The active delivery/spec scan found **36 matching lines in 16 files** outside task records, archives, and journals.
Root and all five submodules were included. Hidden workflow directories were included.

| File | Matching lines | Use |
| --- | --- | --- |
| `.github/workflows/build.yml` | 11 | Explicit manual default |
| `plugins/codex-candy-eval/.github/workflows/build.yml` | 11 | Explicit manual default |
| `plugins/gemini-decisions/.github/workflows/build.yml` | 11 | Explicit manual default |
| `plugins/gemini-signature-rectifier/.github/workflows/build.yml` | 11 | Explicit manual default |
| `plugins/sub2api-plugin-template/.github/workflows/build.yml` | 11 | Explicit manual default |
| `plugins/sub2api-quota-extension/.github/workflows/build.yml` | 11 | Explicit manual default |
| `README.md` | 23, 25, 29–33, 40, 41, 47, 125 | Default, filenames, and build example |
| `plugins/sub2api-plugin-template/README.md` | 17 | Build example |
| `plugins/codex-candy-eval/tests/native_inspection_fixture.py` | 48–51 | Four executable candidates |
| `.trellis/spec/backend/api-key-quota.md` | 5 | Baseline |
| `.trellis/spec/backend/gemini-decisions.md` | 6 | Baseline |
| `.trellis/spec/backend/gemini-signature-rectifier.md` | 6 | Baseline |
| `.trellis/spec/backend/index.md` | 6 | Baseline |
| `.trellis/spec/backend/quality-guidelines.md` | 7 | Baseline |
| `.trellis/spec/backend/runtime-installation.md` | 5 | Baseline |
| `.trellis/spec/backend/minimal-linux-delivery.md` | 6, 16, 17, 35, 43, 78, 316, 360 | Baseline, commands, defaults, and source VERSION fact |

No other active script, test, workflow, README, or spec matches this version at the snapshot.
The local builder without `UPSTREAM_TAG` selects the latest release. Workflow defaults still select `v0.2.26`.
Update all six workflow defaults together when the adaptation passes its gates.
Change the source VERSION statement to `v0.2.27` contains `0.2.27`.

### Other active task references

The full scan also included unarchived task records. These are baseline evidence or another task's explicit build targets.
The parallel Mistral task owns its references. Do not edit them as incidental adaptation cleanup.

| Task file, relative to `.trellis/tasks/` | Matching lines |
| --- | --- |
| `12-02-adapt-plugins-v0-2-27/prd.md` | 9, 11 |
| `12-02-adapt-plugins-v0-2-27/research/worker-task-patch-audit.md` | 9, 11, 15, 30, 31, 38, 53, 76 |
| `12-02-adapt-plugins-v0-2-27/research/worker-task-semantic-audit.md` | 8, 10, 14, 19, 21, 32 |
| `12-02-mistral-vibe-acp-plugin/design.md` | 5 |
| `12-02-mistral-vibe-acp-plugin/check.jsonl` | 4 |
| `12-02-mistral-vibe-acp-plugin/implement.md` | 54, 55 |
| `12-02-mistral-vibe-acp-plugin/implement.jsonl` | 4, 22, 24 |
| `12-02-mistral-vibe-acp-plugin/prd.md` | 5, 9, 47 |
| `12-02-mistral-vibe-acp-plugin/research/mistral-vibe-quota-and-http-api.md` | 1, 4, 105, 107, 108, 129–133 |
| `12-02-mistral-vibe-acp-plugin/research/sub2api-repo-and-plugin-patterns.md` | 49, 287 |
| `12-02-mistral-vibe-acp-plugin/research/sub2api-v0226-hooks-and-fallback.md` | 1, 4, 36, 44, 50, 63 |
| `12-02-mistral-vibe-acp-plugin/research/mistral-models-catalog-2026-12.md` | 1, 8, 44 |

This report's own historical version references are evidence, rather than delivery pins.

### Exact shared build-kit SHA-256 parity

All 13 files below match across **six copies**: root, Codex, Decisions, native Gemini signature rectifier, quota, and template.
The audit found no drift, including the newly added Decisions build kit.

| Shared relative path | SHA-256 in every copy |
| --- | --- |
| `.github/workflows/build.yml` | `f6e102305bd5293a750f8583000252f95d78702fc89eba003bcaf7ca40869ef9` |
| `scripts/build.py` | `70ab4b4fc98bb281adc984a0d8b1f9cf08b489758d6af9a63a259da1b5951064` |
| `scripts/installer/apple.go` | `136504568baee4067260a4fa83d4f6a077c5414077f2480e864c460e2aef9d86` |
| `scripts/installer/executable.go` | `59635347bbe28abdccc3a6922c136b4c938b0a56e3472052e8355fcfc4fa7f21` |
| `scripts/installer/main.go` | `2b2b26ea1fd66a61489cd0f0371b04a52c4c2e8e8cbf7249ea1c645befc1a9f6` |
| `scripts/installer/messages.go` | `32ed10be109c44518483ac8f6158e43279afad49de77888b856e2fc19613afbf` |
| `scripts/installer/native.go` | `5bdfb556126c724e13a1c13db1985b6b41fc94283286eb2181b67b958049262c` |
| `scripts/installer/platform_unix.go` | `c52d2605c6aa7adeccc56f9ab271c391fbbb42c3b167ed7dcb73031d28d1cdfd` |
| `scripts/installer/platform_windows.go` | `18a267d4af388dd5bc0b7cebb602e71cab6635a7b1e2b94d6d70f2cb2a5dd6aa` |
| `scripts/installer/ui.go` | `5d32b0003c48c7ae1632e33104938ac8400b41478afd222171eeb6ee59dcab5c` |
| `tests/support.py` | `5b2f2bc1980e64686d2b30c2e3529c67e8fe6afb7f2497ddd1f32455e6c5a575` |
| `tests/test_build.py` | `cdac9ee418eae52cf29cc4c585d9306dcf8079747469ea6d999d67f691e21f84` |
| `tests/test_installer_test.go` | `9ad228bd5ba0c5a04c4d01725bce85306102a08d697132a7b916d14dcf44e95e` |

## 6. Repository, submodules, and dirty-tree status

Root branch: `main`.
Root HEAD: `75d2194642a837583324d6bc351464b753e20f1b`.

Each row has the same root gitlink, worktree HEAD, and locally stored `origin/main` value.
The audit did not fetch authenticated remotes. A local remote-tracking ref does not prove current remote state.

| Submodule | Gitlink = HEAD = local `origin/main` |
| --- | --- |
| `plugins/codex-candy-eval` | `8e7d503f45a36a737035fd6b096a0bc74e6c8085` |
| `plugins/gemini-decisions` | `85423e0ceaf7d58ea7c16642b3f942cb901b5394` |
| `plugins/gemini-signature-rectifier` | `b28fceb6994336fb5584644552ab0d543e6538f2` |
| `plugins/sub2api-plugin-template` | `91eed2979dd55bd7c2cbf6612c0a0156ad1806be` |
| `plugins/sub2api-quota-extension` | `0304d2a6b900b885f4c9cde084b8ef8997102a8b` |

All five submodule worktrees were clean at the inventory snapshot and final check.
The final root tracked-file diff was empty.
The root had these existing untracked directory groups:

- `.trellis/tasks/12-02-adapt-plugins-v0-2-27/`
- `.trellis/tasks/12-02-mistral-vibe-acp-plugin/`
- `.vscode/`

The adaptation group contained `task.json`, `prd.md`, `check.jsonl`, `implement.jsonl`, and its worker briefs.
The companion `research/v0-2-27-functional-conflict-audit.md` appeared during this audit.
The final status also lists this requested report as untracked.
The Mistral group contained `task.json`, `prd.md`, `design.md`, `implement.md`, both JSONL context files, and its research documents.
Its research files included `dsh-mistral-pool-reference.md`, `mistral-acp-protocol-and-gateway.md`, and `mistral-models-catalog-2026-12.md`.
They also included `mistral-vibe-quota-and-http-api.md`, `patch-coexistence-map.md`, `sub2api-repo-and-plugin-patterns.md`, and `sub2api-v0226-hooks-and-fallback.md`.
The `.vscode/` group contained `settings.json`.
These paths belong to task coordination or parallel work. The audit did not edit them.

## 7. Open questions and risks

The adaptation owner must handle the two textual rebases and the two Decisions moderation integrations together.
An unchanged-case rebase compiles but still leaves D1 and D2.
Clarify the Decisions spec's unconditional before-scheduling statement against native deferred account-exclusion behavior before implementation acceptance.

All five candidates passed backend compilation, unit-tag vet, staged plugin tests, i18n, and frontend type checks.
The standalone Decisions and combined candidates passed their unfiltered five-package suites and explicit route-coverage tests.
The two added counterexamples failed on the textual rebase and passed after the temporary D1 and D2 fixes.
The adaptation owner must integrate those fixes and regression tests into the repository patch and test files.
The owner must then validate the final adapted candidate. The proof candidate received only the two focused regression tests.

Release acceptance still needs the final adapted patches and version-pin updates.
This audit does not supply an embedded frontend release build, installer execution, browser acceptance, or a cross-platform release matrix.

Do not change parallel Mistral task targets or add its future plugin to this snapshot's inventory.
The current inventory and build-kit parity cover the five checked-out submodules only.

Temporary work used `/tmp/sub2api-v0227-patch-audit-fRxJCF` and `/tmp/sub2api-v0227-patch-audit-Hku4ef`.
The host restarts removed both trees. No completed check log from those directories remains available on disk.
The final recovery used `/tmp/sub2api-v0227-patch-audit-1rSaMe`.
All audit check processes finished before cleanup.
The environment's deletion hook required macOS Trash, so `/usr/bin/trash` moved the final temporary tree there.
The audit confirmed that all three temporary paths were absent after cleanup.
The audit starts no subagents and sends its final result only to the current callback terminal.

## 8. Moderation gate and fast-path parity

This follow-up inspected raw source at commit `4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5` with unauthenticated `curl`.
It used no clone. The three requested files are:

- [Moderation extraction](https://raw.githubusercontent.com/Wei-Shaw/sub2api/4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5/backend/internal/service/content_moderation_input.go).
- [Selected-account moderation gate](https://raw.githubusercontent.com/Wei-Shaw/sub2api/4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5/backend/internal/handler/content_moderation_account_gate.go).
- [Native System One handler](https://raw.githubusercontent.com/Wei-Shaw/sub2api/4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5/backend/internal/handler/gateway_systemone.go).

The audit also read [content_moderation.go](https://raw.githubusercontent.com/Wei-Shaw/sub2api/4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5/backend/internal/service/content_moderation.go) to resolve the post-switch `Normalize` call.
The results below trace source branches. They add no new runtime-test claim to Section 2.

### Both text outputs must retain literal reminder text for Decisions

**Confirmed:** copying `geminidecisions.ExtractText(root)` into `parts` and non-nil `keywordParts` matches TypeSafe System One's output policy.
Both protocols treat literal `<system-reminder>` text as client text.
The extraction fields remain protocol-specific. This parity does not permit replacing the Decisions extractor with the System One extractor.

`extractContentModerationInputFast` allocates `kwParts` only when `includeKeywords` is true, at `content_moderation_input.go:36`.
It calls the shared core with `filterReminders=true`, then independently joins and normalizes `kwParts` at line 43.
The core's protocol switch does not derive keywords from the final `parts` slice.

| Protocol branch | Semantic `parts` | `keywordParts` |
| --- | --- | --- |
| TypeSafe System One, line 69 | Uses a new collector with `filterReminders=false`. Literal reminder text remains. | The same collector receives the keyword pointer and records the same text. |
| Anthropic, OpenAI Chat/Responses/Images, Gemini, and default | Use the core collector's `filterReminders` value. With filtering enabled, `addModerationText` omits a text chunk containing `<system-reminder>`. | `addModerationText` appends text before that reminder check. Keywords retain the omitted chunk. |
| Decisions with the proposed D2 fix | Uses the existing text-only `ExtractText` result directly. Literal reminder text remains. | Copies the same result when the pointer is non-nil. |

`addModerationText` trims and rejects empty text at line 514.
It appends keywords at line 519, checks reminder filtering at line 522, and appends semantic text at line 525.
Anthropic also has a prefix-specific reminder check at lines 250 and 267. That path preserves keyword text through `addKeywordOnlyText`.
System One deliberately bypasses both reminder filters through its collector at line 72.

After the switch, lines 78–84 join semantic text, normalize whitespace, normalize images, and optionally call `out.Normalize()`.
That final call does **not** remove reminder text.
`ContentModerationInput.Normalize`, at `content_moderation.go:344`, normalizes whitespace and limits semantic text to 12,000 runes.
The limit is defined at line 64. The keyword return at `content_moderation_input.go:43` has no equivalent rune limit.
Thus, both outputs contain the same selected text before the common semantic length limit.

The proposed direct append preserves this TypeSafe policy without changing other protocol branches.
Do not route native Decisions text through the core collector with `filterReminders=true`.
That would introduce reminder removal that neither the old Decisions branch nor the TypeSafe branch performs.
The companion functional audit's Section 3 A1 test suggestion must also change: Decisions should retain literal reminders in both outputs.

### The gate remains correct across failover-loop re-entry

`deferAccountModerationIfNeeded` stores one pending object in the Gin context at `content_moderation_account_gate.go:68`.
It copies the original request body and group ID before storage.
`checkSelectedAccountModeration` does not delete that pending object when an account is excluded or a check completes.

The account-exclusion check runs at line 144, before the mutex and cached-result check.
The first non-excluded account sets `checkInput.AccountID` at line 155 and runs moderation at line 156.
It sets `checkedNonExcl=true` at line 157, including when moderation returns nil.
Later non-excluded selections return `cachedDecision` at line 151 without another moderation call.

| Selection sequence for one unchanged request | Result from the gate |
| --- | --- |
| Excluded A fails over to non-excluded B | A returns nil before the cache changes. B runs moderation with B's account ID. |
| Non-excluded A passes, then fails over to non-excluded B | A stores an allow decision. B reuses it. The rejection helper accepts `AllowNextStage=true`. |
| Non-excluded A returns nil, then fails over to B | The checked flag remains true. B reuses the nil result. |
| Non-excluded A passes, then fails over to excluded B | B returns nil from the exclusion check before it reads the cache. |
| Non-excluded A blocks | The rejection helper writes the error and returns true. The handler returns, so forwarding and failover do not start. |

The cache belongs to the request, not to each selected account.
The moderation call and its evidence use the first checked non-excluded account ID.
For static Decisions requests, keep the pending object across loop iterations and call the gate on every successful selection.
Do not reset it for ordinary account failover.
The separate WebSocket reset at line 78 handles changed replay payloads. Decisions does not use that path.

### Rejection releases only the callback supplied by its caller

`rejectSelectedAccountIfModerated`, at `content_moderation_account_gate.go:208`, first checks the selected account.
If the decision is nil or allows the request, it returns false without calling the release callback or error writer.
For a rejecting decision, it calls a non-nil release callback at line 219.
It then calls a non-nil error writer at line 222 and returns true.
The caller must immediately return. The helper does not itself abort the handler or start failover.

`selectionReleaseFunc`, at line 190, returns `selection.ReleaseFunc` only when `selection.Acquired` is true.
Otherwise it returns nil, because no account-slot wait has acquired a slot yet.
The rejection helper has no internal once-only guard. Its rejecting branch calls the supplied callback once per invocation.
An immediate caller return prevents the later forwarding path from releasing the same slot again.

The earlier proof candidate instead passes its current wrapped `accountRelease` after any wait has acquired a slot.
That releases the acquired slot on rejection and proves the D1 repair.
Its position differs from native System One and can delay a moderation rejection until after a slot wait.

### Use the native order for the final Decisions integration

The native System One order is exact:

1. Validate the request and platform, then call `checkSecurityAudit` at `gateway_systemone.go:77`.
2. Set request metadata and pricing, then resolve channel mapping at lines 82–88.
3. Acquire the user slot, check billing, and reserve the balance at lines 91–122.
4. Enter the failover loop and call `SelectAccountWithLoadAwareness` at line 129.
5. Assign `account := selection.Account` at line 163.
6. Call `rejectSelectedAccountIfModerated` with `selectionReleaseFunc(selection)` at line 164.
7. Assign `accountRelease`, then acquire an account slot if needed at lines 168–180.
8. Call `GatewayProfitControlVetoLatest` at line 184. Release and continue if profit admission rejects the account.
9. Assign `account = latest`, wrap the release callback, and call `setOpsSelectedAccount` at lines 197–199.
10. Forward at line 203, release at line 205, and process failover at lines 209–225.

The Decisions patch performs its route-specific `checkSecurityAudit` before `serveDecisions`, at patch lines 105 and 159.
Its shared loop selects at patch line 245 and assigns the account at line 265.
It then acquires the account slot, revalidates profit, checks Decisions eligibility, records the selected account, and forwards.
The existing patch omits step 6.
The earlier proof inserts the gate after eligibility, immediately before `setOpsSelectedAccount` at patch line 306.

For native parity, insert the following block immediately after `account := selection.Account`.
Place it before `accountRelease := selection.ReleaseFunc` and any account-slot wait:

```go
writeAuditError := googleSecurityAuditError
if req.systemOne {
    writeAuditError = h.anthropicSecurityAuditError
}
if rejectSelectedAccountIfModerated(c, account.ID, selectionReleaseFunc(selection), writeAuditError) {
    return
}
```

Keep the existing profit revalidation, Decisions eligibility check, slot-release paths, and failover policy after this block.
This replaces the earlier placement recommendation, while preserving its successful focused-test evidence.
It also matches native timing: moderation can reject before a waiting slot or later profit veto.
The final adaptation should cover both failover sequences above, rejection-release counts, and literal reminders in both extraction outputs.

The follow-up temporary directory was `/tmp/sub2api-v0227-moderation-parity-YmmXwX`.
The audit moved it to macOS Trash and confirmed that its original path was absent.
