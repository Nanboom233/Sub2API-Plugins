# v4.7 Produce-Once Reuse, Structural Unification & Defect Remediation Blueprint

> Authoritative target specification for the single `trellis-implement` pass on `plugins/sub2api-mistral-provider` (`Wei-Shaw/sub2api v0.2.27`, commit `4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5`).
> Principle: **produce every artifact (parsed payload, schema, model catalog/pricing, prefix table, wallet schema, identity hash, secret redaction slice, error text, ACP session, cold prompt/images, SQL cleanup expression, UI form/probe key, test harness) ONCE and reuse it** — eliminating silent behavioral drift and reducing net code size while fixing every verified defect.

---

## 1. Non-Negotiable Guardrails

1. **Disjoint 6-Patch Layout (`patches/0001..0006`)**: Preserve strict file-disjointness across all 6 `-U3` LF-only patches, zero plugin tests inside patches, zero `go.mod`/`go.sum` edits, and clean sequential `git apply --binary` coexistence across all 5 active plugins (`codex-candy-eval`, `gemini-decisions`, `gemini-signature-rectifier`, `sub2api-mistral-provider`, `sub2api-quota-extension`) with `d >= 4` on every shared upstream file.
2. **3-Domain Non-Nested Runtime Lock Hierarchy**: `Manager.mu`, `workerProcess.mu`, and `acpSession.mu` must NEVER nest with each other and must NEVER be held across I/O or `ManagerOptions.Log` callbacks.
3. **Repository Boundaries**: Zero edits to root `scripts/build.py`, root `tests/test_build.py`, `.gitmodules`, `README.md`, `.trellis/spec/*`, or sibling submodules. No `git commit`, no `task.py archive`, no `rm -rf` (use `/usr/bin/trash`), and `PYTHONDONTWRITEBYTECODE=1 python3 -B`.
4. **Build Artifact Hygiene**: Run standalone 5-target build once (`plugins/sub2api-mistral-provider/dist/build/`, 10 binaries, zero `BUILD_INFO.txt`, zero `._*` / `__pycache__`).

---

## 2. Patch-by-Patch Produce-Once Refactoring & Bug Fixes

### Patch `0001-platform-catalog.patch` (Platform, Catalog, Pricing, Prefix & Policy Core)
- **Single-source Mistral Pricing (`pricing_service.go` + `mistral.go`)**:
  - Replace the 516-line hand-copied Mistral JSON block in `backend/resources/model-pricing/model_prices_and_context_window.json` (which missed 22 of 50 chat models) by generating default Mistral `LiteLLMModelPricing` entries directly from `mistralModels` (+ `codestral-embed` & `mistral-embed` = 52 total models) in Go and merging missing entries inside `PricingService.parsePricingData` (preserving any remote override entries). Verify all upstream `pricing_service_test.go` tests pass and `0001` has zero 5-plugin overlap.
- **Single-source Model Prefix & Official Host Predicates (`mistral.go`)**:
  - Define one authoritative `mistralModelPrefixes` / `isMistralModel(normalized string) bool` reused by `composite_platform.go:DetectModelPlatform`, `billing_service.go:isDeepSeekModel`, `mistral.go:isFineTunedMistralModel`, and aligned in `openai_model_mapping.go:openAIOAuthForeignModelPrefixes` (**fixes Critical/High missing `"zai-glm-"`**).
  - Fix `mistralModelSpecFor("codestral-embed")` / `voxtral-*-transcribe`/`tts` prefix over-matching (`codestral-embed` must NOT match `codestral-latest`).
  - Export/define `isOfficialMistralAPIHost(host string) bool` once in `mistral.go`, reused by `upstream_models.go` and `0005` `mistral_usage.go`.
  - Precompute `defaultMistralModelIDs` and `defaultMistralChatModels` once at package init (stop sorting/allocating 50-key map per `GET /v1/models`).
