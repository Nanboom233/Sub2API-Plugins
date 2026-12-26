# Patch Census and Stage 1 Browser Preview: codex-candy-eval v0.4.10

- Task: `.trellis/tasks/12-26-codex-candy-eval-upstream-sync`.
- Companion: `research/upstream-v0410-analysis.md`.
- Citation forms: `patches/000N-*.patch:<line>` (patch file line), `<file>:<line>` (post-patch source line), `internal/...` (Sub2API `v0.2.32`).

## 1. Patch Inventory and Touch Points

| Patch | Lines | Touched by v0.4.10? | Target files & anchors |
| --- | --- | --- | --- |
| `0001-evaluation-core.patch` | 3,732 | **Yes** | `codex.go` (`:132-400`), new `audio.go`, `model.go` (`:2622-2692`), `runtime.go` (`:3073-3345`), `state.go` (`:3515-3737`) |
| `0002-evaluation-data.patch` | 156,805 | **Yes** | `data/codex_context.json` (`:155448-155820`, `70,018 B` -> `58,735 B`, 367 -> 369 lines, SHA-256 `7e2b1ecda816f91e607406ea7d4136c50c5116988ec9736651623be6cc4d7db8`); `shared_detector.bin` and `lm-detector/*` byte-identical |
| `0003-vendor-assets.patch` | 486 | No | Untouched (never hand-parse minified vendor patch hunks; always apply via `git apply`) |
| `0004-admin-channel.patch` | 1,192 | **Yes** | `service/account_codex_eval_service.go`: Guard A (`:427-429` `Platform != PlatformOpenAI`, which also precludes `:429`, `:432`, and `:436` because OpenAI has no provider profile), Guard B (`:488-489` `chat`), allowlist (`:554` +`X-Codex-Exclude`, `X-Codex-Exclude-Stream-Fields`), `errAudioOnlyOpenAIResponses`, `responsesBodyHasAudioInput` |
| `0005-inspection.patch` | 1,552 | No | Untouched (fail-closed inspection, `accounts.extra`, `settings`, priority/model-control unchanged) |
| `0006-evaluation-ui.patch` | 2,978 | **Yes** | `web.go` (`:1-99`, `pluginVersion` `:17`), new `web/audio.js`, `app.js` (`:105-655`), `catalog.js` (`:782-912`), `components.js` (`:918-1265`), `credentials.js` (`:1271-1348`), `inspection.js` (`:1484`), `style.css` (`:2199-2669`), `ui.html` (`:2728-2942`) |
| `0007-sub2api-integration.patch` | 210 | No | Untouched (routes, shutdown, `admin_account.go`, `embed_on.go`, `AppSidebar.vue`, i18n, `embedded-url.ts` unchanged) |

## 2. Core (`0001`) Exact Anchors

- **Records (`runtime.go:20-40`, `siwc.go:13-17`)**: `recordMeta` embeds `Info` (`Target{GroupID, AccountID}`, `AccountName`, `RunID`) + `ID`, `Time`, `Model`, `Status`, `Error`, `DurationMS`, `InputTokens`, `OutputTokens`, `ReasoningTokens`. `audioRecord` embeds `recordMeta` + `Answer string` (`json:"answer,omitempty"`), matching `siwcResult`.
- **Timeout & cancellation (`model.go:31-45`, `siwc.go:24-62`)**: `challengeTimeout = 3 * time.Minute`; `withModelTimeout(ctx, limit)` uses `context.WithTimeoutCause` so `executeResponse` (`model.go:132`) surfaces timeout cause. Checking `auth.ctx.Err() != nil` after `executeModel` distinguishes stop/shutdown (`cancelled`, `"检测已取消"`) from timeout (`failed`).
- **Runtime orchestration (`runtime.go:107-269`)**:
  - `:114`: `validModelName(req.Model, req.Type == "candy" || req.Type == "pelican" || req.Type == "audio")`.
  - `:121-143`: add `case "audio":` in type validation switch.
  - `:179-190`: `active[id]` stores `Type: "audio"`, `Status: "running"`, and `Progress: nil` (matching single-request `pelican`/`siwc`; no custom `audioProgress` struct and no dead `audioRunning` map).
  - `:206-215`: add `case "audio": runAudio(auth, req.Model)`.
  - `:248-269`: `State()` adds `"audio": audioResults` alongside `active`, `candy`, `fingerprint`, `pelican`, `siwc`, `storage_error`.
  - `:221-234`: `StopEvaluation` cancels all `active` runs and waits on `runWG`.
