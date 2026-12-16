# Evidence: Mistral ACP Pre-Creation Download UI, Routes, Coexistence, and Installer

Scope: `plugins/sub2api-mistral-provider` (`v0.2.29`), sibling plugin patches, and unauthenticated public `Wei-Shaw/sub2api v0.2.29`.

## 1. Current `0002` / `0003` / `0004` Installer & Runtime Facts

- **Call chain**: `sendMistralCCUpstreamRequest` (`0004` `mistral_http.go:1739-1812`) -> `forwardViaMistralACP` (`0004` `mistral_acp.go:659-846`) -> `mistralACPRuntime` (`:99-146`, detached `runtimeCtx := context.Background()`) -> `newMistralACPManager` (`0003` `mistral_acp_runtime.go:1180-1242`, 10m `installCtx`) -> `ensureACPRuntime(ctx, root)` (`0002` `mistral_acp_install.go:114-169`).
- **Download/extract (`0002`)**: `vibe-acp v3.2.0` (`:38`, `93.7–142.8 MiB`) via `downloadACPToTemp` (`:247-281`, `http.Client{Timeout: 10m}`, process env proxy, `ContentLength`, `256 MiB` cap). `extractACPRuntime` (`:545-638`, `.zip` `:589-593`, `.tar.gz` `:615`) is called directly as 4-arg `extractACPRuntime(good, 0, t.TempDir(), false)` in `test_mistral_acp_runtime_test.go:571,577`.
- **Activation & GLIBC (`0002`)**: `promoteACPStage` (`:283-300,321`) runs before `activateACPRuntime` (`:149,189-215`). `smokeACPRuntime` (`:681-729`, 60s) runs `--version`. Non-glibc Linux (`acpNeedsPrivateGLIBC`, `:219-235`) downloads 3 Ubuntu `.deb`s (`ensureACPGLIBC`, `:324-361`, `<=16 MiB` each, `64 MiB` cap) and prepares loader (`prepareACPPrivateGLIBC`, `:461-543`, Windows-safe `os.CreateTemp` -> write -> `tmp.Close()` before `os.Rename`, `:529-542`).
- **Pre-existing mismatch**: `ensureACPRuntime` (`0002:136,152-154`, `test_mistral_acp_runtime_test.go:546-549`) returns `"version mismatch"` without deleting pre-existing `<root>/v3.2.0`.
- **Data dir & shutdown (`0004`)**: `mistralDataDir` (`mistral_acp.go:84-95`): `cfg.Plugins.DataDir` -> `DATA_DIR` -> `/app/data` -> `./data`. `closeMistralRuntime` (`:149-171`) owns a 10s `closeCtx`.
- **Cross-OS & redaction**: `mistral_acp_proc_unix.go` (`//go:build !windows`, `L805`), `mistral_acp_proc_windows.go` (`//go:build windows`, `L878`); `redactMistralText(account, msg, extraSecrets...)` (`0001:757`, `0003:1060`).

## 2. Upstream `v0.2.29` Routes, Auth, DI & Coexistence (`d >= 4`)

- `AccountHandler` (`account_handler.go:51-72`) holds `cfg *config.Config` (`:70`); adding `handler/admin/mistral_acp_handler.go` requires `0` edits to `wire.go`, `wire_gen.go`, `handlers.go`, `admin_service.go`, `admin_account.go`, `account_handler.go`.
- `admin := v1.Group("/admin")` (`routes/admin.go:26-34`): `adminAuth` (`middleware/admin_auth.go:258-262`, `adminaccess/catalog.go:22-83`) automatically rejects restricted `adm_sc_` keys with `403` on `/api/v1/admin/mistral/acp/*`.

