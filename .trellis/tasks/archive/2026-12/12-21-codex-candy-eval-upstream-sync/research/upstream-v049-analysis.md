# Upstream Analysis: codex-candy-eval v0.4.9

- Task: `.trellis/tasks/12-21-codex-candy-eval-upstream-sync`
- Upstream repository: `https://github.com/haowang02/cpa-plugin-codex-candy-eval.git`
- Local submodule baseline: `plugins/codex-candy-eval` at `b6e93b5` (`v0.4.7` content, prior two-parent merge `6fc5b1fb` merging `9682e76812c035e523a748620bba00c55c5970cb`)
- Verified public upstream target: `refs/tags/v0.4.9` resolves to `297523c6ec6a2765de49aa541a47d8f3a3f8eb3a` (lightweight tag). Live upstream `main` later added one README-only commit `68e554740e11c373a9127ab5490f23f20bc28e0a` (`README.md` `+102/-52`, zero Go/JS/JSON/binary changes), so `297523c6` remains the complete pinned `v0.4.9` release target.

## 1. Upstream Commit History (`9682e76..297523c6`)

Two linear commits by `Hao Wang <haowang02@outlook.com>` span `v0.4.7` to `v0.4.9`:

| Commit | Tag | Date | Summary | Diff Stat |
| --- | --- | --- | --- | --- |
| `33d580559423cb0f2a6cf35bc2f3e0b1b5863416` | `v0.4.8` (annotated `9c4a2dda`) | 2026-12-14 16:07:23 +0800 | Expand bank 72 to 84 models, rename attribution to Dubias | 8 files, `+1,893 / -784` |
| `297523c6ec6a2765de49aa541a47d8f3a3f8eb3a` | `v0.4.9` (lightweight) | 2026-12-21 15:22:48 +0800 | Import Dubias `a948d008` top-4 rerank scorer, new bank, `model_match`, 12-case fixture | 25 files, `+7,663 / -1,899` |
| Cumulative `9682e76..297523c6` | `v0.4.7..v0.4.9` | 2026-12-21 | Cumulative sync delta | 25 files, `+8,269 / -1,396` |

Retired CPA files are untouched by `33d5805` and `297523c6`. Nothing retired re-enters the Sub2API port.

## 2. Detector Binary and Reference Assets

| Asset | v0.4.7 (local) | v0.4.9 (`297523c6`) | Change |
| --- | --- | --- | --- |
| `shared_detector.bin` | `5,232,052 B`, `sha256:f6cf5bb4...` | `12,459,328 B`, `sha256:fcb574e118f6ed1a5d60594284125d9fa9c69ff1dc286b7b94fd7bf162646fd2` | Regenerated (`0002` binary hunk) |
| `models.json` | `509` lines, 72 models | `594` lines (`13,863 B`), 84 models, 16 families, `sha256:00f34a288d6189fc87bdae1c92b5f5ab4eed96e3ef3b3867e99069bc087d7ba0` | Updated (`0002`) |
| `data/README.md` | `LM Fingerpoint Detector` (`33fb43f2`) | `Dubias` (`models.json` `revision` + `update-fingerprint.sh` note) | Updated (`0002`) |
| `data/LICENSE` | `1,064 B`, `sha256:238afb57e498990742f84b9ce6167b4e256ac06104a9938ce953bc41c14bea51` | Byte-identical | Unchanged |
| `data/enrollment-suite.json` | `152,315 B`, `sha256:18ccae737392254cbe3bc274a01d5adc8f896a64e79d2bacac0d3ac1444f40c9` | Byte-identical (36 challenges, 12 system, 9 user_prefix) | Unchanged |
| `assets/lm-detector-golden.json` | `65,602 B`, 4 cases | `246,293 B`, 12 cases, `sha256:94003104d800b00cb9c6a45cde9b1a4f22417b9df7b5e56a22ec46b34580f8a6` | Replaced verbatim |

### 2.1 `shared_detector.bin` Header (`v0.4.9`)

