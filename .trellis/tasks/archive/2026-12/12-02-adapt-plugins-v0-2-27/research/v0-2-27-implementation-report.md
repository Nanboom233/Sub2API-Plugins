# Sub2API v0.2.27 Adaptation Implementation Report (Steps 1–5)

Date: 2026-12-03 (Asia/Shanghai)
Base upstream target: `Wei-Shaw/sub2api` `v0.2.27` (peeled commit `4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5`, cloned unauthenticated with `credential.helper=` and `GIT_TERMINAL_PROMPT=0`).
Scope executed: Steps 1–5 of `implement.md`. Step 6 (`README.md`, `plugins/sub2api-plugin-template/README.md`, `.trellis/spec/backend/*.md`) intentionally untouched for the main agent.

## 1. Files Modified

| Repository | File | Change |
| --- | --- | --- |
| root | `.github/workflows/build.yml` | Updated `default: v0.2.26` -> `default: v0.2.27` at line 11. |
| `plugins/codex-candy-eval` | `.github/workflows/build.yml` | Updated `default: v0.2.26` -> `default: v0.2.27` at line 11. |
| `plugins/codex-candy-eval` | `tests/native_inspection_fixture.py` | Updated 4 binary candidate paths (`lines 48-51`) from `v0.2.26` to `v0.2.27`. |
| `plugins/gemini-decisions` | `.github/workflows/build.yml` | Updated `default: v0.2.26` -> `default: v0.2.27` at line 11. |
| `plugins/gemini-decisions` | `patches/gemini-decisions.patch` | Rebased `content_moderation_input.go` (`A1 + D2`) into `extractContentModerationInputCore` populating `parts` and non-nil `keywordParts`; added `D1` `rejectSelectedAccountIfModerated(c, account.ID, selectionReleaseFunc(selection), writeAuditError)` in `serveDecisions` immediately after `account := selection.Account`; updated `billing_service.go` line offsets to `v0.2.27`. Retains 10 file sections and 18 hunks. |
| `plugins/gemini-decisions` | `tests/test_gemini_decisions_service_test.go` | Extended `TestGeminiDecisionsModerationTextOnly` to assert `extractContentModerationInputFast("gemini_decisions", body, true, false)` populates both semantic and keyword outputs, retains literal `<system-reminder>` text, excludes media `data`/`uri`, and returns empty keywords when `includeKeywords=false`. |
| `plugins/gemini-decisions` | `tests/test_gemini_decisions_handler_test.go` | Extended `decisionsGatewayOptions` / `useDecisionsGateway` with optional multi-account list and `ConcurrencyCache`, and added `TestGeminiDecisionsDeferredModerationGate` (8 subtests across native `/v1beta/decisions` Google envelope and bridged `/v1/systemone` Anthropic envelope: excluded allow, non-excluded 403 + exact single slot release, excluded->non-excluded failover block, allowed non-excluded->non-excluded failover cached allow reuse). |
| `plugins/gemini-signature-rectifier` | `.github/workflows/build.yml` | Updated `default: v0.2.26` -> `default: v0.2.27` at line 11. |
| `plugins/sub2api-plugin-template` | `.github/workflows/build.yml` | Updated `default: v0.2.26` -> `default: v0.2.27` at line 11. |
| `plugins/sub2api-quota-extension` | `.github/workflows/build.yml` | Updated `default: v0.2.26` -> `default: v0.2.27` at line 11. |
| `plugins/sub2api-quota-extension` | `patches/quota-extension.patch` | Rebased `CreateAccountModal.vue` `resetForm()` (`A2`) retaining both native threshold resets and `quotaScript.value = ''`; all other 98 hunks byte-identical. Retains 32 file sections and 99 hunks. |
| `plugins/sub2api-quota-extension` | `tests/test_quota_editor.test.ts` | Extracted shared `clickButton` helper and added `CreateAccountModal` `resetForm()` regression case verifying `quotaScript` resets to `''`, native threshold override resets to unchecked + `100`, and both fields are omitted on submit, unmounting in `finally`. |

Unchanged / untouched verification:
- `plugins/codex-candy-eval/patches/*.patch` and `plugins/gemini-signature-rectifier/patches/*.patch`: byte-identical to `HEAD`.
- `README.md`, `plugins/sub2api-plugin-template/README.md`, `.trellis/spec/`, `.trellis/tasks/12-02-mistral-vibe-acp-plugin/`, `.vscode/`: untouched.