- **Single-source Wallet Schema, Rate-Limit Scopes & Overage Policy (`mistral.go`)**:
  - Define one authoritative `mistralWalletSpecs` table (`vibe`, `api` with `Name`, `RateLimitKey`, `UsedKey`, `InitialBudgetKey`, `ResetAtKey`, `PayGKey`) + `MistralRateLimitScopeKeys = []string{"mistral:shared", "mistral:vibe", "mistral:api", "mistral:overage"}` + `mistralDefaultTestModel = "mistral-small-latest"`.
  - **CRITICAL FIX — `mistral:overage` ignored on `$0`-budget PAYG & never-probed accounts (`resolveMistralLaneState`)**:
    - Evaluate `overage := reset("mistral:overage")` regardless of `used_percent >= 100`:
      - When a wallet is relying on paid overage (either `initial_budget <= 0 && payg`, or `used_percent >= 100 && payg`, or no budget snapshot exists yet / never probed), an active `mistral:overage` hold MUST block that wallet until `overage` (or `min(resetAt, overage)` when `resetAt` is also present and later than `now`, never letting a stale 15m `updatedAt` un-block an active `overage` hold!).
    - Add `func (a *Account) mistralLaneState(now time.Time) (mistralLaneState, error)` so `model_rate_limit.go` (2 sites) and `openai_gateway_cc_pipeline.go` share one call.
  - **Cleanups**: Remove dead `MistralUpstreamError.ResetAt` field (`L905,919`) and fix stale comments (`mistral.go`, `mistral_acp.go`); have `handleMistralUpstreamError` call `s.notifyAccountSchedulingBlocked(...)` consistently on 402/403 holds (not only 429); handle `429` capacity codes `3505`/`3801` cleanly.

### Patch `0002-runtime-install.patch` (Managed Provisioner & Platform Process Helpers)
- **Export `VibeVersion = "3.2.0"`** (single constant reused by `0004` `mistral_http.go` instead of 4 hardcoded `"3.2.0"` copies).
- **Single-source `archSpecs` table (`provisioner.go`)**: Replace 4 repeated arch/loader/multiarch/Ubuntu-pool maps with one `var archSpecs = map[string]archSpec{...}` passed down from `ensure` -> `activate` -> `ensureGLIBC` -> `extractGLIBC`.
- **Single verification & staging pipeline (`provisioner.go`)**:
  - Route `resolvePATHRuntime` through `p.activate(...)` (deduplicating smoke checks & redundant `os.Stat`); add `(c runtimeCommand) resolvedInternalDir() string`.
  - Share `promoteStage(stage, targetDir, sentinel)` between `install` and `ensureGLIBC` (handling non-dir `targetDir` errors safely); fix double-close of `archive` (`L519,524`); open `os.OpenRoot(stage)` **once** in `ensureGLIBC` and share a single aggregate 64 MiB `expanded` counter across all 3 `.deb` files (fixing 192 MiB budget leak).
  - In `preparePrivateGLIBC`, skip temp-file rewrite/rename when `os.ReadFile(program)` already equals the desired wrapper; safely single-quote shell paths.
  - Fix `managed` check when `root == "/"`.
- **Security & Smoke Reliability (`provisioner.go`)**:
  - Reject HTTPS->HTTP redirects in `downloadToTemp` via a `CheckRedirect` policy (when client has `CheckRedirect == nil`).
  - **Fix `smokeRuntime` (`L870, 920-958`)**: Capture `Stdout` and `Stderr` separately; validate version strictly against `Stdout` (including `Stderr` only in error messages), and tighten `smokeVersionPattern` so IPv4 `127.0.0.1` or unrelated numbers never false-match.
- **Windows Process Environment (`proc_windows.go`)**:
  - Deduplicate environment keys case-insensitively, strip/reject NUL bytes, and sort by uppercase key name before `'='` (fixing `FOO2=1` before `FOO=1` and Windows duplicate `HTTP_PROXY`/`http_proxy`).
