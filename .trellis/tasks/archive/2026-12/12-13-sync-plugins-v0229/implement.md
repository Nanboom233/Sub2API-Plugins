# Implementation Plan: Sync Other Sub2API Plugins to `v0.2.29`

- **Pristine read-only upstream `v0.2.29`**: `<scratch>/upstream-v0229` (`b0d97176144fddc6e860a011bb43e10397650165`, NEVER edit).
- **Temp worktrees**: create isolated copies under `/tmp/v0229-sync-*` (or `<tmp>/.sub2api-v0229-sync-tmp/`), never inside the repo; clean up scratch copies via `/usr/bin/trash` (NEVER `rm -rf`, `pkill`, `killall`, `osascript`). Always use `PYTHONDONTWRITEBYTECODE=1 python3 -B`.
- **Forbidden edits**: `plugins/sub2api-mistral-provider/`, `.gitmodules`, `README.md`, `scripts/build.py`, `tests/support.py`, `tests/test_build.py`, any `.trellis/spec/*` other than `.trellis/spec/backend/gemini-decisions.md:103` (ONLY after explicit user approval). No `git commit`/`push`.

## Wave 1 — Per-Plugin Rebase & Workflow Bumps

1. **`plugins/gemini-decisions`**:
   - Edit `routes/gateway.go` (H1 `/messages` + `GD-A1-2` `narrowCompositeDecisionForSystemOne`), `billing_service.go` (H2 `isGPTImage26Model`), `gateway_forward.go` (H2 after `L1046`) on a fresh `v0.2.29` worktree -> regenerate `patches/gemini-decisions.patch` (`-U3`, LF-only).
   - Update `tests/test_gemini_decisions_routes_test.go` (`L257-259` + valid-body ambiguous/wildcard/solo-exact tests).
   - Bump `plugins/gemini-decisions/.github/workflows/build.yml` L11 `v0.2.29`, L73 `"1.27.5"`.
   - Update `.trellis/spec/backend/gemini-decisions.md:103` (1 sentence per `design.md` Section 1.1; main agent or approved write step).
2. **`plugins/sub2api-quota-extension`**:
   - Rebase on fresh `v0.2.29` worktree applying `QE-A1-1` (`EditAccountModal.vue` H5 before `L6713`), `QE-A2-1` (`admin_account.go` H5 after `L921`, removing duplicated `UpstreamBillingProbe*` deletions), `QE-A3-1` (`AccountUsageCell.vue` H1/H2 drop `?.eligible`), and mechanical re-anchors (`scheduler_cache.go` H1, `admin_account.go` H3/H7/H11), preserving all 3 `d = 4` Mistral anchors -> regenerate `patches/quota-extension.patch` (`-U3`, LF-only).
   - Add single-account `ProxyID`-only clear test in `tests/test_upstream_quota_test.go`.
   - Bump `plugins/sub2api-quota-extension/.github/workflows/build.yml` L11 `v0.2.29`, L73 `"1.27.5"`.
3. **`plugins/codex-candy-eval`**:
   - Rebase on fresh `v0.2.29` worktree applying `CC-A1` (delete `buildAnthropicMessagesEvalURL` & dead OAuth branch; reuse `GetAnthropicProtocolBaseURL`, `nativeAnthropicMessagesURL`, `buildAnthropicMessagesURL`, `GetCNProtocolBaseURL(APIProtocolResponses)`, `normalizeDeepSeekResponsesRequestBody`), `CC-A2` (`&& !account.IsOllamaCloud()`), `CC-A3` (`PlatformOllamaCloud` fallback + `ollama_cloud` label), and offset refresh on `0004`/`0007` -> regenerate ONLY `0004`, `0005`, `0006`, `0007` (`0001`/`0002`/`0003` byte-identical).
   - Add focused regression tests in `tests/test_service_account_codex_eval_service_test.go` and `tests/test_service_codex_inspection_models_test.go`; update `tests/native_inspection_fixture.py:48-51` (`v0.2.29`).
   - Bump `plugins/codex-candy-eval/.github/workflows/build.yml` L11 `v0.2.29`, L73 `"1.27.5"`.