| Shared File (`v0.2.29`) | Sibling Anchors | Planned Mistral Anchor | Distance `d` |
|---|---|---|---:|
| `routes/admin.go` | `codex` `L47..49`, `quota` `L409` | After `L67` (`registerCNProviderRoutes`) | `18` / `>300` |
| `frontend/src/api/admin/index.ts` | None | `L38`, `L76`, `L112` barrel export | `0` overlap |
| `CreateAccountModal.vue` | `quota` `L3388`, `L5981`, `L6220` | `L747`, `L4050`, `L5987` (existing), `L6314` | `>= 4` |
| `EditAccountModal.vue` | `quota` `L1960`, `L3554`, `L4835`, `L6710` | `L164`, `L3476`, `L4803` (existing), `L5878` | `>= 78` |
| `locales/{en,zh}/admin/accounts.ts` | `quota` after `L5` | Inside `mistral: { ... }` under `L9` | `4` preserved |

## 3. Upstream `v0.2.29` Frontend & Real-Host Chromium Harness

- `apiClient` (`client.ts:21-109,265-281`, `30s` timeout): attaches Bearer token, `Accept-Language`, `ADMIN_UI_REQUEST_HEADER`, unwraps `{ code: 0, data }`, refreshes `401`.
- Native flat form style (`QuotaScriptEditor.vue` `quota-extension.patch:2366-2477`, `UsageProgressBar.vue:36-60,120-193`): flat `<div>`, `.input-label !mb-0`, `.btn .btn-secondary .btn-sm`, `h-1.5` `bg-green-500` bar, compact `text-[10px]` pills, inline amber `<p role="alert">`.
- Modals: `CreateAccountModal.vue` (`L719-747` `[data-testid="generic-account-mode"]`, `L4050` submit, `L4569` `show`, `L5987` `resetForm`, `L6314` `handleSubmit`); `EditAccountModal.vue` (`L162-164` `[data-testid="edit-generic-account-mode"]`, `L3476` submit, `L3649` `show`, `L4801-4803` `syncFormFromAccount`, `L5878` `handleSubmit`). Enter submits form directly (`test_mistral_account_ui.test.ts:135`).
- `HelpTooltip.vue:106-150`, `floatingPanel.ts:63-91`, `DataTable.vue:958-992`, `style.css:73-80,397-428`: `HelpTooltip` opens even when `content=""` and hardcodes `ml-1`; `.table-body` (`z-index: 0`) + sticky `thead` (`z-index: 200`/`210`) + `.table-wrapper` (`overflow: auto`) clip inline tooltips in `quota-extension.patch:2525-2541` (`UsageProgressBar.vue`), and `.modal-body` (`overflow-y: auto`) can clip scrolled modal tooltips; `<Teleport to="body">` + `getTooltipPosition` (`fixed z-[99999]`) escapes both.
- Chromium harness: built host binary on loopback (`AUTO_SETUP=false SKIP_SETUP=false DATA_DIR=/tmp/.../data SERVER_HOST=127.0.0.1 SERVER_PORT=4180`, wait `GET /setup/status` 200), `1440×900` 2x, `localStorage` (`auth_token`, `auth_user`, `sub2api_locale`, `theme`), intercept `/setup/status`, `/api/v1/settings/public`, `/api/v1/auth/me`, `/api/v1/admin/compliance*`, `/api/v1/admin/accounts*`, `/api/v1/admin/proxies/all`, `/api/v1/admin/groups/all`, `/api/v1/admin/tls-fingerprint-profiles`, `/api/v1/admin/mistral/acp/{status,install}`.
- Starting tree: `plugins/sub2api-mistral-provider` HEAD `0a3e037` (with 7 unstaged feature files); `plugins/sub2api-quota-extension` HEAD `2f7db66` (with 2 unstaged tooltip files); frozen `0001` `03d3cfd16d822d3cdaf205bf6768fe82c96ed18a8cdc3d8af0303a83d94ab48b`; frozen `0003` `5ca9002136f3a95d088fc3f1437c9ff48542c5d5b0361af104aab0a81d7a9717`.
