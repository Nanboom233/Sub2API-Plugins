# Sync Other Sub2API Plugins to Upstream `v0.2.29`

- **Parent task**: `.trellis/tasks/12-02-mistral-vibe-acp-plugin` (already synced to `v0.2.29` and Go `1.27.5`)
- **Upstream target**: `Wei-Shaw/sub2api v0.2.29` (commit `b0d97176144fddc6e860a011bb43e10397650165`, Go `1.27.5`)
- **User-selected decisions**:
  - **Decision 1 (`gemini-decisions` `/v1/systemone`)**: Option A (`GD-A1-2`) — narrow `/v1/systemone` in `routes/gateway.go` only + 1-sentence spec update to `.trellis/spec/backend/gemini-decisions.md:103`.
  - **Decision 2 (`codex-candy-eval` `ollama_cloud` alignment)**: Option A (`CC-A1` + `CC-A2` + `CC-A3`) — fix multi-protocol key-leak sender via upstream native helpers, guard `ollama_cloud` pricing gate, and add `PlatformOllamaCloud` model fallback + label.

## Goal

Synchronize the remaining registered Sub2API plugin submodules (`plugins/gemini-decisions`, `plugins/sub2api-quota-extension`, `plugins/codex-candy-eval`, `plugins/gemini-signature-rectifier`, `plugins/sub2api-plugin-template`) and root `.github/workflows/build.yml` from `v0.2.27` / Go `1.27.4` to `Wei-Shaw/sub2api v0.2.29` / Go `1.27.5` using function-driven verification, zero breaking changes towards upstream Sub2API, and verified 5-plugin coexistence with `plugins/sub2api-mistral-provider`.

## Requirements

1. **`plugins/gemini-decisions`**:
   - Eliminate valid-body HTTP 404 on `/v1/systemone` for mixed `["gemini", "typesafe"]` Composite Account Pools and block solo wildcard `"*"` Gemini claims from hijacking `/v1/systemone`, using a `routes/gateway.go`-only narrowing helper (`GD-A1-2`).
   - Preserve upstream `account == nil` and `GenericCompositePoolActive` guards in `gateway_forward.go`, re-anchor `billing_service.go` (`isGPTImage26Model`) and `routes/gateway.go` (`/messages`), add valid-body `/v1/systemone` route tests, and bump `.github/workflows/build.yml` to `v0.2.29` / Go `1.27.5`.
   - Update `.trellis/spec/backend/gemini-decisions.md:103` (1 sentence, user-approved) to document `v0.2.28+` mixed TypeSafe+Gemini Composite behavior.
2. **`plugins/sub2api-quota-extension`**:
   - Place `EditAccountModal.vue` H5 before `v0.2.29`'s `auto_reset_credit_*` sanitizer (`L6713`) so upstream `EditAccountModal.spec.ts` passes with zero duplicated key deletions (`QE-A1-1`).
   - Move `admin_account.go` H5 after upstream probe cleanup (`L921`), removing duplicated `UpstreamBillingProbe*` deletions (`-5` net lines) so single-account `ProxyID`-only edits clear `apikey_quota_*` pauses, and add a focused regression test (`QE-A2-1`).
   - Update `AccountUsageCell.vue` H1/H2 from `account.ollama_cloud_usage?.eligible` to `account.ollama_cloud_usage` (`QE-A3-1`).
   - Adapt the 4 conflicting upstream `AccountUsageCell.spec.ts` assertions (Option 2: `L197` expects `3` for `apikey`, `L236` `it.skip.each([false, true])`, `L2377` expects `toHaveBeenCalledWith(4002)` -> `99 passed | 2 skipped | 0 failed`), and document the scoped exception in `.trellis/spec/backend/api-key-quota.md` and `quality-guidelines.md`.
   - Re-anchor remaining 4 failing hunks (`scheduler_cache.go`, `admin_account.go` H3/H7/H11), preserve all 3 `d = 4` boundaries with `sub2api-mistral-provider`, and bump `.github/workflows/build.yml` to `v0.2.29` / Go `1.27.5`.
3. **`plugins/codex-candy-eval`**:
   - Eliminate third-party API-key leaks to `api.anthropic.com`, `api.openai.com`, and `generativelanguage.googleapis.com` by deleting custom `buildAnthropicMessagesEvalURL` and dead OAuth `baseURL != ""` code, reusing upstream same-package native URL/normalizer helpers (`CC-A1`), restricting the empty-`base_url` `"https://api.openai.com"` fallback strictly to `credentialAccount.IsOpenAI()` (`C1`), and rejecting non-`PlatformGemini` empty `base_url` in `sendCodexGeminiEvaluation` (Blocker 1: `PlatformAntigravity` on `gemini-*` / legacy `upstream`), with regression tests.
   - Guard degraded `model_mapping` blacklist mutation with `&& !account.IsOllamaCloud()` to avoid breaking `v0.2.28`'s pricing gate, with a skip test (`CC-A2`).
   - Add `PlatformOllamaCloud` fallback in `fallbackCodexEvalModels` (reusing upstream helpers) and `ollama_cloud: "Ollama Cloud"` in `PLATFORM_LABELS` (`CC-A3`).
   - Refresh `0004`/`0007` offsets for zero-offset apply on `v0.2.29`, bump `tests/native_inspection_fixture.py` (`v0.2.29`), and bump `.github/workflows/build.yml` to `v0.2.29` / Go `1.27.5`.
