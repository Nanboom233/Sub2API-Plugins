# Research: Empirical Verification of `final-check-codex-astra-v2.md`

- **Query**: Strictly read-only, zero-context empirical verification of every blocker and residual observation reported in `scratch/final-check-codex-astra-v2.md` against primary source (`plugins/*/patches/*.patch`, `plugins/*/tests/*`, `.trellis/spec/backend/*.md`, and pristine `scratch/upstream-v0229` / `upstream-v0227`).
- **Scope**: Internal (read-only primary source + git history + Go module cache `tidwall/gjson`).
- **Date**: 2026-12-13

## Executive Verdict Summary

| # | Item | Verdict | Release-Blocking? | Recommended Action |
|---|---|---|---|---|
| 1 | **Blocker 1**: Antigravity API-key (and legacy `upstream`) empty `base_url` on `gemini-*` models (`codex-candy-eval` `0004:432-437, 806-818`) | **CONFIRMED REAL (High — third-party credential leak)** | **YES** | Add 3-line guard at `0004:807` (`+3` net lines, `0` new helpers/types) + extend existing subtest `test_service_account_codex_eval_service_test.go:437-449` (`+2` net lines). |
| 2 | **Blocker 2**: 4 upstream `AccountUsageCell.spec.ts` failures (`97/101`) | **FALSE BLOCKER FOR `v0.2.29` SYNC (100% pre-existing, spec-documented intentional overrides)** | **NO** (AC2 wording caveat) | **Do NOT apply auditor's proposed revert** (breaks default `/v1/usage` for third-party Gemini relays and `api-key-quota.md:247, 263-268`). Document the 4 pre-existing spec overrides against AC2. |
| 3 | **Blocker 3**: `.trellis/scripts/common/__pycache__/` (6 `.cpython-314.pyc` files at `13:48:30`) | **SELF-INFLICTED BY CODEX CLI HOOK (`.codex/hooks.json:7`, missing `-B`)** | **NO** (hygiene cleanup only) | Trash `.trellis/scripts/common/__pycache__/` before final hygiene check. Already gitignored (`.trellis/.gitignore:31`); zero other `__pycache__`/`*.pyc` in repo. |
| 4 | **Residual A**: `gjson.Result.String()` non-string coercion in `parseACPSessionUpdate` (`mistral` `0003:1849, 1851`) | **THEORETICAL / LOW RISK** | **NO** | **Optional `+0`-line fix** (`.String()` -> `.Str`, drops non-string cleanly without killing worker) **only if** Mistral rebuild is already planned; otherwise **no change** to avoid rebuilding 10 standalone Mistral binaries for theoretical input. Never fail-closed. |
| 5 | **Residual B**: `M-LIVE-2` same-turn duplicate tool IDs & `M-LIVE-3(a)` modulo bias (`5/256` vs `4/256`) / ACP collision check | **THEORETICAL NOISE** | **NO** | **No change** (KISS/YAGNI). Same-turn duplicate IDs are protocol-invalid; modulo bias costs `0.08` bits (`p_collision = 3.87e-13` at 100 calls/session). |

---

## 1. Blocker 1 — Antigravity API-Key Account with Empty `base_url` on `gemini-*` Models

**Verdict: CONFIRMED REAL (High — Credential Disclosure to Google AI Studio).**

### 1.1 Exact Call Chain Verification

1. **Creation form vs stored rows**: `upstream-v0229/frontend/src/components/account/CreateAccountModal.vue:6393-6427` rejects empty `upstreamBaseUrl` at `L6398` when creating an Antigravity upstream (`type: 'apikey'`, `L6426`) account via UI. Stored DB rows (API-created, imported, edited, or legacy) bypass the form and are accepted directly by `SendCodexEvaluation`.
2. **Entry & dispatch (`plugins/codex-candy-eval/patches/0004-admin-channel.patch:193-198, 429-438`)**:
   ```go
   // 0004:197
   return account.IsOAuth() || account.Type == AccountTypeAPIKey || account.Type == AccountTypeUpstream
   ```
   ```go
   // 0004:432-438
   if credentialAccount.Platform == PlatformAntigravity && credentialAccount.Type == AccountTypeAPIKey && !strings.HasPrefix(model, "gemini-") {
       return s.sendCodexAnthropicEvaluation(ctx, account, credentialAccount, model, body)
   }
   switch credentialAccount.Platform {
   case PlatformGemini, PlatformAntigravity:
       return s.sendCodexGeminiEvaluation(ctx, account, credentialAccount, model, body)
   }
   ```
   - `PlatformAntigravity` + `AccountTypeAPIKey` + `gemini-*` model skips `L432` and enters `sendCodexGeminiEvaluation` at `L437`.
   - **Additional hit found**: legacy `PlatformAntigravity` + `AccountTypeUpstream` (which also stores a relay `api_key` + `base_url`, see `upstream_billing_probe.go:1106-1109`, `antigravity_token_provider.go:77-83`) ALSO skips `L432` (for *any* model) and enters `sendCodexGeminiEvaluation` at `L437`.