## 2. Patch Apply, Whitespace, and Build-Kit Parity (AC1, AC5)

- Pristine `v0.2.27` (`4f41f253`) `git apply --binary --check`:
  - Standalone `gemini-decisions.patch`: PASS (10 file sections, 18 hunks)
  - Standalone `gemini-signature-rectifier.patch`: PASS
  - Standalone `quota-extension.patch`: PASS (32 file sections, 99 hunks; byte-exact tree match against merged `v0.2.27` candidate)
  - Combined sequence (`codex-candy-eval` -> `gemini-decisions` -> `gemini-signature-rectifier` -> `sub2api-quota-extension`): PASS (only pre-existing 3 Codex `0003-vendor-assets.patch` trailing-whitespace warnings; `git diff --check` on combined applied tree exited `0`).
- Shared build-kit SHA-256 parity across all 6 repositories (root + 5 submodules): all 13 files identical.
  - `.github/workflows/build.yml` SHA-256: `fbc227df2458804d678a208c6bdf6cc5d278232efb565d15b9efc90305241af9`
  - Other 12 build-kit files unchanged from baseline audit hashes.

## 3. Unfiltered 5-Package Decisions Gate (AC2)

Ran inside isolated pristine `v0.2.27` tree with all 5 Decisions test suites staged:
- `go vet -mod=readonly -tags=unit ./internal/pkg/geminidecisions ./internal/service ./internal/handler ./internal/server/routes ./internal/securityaudit`: PASS
- Focused verification (`TestGeminiDecisionsModerationTextOnly`, `TestGeminiDecisionsDeferredModerationGate` all 8 subtests, `TestEveryGatewayPOSTRouteIsClassifiedForPromptAuditCoverage`): PASS
- Unfiltered `go test -mod=readonly -tags=unit -count=1 -p 2` across all 5 packages:
  - `internal/pkg/geminidecisions`: PASS (`0.528s`)
  - `internal/securityaudit`: PASS (`1.107s`)
  - `internal/server/routes` (includes `TestEveryGatewayPOSTRouteIsClassifiedForPromptAuditCoverage`): PASS (`11.229s`)
  - `internal/handler` (includes `TestGeminiDecisionsDeferredModerationGate`): PASS (`67.634s`)
  - `internal/service` (includes extended `TestGeminiDecisionsModerationTextOnly`): PASS (`273.899s`)

## 4. Build Gates (AC2, AC3, AC4)

All 3 builds ran serially with `PYTHONDONTWRITEBYTECODE=1`, `python3 -B`, and credential helper disabled (`GIT_CONFIG_COUNT=1 GIT_CONFIG_KEY_0=credential.helper GIT_CONFIG_VALUE_0= GIT_TERMINAL_PROMPT=0`):

| Build | Command | Exit | Key Test Results | Artifacts & Darwin `arm64` `-version` |
| --- | --- | ---: | --- | --- |
| Decisions standalone (`plugins/gemini-decisions`) | `UPSTREAM_TAG=v0.2.27 python3 -B scripts/build.py` | 0 | `check:i18n` (3), `vue-tsc -b`, `vite build`, 5 Decisions Go suites (64 top-level cases), `test_build.py` (4), `test_installer_test.go` | 10 binaries in `plugins/gemini-decisions/dist/build/`; `Sub2API 0.2.27` |
| Quota standalone (`plugins/sub2api-quota-extension`) | `UPSTREAM_TAG=v0.2.27 python3 -B scripts/build.py` | 0 | `check:i18n` (3), `vue-tsc -b`, `vite build`, 4 Quota Go suites, 3 Vitest files / 25 tests (`test_quota_editor.test.ts` 4, `test_usage_cell.test.ts` 17, `test_usage_batch.test.ts` 4), `test_build.py` (4), `test_installer_test.go` | 10 binaries in `plugins/sub2api-quota-extension/dist/build/`; `Sub2API 0.2.27` |
| Combined root | `env -u UPSTREAM_TAG python3 -B scripts/build.py` | 0 | Auto-selected `v0.2.27`; `check:i18n` (3), `vue-tsc -b`, `vite build`, all 4 plugins' Go suites, Codex `test_ui.cjs`, Rectifier Vitest (2), Quota Vitest (25), `test_build.py` (4), `test_installer_test.go` | 10 binaries in `dist/build/`; `Sub2API 0.2.27` |