4. **`plugins/gemini-signature-rectifier`**:
   - Refresh patch offsets for zero-offset apply on `v0.2.29` (zero functional changes) and bump `.github/workflows/build.yml` to `v0.2.29` / Go `1.27.5`.
5. **Root & `plugins/sub2api-plugin-template`**:
   - Bump `.github/workflows/build.yml` L11 (`v0.2.29`) and L73 (`"1.27.5"`) in root and `plugins/sub2api-plugin-template`.

## Constraints

- **NO BREAKING CHANGES TOWARDS Sub2API** (`.trellis/spec/backend/quality-guidelines.md`): zero modifications to upstream struct layouts (`CompositeModelOwnership`), zero broken upstream unit or frontend tests, zero new patched upstream files.
- **No edits** to `.gitmodules`, `scripts/build.py`, `tests/support.py`, or `tests/test_build.py`. Approved documentation syncs cover the 9 `.trellis/spec/backend/*.md` files, root `README.md`, and `plugins/sub2api-plugin-template/README.md` (user-approved `同步spec build` / `B-1`). Approved Mistral post-audit fixes are tracked in parent task `.trellis/tasks/12-02-mistral-vibe-acp-plugin`.
- **No git commit/push** without explicit user approval; pre-existing uncommitted build-kit edits (`scripts/build.py`, `tests/support.py`, `tests/test_build.py`) stay intact.
- **English ASD-STE100 comments** (`0` new CJK comments) and clean `-U3` LF-only patches.

## Acceptance Criteria

- [ ] **AC1 (Zero-Offset Standalone Apply)**: Every updated plugin applies cleanly (`git apply --check --binary`) with `0` offsets / `0` fuzz on pristine `v0.2.29` (`b0d97176`).
- [ ] **AC2 (Standalone Tests Pass on `v0.2.29`, Go `1.27.5`)**: Unfiltered plugin Go tests, affected upstream Go tests (`TestCompositePool*`, `TestEveryGatewayPOSTRouteIsClassifiedForPromptAuditCoverage`, `account_repo_upstream_billing_probe_update_test.go`), Node (`test_ui.cjs`), and Vitest suites (plugin + upstream `EditAccountModal.spec.ts` and `AccountUsageCell.spec.ts` at `99 passed | 2 skipped | 0 failed`) all pass with zero failures.
- [ ] **AC3 (4-Plugin Root Build)**: `tests/test_build.py` (`4/4`) and root `UPSTREAM_TAG=v0.2.29 scripts/build.py` pass cleanly on `v0.2.29`.
- [ ] **AC4 (5-Plugin Bidirectional Coexistence with Mistral)**: All 5 business plugins (`codex-candy-eval`, `gemini-decisions`, `gemini-signature-rectifier`, `sub2api-quota-extension`, `sub2api-mistral-provider`) apply cleanly in BOTH orders (`4-registered -> mistral` and `mistral -> 4-registered`) on a temporary `v0.2.29` tree, and pass `go vet` + `go test -race -count=1` on all touched packages (`routes`, `service`, `repository`, `handler`, `handler/admin`, `codexeval`).
- [ ] **AC5 (Gate 2 Independent Review)**: Fresh zero-context `trellis-check` passes with `0` blocking issues, verified net line deltas, verified spec parity on `gemini-decisions.md:103`, and clean workspace hygiene.

## Out of Scope

- Registering `plugins/sub2api-mistral-provider` in `.gitmodules` or creating/pushing any GitHub remote (`AT1-1`).
- Unapproved edits to `.trellis/spec/*` or `README.md` beyond the user-approved `v0.2.29` sync (`B-1`), and unapproved feature/product-scope changes (`H1` Ollama recovery guard, `M2`, `L1`, Grok `x.ai` default eval, TypeSafe scope removal).
- `GD-A2`, `QE-A4`, `QE-A5`, `CC-A4`, `CC-A5`, and adding `mistral` to `codex-candy-eval` `PLATFORM_LABELS`.
- Live multi-turn tool-calling test on `mistral-custom` (deferred until after user deploys the rebuilt `v0.2.29` binaries).