3. **Fallback to Google AI Studio (`0004:764-818` -> upstream `account_test_service.go:2585-2615`)**:
   - In `sendCodexGeminiEvaluation` (`0004:765-808`), both `IsOAuth()` branches (`L765`, `L767`) are `false` for `AccountTypeAPIKey` and `AccountTypeUpstream` (`Account.IsOAuth()` is `AccountTypeOAuth || AccountTypeSetupToken` at `upstream-v0229/backend/internal/service/account.go:284-286`).
   - `0004:806-808` executes `s.buildGeminiAPIKeyRequest(ctx, credentialAccount, model, geminiPayload)`.
   - Upstream `buildGeminiAPIKeyRequest` (`upstream-v0229/backend/internal/service/account_test_service.go:2591-2594, 2612`):
     ```go
     baseURL := account.GetCredential("base_url")
     if baseURL == "" {
         baseURL = geminicli.AIStudioBaseURL
     }
     ...
     req.Header.Set("x-goog-api-key", apiKey)
     ```
   - `geminicli.AIStudioBaseURL` is `"https://generativelanguage.googleapis.com"` (`upstream-v0229/backend/internal/pkg/geminicli/constants.go:7`).
   - `0004:818` sends the HTTP request with the Antigravity relay key in `x-goog-api-key` to `https://generativelanguage.googleapis.com/v1beta/models/<model>:streamGenerateContent?alt=sse`.

### 1.2 How Upstream Sub2API v0.2.29 Itself Handles `PlatformAntigravity` + `AccountTypeAPIKey`

- **Upstream connection test**: `routeAntigravityTest` (`account_test_service.go:2524-2532`) routes `AccountTypeAPIKey` + `gemini-*` straight to `testGeminiAccountConnection` (`L2485`) -> `buildGeminiAPIKeyRequest` (`L2591-2612`), so **upstream's own connection test also falls back to `AIStudioBaseURL`** (and its Claude branch at `L2529 -> L592 -> account.go:1227` also falls back to `https://api.anthropic.com`).
- **Upstream live Gemini gateway**: `gemini_messages_compat_service.go:592,670,1171,1239` and `gemini_chat_completions_compat_service.go:357,434` call `account.GetGeminiBaseURL(geminicli.AIStudioBaseURL)` (`account.go:1237-1246`), which also returns `AIStudioBaseURL` when `base_url == ""`.
- **Upstream model catalog sync**: `buildAntigravityAPIKeyModelsRequest` (`upstream_models.go:1186-1189`) explicitly **rejects** empty `base_url`:
  ```go
  if baseURL == "" {
      return nil, newUpstreamModelSyncConfigError("Antigravity API-key base URL is required for upstream model sync", nil)
  }
  ```
- **Why this is still a real blocker in `codex-candy-eval`**: Our plugin explicitly guards against leaking non-official relay keys to official hosts on both its Anthropic branch (`0004:700-702`, tested for Antigravity on Claude at `test_service_account_codex_eval_service_test.go:437-449`) and its OpenAI branch (`0004:501-505`, fixed in C1 and tested at `L510-524`). Leaving `sendCodexGeminiEvaluation:806` unguarded violates the exact same security invariant on the `gemini-*` half of Antigravity API-key accounts.

### 1.3 Exhaustive Empty-`base_url` Sweep Across All Remaining Branches

Verified across all 14 concrete upstream platforms (`domain/platforms.go:40-52`: `anthropic`, `openai`, `gemini`, `antigravity`, `grok`, `kimi`, `zhipu`, `deepseek`, `minimax`, `opencode_go`, `typesafe`, `command_code`, `cline`, `ollama_cloud`) plus sibling `mistral`, and all supported account types (`0004:197`: `oauth`, `setup-token`, `apikey`, `upstream`):

