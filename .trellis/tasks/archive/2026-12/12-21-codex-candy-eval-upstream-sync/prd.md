# PRD: Sync codex-candy-eval Upstream v0.4.9 and Expand Default Degraded-Removal Models

## Goal

Sync `haowang02/cpa-plugin-codex-candy-eval` cumulatively from `v0.4.7` (`9682e76812c035e523a748620bba00c55c5970cb`) through `v0.4.9` (`297523c6ec6a2765de49aa541a47d8f3a3f8eb3a`, including `v0.4.8` `33d5805`) and upstream `main` README-only alignment (`68e554740e11c373a9127ab5490f23f20bc28e0a`) into `plugins/codex-candy-eval` on Sub2API `v0.2.30` (`bbdd6de93857a7c3c1a678488f9a963ba4406896`). Upgrade the embedded fingerprint scorer to Dubias `a948d008` with 84 models and top-four shortlist reranking, persist per-record model comparison (`model_match`) with legacy `deepseek-v4.1-flash-1017` load backfill, update version and Dubias attribution to `v0.4.9`, append `gpt-6.1-astra`, `gpt-6.2-astra`, and `gpt-6.3-astra` to the default automatic-inspection `degraded_remove_models` list, and record a verified signed two-parent merge commit in Stage 3 after explicit approval.

## Confirmed Facts

Primary-source evidence is recorded in `research/upstream-v049-analysis.md` and `research/degraded-models-default-probe.md`.

- **Local baseline**: `plugins/codex-candy-eval` `HEAD` is `b6e93b5` on `main`. The prior upstream sync is two-parent merge `6fc5b1fb` merging `v0.4.7` (`9682e76`).
- **Upstream target (`9682e76..68e55474`)**: Three linear commits (`33d5805` `v0.4.8`, `297523c6` `v0.4.9` lightweight tag `refs/tags/v0.4.9`, and `68e55474` README-only update on `main` with zero Go/JS/JSON/binary changes). The `v0.4.9` scorer sync and `68e55474` README alignment are already implemented and verified; the remaining mid-session addition is expanding default `degraded_remove_models`.
- **Bank and fixture**: `shared_detector.bin` grows from `5,232,052 B` to `12,459,328 B` (`sha256:fcb574e1...`, `rerank_version: 2`, `transition_tau: 4.307081`, 84 models across 16 families). `models.json` reaches 594 lines (`sha256:00f34a28...`). `assets/lm-detector-golden.json` grows from 4 to 12 cases (`246,293 B`, `sha256:94003104...`), adding six full scored Claude cases, `partial-one`, and `unscorable-short` (`expected: null`). `data/LICENSE` and `data/enrollment-suite.json` are byte-identical.
- **Default `degraded_remove_models` single source of truth**: Defined solely in `backend/internal/codexeval/inspection_settings.go:40-44` (`patches/0005-inspection.patch:938-942`) with six models in order: `gpt-6.1-sol`, `gpt-6-sol`, `gpt-5.6-sol`, `gpt-6-astra`, `gpt-6.1-terra`, `gpt-6.2-sol`. Frontend `web/inspection.js` (`0006`) holds no hardcoded list copy and renders whatever `GET /api/v1/admin/settings/codex-eval-inspection` returns. `GetCodexInspectionSettings` seeds defaults and overlays stored keys, while `UpdateCodexInspectionSettings` writes every field.
- **Runtime compatibility**: `historySchemaVersion` stays `3` with zero new migration files. No Sub2API routes, PostgreSQL settings keys, `rpcSchemaVersion = 6`, or retired CPA paths change.

## Requirements