- **Persistence (`state.go:14-231`)**:
  - `:14`: `historySchemaVersion = 4`.
  - `:16-22`: `persistedState` adds `Audios map[string][]audioRecord` (`json:"audios,omitempty"`).
  - `:42-123`: `loadState()` decodes `audios`, initializes nil map, calls `keepRecent(audioResults)` (`historyLimit = 20`), backs up `history.v3.json` (`0600`) before rewriting schema 4, rejects schema `< 1` or `> 4`.
  - `:140-142`: `currentState()` includes `Audios: audioResults`.
  - `:179-202`: `recordResponse()` unchanged (audio renders inline via `historyCard`).
  - `:204-231`: `clearHistoryResponse()` adds `case "audio":`, resets `audioResults` in `case "all":`, and restores `audioResults = previous.Audios` via the existing `previous` rollback snapshot (`:224`).

## 3. UI (`0006`) Exact Anchors

- **`web.go:11,71-90`**: `pluginVersion = "0.4.10"`, embed `web/audio.js`, add `"/*AUDIO_SCRIPT*/", audioScript` to `NewReplacer`.
- **`ui.html:21-25,90-101,172,2919-2940`**:
  - Tab button `tab-audio` (`音频检测`) between `指纹` and `鹈鹕` (`role="tab"`, `aria-selected="false"`, `aria-controls="audio-panel"`, `tabindex="-1"`).
  - Panel `#audio-panel` (`role="tabpanel"`, `aria-labelledby="tab-audio"`, `hidden`) matching `#siwc-panel`: verbatim upstream `.panel-intro`, `#audio-toolbar` (`#audio-group` with `data-group-select`, `#audio-model-select` + hidden `#audio-model`, `#audio-run-batch` `测试全部`), `.legend` (`每个账户 1 次请求，插件不重试。`), `#audio-credentials`.
  - Script tag `<script>/*AUDIO_SCRIPT*/</script>` between `FINGERPRINT_SCRIPT` and `PELICAN_SCRIPT`.
  - Footer keeps exact order: CPA MIT link, `LGPL-3.0`, `版本 v<!--PLUGIN_VERSION-->`.
- **`style.css:6,201,304,420,462`**: `:root` sets `--credential-track: minmax(0, 1fr)` and `--result-track: minmax(0, 1fr)` so all 5 test panels avoid `space-between` checkbox-to-account offset; `#audio-panel` reuses `var(--list-checkbox) var(--credential-track) var(--result-track) var(--switch-width) var(--action-width)`; `.collection-progress` adds `display: block; max-width: 220px`; `@media (max-width: 900px)` adds `#pl-toolbar > .btn { grid-column: 1 / -1; }` and `@media (max-width: 768px)` uses `.toolbar > .btn { grid-column: 1 / -1; }`. Dark mode inherits from `theme.css` tokens with zero new color values.
- **`components.js:52-67,164-308`**: Add `"audio-model"` to `initializeModelPickers` (`:66-67`); reuse `credentialCard`, `credentialRow` (`.row-meta` has `display: contents`, so `meta: ""` produces exact 5 tracks with `enableSwitch` aligned under `启用`), `collectionOutcome`, `collectionButton`, `latestResult`, `historyCard`, `statusPill`, `updateModelPicker`.
- **`credentials.js:35-77`**:
  - `matchesCredentialType`: for `prefix === "audio-"`, require `accountPlatform(a) === "openai"`, then apply selected type (`all` or exact type).
  - `fillCredentialTypes`: add `"audio-"` inline to the existing prefix array; for `"audio-"` build OpenAI-only options (`[["all", "全部 OpenAI 账户"], ...]` sorted present OpenAI types).