- **Unify inline comments to English** across `0002` (`provisioner.go`, `proc_unix.go`, `proc_windows.go`).

### Patch `0003-runtime-session.patch` (ACP Runtime, Session Pool, MCP Bridge & Egress Forwarder)
- **H1 + B1/B2 — Clean Separation of Caller Cancel vs Internal Upstream Abort & Zero Context Leaks (`runtime.go`)**:
  - **`step.ctx` is strictly for aborting upstream/egress I/O, NEVER for deciding caller cancellation.**
  - `RunTurn` selects on `<-ctx.Done()` (caller ctx) + `<-m.closingCtx.Done()` + `<-sess.notify` + `<-sess.prompt.done` — NEVER `<-step.ctx.Done()`.
  - `startColdStep` derives setup timeout from caller `ctx` + `m.closingCtx` (not `step.ctx`) and checks `sess.stepFailure(step)` before returning.
  - `case <-sess.prompt.done:` ALWAYS drains pending events and checks `sess.stepFailure(step)` before returning `sess.prompt.err`.
  - `finishStep`: `defer func() { step.cancelUpstream(); step.cancelEmit() }()` at entry (**fixes guaranteed `context.WithCancel` leak on EVERY normal & parked turn!**), and overrides `*err` with `sealErr` whenever `sealErr != nil && ctx.Err() == nil` (so internal `context.Canceled` or stale `prompt.err` never masks `overflowErr`/`step.failure`).
- **H2a/c + S1 — Unified Manager Closing Lifecycle (`runtime.go`)**:
  - Introduce `closingCtx, cancelClosing` alongside worker `m.ctx, m.cancel` (replacing dual `m.closed` + `m.closeSignal` drift via `m.isClosing()`).
  - `acquireSpawn` derives `spawnCtx` from caller `ctx` + `m.closingCtx` and passes it to `newWorker`, so `Manager.Close()` interrupts in-flight 90s spawns immediately without waiting behind `m.wg.Wait()`. When `!m.isClosing() && ctx.Err() != nil`, return `ctx.Err()` (and park healthy worker as `workerIdle` like `acquireEvict`).
  - `Manager.Close(ctx)`: if `<-ctx.Done()` fires before `<-m.closedDone`, call `m.cancel()` to terminate wedged workers before returning `ctx.Err()`.
- **H5 + B3/B4/B5/N2/N3 + S2–S7 — Single-Owner Session/Worker Liveness & Memory Cleanup (`runtime.go`, `mcp_bridge.go`)**:
  - Add lock-free `(s *acpSession) promptClosed() bool` (`select { case <-s.prompt.done: return true; default: return false }`). Enforce `!sess.promptClosed()` in `finishStep` before parking, in `resumeMatches`, in `beginResumedStep`, and reclaim prompt-closed `workerParked` workers immediately in `nextAcquireDecisionLocked`.
  - **Fix B3**: Guard `applyUpdate:2010` with `if s.closed || s.overflowErr != nil`.
  - **Fix B4**: Check `if park && (sess.isClosedOrOverflowed() || sess.promptClosed()) { park = false }` BEFORE acquiring `m.mu` in `finishStep` (still keeping the post-unlock safety check).
  - **Fix B5 + S2**: Wrap session attach/detach in `w.attachSessionLocked(s)` / `w.detachSessionLocked()` under `m.mu` so `worker.activeSess` is cleared synchronously with `worker.session = nil`; guard `answerCallback` with `!sess.closed && sess.overflowErr == nil`.
  - **Fix N2**: Have `stopForClose()` return `(sessionID string, promptSent, retire bool)` and `cleanupSession` return `(retire bool, err error)` — zero naked `claim.session.*` reads under `Manager.mu`.
  - **Fix B9**: On `<-r.Context().Done()` in `serveHTTP` (`mcp_bridge.go`), remove the disconnected `pendingCall` from `s.activeBatch`/`s.nextBatch` under `s.mu`.
  - **Fix S3/S5/S6/S7**: Delete dead `w.close():1566` + dead `NewManager:1317-1321` + dead `beginResumedStep:725-727` (`N3`) + shadow `batchFrozen` (use `len(s.frozenBatch) > 0`) + unused `s.mcpNames` + per-session `s.mcpInitialize`; replace `step.draining`+`sealed` with `stepPhase`; replace `s.maxCalls` with `s.singleCall bool`; close worker `Stdout`/`Stderr` right after readers exit; **nil out `s.mcpCatalog = ""` and `s.request.Prompt = nil` as soon as `session/prompt` is sent in `startColdStep`** (stopping 15 MiB retention across 30s park TTL!).