1. **Core scoring and state (`patches/0001-evaluation-core.patch`)**:
   - Port the Dubias `a948d008` decoder, deterministic ASCII number scanner (`parseNumbers`), feature extractors, ranker, and top-four shortlist reranker with sequence transitions into `backend/internal/codexeval/fingerprint_detector.go` (keeping zero new Go files and omitting dead `rawOutOfRange`).
   - Change `analyzeFingerprint` to return `(*fingerprintAttribution, error)`, raise the `sequenceShape` nearby-pair limit to `0.08` when a rerank bank is loaded (`0.07` without rerank), and move calibration validation from load-time panic to per-call `calibrate` returning `nil` on binding mismatch.
   - Replace `fingerprintAliases` with `deepseekFlash = "deepseek-v4.1-flash-1214"`, `legacyDeepSeekFlash = "deepseek-v4.1-flash-1017"`, and unexported `fingerprintModelID(model, flash string) string`. Add `ModelMatch *bool` (`json:"model_match,omitempty"`) and `compareModel(flash string)` on `fingerprintResult`, handle scoring errors in `runFingerprint` (`failed`, `"指纹评分失败：" + err.Error()`), and backfill loaded records in `state.go` `loadState()` with `legacyDeepSeekFlash` outside the `version < historySchemaVersion` block.
2. **Embedded data (`patches/0002-evaluation-data.patch`)**:
   - Regenerate `shared_detector.bin` (`12,459,328 B`), `models.json` (`594` lines), and `data/lm-detector/README.md` verbatim from `297523c6` under `backend/internal/codexeval/data/lm-detector/`, leaving `LICENSE`, `enrollment-suite.json`, and `codex_context.json` byte-identical.
3. **Native inspection (`patches/0005-inspection.patch`)**:
   - Require `results[0].ModelMatch != nil` at `:716` and replace `:722` with `ok := *results[0].ModelMatch` to preserve local normal-vs-degraded polarity.
   - Append `"gpt-6.1-astra"`, `"gpt-6.2-astra"`, and `"gpt-6.3-astra"` in that order to `DefaultInspectionSettings().DegradedRemoveModels` (`codexeval/inspection_settings.go:44`, `0005:942`), yielding the 9-model default array: `gpt-6.1-sol`, `gpt-6-sol`, `gpt-5.6-sol`, `gpt-6-astra`, `gpt-6.1-terra`, `gpt-6.2-sol`, `gpt-6.1-astra`, `gpt-6.2-astra`, `gpt-6.3-astra`.
4. **Embedded UI and version (`patches/0006-evaluation-ui.patch`)**:
   - Update `pluginVersion` to `"0.4.9"` (`:16`), update HTML license comment to `"<!-- Dubias\n"` (`:81`), add `"strconv"` while keeping `"encoding/json"` (still used for `pelicanVariants`), and inject `strconv.Itoa(fingerprintChallengeCount)` into `/*FINGERPRINT_REQUESTS*/3`.
   - Update `web/fingerprint.js` to use `FP_REQUESTS`, remove JS alias matching in favor of `r.model_match`, and display `"未校准，不计算归因概率"` when probability is null and `a.decision !== "partial"`. Keep `web/ui.html` layout unchanged and add no frontend default model list copy.
5. **Fixture, tests, README, and gated specs**:
   - Replace `assets/lm-detector-golden.json` with upstream `297523c6` `analyze.json` (12 cases).
   - Update `test_codexeval_fingerprint_test.go`, `test_codexeval_runtime_test.go`, `test_service_account_codex_eval_service_test.go`, `test_service_codex_inspection_settings_test.go` (`:105` exact 9-model default assertion), `test_ui.cjs` (v0.4.9 UI states and `:20` 9-model fixture), and `plugins/codex-candy-eval/README.md` (aligned with `68e55474` while retaining Sub2API features).
   - Update `.trellis/spec/backend/runtime-installation.md` and clean `.trellis/spec/backend/native-inspection.md:58` (removing the hardcoded volatile model-name list in favor of pointing to `DefaultInspectionSettings`) per explicit user approval.