- **`catalog.js:807` & `inspection.js:1484`**:
  - `catalog.js:807` (`syncGroupControls`) adds `"audio-"` inline to the existing prefix array.
  - `inspection.js:1484` (`fillInspectionSettings`) adds `audioSelected` inline to the existing selection clear array.
- **`app.js:3-652`**:
  - Keep `DEFAULT_MODEL = "gpt-6.1-sol"` (project decision); add `AUDIO_DEFAULT_MODEL = "gpt-6.3-astra"`.
  - `fillModels()`: parameterize fallback (`fill(id, options, saved, fallback = DEFAULT_MODEL)`), wire `fill("audio-model", ids, stored(PREF_STORE + ".audio")?.model, AUDIO_DEFAULT_MODEL)`.
  - Wire `tabNames`, initial/reset `evaluationState` (`audio: {}`), `stateCredentials` (`audios`, `audio_running` reading `{ ...(task.progress || { done: 0, total: 1 }), phase: task.status === "cancelling" ? "cancelling" : task.progress?.phase }`), `BUSY_TESTS` (`"audio_running"`), `busyTest` other-group map (`:450` `audio: "音频检测"`), inline `"audio-"` / `"audio-mask"` / `audioSelected` additions at `:253,:313,:316,:407,:431,:599,:652`, `renderPageActions`, `initializeLayout` (`credentialCard("audio-", "音频检测", ["账户", "最近一次"])` — 2 headers; `components.js:1224` auto-appends `"启用"` and `""` for exact 5 tracks), `bindCollectionActions` (`:530-535` guards optional detail dialog), clear map (`["audio-clear", "audio"]`), submit map (`["audio-", "audio", audioSelected, runAudio]`), and `initializeAudio()`.
- **`web/audio.js`**: 6 statuses matching `siwc.js` and upstream (`heard: ["ok","听到音频"]`, `unsupported: ["bad","不支持音频"]`, `unheard: ["err","没听到"]`, `cancelled: ["skip","测试已停止"]`, `failed: ["err","出错"]`, `skipped: ["skip","已跳过"]`; fallback `failed`), `renderAudioRow` with `credentialRow` (`meta: ""`, `collectionOutcome(p, p.total || 1, false)`) + inline `historyCard` (`<span class="mono">` and `<span class="detail-warning">`), `runAudio` calling `update("/start", ...)`, `initializeAudio` persisting `PREF_STORE + ".audio"` on `input` + `change` and binding `bindCollectionActions`.
- **`README.md` touch points**: Plugin `README.md` (`:3` scope qualifier, `:10` audio row, `:14` `1.4 万` -> `1.1 万`, `:19/:21/:23` no-retry/timeout/stoppable, `:36` append `history.v3.json`, add `音频检测` section); Parent `README.md:10` add `音频`.

## 4. Test Inventory and Verification Gaps