- **Produce-Once Hot-Path Wins (`runtime.go`, `mcp_bridge.go`, `egress.go`)**:
  - **R1 (Defer `newACPSession`)**: Do NOT call `newACPSession(request)` before `acquireTurn`! Only construct `acpSession` on the cold path (after resume misses). Also support lazy `TurnRequest.BuildColdPrompt func(context.Context) ([]json.RawMessage, error)` called ONLY inside `startColdStep` so resumed turns skip history building & remote image downloads entirely!
  - **R2/R4/R12/R13/R14 + M6**: Export `NormalizeToolSchema(raw json.RawMessage) (json.RawMessage, error)` (fast `{}` check without full map unmarshal); reject duplicate tool names in `initMCPState`; fix `programmaticToolNamesWithCap` with precomputed `{raw, norm}` and fixed-width hashed disambiguation strictly `<= maxLen` (zero `suffix[:65]` panic, zero `maxLen` overflow); canonicalize `call.Arguments` ONCE in `serveHTTP` (drop re-canonicalization in `finishStep`); drop redundant `json.Valid` inside `DecodeJSON`; store `mcpPrefix` & `callPrefix` once in `initMCPState`; eliminate `delivery.content` string round-trip and promote static MCP JSON replies to package vars.
  - **R3/R11**: Single-pass outbound RPC marshaling struct (remove `Marshal(inner)` -> `RawMessage` -> `Marshal(envelope)` double-marshal in `send`, `cancelPrompt`, `answerCallback`); single-pass `parseSessionUpdate` struct decode + shared `parseACPUsage`.
  - **R5/R6/R7/R8/R9/R10 + M5 + B10 + B11 + B15 + L3a (`egress.go`)**:
    - Export `SanitizeErrorText(msg string, secrets ...string) string` + single-pass `gjson.ParseBytes` for `ExtractProviderCode` + `UpstreamErrorMessage` (eliminating `json.Marshal`->`gjson` round-trip at `L282-283` and dual JSON parsing).
    - Build `egressSecrets` lazily ONLY on error paths via `m.egressSecrets(target, worker)` (no per-attempt allocation on 200 OK; reuse `RedactSecrets` in `workerProcess.startupError` with `w.token, w.home, m.root`).
    - Redact ALL `egress.go` failure errors written to `finishAttempt`/`recordFailure` (`L224, 244, 285-286, 306-308, 323-324, 348, 354, 365, 371`).
    - Guard `recordFailure` with `s.step == step && step.phase == stepActive` (`B10a`); canonicalize `target.Headers` and run `stripHopByHopHeaders` AFTER merging `target.Headers` (`B10b`); `request.Header.Del("Content-Length")` (`L3a`); keep SSE+`[DONE]` mandatory for `stream: true` (`L3b` intentionally preserved).
    - Short-circuit `3xx` before `ExtractProviderCode`/`UpstreamErrorMessage`; reuse `controller := http.NewResponseController(w)`; eliminate duplicate `response.Header.Clone()` on 200 OK; single `gjson.GetManyBytes(body, "tools", "tool_choice")` scan; trim `[DONE]` once per SSE frame; fix `attemptObserver.observe` so trailing `usage: {}` never overwrites non-zero tokens (`B15`).
  - **R18/R19/R20 + L4c + L6**: Deduplicate `applyUpdate`/`installID` overflow & metadata blocks, `acquireEvict` -> `claimCleanupLocked`, `waitCall`, `sendAsync` (nil `ack`), `drainAndCheck`, `worker.isDead()`, sentinel errors `errWorkerStopped`/`errManagerStopped`, shared `mistralProviderTOML`; omit duplicate lowercase `http_proxy`/`https_proxy`/`no_proxy` on `runtime.GOOS == "windows"`; convert all inline comments in `runtime.go`/`egress.go`/`mcp_bridge.go` to English.