6. **Stage 3 two-parent merge (after Gate 2 and explicit approval)**:
   - Fetch public upstream `68e554740e11c373a9127ab5490f23f20bc28e0a` (direct child of `297523c6` `v0.4.9`) without user Git credentials, record it as the second parent of a signed merge commit keeping the Sub2API tree and retired CPA files removed, verify `git rev-list --parents -n 1 HEAD`, and update the parent submodule pointer after explicit approval.

## Out of Scope and Accepted Limits

- **Persisted inspection settings remain untouched**: Existing deployments where `codex_eval_inspection_degraded_remove_models` is already persisted (explicit `[]`, custom list, or any prior UI/API save because `UpdateCodexInspectionSettings` writes every field) retain their saved list without database migration or overwrite, matching `.trellis/spec/backend/native-inspection.md:138`. Any database where that key is absent or stored as `null` receives the expanded 9-model default.
- **Unchanged patches and assets**: `0003-vendor-assets.patch`, `0004-admin-channel.patch`, `0007-sub2api-integration.patch`, `scripts/build.py`, `tests/support.py`, `test_codexeval_inspection_test.go` (`:535` checks index 0 `gpt-6.1-sol`, unchanged), `licenses/LM-detector-MIT.txt`, `data/lm-detector/` paths, and all other plugin submodules receive zero edits.
- **Unchanged architecture and UI**: Keep the two-file detector layout (`fingerprint.go` + `fingerprint_detector.go`), omit upstream `ui.html` help text (`fp-principle` remains absent), keep `historySchemaVersion = 3`, and keep `rpcSchemaVersion = 6`.
- **Accepted baseline and environment limits**: Pre-existing whitespace warnings in untouched `0003-vendor-assets.patch:238,290,354` and pre-existing `tests/native_inspection_fixture.py` ruff notices remain untouched. Live third-party provider calls and executing non-Darwin binaries are outside local verification scope (all five targets compile and receive static OS-file inspection).

## Acceptance Criteria

- [ ] Only the 11 approved files in `plugins/codex-candy-eval` plus the 2 gated parent spec files (and already-approved `.trellis/config.yaml`) are edited. Zero new production Go/JS files and zero retired CPA files enter the tree.
- [ ] Standalone Candy patches (`7/7`) and combined plugin patches (`16/16`) apply cleanly onto Sub2API `v0.2.30` with clean `gofmt -l` and zero whitespace errors on modified hunks.
- [ ] `env -u CC UPSTREAM_TAG=v0.2.30 PYTHONDONTWRITEBYTECODE=1 COPYFILE_DISABLE=1 python3 -B scripts/build.py` exits `0`, passing all 12 golden parity cases, rerank/threshold/model-match/legacy-load/uncalibrated tests, the 9-model default and explicit-empty-list preservation checks in `test_service_codex_inspection_settings_test.go`, `test_ui.cjs`, all other plugin suites, installer tests, and producing 10 fresh binaries across all 5 platforms newer than every modified source.
- [ ] Built-host Chromium (`1440x900 2x`, light and dark) confirms footer `v0.4.9`, `Dubias` comment, Fingerprint detail dialog states (scored, partial, uncalibrated `"未校准，不计算归因概率"`, `model_match` match/mismatch, 84-rank scroll), Settings `模型控制` card rendering all 9 default `降级移除模型` tags cleanly in the 2-column grid without clipping or overflow, keyboard focus/navigation, zero console errors, and zero leaked internal scaffolding.
- [ ] Compiled Darwin `arm64` binary passes `-version` (`0.2.30`), `-help`, isolated setup-mode HTTP `200` + `SIGTERM` `143` smoke, and `schema_version: 3` legacy `1017` history reload verification.
- [ ] Stage 3 (after explicit approval) records a signed two-parent merge (`b6e93b5` + `68e554740e11c373a9127ab5490f23f20bc28e0a`) in `plugins/codex-candy-eval` before committing parent `.trellis/config.yaml`, specs, and the updated submodule pointer.