All 30 published binaries across the 3 `dist/build/` trees have mtimes strictly newer than the newest edited source file.

## 5. Chromium UI Gate at 1440×900 (AC6)

Launched `./dist/build/darwin-arm64/sub2api-plugins-v0.2.27-darwin-arm64` in an isolated `/tmp` `DATA_DIR` and dedicated process group (serving its embedded frontend directly; CDP `Fetch` mocked only `/setup/status` and `/api/v1/*` JSON). Tested all 4 combinations (`en/light`, `en/dark`, `zh/light`, `zh/dark`) in headless Google Chrome at `1440×900` and visually inspected rendered PNGs:

| Combo | Theme class | Console / Page Errors | Overflow (`scrollWidth`/`innerWidth`) | Accounts Quota Cells & Reset Tooltip Hover | `CreateAccountModal` Controls & Close/Reopen Reset |
| --- | --- | ---: | --- | --- | --- |
| `en` / `light` | `dark=false` | 0 | `1440 / 1440` (table & modal) | `5h`/`1d`/`7d` + `USD 42.50`, `credits 0.00`, amber `HTTP 403`; hover tooltip `Resets 12/03/2026, 03:57` (`opacity: 1`) | Native threshold override (`75`) + `QuotaScriptEditor` rendered cleanly; close/reopen reset script -> `""`, toggle -> `false`, default value -> `"100"` |
| `en` / `dark` | `dark=true` | 0 | `1440 / 1440` (table & modal) | Same assertions + hover tooltip (`opacity: 1`) | Same assertions PASS |
| `zh` / `light` | `dark=false` | 0 | `1440 / 1440` (table & modal) | Same assertions + hover tooltip `2026/12/03 03:57 重置` (`opacity: 1`) | Same assertions PASS |
| `zh` / `dark` | `dark=true` | 0 | `1440 / 1440` (table & modal) | Same assertions + hover tooltip `2026/12/03 03:57 重置` (`opacity: 1`) | Same assertions PASS |

Note: the initial run caught a script bug where `form#create-account-form textarea` selected the `Notes` textarea instead of `QuotaScriptEditor`; the harness was corrected to target `form#create-account-form div.grid > pre[aria-hidden="true"] + textarea`, re-run across all 4 combinations, and confirmed visually on screenshots of both the native threshold controls and `QuotaScriptEditor`.

## 6. Cleanup and Hygiene

- Both Chromium and the Darwin Sub2API server were terminated by exact process group (`-pid`), verified absent via `ps`.
- Temporary tree `/tmp/sub2api-v0227-impl-XgQzVz` moved to Trash via `/usr/bin/trash` and verified absent.
- Zero `__pycache__` or `.pyc` files created under `scripts/`, `tests/`, or `plugins/` (the only pre-existing `__pycache__` is under `.trellis/scripts/common/` from Trellis hooks).
- Zero git commits, pushes, `gh` calls, or GitHub credential reads performed.

## 7. Post-Review Cleanup Addendum (2026-12-03)

- Removed single-call constructor `newDecisionsSlotTracker()` in `plugins/gemini-decisions/tests/test_gemini_decisions_handler_test.go`, inlined `&decisionsSlotTracker{fakeConcurrencyCache: &fakeConcurrencyCache{}, acquired: map[int64]int{}, released: map[int64]int{}}` inside `TestGeminiDecisionsDeferredModerationGate`, and formatted with `gofmt`.
- Re-ran the two affected builds serially (unauthenticated, `python3 -B`, `PYTHONDONTWRITEBYTECODE=1`):
  - `plugins/gemini-decisions` standalone (`UPSTREAM_TAG=v0.2.27 python3 -B scripts/build.py`): exit `0`, 10 binaries published, Darwin `arm64` `-version` = `Sub2API 0.2.27`, oldest binary `326.9s` newer than `test_gemini_decisions_handler_test.go`.
  - Root combined (`env -u UPSTREAM_TAG python3 -B scripts/build.py`): exit `0`, 10 binaries published, Darwin `arm64` `-version` = `Sub2API 0.2.27`, oldest binary `770.6s` newer than `test_gemini_decisions_handler_test.go`.
- Verified `0` `__pycache__`/`.pyc` entries across `scripts/`, `tests/`, and `plugins/`. Quota standalone build and Chromium UI gate remain valid (zero production/Quota/frontend edits).
