# Adapt Plugins to Sub2API v0.2.26

## Goal

Restore clean standalone and combined plugin builds, unit and UI checks, CI default tags, documentation examples, and backend specifications on upstream Sub2API `v0.2.26`. Add no compatibility shims or version gates.

## Confirmed Facts

Evidence: [upstream and patch audit](research/v0-2-26-upstream-and-patch-audit.md), [quota functional conflict audit](research/v0-2-26-quota-functional-conflict-audit.md).

- Upstream `releases/latest` is `v0.2.26` (published `2026-11-28T08:23:08Z`). The annotated tag object is `bb3690b32171c0f6003b55e00ddb66a8026bbcdb`. The peeled commit is `9494105c7e350937a61bd78b3f913a5a10867f58`. The range from `v0.2.25` (`348997267d756eab5729bb6b78a275a15d18796a`) has 152 commits, 201 files, and `+10,030/-1,110` lines.
- The toolchain and dependencies are unchanged: `backend/go.mod` keeps `go 1.27.4`, and `go.sum`, `frontend/package.json`, and `pnpm-lock.yaml` have no diff. `backend/cmd/server/VERSION` at `v0.2.26` contains `0.2.25`. `scripts/build.py` injects `0.2.26` through `-ldflags`. The shared build kit needs no change.
- `plugins/codex-candy-eval` (7 patches) and `plugins/gemini-signature-rectifier` apply cleanly, both standalone and combined. Go build, `go vet -tags=unit`, staged Go tests (Codex 44 cases, Gemini 17 cases), i18n, and `vue-tsc --noEmit` pass. Upstream `a0522fae` (`response.incomplete` on length truncation) already reaches Codex evaluation through `account_codex_eval_service.go:680` and `codexeval/model.go:282,293`.
- `plugins/sub2api-quota-extension/patches/quota-extension.patch` (32 file sections, 99 hunks, `+1805/-49`) rejects 5 hunks in 4 files. Combined application adds no further rejections:
  1. `backend/cmd/server/wire_gen.go:211`: upstream `8decae97` adds `opsService` to `ProvideAccountUsageService`.
  2. `backend/internal/service/account_usage_service.go:12`: `8decae97` adds the `sort` import. This causes `undefined: config` (`:360`) and `undefined: url` (`:437`).
  3. `backend/internal/service/wire.go:241`, parameter hunk: `8decae97` adds `opsService *OpsService`.
  4. `backend/internal/service/wire.go:257`, assignment hunk: `8decae97` adds the conditional `opsMonitoring` assignment.
  5. `frontend/src/utils/accountUsageRefresh.ts:73`: upstream `cc2a2616` adds the native `credentials` input for the Gemini tier refresh.
- **Quota functional conflicts (all 152 commits reviewed, plus 7 implicit-dependency checks):** No upstream feature duplicates the plugin's API-key probe, script runtime, `apikey_quota_*` state, or unsupported memoization. No new write path drops quota keys or bypasses `lockAndMergeAccountProbeExtra`. No scheduler path bypasses quota eligibility. No new credential key affects billing identity. No transport, redaction, or DTO contract changed. `account_repo.go`, `scheduler_cache.go`, `admin_account.go`, `account_service.go`, and `account_handler.go` are unchanged between the tags. The audit found two real conflicts:
  - **C1 (`8decae97`, provider boundary):** If the rebase replaces upstream wiring, `opsMonitoring` stays nil, and `account_usage_service.go:1565` silently returns no upstream error counts.
  - **C2 (`cc2a2616`, refresh key):** The patch's early API-key return in `accountUsageRefresh.ts` hides the native Gemini inputs. For a Gemini API-key account without a script and with the same `updated_at`, changes to `tier_id`, `oauth_type`, `project_id`, or `last_used_at` change the pristine key but not the merged key. This was reproduced under Node. `tier_id` changes native Pro RPD from 50 to unlimited (`gemini_quota.go:385`). The `last_used_at` omission already existed in the v0.2.25 patch.
  - With the 5 hunks merged temporarily, the focused quota service and repository tests pass, and the `unit`-tag native statistics, retry, and Gemini tier tests pass.
- The audit found no `v0.2.26` upstream helper that can replace a complete plugin hunk. It rejected these replacements as false simplifications because their contracts differ: `ensureGeminiChatThoughtSignatures` vs the native rectifier; native usage refresh vs the API-key refresh branch; `WindowStats.UpstreamErrors` vs quota limits; `precisePercent` / long-label width vs reset tooltips; `fetchBilling` vs quota requests; group preview vs script draft tests. The only reduction is in the refresh helper: upstream now owns `credentials`, and the API-key branch can reuse the native `credentials` / `extra` bindings (−2 declarations, 0 hunks).
- There are 34 `v0.2.25` pins in 14 active files: five `.github/workflows/build.yml:11` (byte-identical today), root `README.md` (11 lines), `plugins/sub2api-plugin-template/README.md:17`, `plugins/codex-candy-eval/tests/native_inspection_fixture.py:48-51`, and 14 lines in six `.trellis/spec/backend/*.md` files.
- Root HEAD is `84f5f44`. All four submodule gitlinks equal worktree HEAD and remote `main`, and all submodule worktrees are clean. Untracked `.vscode/` exists already.