### Patch `0004-gateway-forwarding.patch` (Gateway Forwarding, Unified Request IR, WS Bridge & Shutdown)
- **Unified Single-Parse Request Pipeline (`mistral_http.go` + `mistral_acp.go`)**:
  - Introduce one shared `parseMistralChatRequest(body []byte) (*mistralParsedChatRequest, error)` (single `json.Unmarshal`, resolving `model`, `modelSpec`, `stream`, `thinking`, `temperature`/`top_p`, `max_output_tokens` as normalized int, `tools` with `mistralacp.NormalizeToolSchema` + duplicate-name rejection, `tool_choice`, `parallel_tool_calls`, and typed `messages` with single-pass `role`/`content` decode).
  - Both `buildMistralHTTPPayload` (reusing precomputed static `init()` Vibe metadata using `mistralacp.VibeVersion`, and reused directly on 402/2304 fallback without re-parsing `body`!) and `buildMistralACPRequest` (with lazy `BuildColdPrompt` so resumed turns skip history building & remote image downloads!) project from this SAME IR — eliminating the 11 normalizer drifts!
  - Fix every verified protocol/sanitization bug inside the unified pipeline:
    - **H3**: `mistralThinkingSubchunks` returns `(chunks, nonEmpty, modified)`; single-block branch preserves outer `signature`/`closed` untouched only when `!modified`, and rewrites `thinkBlocks[0]["thinking"]` + `changed = true` when modified.
    - **H4 + N1**: `mistralResumeCandidate.accept(id)` resets candidate on unmatched/orphan `tool` messages instead of returning HTTP 400 `"duplicate Mistral tool_call_id"`, and **delete `L699`** (`request.PrefixHash = candidate.prefixHash`) so cold-replayed Turn 2 stores `fullHash` and allows Turn 3 resume!
    - **M4 + B15 + B17**: Leading-`user` bridge checks first non-system message (`[system, assistant]`, `[assistant, user]`, `[system, assistant, user]`); always delete `tool_choice` & `parallel_tool_calls` when `tools` is absent OR empty; normalize scalar `""` content alongside `tool_calls` to `null`; emit integer `max_tokens` (never float `64.0`).
    - **M6**: Reject duplicate `tool.Function.Name` with HTTP 400.
    - **B8**: Ensure conversation-wide unique 9-char `tool_call_id`s across turns AND collision-safe synthetic `"call_syn_N"` generation.
    - **B13 + M3a**: Validate `data:` image URLs with magic-byte/MIME checks (`isBackfillImageContent` + `detectedImageContentType`), wrap `fetchMistralACPImageBase64` `io.ReadAll` with `context.AfterFunc`, and disable unallowlisted redirects (`WithHTTPUpstreamRedirectsDisabled`).
    - **B16**: Align unknown-model reasoning support when `reasoning_effort` is passed.
- **Shutdown Ordering (`H2b` — `openai_gateway_service.go` + `mistral_acp.go`)**:
  - In `CloseOpenAIWSPool`: capture `manager, init, cancel` under `s.mistralMu`; if `manager != nil`, call `manager.Close(closeCtx)` **before** `cancel()`; if `manager == nil && init != nil`, cancel `runtimeCtx` to abort in-flight provisioning and wait on `<-init.ready` bounded by `closeCtx`.
  - In `mistralRuntime`: if `closed && manager != nil`, call `manager.Close` **before** `cancel()` and **before** `close(init.ready)`.