| Function & Branch (`0004-admin-channel.patch`) | Reached By | Empty `base_url` Destination | Third-Party Leak? |
|---|---|---|---|
| `sendCodexAnthropicEvaluation` `isOAuth` (`672-682`) | `PlatformAnthropic` (`oauth`, `setup-token`) | `testClaudeAPIURL` (`api.anthropic.com`) | **No** (Anthropic's own host) |
| `sendCodexAnthropicEvaluation` `!isOAuth` `GetAnthropicProtocolBaseURL() != ""` (`692-698`) | Multi-protocol (`kimi`, `zhipu`, `deepseek`, `minimax`, `opencode_go`, `command_code`, `ollama_cloud`, `mistral`) | Provider's own `defaultProviderBaseURL(APIProtocolAnthropic)` (`provider_profile.go:93-249`) | **No** (each provider's own official host) |
| `sendCodexAnthropicEvaluation` `!isOAuth` `else` (`699-713`) | `PlatformAnthropic` or `PlatformAntigravity` (`apikey`, non-`gemini-*`) | Rejects if `Platform != PlatformAnthropic` (`L700-702`); `api.anthropic.com` for `PlatformAnthropic` only | **No** |
| `sendCodexGeminiEvaluation` `IsOAuth() && PlatformGemini` (`765-766`) | `PlatformGemini` (`oauth`, `setup-token`) | Google Code Assist or `AIStudioBaseURL` (`account_test_service.go:2618-2656`) | **No** (Google OAuth -> Google) |
| `sendCodexGeminiEvaluation` `IsOAuth()` (`767-805`) | `PlatformAntigravity` (`oauth`, `setup-token`) | Google Code Assist (`project_id != ""`) or `AIStudioBaseURL` with Google OAuth token (`antigravity_token_provider.go:84-115`) | **No** (Google OAuth -> Google) |
| `sendCodexGeminiEvaluation` `else` (`806-808`) | `PlatformGemini` (`apikey`/`upstream`), `PlatformAntigravity` (`apikey` on `gemini-*`, `upstream` on all models) | `buildGeminiAPIKeyRequest` -> `generativelanguage.googleapis.com` with `x-goog-api-key` | **YES — `PlatformAntigravity` leaks relay key to Google (Blocker 1)** |
| `SendCodexEvaluation` `isOAuth` (`449-467`) | `PlatformOpenAI` (`oauth`/`setup-token`); any other OAuth (`grok` OAuth) | `IsOpenAIAgentIdentity()` requires `IsOpenAIOAuth()` (`openai_agent_identity.go:57-62`); `GetOpenAIAccessToken()` returns `""` if `!IsOpenAI()` (`account.go:1904-1909`) -> error at `L453`, 0 requests | **No** |
| `SendCodexEvaluation` `!isOAuth` (`468-516`) | `PlatformOpenAI` (`apikey`/`upstream`/SIWC), multi-protocol, `PlatformGrok`, `PlatformTypeSafe` | Multi-protocol uses own `defaultProviderBaseURL` or `""` (`account.go:1671-1697, 1778-1795`); empty `baseURL` rejected at `L502-504` whenever `!credentialAccount.IsOpenAI()`; `api.openai.com` for `PlatformOpenAI` only | **No** |
| `CodexEvalModels` (`202-254`) | All platforms | `PlatformOpenAI` -> OpenAI host; `IsOpenAICompatible()` requires `strings.TrimSpace(GetCredential("base_url")) != ""` (`L247`); others return static `fallbackCodexEvalModels` (0 network requests) | **No** |

**Result**: **ZERO other empty-`base_url` third-party leaks exist.**

### 1.4 Minimal Structural Fix & Regression Test