4. **`plugins/gemini-signature-rectifier`**:
   - Refresh `patches/gemini-signature-rectifier.patch` on fresh `v0.2.29` worktree (zero functional changes).
   - Bump `plugins/gemini-signature-rectifier/.github/workflows/build.yml` L11 `v0.2.29`, L73 `"1.27.5"`.
5. **Root & `plugins/sub2api-plugin-template`**:
   - Bump `.github/workflows/build.yml` L11 `v0.2.29`, L73 `"1.27.5"` in both files.

## Wave 2 — Standalone Verification on Pristine `v0.2.29` (Go `1.27.5`)

- Verify `git apply --check --binary -v` yields **0 offsets / 0 fuzz** for every plugin on pristine `v0.2.29`.
- Verify `gofmt -l` empty and `0` unexempted CJK comments in added/modified patch & test lines.
- Run unfiltered tests per plugin:
  - `gemini-decisions`: `go vet -mod=readonly -tags=unit` + `go test -mod=readonly -tags=unit -count=1` on `geminidecisions`, `service`, `handler`, `routes`, `securityaudit` (including upstream `TestEveryGatewayPOSTRouteIsClassifiedForPromptAuditCoverage` & `CompositeModelOwnership` suites).
  - `sub2api-quota-extension`: `go mod verify`, `go test -mod=readonly` on plugin Go suites + upstream `account_repo_upstream_billing_probe_update_test.go`, Vitest on `test_{quota_editor,usage_cell,usage_batch}.test.ts` + upstream `EditAccountModal.spec.ts` & `AccountUsageCell.spec.ts`.
  - `codex-candy-eval`: `go test -mod=readonly` on `codexeval`, `service`, `handler/admin`, `repository` + `node tests/test_ui.cjs`.
  - `gemini-signature-rectifier`: `go test -mod=readonly` + Vitest (`test_rectifier_settings.test.ts`).

## Wave 3 — 4-Plugin Root Combined Build

- Run `PYTHONDONTWRITEBYTECODE=1 python3 -B -m unittest tests/test_build.py` (`4/4`).
- Run `UPSTREAM_TAG=v0.2.29 TMPDIR="<tmp>/.sub2api-v0229-sync-tmp" PYTHONDONTWRITEBYTECODE=1 COPYFILE_DISABLE=1 python3 -B scripts/build.py` (confirm 10 fresh `v0.2.29` combined binaries under root `dist/build/`, `0` `BUILD_INFO.txt`/`._*`/`__pycache__`).

## Wave 4 — 5-Plugin Bidirectional Coexistence & `-race` Check (Including Mistral)

- On an isolated `/tmp/` copy of pristine `v0.2.29`, apply ALL 5 business plugins (`codex-candy-eval`, `gemini-decisions`, `gemini-signature-rectifier`, `sub2api-quota-extension`, `sub2api-mistral-provider`) in **BOTH orders** (`4-registered -> mistral` and `mistral -> 4-registered`).
- Run `go vet` + `go test -race -tags=unit -count=1` on touched packages (`routes`, `service`, `repository`, `handler`, `handler/admin`, `codexeval`), then trash the temp copy via `/usr/bin/trash`.

## Wave 5 — Gate 2 Independent Check (`trellis-check`)

- Dispatch a fresh zero-context `inherit` `trellis-check` subagent to verify scope, net line deltas, native reuse, coexistence `d >= 4`, spec parity (`gemini-decisions.md:103`), build timestamps, and zero regressions.

## Wave 6 — Post-Final-Check Approved Fix (`C1`) & Complete 5-Plugin Release Rebuild (User-Approved 2026-12-13)