- **Separate Retry Tokens (`B9` — `mistral.go` / `mistral_http.go` / `openai_upstream_connection_reset.go`)**:
  - Keep `resetRetry` (`openAIUpstreamRetryKey`) strictly for TCP keepalive resets, and a separate `walletFallback` `atomic.Bool` on `mistralRequestState` for 402/2304 `allow_api_fallback` so a keepalive reconnect never disables 402 fallback!
- **Unified Outbound Request, Header Hygiene, Response Normalizer & Ops (`mistral_http.go`, `mistral_acp.go`, `openai_plugin_transport.go`, `openai_gateway_cc_pipeline.go`, `openai_ws_http_bridge.go`)**:
  - **M1 + B4 + B5 (`openai_plugin_transport.go`, `openai_gateway_cc_pipeline.go`)**: In `doMistralAccountTestUpstream`, derive `stream := gjson.GetBytes(body, "stream").Bool()` and pass `account.GetOpenAIUserAgent()` (never Codex's `User-Agent`), avoid double `ApplyHeaderOverrides`, and strip `Originator`, `X-Codex-*`, `X-Openai-Internal-Codex-Responses-Lite` in `carrierCCHeaders`.
  - Pass `targetURL` & `bearerToken` through to `forwardViaMistralACP` (no re-derivation); compute `affinity` lazily ONLY on HTTP lanes (`R8`); call `EnsureMistralRequestIDHeader` only on HTTP lanes (`R18`); add `beginMistralForward` helper deduplicating the 4 gateway entrypoints (`R5`).
  - **L5 + R11 (`mistralCCResponseNormalizer`)**: Only allocate `SSEReader` when `stream == true`; restrict empty-string `content == ""` slow-path trigger to `delta` only; only trigger `tool_calls` slow path when `n.rewrite != nil && len(n.rewrite.ToolIDReverse) > 0` and an actual ID matches; fix raw `string(part["type"]) == "\"thinking\""` (`B19`).
  - **R14 + M5 + L7 + B10 (`mistral_acp.go`)**: Only allocate `delta`/`mistralToolCalls(..., true)` when `s.stream`; share `mistralChatEnvelope` & `mistralJSONErrorResponse`; scrub `turnErr` via `scrubMistralClientError` (without double `logredact.RedactText`) before `writer.CloseWithError` and `return nil, firstErr` (preserving `context.Canceled`/`DeadlineExceeded`/`ErrACPBusy`); log `finish_reason = ""` when `turnErr != nil` (`L7`); track explicit `state.returnedHTTPError` flag so post-200 mid-stream 4xx/5xx ACP errors are always recorded to Ops (`B10`); guard `s.openaiGatewayService == nil` and handle 3xx in `testMistralConnection` (`B11`, `B14`).
  - **B11 (`openai_ws_http_bridge.go`)**: Call `validateMistralResponsesHistory(body)` and check `resp.StatusCode >= 200 && resp.StatusCode < 300` before `newMistralChatResponsesBody`; skip redundant `mistralCCResponseNormalizer` SSE re-framing on WS bridge when `mistralChatResponsesBody` normalizes chunks directly (or share the chunk helper cleanly).

### Patch `0005-quota-account-policy.patch` (Quota Probe, Repo Locks, Identity & Rate-Limit Policy)
- **Single-source COW Extra / Rate-Limit Helpers & JSON Equality (`mistral_usage.go`, `account_repo.go`, `admin_account.go`)**:
  - Export `service.MistralJSONEqual(left, right any) bool` (delete duplicate `repository.jsonValueEqual` — `N4`).
  - Export COW `service.StripMistralModelRateLimits(extra map[string]any, wallets ...string)` and `service.StripMistralManagedExtra(extra map[string]any, stripHolds bool)` — NEVER mutating caller's nested `extra["model_rate_limits"]` map in place (`M2`, `B5a/b/c`).
  - In `account_repo.go`: pass Query 1's `identityUnchanged` & `proxyUnchanged` into `lockedMistralAccountState` to eliminate redundant DB credential fetches and 14 JSON marshals (`R6`); always clone `model_rate_limits` from locked `currentExtra` (preserving concurrent non-Mistral holds); deduplicate `RecoveredWallets` validation in `updateMistralQuotaSnapshotInTx`; avoid 4× SQL expansion in `mistralQuotaCleanupSQL` (`R8`); fix `NULLIF(extra ->> 'mistral_usage_updated_at', '')::timestamptz` (`B6b`); add `accountTransactionScope` & `ErrTxStarted` sync in `UpdateMistralQuotaSnapshot` (`B6c`); fix `BulkUpdate` SQL proxy branch to include `AND type = 'apikey'` and align `NULL` vs `'null'::jsonb` (`COALESCE(..., 'null'::jsonb)`); check & patch `UpdateCredentials` / `RevertProxyFallback` if clean (`d >= 4` with `quota-extension`).
  - **Unify `MistralQuotaConnectionKey` (`mistral_usage.go`)**: Hash ONLY `[Platform, Type, filteredCredentials(MistralQuotaIdentityKeys()), ProxyID, proxyConnectionTuple(Proxy)]` so editing `model_mapping` or proxy `Name`/`UpdatedAt` never invalidates quota probes or evicts parked ACP workers! Pass computed `connectionKey` from `QueryUsageForAccount` into `queryMistralQuota` (`R4`).
- **Quota Probe & Security Fixes (`mistral_usage.go`, `cn_provider_quota_service.go`)**:
  - **B4 (Security)**: Enforce `cnValidateProbeURL(s.cfg, budgetURL)` and `cnValidateProbeURL(s.cfg, subURL)` in `QueryUsageForAccount` / `queryMistralQuota`! Reuse `isOfficialMistralAPIHost` from `0001`.
  - **M3a + B6a**: Add `context.AfterFunc(callCtx, func() { _ = resp.Body.Close() })` around `io.ReadAll`, and separate HTTP `callCtx` (`15s`) from outer `probeCtx` (`20s`) so DB persistence is never starved!
  - **M3b + B8 + R3**: Use `mistralWalletSpecs` to write `effectivePayG` once per wallet (no double write); when HTTP 200 `/v1/billing/budget` parses cleanly and a wallet is `null`, write `nil` removals for that wallet's `mistral_<w>_*` keys; when `subscription` returns `401`, do NOT mark `Success: true` or persist; recover `mistral:<wallet>` holds when `used < 100` OR `payg` is enabled (`B1` recovery counterpart); sync cleared `recoveredWallets` out of in-memory `account.Extra["model_rate_limits"]` via COW after commit (`M2`/`B5c`).
- **Admin & Rate-Limit Fixes (`admin_account.go`, `ratelimit_service.go`, `scheduler_cache.go`)**:
  - **B2**: Validate `validateMistralPolicy` in `UpdateAccountExtra` (on merged extra) before persisting!
  - **B3**: Clear `MistralManagedExtraKeys` inside `ResetAccountQuota` (atomically or cleanly alongside clearing `model_rate_limits`).
  - **B7**: Place `HandleUpstreamError` Mistral hook AFTER `tempUnschedRulesApply` / `HandleUpstreamModelNotFound` / `529` (matching Command Code / Cline placement) and only classify on `402`/`403`/`429`!
  - **R9 + R10**: Replace `filterSchedulerExtra` duplicate loop with `keys = append(keys, service.MistralManagedExtraKeys...)` (verify `d >= 4` with `quota-extension`), and replace `mergeBulkJSONMap` with `maps.Clone` + `maps.Copy`.

### Patch `0006-admin-ui.patch` (Admin UI & Frontend Reuse)
- **Reuse & Cleanups (`credentialsBuilder.ts`, `useModelWhitelist.ts`, `UseKeyModal.vue`, `platformColors.ts`)**:
  - Reuse `resolveProviderAccountMode('mistral', value)` instead of duplicating `mistralAccountMode()` (`R1`).
  - Replace `applyMistralAccountFields` with form-mode-aware `applyMistralExtra(extra, accountMode, allowApiFallback, formMode)` so `CreateAccountModal` and `EditAccountModal` do not re-write `credentials.account_mode` twice or diverge on `payg` `allow_api_fallback` (`R2`, `Bug 5`).
  - Remove dead `if (!trimmed) return true` and reject empty userinfo in `isOfficialMistralBaseUrl` (`R4`).
  - Remove test-only `export const mistralPresetMappings` in `useModelWhitelist.ts` and define the single array matching all sibling platforms (`R7`).
  - Delete dead `case 'mistral':` in `UseKeyModal.vue:710` and add `mistral: 'mistral-large-latest'` to `preferredModels` (`UseKeyModal.vue:1308`).
  - Align `platformColors.ts` dark classes on `BADGE_LIGHT` & `BUTTON` (`R9`).
- **UI Reactive & Form Fixes (`CNProviderQuotaCell.vue`, `CreateAccountModal.vue`, `EditAccountModal.vue`)**:
  - **M7 + Bugs 1–3 (`CNProviderQuotaCell.vue`)**:
    - Include `props.account.updated_at ?? ''` in Mistral's `autoProbeKey` so rotating `api_key` / changing `account_mode` / `header_overrides` clears the old key's 15m `403` backoff.
    - Include `account_mode` and `header_override_enabled`/`header_overrides` (or `updated_at` + cleared-snapshot detection `snap !== prevSnap && snapshotIsStale.value`) in Mistral's probe-invalidation watcher so rotating `api_key`/`account_mode`/`header_overrides` clears stale `error.value` / `probeData.value` and triggers `maybeAutoProbe()`; also trigger `maybeAutoProbe()` when a mounted cell is rebound to a different Mistral `account.id` with a stale/missing snapshot.
  - **Bug 4 (`CreateAccountModal.vue`)**: Reset `mistralAllowApiFallback.value = false` when `form.platform` switches away from `'mistral'`.
  - **Bug 5 & 6 (`EditAccountModal.vue`)**: Guard Mistral submission block with `props.account.type === 'apikey'`, and coerce legacy stored `api_protocol: 'anthropic'` to `'chat_completions'` for Mistral accounts on load.

### Plugin Tests (`plugins/sub2api-mistral-provider/tests/`)
- Deduplicate ~850–900 lines of boilerplate across `test_mistral_acp_runtime_test.go` (`T1–T9`, also fixing wrong-mutex reads at `1415/1470/2595`, lock-nesting at `1385/1420`, and `"egress-mcp:close"` at `2544`), `test_mistral_service_test.go` (`T1–T8`, replacing tautological `noAllowlistUpstream` at `L1035` and actually asserting `ResetAccountQuota` clears `MistralManagedExtraKeys` at `L1053`), `test_account_repo_mistral_quota_test.go` (`T1–T4`, fixing unlocked `scripted.queries` read at `L462`), and `test_mistral_account_ui.test.ts` (`T1–T6`, replacing tautology at `L201` with literal 6-pair assertions).
- Add focused regression tests covering EVERY confirmed High/Critical/Medium bug above (`H1–H5`, `N1`, `M1–M7`, `L4`, `L7`, `A-B2/B3/B4/B5/B6/B9/B10/B15`, `B-B1/B2/B4/B8/B9/B10/B11/B12/B13`, `C-B1/B2/B3/B4/B5/B6/B7/B8`, `D-Bugs 1–6`).
