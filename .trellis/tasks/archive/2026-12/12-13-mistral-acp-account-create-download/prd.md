# Mistral ACP Pre-Creation Download UI, Submit Gate, and Tooltip Clipping Fix

## Goal

Update `plugins/sub2api-mistral-provider` (`Wei-Shaw/sub2api v0.2.29`) so admins download and verify `vibe-acp` with live progress directly beneath Account Type in `CreateAccountModal` and `EditAccountModal` before submitting a `mistral` `vibe_acp` account, while preserving request-time auto-download. Also fix clipped hover tooltips in `plugins/sub2api-quota-extension` (`UsageProgressBar.vue`) and `MistralHoverTooltip.vue`.

## Deliverable Contract and Bound Add-ons

- **Edit scope**:
  - `plugins/sub2api-mistral-provider`: `patches/{0002,0004,0005,0006}.patch` (`-U3`, LF-only, file-disjoint, diffed against Mistral-only `v0.2.29`) and `tests/{test_mistral_acp_runtime_test.go,test_mistral_handler_test.go,test_mistral_account_ui.test.ts}`. Keep `0001` and `0003` untouched.
  - `plugins/sub2api-quota-extension`: `patches/quota-extension.patch` (`UsageProgressBar.vue` section only, 32/33 other sections byte-identical) and `tests/test_usage_cell.test.ts`.
  - Targets: `linux/{amd64,arm64}`, `darwin/{amd64,arm64}`, `windows/amd64`. Comments: 100% English ASD-STE100. UI copy: symmetric EN/ZH. Keep braced `if` blocks.
- **Bound add-ons**:
  - `Add-on A` (**Bound**): Verified on real built host binary with 7 Chromium `1440x900` 2x captures covering light/dark table hover, keyboard focus/flip, scrolled modal hover, unknown-length download, dark error hover, and EN light ready states.
  - `Add-on B` (**Bound**): 5-target combined build (`v0.2.29`), Linux musl private GLIBC, Windows `tmp.Close()` before `os.Rename`, eager Windows `File.Stat` identity checks, and `.acp-verified` compatibility. Per `.trellis/spec/backend/quality-guidelines.md`, Go builds, vet, and tests run through `python3 scripts/build.py`.
- **Follow-up deferral**: Broader Mistral plugin type, constant, and cross-patch structural slimming (`0001..0006` and tests) is explicitly deferred to a dedicated follow-up task after closing and archiving this deliverable.

## Requirements

- **R1 (Backend Install Coordination & Admin Routes — `0002`, `0004`, `0005`)**:
  - Add `GET /api/v1/admin/mistral/acp/status` and `POST /api/v1/admin/mistral/acp/install` under `/api/v1/admin` (`adminAuth` rejects restricted `adm_sc_` keys with `403`; zero edits to `wire.go`/`wire_gen.go`/`admin_service.go`/`admin_account.go`).
  - Coordinate single-job status, progress, local probe, atomic upgrade-or-publish, marker-failure memoization, intervening `PATH` recheck, pre-promotion stage ownership, Linux private GLIBC retry, and shutdown cancellation with 2 new Go structs (`MistralACPInstallStatus`, `acpInstallState`), 1 coordinator mutex (`acpInstallMu`), 0 progress structs, and 0 `flight` identifiers.
  - Redact error strings through `redactMistralText(nil, err.Error(), root)`.
- **R2 (Frontend Pre-Creation Download Field & Teleported Tooltips — `0006`)**:
  - Mount `MistralACPRuntimeField.vue` beneath Account Type in `CreateAccountModal.vue` and `EditAccountModal.vue` when `mistral` + `apikey` + `vibe_acp` is active; leave `MistralAccountFields.vue` untouched.
  - Provide live progress bar, retry/download controls, submit gate (`update:blockReason`), and teleported `MistralHoverTooltip.vue` that escapes scrolled modal containers.
- **R3 (Request-Time Auto-Download & Coexistence)**:
  - Keep request-time `ensureACPRuntime` auto-download, `version mismatch` parity, non-blocking backend account APIs, untouched `0001`/`0003`, and `d >= 4` sibling plugin coexistence on `v0.2.29`.
- **R4 (Usage Bar Tooltip Clipping Fix — `quota-extension.patch`)**:
  - Teleport the reset-time hover/focus tooltip in `UsageProgressBar.vue` to `body` with viewport clamping and top-edge flip while keeping all other 32/33 patch sections byte-identical.
- **R5 (Automated Verification)**:
  - Cover concurrency, cancellation, ownership, exact-`io.EOF`, progress, GLIBC, handler auth/status, modal submit-gate/tooltip UI, and usage-bar tooltip positioning across Go and Vitest suites.

## Out of Scope

- Blocking backend account APIs; changing `vibe-acp` version (`3.2.0`), URLs, proxy transport, or `vibe_http`/`payg`; editing `0001`, `0003`, `wire.go`, `wire_gen.go`, `admin_service.go`, `admin_account.go`, `MistralAccountFields.vue`, committed build-kit files, other sibling submodules, or `.trellis/spec/*`; plugin-wide type and cross-patch structural slimming (deferred to follow-up task).

## Acceptance Criteria

- [x] **AC1**: `0002` uses 2 new Go structs (`MistralACPInstallStatus`, `acpInstallState`), 1 coordinator mutex (`acpInstallMu`), 0 progress structs, 0 `flight` identifiers, and passes all concurrency, cancellation, ownership, GLIBC, `PATH`, and exact-`io.EOF` tests.
- [x] **AC2**: `ensureACPRuntime` retains request-time auto-download and `TestMistralACPProvisionerAndGLIBC` parity; `0004` cancels installs on runtime close and `0005` exposes `/api/v1/admin/mistral/acp/{status,install}`.
- [x] **AC3**: Frontend modals, `MistralACPRuntimeField.vue`, `MistralHoverTooltip.vue`, and `UsageProgressBar.vue` render cleanly on real Chromium captures (`1440x900` 2x) with braced `if`s, EN/ZH i18n parity, `vue-tsc`, and Vitest passing.
- [x] **AC4**: `0001`/`0003` untouched, `quota-extension.patch` 32/33 other sections byte-identical, `gofmt -l` empty, 0 unexempted CJK comments, pinned `v0.2.29` combined `python3 -B scripts/build.py` exits `0` with 10/10 fresh binaries, and independent zero-context audit passes 28/28.