## Requirements

- **R1 (Quota rebase):** Rebase the 5 rejected hunks of `quota-extension.patch` on pristine `v0.2.26`. Keep upstream `opsService`, its `opsMonitoring` assignment, the `sort` import, and the native Gemini `credentials` / tier inputs. Add quota's `httpUpstream` / `cfg` parameters, the `upstreamHTTP` / `upstreamConfig` field assignments, the `net/url` / `config` imports, the `proxy_id` input, and the API-key refresh branch. The API-key branch reuses the native `credentials` / `extra` bindings instead of declaring its own. Change no other hunk (`R1 -> AC1, AC2, AC3`).
- **R1a (C2 fix):** For a Gemini API-key account without a quota script, the API-key refresh key must change whenever the pristine native key would change, even if `updated_at` stays the same. Reuse the native Gemini key inputs rather than copying a second field list. Script accounts keep their current key, so `last_used_at` changes do not re-run scripts (`R1a -> AC2a`).
- **R1b (Focused tests):** Extend the existing plugin tests; do not add new test files unless no suitable file exists. Cover: (1) Gemini API-key `tier_id` and `last_used_at` invalidation with unchanged `updated_at`, plus script accounts staying stable; (2) `ProvideAccountUsageService` sets both `opsMonitoring` and the quota transport/config. Fix any test compile breaks that the rebase exposes (`R1b -> AC2, AC2a, AC3`).
- **R2 (Unchanged patches):** Keep all Codex and Gemini patch files and tests unchanged. Change only the Codex manual fixture version strings (`R2 -> AC1, AC4`).
- **R3 (Workflow alignment):** Change `default: v0.2.25` to `default: v0.2.26` at `.github/workflows/build.yml:11` identically across the root and the 4 submodules. Keep the 12 other shared build-kit files byte-identical (`R3 -> AC4`).
- **R4 (Docs and fixture):** Change `v0.2.25` to `v0.2.26` in root `README.md` (11 lines), `plugins/sub2api-plugin-template/README.md:17`, and `plugins/codex-candy-eval/tests/native_inspection_fixture.py:48-51` (`R4 -> AC4`).
- **R5 (Spec sync):** After the build gates pass, update the 6 active backend specs to baseline `v0.2.26`. Record that `minimal-linux-delivery.md:78` embeds `0.2.25` in the `v0.2.26` `VERSION` (`R5 -> AC6`).

## Acceptance Criteria

- **AC1:** On pristine `9494105c`, the standalone patch sets for all three plugins and their combined lexical application pass `git apply --binary --check` and `git diff --check` with zero rejected hunks. `quota-extension.patch` still has 32 file sections and 99 hunks. The Codex and Gemini patch files are byte-identical to `HEAD`.
- **AC2:** The generated provider call ends `..., openAIGatewayService, opsService, httpUpstream, configConfig)`. A plugin test proves that `opsMonitoring` and the quota transport/config are all set. `NewAccountUsageService` callers keep their existing contract.
- **AC2a:** A Vitest case proves this for a Gemini API-key account without a script: changing `tier_id` or `last_used_at` with the same `updated_at` changes the key. With a script, changing `last_used_at` does not change the key. The existing API-key snapshot fields and the stale-reply guards still hold.
- **AC3:** A standalone `UPSTREAM_TAG=v0.2.26` quota build and one clean argument-free combined root build (`python3 -B scripts/build.py`) exit `0` and auto-select `v0.2.26`. They pass i18n, `vue-tsc`, Vite, Go unit tests, `go vet`, and the common tests, and they publish all ten executables under `dist/build/`. Darwin `arm64` `-version` reports `0.2.26`.
- **AC4:** All five `build.yml` files have the same SHA-256 and contain `default: v0.2.26`. The 12 other shared build-kit files stay byte-identical across the 5 repositories. No active file outside historical archives and journals still pins `v0.2.25`.
- **AC5:** A Chromium check at 1440×900 (`en`/`zh`, `light`/`dark`) of the built server's accounts table shows: quota usage cells and reset tooltips render, there are zero console or page errors, and there is zero horizontal overflow.
- **AC6:** The active `.trellis/spec/backend/` docs match the verified `v0.2.26` contracts. `.vscode/` is preserved. All temporary trees, processes, and caches that the task created are removed.

## Out of Scope

- Compatibility shims, version checks, fallback interfaces, and new Go or npm dependencies.
- Codex vendor-patch trailing-whitespace warnings (patch lines 238, 290, 354). They exist already and do not reject.
- Replacing captured Codex evaluation identity or context with native gateway prompt updates.
- Historical Trellis archives, journals, and synthetic installer test data (`tests/test_installer_test.go:661`).
- Git commits, pushes, Releases, and GitHub credential use without separate explicit user approval.
