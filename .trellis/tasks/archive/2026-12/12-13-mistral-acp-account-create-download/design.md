# Technical Design: Mistral ACP Pre-Creation Download & Teleported Tooltips (Delivered State)

Evidence: `research/acp-precreate-download-evidence.md`.

## 1. Backend Coordination & Routes (`0002`, `0004`, `0005`)

- **Structs & Lock (`0002`, `backend/internal/service/mistral_acp_install.go`)**:
  - 6 total Go structs (`acpArchSpec`, `acpChild`, `acpCommand`, `acpBoundedBuf` pre-existing; 2 new: `MistralACPInstallStatus`, `acpInstallState`).
  - 1 coordinator mutex `acpInstallMu` guarding `acpInstallStates` (`map[string]*acpInstallState`), 0 progress structs (`acpCopyProgress`, `archive.Seek(0, io.SeekCurrent)`, `acpSetProgress`), and 0 `flight` identifiers.
  - Atomic single-lock upgrade-or-publish in `runACPJob`, intervening state-pointer recheck in `StartMistralACPInstall`, marker-failure memoization across all 3 success paths, pre-promotion `stageExecInfo` + `stageDirInfo` ownership proof (`acpSameFile`), `*attempted = true` at `client.Do`, exact `readErr == io.EOF`, and Unix `os.Stat` vs Windows handle `f.Stat()` in `acpStatFile`.
- **Shutdown & Admin API (`0004`, `0005`)**:
  - `0004` (`mistral_acp.go`): `closeMistralRuntime` calls `cancelACPInstall(closeCtx, root)`.
  - `0005` (`routes/admin.go`, `handler/admin/mistral_acp_handler.go`): registers `GET /api/v1/admin/mistral/acp/status` and `POST /api/v1/admin/mistral/acp/install` on `/api/v1/admin`, delegating to `service.GetMistralACPInstallStatus` and `service.StartMistralACPInstall` without touching DI/Wire files.

## 2. Frontend Pre-Creation Download UI & Teleported Tooltips (`0006`, `quota-extension.patch`)

- **Mistral Admin UI (`0006`)**:
  - `frontend/src/api/admin/mistral.ts` + barrel `index.ts`: exposes `getACPStatus` and `installACP` typed with `MistralACPInstallStatus`.
  - `MistralACPRuntimeField.vue`: polls installation status, displays live progress bar / status badge / inline amber alert / action button, and emits `update:blockReason` to gate form submission while keeping `MistralAccountFields.vue` untouched.
  - `CreateAccountModal.vue` (`after L747`) & `EditAccountModal.vue` (`after L164`): mount `MistralACPRuntimeField.vue` when `mistral` + `apikey` + `vibe_acp` is active and block submission until ready.
  - `MistralHoverTooltip.vue`: `<Teleport to="body">` floating tooltip with `getTooltipPosition` viewport clamping, top-edge flip, scroll/resize sync, and empty-text guard.
  - Symmetric EN/ZH copy in `locales/{en,zh}/admin/accounts.ts`.
- **Quota Usage Bar Tooltip (`quota-extension.patch`)**:
  - `UsageProgressBar.vue` section only (32/33 other sections byte-identical): `<Teleport to="body">` reset-time hover/focus tooltip escaping `.table-wrapper` overflow and sticky `thead` stacking, with Vue 3 `watch(..., onCleanup)` scroll/resize listener teardown and braced `if` blocks.

## 3. Verification & Deferred Follow-Up

- **Delivered Verification**:
  - Combined `UPSTREAM_TAG=v0.2.29 python3 -B scripts/build.py` exited `0` (10/10 `dist/build/*/*` binaries newer than all modified sources).
  - 7 real Chromium `1440x900` 2x captures verified table hover, focus/flip, scrolled modal hover, unknown-length download, dark error hover, and EN light ready states.
  - Independent zero-context audit verified 28/28 delivery and structure checks.
- **Deferred Follow-Up**:
  - Comprehensive Mistral plugin slimming (removing ceremonial `0002` constants, `acpArchSpec`, derived `acpCommand` fields, `RuntimeState` mirroring, test fakes, and pre-existing `0001..0006` structural/type debt) is deferred to a dedicated new Trellis task created after closing this task.