- Container: `uint32 LE` header length (`127,201 B`), JSON header, zero padding to 4-byte boundary (`127,208`), `3,083,030` byte-plane-interleaved `float32` values (`127,208 + 4 * 3,083,030 = 12,459,328 B`).
- `schema`: `"shared-detector-v2"`, `bank_built_at`: `"2026-12-18T17:45:14.810Z"`, `source_run`: `"20261218T174517057Z-730b95fd"`, `models.json` `revision`: `"a948d008d14359abe101cb0945b7f27c524a62ba"`.
- New top-level keys: `rerank` (84 vectors, offsets `0..1,172,223`, lengths `8,788..63,711`) and `rerank_version: 2` (enables transition descriptors).
- `bank`: `robust_ready: true`, `training_rows: 4069`, `ordered_blocks.weight: 0.25`.
- `calibration`: `schema: "shared-confidence-v2"`, `method: "ranking-temperature"`, `tau: 6.7159140440844585`, `rerank_tau: 4.3132626227651585`, `transition_tau: 4.30708109252007`, `fit_groups: 1333`, `fit_environments: 12`, `binding` (`base_sha256`, `source_reference_sha256`, 84 `model_ids`). At decode time, `rerank != nil` sets `calibration.Tau` to `RerankTau`, and `rerank.transitions` (`rerank_version == 2`) sets it to `TransitionTau = 4.30708109252007`.
- Model bank delta vs `v0.4.7` (72 to 84): added 14 (`gemini-4-neon`, `gemini-helium`, `gpt-6.3-astra`, `deepseek-v4.1-flash-1214`, `glm-5.4`, `qwen4-max`, `qwen4-35b-a3b`, `hy4`, `hy4-flash`, `swe-2.1`, `step-5`, `ergo-1.0`, `minimax-m4`, `muse-ember-1.1`), removed 2 (`openpangu-2.0-flash`, `openpangu-2.0-pro`), raised response counts (`gpt-6-astra` 72 to 216, `gpt-6.2-sol/astra` and `gpt-6.3-astra` 36 to 108). Retained alias targets: `gpt-6-astra` (index 45), `deepseek-v4.1-flash-1017` (index 58, legacy), `deepseek-v4.1-flash-1214` (index 82, current).

### 2.2 Conformance Fixture (`12` Cases)

Six full 3-reply scored Claude cases (`scored-claude-haiku-4.5`, `sonnet-4.6`, `sonnet-5`, `opus-4.6`, `opus-4.7`, `opus-4.8`, all 84 results), `truncated` (3 replies, scored, 84 results), `partial-two` (2 replies, `partial`, `probability: null`, 84 results), `partial-one` (1 reply, `partial`, `probability: null`, 84 results), `partial-issue-40` (1 reply, `partial`, `probability: null`, 84 results), `not-model-sorted` (3 replies, `not_model`, `probability: null`, 0 results, no `prediction_name`), and `unscorable-short` (`expected: null`). Diagnostics omit `raw_out_of_range_count` (already absent locally).

## 3. Scoring Engine and Local Anchor Register

Upstream `internal/fingerprint/` spans 22 named structs and 83 functions across 8 files (`1,892` core lines). Locally, `backend/internal/codexeval/` keeps one package with two detector files: `fingerprint.go` (232 lines, retaining Sub2API orchestration) and `fingerprint_detector.go` (currently 712 lines, growing to ~1,660 lines to hold the Dubias `a948d008` scorer cohesively and preserve `.trellis/spec/backend/directory-structure.md:140`). Upstream `rawOutOfRange` (`features.go:74-94`) has zero callers in `v0.4.9` and is omitted.

Complete local census confirmed **4 affected patches** (`0001`, `0002`, `0005`, `0006`, leaving `0003`, `0004`, `0007` untouched), **1 golden asset**, **4 affected test files** (unchanged `test_codexeval_inspection_test.go` automatically exercises `ModelMatch` via `runFingerprint`, and zero tests construct `fingerprintResult{...}` literals with fields), **1 README**, and **2 gated spec files**:

| Local File and Anchor | Current State | v0.4.9 Action |
| --- | --- | --- |
| `patches/0001-evaluation-core.patch:424-434` (`fingerprint.go:60-73`) | `fingerprintAliases` (`1017`), exported `FingerprintModelID(model)` | Replace with `deepseekFlash` (`1214`), `legacyDeepSeekFlash` (`1017`), unexported `fingerprintModelID(model, flash)` |
| `0001:450-467` (`fingerprint.go:85-102`) | `fingerprintResult` without `ModelMatch`, value-copy `summary()` | Add `ModelMatch *bool` (`json:"model_match,omitempty"`) and `compareModel(flash string)` |
| `0001:558-569` (`fingerprint.go:193-201`) | Single-return `analyzeFingerprint(replies)` | Handle `(attr, err)`, call `r.compareModel(deepseekFlash)`, add `case err != nil:` failed branch (`"指纹评分失败：" + err.Error()`) |
| `0001:603-1315` (`fingerprint_detector.go:1-712`) | Regex `parseNumbers`, v0.4.7 `detector`, `0.07` limit, load-time calibration panic | Port Dubias `a948d008` codec, deterministic `parseNumbers` (omit dead `rawOutOfRange`), features, ranker, top-4 reranker, `0.08`/`0.07` `sequenceShape`, per-call `calibrate`, `(*fingerprintAttribution, error)` |
| `0001:2270-2280` (`state.go:80-92`) | `loadState()` sets `fingerprintResults`, calls `keepRecent`, enters `version < historySchemaVersion` (`3`) | Backfill `compareModel(legacyDeepSeekFlash)` immediately after `keepRecent(fingerprintResults)` outside version gate |
| `patches/0002-evaluation-data.patch:1,84512,84868` | `5,232,052 B` bin, old `README.md`, 72-model `models.json` | Regenerate binary hunk (`12,459,328 B`), `models.json` (`594` lines), `data/lm-detector/README.md`, keeping `LICENSE`, `enrollment-suite.json`, and `codex_context.json` byte-identical |
| `patches/0005-inspection.patch:716,722` | `valid` checks `Attribution != nil`, `ok := FingerprintModelID(...) == FingerprintModelID(...)` | Add `results[0].ModelMatch != nil` at `:716` and set `ok := *results[0].ModelMatch` at `:722` (`true` = normal locally) |
| `patches/0006-evaluation-ui.patch:10-16,73-81` (`web.go:2-73`) | Imports `encoding/json` (used at `web.go:67` for `pelicanVariants`), no `strconv`, `pluginVersion = "0.4.7"`, `FINGERPRINT_CONFIG`, `"<!-- lm-detector\n"` | Add `"strconv"`, keep `"encoding/json"`, set `pluginVersion = "0.4.9"`, inject `strconv.Itoa(fingerprintChallengeCount)` into `/*FINGERPRINT_REQUESTS*/3`, set `"<!-- Dubias\n"` |
| `0006:1357-1443` (`web/fingerprint.js`) | `FP_CONFIG`, JS `fingerprintModelID`/aliases, `"有效回答不足三条，不计算归因概率"` | Use `FP_REQUESTS = /*FINGERPRINT_REQUESTS*/3`, remove JS alias helper, read `r.model_match` in `fingerprintComparison`, distinguish `a.decision === "partial"` vs `"未校准，不计算归因概率"` (`ui.html` layout unchanged) |
| `assets/lm-detector-golden.json` | 4 cases (`65,602 B`) | Replace with 12-case `v0.4.9` fixture (`246,293 B`, `sha256:94003104...`) |
| `tests/test_codexeval_fingerprint_test.go:32-174` | Non-nil `Expected`, single-return `analyzeFingerprint`, 1-arg `sequenceShape`, `FingerprintModelID`, `5232052`, `v0.4.7` | Update for nullable `Expected` (12 cases), `(got, err)`, `sequenceShape(..., rerank)`, `fingerprintModelID(..., flash)`, `12459328` / `2026-12-18T17:45:14.810Z` / `v0.4.9`, plus tests for `0.08`/`0.07` threshold, `ModelMatch` + legacy `1017` `loadState` backfill, and uncalibrated `calibrate` -> `nil` |
| `tests/test_codexeval_runtime_test.go:100-101` | Calls `FingerprintModelID("openai/gpt-6.1-sol")` | Update to `fingerprintModelID(..., deepseekFlash)` |
| `tests/test_service_account_codex_eval_service_test.go:338,375,714` | `cpa-siwc-check/0.4.7` | Update to `cpa-siwc-check/0.4.9` |
| `tests/test_ui.cjs:10,37,141-168` | `0.4.7`, `FINGERPRINT_CONFIG`, fixtures without `model_match` | Update to `0.4.9`, `/*FINGERPRINT_REQUESTS*/3`, `model_match: true/false`, and uncalibrated `"未校准，不计算归因概率"` |
| `plugins/codex-candy-eval/README.md:31-33,131` | 72-model summary, `LM Fingerprint Detector` link | Update fingerprint behavior summary and credit `[Dubias](https://github.com/Ikaleio/dubias)` |
| `.trellis/spec/backend/runtime-installation.md:73,131,134,140,145,190` | `0.4.7`, `0.07`, `1017`, 2 null states | Gated update after user approval |
| `.trellis/spec/backend/native-inspection.md:253-254` | Recompares `FingerprintModelID` | Gated update to `ModelMatch != nil` and `*ModelMatch` after user approval |
