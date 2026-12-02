# Implementation Plan: Sub2API v0.2.27 Adaptation

References: [prd.md](prd.md), [design.md](design.md), [upstream and patch audit](research/v0-2-27-upstream-and-patch-audit.md).
Pristine base: `v0.2.27` = `4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5`.
Use unauthenticated public Git/HTTP only (NO `gh`, NO GitHub credentials), isolated `/tmp` trees outside the repo, and `python3 -B`. Leave `.trellis/tasks/12-02-mistral-vibe-acp-plugin/` and `.vscode/` untouched.

## 1. Adapt `plugins/gemini-decisions` (R1, R3 — `trellis-implement` `inherit`)

- [x] Clone pristine `v0.2.27` (`4f41f253`) into a unique `/tmp` tree. Apply `gemini-decisions.patch` with `--reject`.
- [x] Rebase `backend/internal/service/content_moderation_input.go` into `extractContentModerationInputCore` with both `parts` and non-nil `keywordParts` populated from `geminidecisions.ExtractText(root)` per [design.md](design.md) Section 1.
- [x] Integrate `rejectSelectedAccountIfModerated(c, account.ID, selectionReleaseFunc(selection), writeAuditError)` into `serveDecisions` in `backend/internal/handler/gemini_decisions_handler.go` at exact native `gateway_systemone.go:164` order per [design.md](design.md) Section 2.
- [x] Format changed Go files with `gofmt` and re-export `plugins/gemini-decisions/patches/gemini-decisions.patch`. Verify 10 file sections and 18 hunks; confirm `git apply --binary --check` and `git diff --check` pass standalone and combined.
- [x] Extend `plugins/gemini-decisions/tests/test_gemini_decisions_service_test.go` (D2 fast-path + literal reminder + no media) and `plugins/gemini-decisions/tests/test_gemini_decisions_handler_test.go` (D1 excluded/non-excluded, native Google & bridge Anthropic 403 envelopes, single slot release, both failover sequences; inlined `decisionsSlotTracker` after Party 3 review).
- [x] Run unfiltered `go test -mod=readonly -tags=unit -count=1` and `go vet -mod=readonly -tags=unit` on all 5 packages (`internal/pkg/geminidecisions`, `internal/service`, `internal/handler`, `internal/server/routes`, `internal/securityaudit`), including `TestEveryGatewayPOSTRouteIsClassifiedForPromptAuditCoverage`, inside `/tmp`.

## 2. Adapt `plugins/sub2api-quota-extension` (R2, R3 — `trellis-implement` `inherit`)

- [x] In a pristine `v0.2.27` `/tmp` tree, apply `quota-extension.patch` with `--reject`, merge `CreateAccountModal.vue` `resetForm()` retaining both native threshold resets and `quotaScript.value = ''` per [design.md](design.md) Section 3.
- [x] Re-export `plugins/sub2api-quota-extension/patches/quota-extension.patch`. Verify 32 file sections and 99 hunks, and confirm `git apply --binary --check` and `git diff --check` pass standalone and combined (`codex-candy-eval` -> `gemini-decisions` -> `gemini-signature-rectifier` -> `sub2api-quota-extension`).
- [x] Extend `plugins/sub2api-quota-extension/tests/test_quota_editor.test.ts` with the `CreateAccountModal` `resetForm()` test.

## 3. Align Workflows and Test Fixture (R4, R5 — `trellis-implement` `inherit`)

- [x] Update `default: v0.2.26` -> `default: v0.2.27` at `.github/workflows/build.yml:11` in root and all 5 submodules (`codex-candy-eval`, `gemini-decisions`, `gemini-signature-rectifier`, `sub2api-plugin-template`, `sub2api-quota-extension`). Verify identical SHA-256 across all 6 workflow copies and all 12 other shared build-kit files.
- [x] Update `plugins/codex-candy-eval/tests/native_inspection_fixture.py:48-51` from `v0.2.26` to `v0.2.27`.
- [x] Confirm `plugins/codex-candy-eval/patches/*.patch` and `plugins/gemini-signature-rectifier/patches/*.patch` are byte-identical to `HEAD`.

## 4. Build Gates (AC1–AC4 — `trellis-implement` `inherit`)

- [x] Run standalone Decisions build: `UPSTREAM_TAG=v0.2.27 python3 -B scripts/build.py` in `plugins/gemini-decisions`. Expect exit `0`, 10 binaries under `dist/build/`, Darwin `arm64` `-version` = `0.2.27` (refreshed after post-review cleanup).
- [x] Run standalone Quota build: `UPSTREAM_TAG=v0.2.27 python3 -B scripts/build.py` in `plugins/sub2api-quota-extension`. Expect exit `0`, 10 binaries under `dist/build/`, Darwin `arm64` `-version` = `0.2.27`.
- [x] Run clean argument-free combined root build: `python3 -B scripts/build.py` in root. Expect exit `0`, auto-selection of `v0.2.27`, all 4 plugin suites + common suite passing, 10 executables under `dist/build/`, Darwin `arm64` `-version` = `0.2.27` (refreshed after post-review cleanup).
- [x] Codex and rectifier standalone builds skipped because their patches are byte-identical to `HEAD`, already passed standalone in audit, and are covered by the combined build.

## 5. UI Gate (AC6 — `trellis-implement` `inherit`)

- [x] Start the built Darwin combined server in an isolated temp directory and dedicated process group.
- [x] Run Chromium at 1440×900 (`en`/`zh` × `light`/`dark`): verify `CreateAccountModal` renders native scheduling threshold controls + `QuotaScriptEditor` and resets cleanly on close/reopen; verify accounts table quota usage cells and reset tooltips render; confirm zero console/page errors and `scrollWidth == innerWidth`.
- [x] Stop the server by exact PID/process group and clean up the temporary directory (never kill by process name).

## 6. Three-Party Review, Docs/Spec Sync, and Final Check (R5, R6, AC5, AC7)

- [x] Three-party independent review: Party 1 (GPT-6.1-Sol high: PASS 0/0/0), Party 2 (DeepSeek V4.1 Flash max: PASS 0/0/0 + positive/negative mutation verification), Party 3 (Gemini inherit read-only: PASS WITH MINOR CLEANUPS — inlined single-call `newDecisionsSlotTracker()` and refreshed affected builds).
- [x] Main agent updated user-facing docs: root `README.md` (11 lines) and `plugins/sub2api-plugin-template/README.md:17`.
- [x] Main agent updated the 7 `.trellis/spec/backend/*.md` files to baseline `v0.2.27`, updated `minimal-linux-delivery.md:78` (`v0.2.27` contains `0.2.27`), and updated `gemini-decisions.md` + `api-key-quota.md` contracts in `/output` English style.
- [x] Final read-only subagent verification of post-cleanup diff, spec-to-code parity, `/output` writing rules, zero remaining `0.2.26` pins, timestamps, and workspace hygiene (all items PASS after final spec polish).
- [x] Committed 5 submodules (`2b2b619`, `3e3f478`, `b16ddcf`, `2034c60`, `6a559bf`) and root (`9a1d9a6`) after explicit user approval (no push).

## Rollback Points

- After step 1: `git -C plugins/gemini-decisions checkout -- patches tests`
- After step 2: `git -C plugins/sub2api-quota-extension checkout -- patches tests`
- After step 3: revert workflow and fixture diffs across root and submodules
- On any gate failure: stop immediately and return root-cause rework to the implementing agent