- **Authoritative audit**: `research/fix-plan-structural-audit.md` (Section `C1`).
- **Exact approved edit (`plugins/codex-candy-eval` only)**:
  1. `plugins/codex-candy-eval/patches/0004-admin-channel.patch:502` (`backend/internal/service/account_codex_eval_service.go`): replace `if credentialAccount.IsMultiProtocolAPIKey() {` with `if !credentialAccount.IsOpenAI() {` (`0` net lines, `0` new helpers/types).
  2. `plugins/codex-candy-eval/tests/test_service_account_codex_eval_service_test.go`: add 1 focused subtest looping over `PlatformGrok` and `PlatformTypeSafe` (`AccountTypeAPIKey`, empty `base_url`), asserting `"No base URL configured"` and `0` upstream requests (no sender matrix per `native-inspection.md:362`).
- **Locked untouched files in this wave**: `codex-candy-eval` `0001..0003`, `0005..0007`; `gemini-decisions`; `gemini-signature-rectifier`; `sub2api-quota-extension`; all 7 workflows; all `.trellis/spec/*` and `README.md`; `.gitmodules`; `scripts/build.py`; `tests/support.py`; `tests/test_build.py`.
- **Combined 5-plugin rebuild & Gate 2**:
  - After both `C1` and the 5 approved Mistral fixes in parent task `12-02-mistral-vibe-acp-plugin` Section 11 are implemented and verified, run the complete 5-plugin `UPSTREAM_TAG=v0.2.29` build using unmodified `scripts/build.py` in a temp staging root (linking all 5 business plugins), publish the 10 fresh `v0.2.29` binaries to root `dist/build/`, and run fresh zero-context Gate 2 `trellis-check`.
  - Stop before live multi-turn `mistral-custom` testing (deferred until after user deploys the rebuilt binaries).

## Wave 7 — Codex v2 Final Audit Fixes (Blocker 1 + Option 2) & Root 5-Plugin Rebuild (User-Approved 2026-12-13)

- **Authoritative audits**: `research/final-check-codex-v2-verification.md` (Blocker 1) and `research/account-usage-cell-spec-option2-audit.md` (Option 2).
- **Exact approved edits (ONLY 2 patches + 1 Go test + 2 spec lines)**:
  1. `plugins/codex-candy-eval/patches/0004-admin-channel.patch` (`sendCodexGeminiEvaluation:807`, `+3` net lines): reject `credentialAccount.Platform != PlatformGemini && strings.TrimSpace(credentialAccount.GetCredential("base_url")) == ""` with `"No base URL configured for %s account"`. Extend existing Antigravity subtest in `plugins/codex-candy-eval/tests/test_service_account_codex_eval_service_test.go:437-449` with `[]string{"claude-sonnet-4-6", "gemini-3-flash"}` (`+2` net lines).
  2. `plugins/sub2api-quota-extension/patches/quota-extension.patch` (`frontend/src/components/account/__tests__/AccountUsageCell.spec.ts`, `+1` net source line): `L197` -> `type === 'apikey' ? 3 : 2`; `L236` -> 1-line ASD-STE100 comment + `it.skip.each([false, true])`; `L2377` -> `expect(getUsage).toHaveBeenCalledWith(4002)`.
  3. Specs (main agent): `.trellis/spec/backend/quality-guidelines.md:66` (`0` net) and `.trellis/spec/backend/api-key-quota.md:355` (`+1` net).
- **Locked untouched**: all 14 other patches (incl. all 6 `sub2api-mistral-provider` patches and its 10 standalone `dist/build` binaries), all 7 workflows, `README.md`, `.gitmodules`, `scripts/build.py`, `tests/support.py`, `tests/test_build.py`.
- **Rebuild & Gate 2**: rebuild root complete 5-plugin `dist/build/` (`10` fresh `v0.2.29` Go `1.27.5` binaries), trash `.trellis/scripts/common/__pycache__/` and all temp copies via `/usr/bin/trash`, verify `AccountUsageCell.spec.ts` (`99 passed | 2 skipped | 0 failed`) + Go `-race` + 5-plugin coexistence, then run fresh zero-context Gate 2 `trellis-check`.