- **Tests to update / add (5 files)**:
  1. `tests/test_codexeval_codex_test.go`: remove `TestCodexPrefixMatchesCapturedThread`; update remaining 3 tests to `codex-tui/0.180.0`, variadic `codexTurn`, UUIDv7 IDs, provenance, `stream_options`, `reasoning.summary`, `originator`, `workspace_kind`, `X-Codex-Exclude*`, preserving item count `7`.
  2. `tests/test_codexeval_audio_test.go` (new flat Go test): WAV RIFF/WAVE header integrity, single-request non-retry `audio_url` wire shape (`user.text` + `user.audio`), all 5 classifications (`heard` exact + miscounted, `unheard`, `unsupported` on HTTP 400 and SSE error with empty `Error`, `failed` on other errors/timeout, `cancelled` on parent context cancel), `validModelName` allowEffort for `audio`.
  3. `tests/test_codexeval_runtime_test.go`: add `Audio` to `evaluationSnapshot` (`:20`), `Start` loop (`:116-122`), clear scope `audio` + `all` rollback (`:282`), schema 3 -> 4 migration (`:338` `range 4`, `:342` `version >= 2` with `siwc` seeded for schema 3, `:393` `saved.SchemaVersion != 4`, writing `history.v3.json`), reject `{"schema_version":5}` (`:410`), update retention fixture (`:422` `schema_version: 4` with 25 `audios`), update SIWC UA literal to `cpa-siwc-check/0.4.10` (`:595`).
  4. `tests/test_service_account_codex_eval_service_test.go`: update SIWC UA literals (`:345,:382,:728`) to `0.4.10`, Codex UA fixture (`:571`) to `0.180.0`, assert `X-Codex-Exclude` and `X-Codex-Exclude-Stream-Fields` forwarding on non-official (`:652-653`) and stripping on official API key (`:648`), assert OpenAI OAuth / official API key / non-official Responses pass `input_audio` while Chat Completions, Anthropic, Antigravity, Gemini, and non-OpenAI platforms return `errAudioOnlyOpenAIResponses` (`errors.Is`) with zero upstream calls, and assert `normalizeDeepSeekResponsesRequestBody` preserves `input_audio`.
  5. `tests/test_ui.cjs`: add `read("audio.js")` to `w.eval` (`:66-70`), add `audio: {}` to fixtures, 6-tab loop, `audio-model` default `gpt-6.3-astra` vs sibling `gpt-6.1-sol`, `initializeModelPickers` includes `audio-model`, OpenAI-only row filtering + type dropdown (`apikey`), all 6 wiring sites (`syncGroupControls`, `fillPlanFilter`, `audio-mask` click, cross-group `busyTest`, group/inspection selection clear), audio row/history/status pills (`heard`/`unsupported`/`unheard`/`cancelled`/`failed`), clear button gating, busy gating, and `v0.4.10` footer.
- **Unchanged tests (14 suites)**: `candy`, `pelican`, `fingerprint`, `inspection`, `model` (retries), `lifetime`, `inspection_models`, `inspection_settings`, `account_codex_inspection`, `admin_codex_inspection_handler`, `test_embedded_url.test.ts`, `test_installer_test.go`, `test_build.py`, `native_*`.

## 5. Historical Stage 1 Browser Preview and Final Stage 2 Verification (Add-on A)

- **Historical Stage 1 scratch preview** (superseded in Stage 2 after user-directed alignment reverted `TEST_PREFIXES`/`clearTestSelections` to inline arrays, changed `tab-audio` to `音频检测`, restored verbatim upstream `.panel-intro` and `AUDIO_STATUS.skipped`, admitted OpenAI `setup-token`, and unified `:root` `minmax(0, 1fr)` list tracks + `220px` `.collection-progress` + full-width mobile toolbars): assembled an isolated scratch `audio-preview.html` (`536,977 B` UTF-8, `34` anchored edits, `5` applied `0003` vendor assets) verifying `0` console/page errors, `0` horizontal overflow, `0` ARIA violations across 6 tabs, `ArrowRight`/`ArrowLeft` keyboard focus, cross-group `busyTest`/`runBlocker` (`音频检测（其他分组）`, `8/8` checks), dual browser/test load order (`26/26` and `11/11` checks), and footer order `["CPA Codex Candy Eval", "MIT", "LGPL-3.0"]` + `版本 v0.4.10`.
- **Final Stage 2 built-host & real-Vue verification**: verified on real Vite-built Sub2API `v0.2.32` Vue `/admin/codex-eval` hosting Go-assembled `codexeval.Page()` (`0` console/page/HTTP errors across 47 requests; all 5 test tabs aligned with `16px` checkbox-to-account gap; `.collection-progress` capped at `220px` for `0/1` audio/SIWC and `2/3` fingerprint; `768px` full-width `702px` toolbar buttons; `900px` full-width pelican button; `0` overflow across `375/768/899/900/901/1440`; `DIFF_COUNT = 0` stylesheet equivalence against shipped `0006` `style.css`), backed by uncached 5-platform `scripts/build.py` (`20` Go packages `ok`, `0` cached, `10` fresh binaries, Darwin `arm64` smoke) and fresh zero-context Gate 3 PASS.