- **Patch edit**: `plugins/codex-candy-eval/patches/0004-admin-channel.patch:806-808` (inside `sendCodexGeminiEvaluation`'s final `else` branch; update new-file hunk header at `L170` from `@@ -0,0 +1,986 @@` to `@@ -0,0 +1,989 @@`):
  ```go
  	} else {
  		if credentialAccount.Platform != PlatformGemini && strings.TrimSpace(credentialAccount.GetCredential("base_url")) == "" {
  			return nil, fmt.Errorf("No base URL configured for %s account", credentialAccount.Platform)
  		}
  		req, err = s.buildGeminiAPIKeyRequest(ctx, credentialAccount, model, geminiPayload)
  	}
  ```
- **Cost & properties**: **`+3` net lines**, `0` new helpers, `0` new types, `0` upstream file edits, exact symmetry with `0004:700-702` and `0004:502-503`. Protects **both** `PlatformAntigravity` `AccountTypeAPIKey` (`gemini-*`) and legacy `PlatformAntigravity` `AccountTypeUpstream`, catches whitespace-only `base_url`, and preserves native `PlatformGemini` API-key default, Gemini/Antigravity OAuth, and Antigravity API-key with configured `base_url` (`TestCodexEvalAntigravityAPIKeyProtocols` at `test_service_account_codex_eval_service_test.go:131-159` and `L278-302`).
- **Regression test**: extend existing subtest at `plugins/codex-candy-eval/tests/test_service_account_codex_eval_service_test.go:437-449` (**`+2` net lines**, no new `Test*` function or sender matrix, compliant with `.trellis/spec/backend/native-inspection.md:362`):
  ```go
  	t.Run("non-anthropic-empty-base-never-leaks-to-api-anthropic", func(t *testing.T) {
  		account := &Account{
  			ID: 74, Name: "ag-missing-base", Platform: PlatformAntigravity, Type: AccountTypeAPIKey, Concurrency: 1,
  			Credentials: map[string]any{"api_key": "ag-secret-key"},
  		}
  		repo := &openAIAccountTestRepo{mockAccountRepoForGemini: mockAccountRepoForGemini{accountsByID: map[int64]*Account{74: account}}}
  		upstream := &queuedHTTPUpstream{}
  		svc := &AccountTestService{accountRepo: repo, httpUpstream: upstream, cfg: &config.Config{}}
  		for _, model := range []string{"claude-sonnet-4-6", "gemini-3-flash"} {
  			reqBody := []byte(`{"model":"` + model + `","stream":true,"input":[{"role":"user","content":"Reply with OK."}]}`)
  			_, err := svc.SendCodexEvaluation(context.Background(), 74, reqBody, nil)
  			require.ErrorContains(t, err, "No base URL configured", model)
  			require.Empty(t, upstream.requests, model)
  		}
  	})
  ```

---

## 2. Blocker 2 — Four Upstream `AccountUsageCell.spec.ts` Failures (`97/101`)

**Verdict: FALSE BLOCKER FOR `v0.2.29` SYNC — ALL 4 FAILURES ARE 100% PRE-EXISTING, SPEC-DOCUMENTED INTENTIONAL PLUGIN OVERRIDES.**

### 2.1 Exact Provenance (`v0.2.27` HEAD vs `v0.2.29` Working Tree)

1. **`git -C plugins/sub2api-quota-extension diff HEAD -- patches/quota-extension.patch`** confirms **ZERO functional changes** between `v0.2.27` `HEAD` (`6a559bf`) and our `v0.2.29` working tree in:
   - `AccountUsageCell.vue` `shouldFetchUsage` (`patch:2152-2155` vs `HEAD:2153-2156`),
   - `AccountUsageCell.vue` `watch(usageRefreshKey)` (`patch:2211-2223` vs `HEAD:2212-2224`),
   - `accountUsageRefresh.ts` `buildAccountUsageRefreshKey` (`patch:2656-2674` vs `HEAD:2679-2691`),
   - `AccountsView.vue` `accountSupportsBatchUsage` (`patch:2704-2706` vs `HEAD:2721-2723`).
   The **only** functional diff in `AccountUsageCell.vue` for `v0.2.29` was dropping `?.eligible` on `account.ollama_cloud_usage` (`L705`, `L775`), which made all 3 new `v0.2.28` `ollama_cloud` tests in `AccountUsageCell.spec.ts:471-541` pass.
2. **All 4 failing tests ALREADY existed verbatim in pristine `upstream-v0227/frontend/src/components/account/__tests__/AccountUsageCell.spec.ts`**:
   - `v0.2.27:163-182` (`v0.2.29:180-199`, `L197`): `'refreshes gemini apikey snapshots without forcing upstream reads and reuses the new cache'`
   - `v0.2.27:219-237` (`v0.2.29:236-254`, `L252` ×2 for `batch = false` & `batch = true`): `'sends no usage request when one relay Gemini base_url becomes another (batch false/true)'`
   - `v0.2.27:2237-2285` (`v0.2.29:2329-2378`, `L2377`): `'Gemini 第三方上游 API Key 按普通 Key 账号展示今日统计与额度，不显示 Gemini 徽章'`

### 2.2 Detailed Verification of Both Failure Groups Against Spec & Backend

#### Group A — 3 Failures (`L252`×2, `L2377`): Gemini Third-Party Relay API-Key Query Eligibility

- **Plugin code**: `quota-extension.patch:2153-2154` (`AccountUsageCell.vue` `shouldFetchUsage`) and `quota-extension.patch:2705-2706` (`AccountsView.vue` `accountSupportsBatchUsage`):
  ```ts
  if (usesQuotaScript.value) return true
  if (props.account.type === 'apikey' && props.account.credentials?.base_url && !isMultiProtocolApiKeyPlatform(props.account.platform)) return true
  ```
- **Git provenance**: Introduced in the **initial feature commit** `c15a454` (2026-10-26, `feat(quota): extend native API-key usage reporting`); unchanged through `HEAD` (`6a559bf`) and `v0.2.29`.
- **Spec contract (`.trellis/spec/backend/api-key-quota.md:247-248`)**:
  > Without a script, add general usage requests only for standard-cell API-key platforms with a nonempty `base_url`.
  > Keep existing multi-protocol eligibility and native platform cells for those accounts.
- **Backend alignment (`quota-extension.patch:1738-1761`, `account_usage_service.go`)**:
  - Upstream `AccountUsageCell.vue:878` sets `showUsageWindows = false` for `isGeminiThirdPartyApiKey` (`!isOfficialGeminiBaseUrl(creds?.base_url)`), placing third-party Gemini relay API keys into the **standard API-key cell** (which mounts `<UpstreamQuotaUsage>`).
  - Backend `getUsageForAccount` (`patch:1738-1761`) treats `platform: "gemini", type: "apikey"` with a relay `base_url` as eligible (`IsUpstreamBillingProbeIdentity("gemini", "apikey") == true` at `upstream_billing_probe.go:1111-1113`; `upstreamBillingProbeTargetIsOfficialAPI(relayURL) == false`), calls `getGeminiUsage` (returns empty `&UsageInfo{UpdatedAt: &now}` because `QuotaForAccount` is false for relays, `upstream-v0229/backend/internal/service/account_usage_service.go:1113-1116`), and then calls `s.fillUpstreamAPIKeyUsage` (`GET <relay>/v1/usage`) to populate relay quota bars and balance!
- **Impact of following `codex-astra-v2`'s recommendation (`L39-41`)**: Reverting Gemini API-key eligibility to native upstream rules would **disable default upstream `/v1/usage` detection for all third-party Gemini relay API-key accounts**, breaking `api-key-quota.md:247` and stranding the backend handler that supports them.

#### Group B — 1 Failure (`L197`): Gemini API-Key `updated_at` in `buildAccountUsageRefreshKey`

- **Plugin code**: `quota-extension.patch:2656-2674` (`accountUsageRefresh.ts`) and `quota-extension.patch:2213-2223` (`AccountUsageCell.vue` `watch(usageRefreshKey)`):
  ```ts
  if (account.type === 'apikey') {
    return serializeSnapshotRefreshValue({
      ...
      // Saved keys are redacted. A saved update can change the hidden key.
      updated_at: account.updated_at,
      native_usage: account.platform === 'gemini' && !hasQuotaScript(account) ? nativeRefreshKey : undefined
    })
  }
  ```
- **Git provenance**:
  - `0e5f13b` (2026-11-21, `refactor(quota): align usage refresh with Sub2API v0.2.24`): added `account.type === 'apikey'` branch with `updated_at` and the `watch(usageRefreshKey)` invalidation block.
  - `0304d2a` (2026-11-29, `fix(quota): adapt quota patch and refresh key to Sub2API v0.2.26`): added `native_usage: account.platform === 'gemini' && !hasQuotaScript(account) ? nativeRefreshKey : undefined` while explicitly keeping `updated_at` in the same object.
  - Identical at `HEAD` (`6a559bf`) and `v0.2.29`.
- **Spec contract (`.trellis/spec/backend/api-key-quota.md:263-268`)**:
  > Extend native `buildAccountUsageRefreshKey(account)` with the API-key branch and reuse `serializeSnapshotRefreshValue`.
  > Include connection fields, `extra.quota_script`, proxy ID, TLS fields, and `updated_at` for API-key accounts.
  > Account responses omit the saved key. The save timestamp detects key-only changes without exposing credentials.
  > Reuse the native Gemini snapshot expression as `native_usage` for Gemini API-key accounts without a quota script.
- **Plugin test confirmation**: `plugins/sub2api-quota-extension/tests/test_usage_cell.test.ts:193-195` explicitly tests `['anthropic', 'oauth'], ['anthropic', 'setup-token'], ['gemini', 'oauth']` (deliberately excluding `['gemini', 'apikey']`) for ignoring unrelated `updated_at` changes, while `L107-109, 257-275` and `test_usage_batch.test.ts:116-119` explicitly assert that `updated_at` changes trigger refresh on API-key accounts.
- **Factual nuance on official Gemini API keys**: `AccountUsageCell.spec.ts:183` creates a Gemini API-key account with `credentials: undefined` (so `isOfficialGeminiBaseUrl(undefined) === true`), where backend `account_usage_service.go:1738, 1757` never makes an upstream `/v1/usage` call (only local DB `getGeminiUsage`). Thus an official Gemini API-key without a script technically gains nothing from `updated_at` invalidation — **but** the uniform `account.type === 'apikey'` branch is an explicit pre-existing design choice documented in `api-key-quota.md:263-268`, NOT a `v0.2.29` regression.

### 2.3 Relation to `NO BREAKING CHANGES TOWARDS Sub2API` & Task `AC2`

- `sub2api-quota-extension`'s **entire purpose** is extending API-key accounts (including third-party Gemini relays) to query `/admin/accounts/:id/usage`, so upstream tests asserting "third-party Gemini API keys never call `getUsage`" (`L252`×2, `L2377`) inherently contradict the plugin's spec (`api-key-quota.md:247`).
- Our `v0.2.29` sync introduced **zero new failures** (all 97/101 non-overridden upstream cases, including all new `v0.2.28`/`v0.2.29` `ollama_cloud` and `antigravity` tests and all of `EditAccountModal.spec.ts`, pass 100%).
- **Why `codex-astra-v2` marked it a blocker**: `.trellis/tasks/12-13-sync-plugins-v0229/prd.md:36, 44` (`AC2`) stated *"upstream `EditAccountModal.spec.ts` and `AccountUsageCell.spec.ts` all pass with zero failures"* without noting the 4 pre-existing spec-documented `sub2api-quota-extension` overrides.

---

## 3. Blocker 3 — `.trellis/scripts/common/__pycache__/` (6 `.cpython-314.pyc` Files at `13:48:30`)

**Verdict: SELF-INFLICTED BY CODEX CLI'S OWN `UserPromptSubmit` HOOK — NOT A RELEASE DEFECT.**

### 3.1 Forensic Evidence

1. **Filesystem inspection** (`stat -f "%Sm %z %N"` and repo-wide `find`):
   - Exact 6 files in `.trellis/scripts/common/__pycache__/` (all mtime `2026-12-13 13:48:30`, host `python3 -B --version` = `Python 3.14.8`):
     - `__init__.cpython-314.pyc` (3,152 B)
     - `active_task.cpython-314.pyc` (36,356 B)
     - `git.cpython-314.pyc` (9,964 B)
     - `io.cpython-314.pyc` (7,380 B)
     - `paths.cpython-314.pyc` (18,491 B)
     - `trellis_config.cpython-314.pyc` (11,515 B)
   - Repo-wide scan `find <repo> \( -name "__pycache__" -o -name "*.pyc" \) -not -path "*/.git/*"` confirms **zero other `__pycache__` or `*.pyc` files exist anywhere in the repository**.
   - Already ignored by git: `.trellis/.gitignore:31` (`**/__pycache__/`) and root `.gitignore:2` (`__pycache__/`).

2. **Exact root cause (6/6 transitive import fingerprint)**:
   - `.codex/hooks.json:4-11`:
     ```json
     "UserPromptSubmit": [
       {
         "hooks": [
           {
             "type": "command",
             "command": "python3 -X utf8 .codex/hooks/inject-workflow-state.py",
             "timeout": 15
           }
         ]
       }
     ]
     ```
     Notice `.codex/hooks.json` invokes `python3 -X utf8` **without `-B`** (unlike `.agent/hooks.json:6,14,23`, which invokes `python3 -B -X utf8`).
   - Exact transitive import closure of `.codex/hooks/inject-workflow-state.py`:
     - `inject-workflow-state.py:156`: `from common.active_task import resolve_active_task`
       -> imports `common.__init__` (`__init__.py:58` -> `paths.py`; `paths.py:20` -> `git.py`; `__init__.py:88` -> `active_task.py`; `active_task.py:21` -> `io.py`)
     - `inject-workflow-state.py:245`: `from common.trellis_config import read_trellis_config` -> `trellis_config.py`
     - **Resulting module set = `{__init__, paths, git, active_task, io, trellis_config}` — an exact 6-for-6 match!**
   - **Ruled out**:
     - `.trellis/scripts/task.py:33-71`: also imports `common.log`, `common.task_utils`, `common.tasks`, `common.task_store`, `common.task_context` (none of which have `.pyc` files).
     - `.codex/hooks/inject-subagent-context.py:194`: also imports `common.config` (no `.pyc` file).
     - `.codex/hooks/session-start.py:373`: also imports `common.tasks` (no `.pyc` file).
   - **Timeline match**: Codex auditor `t3hk` launched at `13:47:06`, received its prompt at `13:48:19`, triggering Codex CLI's `UserPromptSubmit` hook (`inject-workflow-state.py`) without `-B`, writing the 6 `.cpython-314.pyc` files at `13:48:30`.
   - **Cleanup**: Main agent can remove `.trellis/scripts/common/__pycache__/` before final hygiene check (note: any future Codex CLI prompt will recreate it unless `.codex/hooks.json` is updated with `-B` in a separate platform-config change).

---

## 4. Residual A — `gjson.Result.String()` Non-String Coercion in `parseACPSessionUpdate`

**Verdict: THEORETICAL / LOW RISK — NON-BLOCKING. If fixed, use `.Str` (`+0` net lines, drop non-string); DO NOT fail-closed.**

### 4.1 Primary-Source Verification

- `plugins/sub2api-mistral-provider/patches/0003-runtime-session.patch:1846-1855`:
  ```go
  switch update.Kind {
  // Only chunk updates send one text block. Tool updates send a content array.
  case "agent_message_chunk":
      parsed.kind, parsed.text = "text", gjson.GetBytes(update.Content, "text").String()
  case "agent_thought_chunk":
      parsed.kind, parsed.text = "reasoning", gjson.GetBytes(update.Content, "text").String()
  case "usage_update":
      parsed.usage, parsed.hasUsage = parseACPUsage(update.Meta)
  }
  ```
- **`tidwall/gjson` (`gjson.go:53-97, 391-413, 3301-3335`)**:
  - `Result.String()` (`gjson.go:72-97`) returns `"false"` for `False`, `"true"` for `True`, raw/formatted digits for `Number`, raw JSON text for `JSON` (objects/arrays), `t.Str` for `String`, and `""` for `Null`/missing.
  - Thus `{"sessionUpdate":"agent_message_chunk","content":{"text":false}}` or `{"content":{"text":{"a":1}}}` would produce `"false"` or `{"a":1}` as visible assistant/reasoning text.
  - By contrast, **`Result.Str`** (`gjson.go:57-59, 93-94, 391-413, 3301-3335`) is **only** populated for `Type == gjson.String` and is `""` for every non-string type (`False`, `True`, `Number`, `JSON`, `Null`/missing). `getBytes` (`gjson.go:3301-3335`) preserves `result.Str = ""` whenever `strh.data == nil` and copies the unescaped Go string when `Type == gjson.String`.

### 4.2 Risk & Fix Comparison

- **Practical risk**: **Very low / theoretical**. Valid ACP `agent_message_chunk` / `agent_thought_chunk` `ContentBlock` payloads carry a JSON string `"text"` (non-text content blocks like image/audio/resource omit `"text"`). Coercion only triggers if Vibe emits a schema-violating non-string `"text"` field on a chunk update.
- **Drop non-string vs fail-closed**:
  - **Fail-closed (`return acpUpdate{}, err`)**: **NOT recommended**. `read()` (`0003:1768-1772`) responds to any error from `parseACPSessionUpdate` by calling `w.closeTransport(err)`, killing the entire `vibe-acp` worker and aborting the user's turn — the exact failure mode fixed after the two live 502s (`acp-content-parse-audit.md:64-67, 120-129`). Reference bridges (`dsh/acp-runtime.js:1166`, `pi/acp-runtime.js:1225`) skip non-text chunks instead of killing the worker.
  - **Drop non-string via `.Str` (net `+0` lines)**: Replace `.String()` with `.Str` at `0003:1849` and `0003:1851`. Non-string `text` evaluates to `""` and is dropped cleanly by the existing downstream filters (`applyUpdate` `0003:1897`, `installID` `:1949`, drain `:2140`).
  - **Explicit `Type == gjson.String` alternative**: `+2` net lines (if collapsing both chunk cases) or `+4` net lines (separate cases); semantically identical to `.Str`.
- **Rebuild trade-off**: Fixing Blocker 1 alone touches **only** `plugins/codex-candy-eval` (requiring only the root combined build). Editing `plugins/sub2api-mistral-provider/patches/0003-runtime-session.patch` for Residual A would ALSO invalidate and require rebuilding the 10 standalone Mistral binaries (`plugins/sub2api-mistral-provider/dist/build/`). Recommendation: **optional / skip unless rebuilding Mistral anyway**; if edited, use `.Str` (`+0` net lines) + 1 table case in `TestMistralParseACPSessionUpdateContentShapes` (`test_mistral_acp_runtime_test.go:528-538`).

---

## 5. Residual B — `M-LIVE-2` Same-Turn Duplicate Tool IDs & `M-LIVE-3(a)` Modulo Bias / ACP Collision Check

**Verdict: THEORETICAL NOISE — RECOMMEND NO CHANGE (KISS / YAGNI).**

### 5.1 `M-LIVE-2`: Same-Turn Duplicate Tool IDs (`0004-gateway-forwarding.patch:1516-1562, 1600-1658`)

- **Verified behavior**: At `0004:1611`, if a single assistant message contains two `tool_calls` with the exact same `id`, the second hits `nextByRaw[rawID] != ""` and is assigned `syntheticID()` (`"call_syn_1"`). In `case "tool":` (`0004:1646-1651`), the first `tool` message with that `rawID` consumes and deletes `pendingByRaw[rawID]`; a second `tool` message with the same `rawID` finds `mapped == ""` and is skipped, so `closeTurn()` (`L1555-1562`) emits `"Tool call cancelled by user."` for the synthetic ID.
- **Why no change is warranted**:
  1. Duplicate `tool_calls[].id` inside a **single** assistant turn is **protocol-invalid and inherently ambiguous** across OpenAI Chat Completions, Responses API, Anthropic Messages, and Mistral API (no wire mapping can disambiguate which call a `tool_call_id` answers without assuming strict positional ordering, which breaks out-of-order parallel tool responses).
  2. No conformant client emits same-turn duplicate IDs (verified in `fix-plan-structural-audit.md:334` that `omp` itself appends `"dup"` when deduplicating).
  3. Separate-turn duplicate IDs (the real bug addressed by `M-LIVE-2`) work cleanly and are covered by `test_mistral_service_test.go:180-224`.
  4. Rejecting with HTTP 400 changes forgiving recovery behavior on malformed histories; adding queue slices to `pendingByRaw` adds complexity for invalid inputs (violating YAGNI).

### 5.2 `M-LIVE-3(a)`: Modulo Bias (`5/256` vs `4/256`) & ACP Collision Check (`0003-runtime-session.patch:374, 402-410, 815-817`)

- **Verified math**:
  - `mistralBase62Alphabet` has length `62` (`0003:374`); `256 = 4 × 62 + 8`.
  - `int(sum[i]) % 62` (`0003:407`) gives probability `5/256` (`1.953%`) for `'0'..'7'` and `4/256` (`1.5625%`) for the remaining 54 characters.
  - Per-character collision probability: $p_{\text{char}} = 8(5/256)^2 + 54(4/256)^2 = 1064/65536 \approx 0.01623535$ (vs uniform $1/62 \approx 0.01612903$).
  - 9-character pairwise collision probability: $p_{\text{pair}} = (1064/65536)^9 \approx 7.81 \times 10^{-17}$ (**53.51 bits** effective entropy vs **53.59 bits** uniform — a difference of **0.08 bits**).
  - Birthday collision probability inside a single ACP session (30 s park TTL, `s.mcpToken` 256-bit random hex at `0003:541`, monotonic mutex-protected `s.nextCallSeq` at `0003:815-817` never reset on resume):
    - `N = 100` tool calls: $\binom{100}{2} \times 7.81 \times 10^{-17} \approx 3.87 \times 10^{-13}$ (~1 in 2.6 trillion sessions).
    - `N = 1,000` tool calls: $\approx 3.9 \times 10^{-11}$ (~1 in 25 billion sessions).
- **Why no change is warranted**: `mistralToolCallID` generates non-cryptographic 9-character wire IDs only; adding rejection sampling or a `usedIDs` map on `acpSession` adds state and branches for a `< 4 × 10^-13` event (pure theoretical noise violating KISS/YAGNI).

---

## Files & Specs Referenced

| File Path | Relevance |
|---|---|
| `plugins/codex-candy-eval/patches/0004-admin-channel.patch:193-198, 429-516, 662-828` | Blocker 1 leak site (`L806-808`) & full empty-`base_url` sweep |
| `plugins/codex-candy-eval/tests/test_service_account_codex_eval_service_test.go:131-159, 278-302, 437-449, 510-524` | Existing Antigravity / empty-`base_url` regression tests |
| `scratch/upstream-v0229/backend/internal/service/account_test_service.go:2483-2656` | Upstream `routeAntigravityTest` & `buildGeminiAPIKeyRequest` |
| `scratch/upstream-v0229/backend/internal/service/upstream_models.go:1175-1213` | Upstream Antigravity API-key `base_url` requirement |
| `scratch/upstream-v0229/backend/internal/service/account.go:284-286, 1217-1246, 1671-1834, 1904-1909` | `IsOAuth`, `GetBaseURL`, `GetGeminiBaseURL`, `GetOpenAIBaseURL`, `GetOpenAIAccessToken` |
| `scratch/upstream-v0229/backend/internal/pkg/geminicli/constants.go:7` | `AIStudioBaseURL = "https://generativelanguage.googleapis.com"` |
| `scratch/upstream-v0229/frontend/src/components/account/CreateAccountModal.vue:6393-6427` | Antigravity upstream `base_url` UI validation |
| `plugins/sub2api-quota-extension/patches/quota-extension.patch:1738-1761, 2152-2223, 2656-2727` | Blocker 2 backend & frontend Gemini API-key / refresh-key hunks |
| `plugins/sub2api-quota-extension/tests/test_usage_cell.test.ts:27-53, 107-120, 193-215, 257-275` | Plugin Vue contracts for `updated_at` and Gemini refresh keys |
| `scratch/upstream-v0227` & `upstream-v0229` `frontend/src/components/account/__tests__/AccountUsageCell.spec.ts` | Pre-existing 4 upstream assertions (`L197`, `L252`×2, `L2377`) |
| `.trellis/spec/backend/api-key-quota.md:247-278` | Documented quota eligibility & `buildAccountUsageRefreshKey` contract |
| `.trellis/spec/backend/native-inspection.md:362` | Test-matrix restraint rule for `codex-candy-eval` |
| `.trellis/spec/backend/quality-guidelines.md:60-66` | `NO BREAKING CHANGES TOWARDS Sub2API` contract |
| `.trellis/tasks/12-13-sync-plugins-v0229/prd.md:36, 44` | Task AC2 wording covering `AccountUsageCell.spec.ts` |
| `.codex/hooks.json:4-11`, `.codex/hooks/inject-workflow-state.py:156, 245`, `.agent/hooks.json` | Blocker 3 root cause (`python3 -X utf8` without `-B`) |
| `plugins/sub2api-mistral-provider/patches/0003-runtime-session.patch:374, 402-410, 541-547, 815-817, 1822-1856, 1896-1897, 1948-1949, 2140-2143` | Residual A (`parseACPSessionUpdate`) & Residual B (`mistralToolCallID`, ACP seq) |
| `plugins/sub2api-mistral-provider/patches/0004-gateway-forwarding.patch:1516-1562, 1600-1658, 2018-2021` | Residual B (`buildMistralHTTPPayload` same-turn vs cross-turn tool IDs) |
| `GOMODCACHE/github.com/tidwall/gjson@*/gjson.go:53-97, 391-413, 3301-3335` | `gjson.Result.String()` vs `Result.Str` verified implementation |

## Caveats / Not Found

- Strictly read-only verification; no tests, builds, or file deletions were executed.
- In Blocker 2, note the tension between `.trellis/spec/backend/api-key-quota.md:247, 263-268` and the unqualified wording of `.trellis/tasks/12-13-sync-plugins-v0229/prd.md:44` (`AC2`); the main agent should decide whether to record the 4 pre-existing spec-documented overrides explicitly against AC2 rather than reverting plugin functionality.
- Removing `.trellis/scripts/common/__pycache__/` clears the workspace now, but any subsequent Codex CLI prompt will regenerate those exact 6 `.pyc` files while `.codex/hooks.json:7` omits `-B`.
