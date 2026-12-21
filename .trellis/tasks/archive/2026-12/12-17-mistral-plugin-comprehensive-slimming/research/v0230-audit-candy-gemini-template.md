# Research: Sub2API v0.2.30 Gemini, Candy, and Template Audit

- Query: Compare the current plugin patches with Sub2API v0.2.29 and v0.2.30.
- Scope: Gemini Decisions, Gemini Signature Rectifier, Codex Candy Eval, and the shared build kit.
- Date: 2026-12-18.
- Sources: Public Sub2API release tags, public Candy fork refs and release metadata, and the current working tree.

## Executive verdict

| Class | Count | Definition |
| --- | ---: | --- |
| Real bugs or regressions | 1 | A shared URL helper no longer preserves an upstream input contract. |
| Optional feature gaps or upgrades | 3 | Decisions retry timing, Decisions disconnect handling, and Candy request identity need owner decisions. |
| Upstream fork updates | 1 | Candy v0.4.8 is newer than the merged v0.4.7. |
| Verified clean groups | 9 | The bounded source checks D1, D2, R1, R2, C1, C2, C3, T1, and T2 found no additional issue. |

Fix the shared URL helper contract before, or shortly after, shipment.
The bug comes from the existing Candy integration patch. The audit does not establish that v0.2.30 introduced it.
The three optional gaps do not violate the current plugin specifications.
The clean groups state the result of static checks, not proof of runtime behavior.

## Source and evidence key

`P:` identifies a path in the current repository working tree.
`U29:` and `U30:` identify files in the unmodified v0.2.29 and v0.2.30 source trees.
`C:` identifies the v0.2.30 source tree after all 16 active patches applied in build order.
The source trees use the placeholders `<tmp>/v0229`, `<tmp>/v0230`, and `<tmp>/composed`.
Line numbers refer to the indicated tree. Patch line numbers refer to the current working tree.

| Source | Commit or method |
| --- | --- |
| Sub2API v0.2.29 | `b0d97176144fddc6e860a011bb43e10397650165` |
| Sub2API v0.2.30 | `bbdd6de93857a7c3c1a678488f9a963ba4406896` |
| Composition | Candy, Decisions, Rectifier, Mistral, then Quota. All 16 current patches applied successfully. |
| Build order | `P:scripts/build.py:61` discovers plugin paths. `P:scripts/build.py:81` sorts each plugin's patches. |

The audit compared the full upstream diff of every file touched by the three plugin patch sets.
It also inspected the relevant callers, helpers, specifications, and current test fixtures.
Decisions touches three changed upstream files, four unchanged upstream files, and three plugin-added files.
Rectifier touches one changed and nine unchanged upstream files.
Candy touches two changed upstream files, ten unchanged upstream files, and 44 plugin-added files.

## Gemini Decisions

| ID | Area | Result and evidence |
| --- | --- | --- |
| D1 | Routes and middleware | Clean. `C:backend/internal/server/routes/gateway.go:36`, `:210`, `:227`, `:247`, `:362`, and `:804` retain the relevant limits, routes, and dispatch. |
| D2 | Audit, selection, and billing | Clean within static scope. `C:backend/internal/handler/gemini_decisions_handler.go:74`, `:128`, `:147`, `:193`, and `:339` retain the relevant paths. |
| G1 | Subsecond 429 hints | Optional upgrade. `C:backend/internal/service/gemini_decisions_service.go:189` uses the generic handler. The new native parser has a separate call site. |
| G2 | Disconnect handling | Optional upgrade. `C:backend/internal/handler/gemini_decisions_handler.go:285` forwards with the request context. |

### Route and dependency details

The changed upstream patch targets are `backend/internal/handler/endpoint.go`, `backend/internal/server/routes/gateway.go`, and `backend/internal/server/routes/prompt_audit_route_coverage_test.go`.
The composed routes keep the text body limit for System One and the normal body limit for the Gemini group.
The System One route dispatches Gemini traffic to Decisions and retains the native handler for other platforms.
The composite middleware reads and restores the Decisions body when it needs the model.
It also retains the video-read candidate branch and excludes staged file routes from body-model resolution.
See `C:backend/internal/server/routes/gateway.go:41`, `:227`, `:694`, `:766`, and `:812`.

The composed prompt-audit coverage includes both System One handlers and the Decisions handler at `C:backend/internal/server/routes/prompt_audit_route_coverage_test.go:32` and `:51`.
The handler checks the correct audit protocol before it enters the shared forwarding path.
The Decisions handler fixes the pricing time, reserves estimated balance, and submits mandatory usage after a complete accepted response.
The updated reservation service uses that pricing context at `C:backend/internal/service/billing_inflight_reservation.go:500`.
The v0.2.30 changes to multi-turn estimation and balance notifications did not show a separate Decisions contract break in this static review.

The upstream `billing_service.go`, `gateway_forward.go`, `prompt_snapshot.go`, `content_moderation_input.go`, and `composite_route_resolver.go` files are unchanged between the tags.
The native `gateway_systemone.go` file is also unchanged.
The changed upstream `gateway_handler.go` and `gateway_usage_billing.go` add disconnect support for other non-streaming paths.
Patch offsets alone do not show a routing defect in the composed source.

### Optional Decisions upgrades

For an eligible Gemini API-key 429, the generic handler parses the established reset format at `C:backend/internal/service/ratelimit_service.go:1351`.
It does not call the new subsecond message parser at `C:backend/internal/service/gemini_messages_compat_service.go:3504`.
For a 429 that reaches ordinary Gemini reset handling, the generic path uses its configurable fallback when only that hint exists.
See `C:backend/internal/service/ratelimit_service.go:1351` and `:1378`.
Pool mode and configured error rules can handle or skip the error earlier at `C:backend/internal/service/ratelimit_service.go:340` and `:392`.
The fallback can be disabled. Its default is five seconds at `C:backend/internal/service/ratelimit_service.go:76` and `:1438`.
The native Gemini path checks the new parser for its eligible API-key branch at `C:backend/internal/service/gemini_messages_compat_service.go:3392` and `:3402`.
The Decisions specification explicitly requires the generic handler at `P:.trellis/spec/backend/gemini-decisions.md:262`.
The owner can decide whether to share the new parser without changing existing error policy.

The new non-stream disconnect drain retains slots and waits for the upstream response when enabled at `C:backend/internal/handler/gateway_nonstream_drain.go:35`.
Decisions currently sends with the request context and records usage only after the full response arrives at `C:backend/internal/service/gemini_decisions_service.go:110` and `:129`.
A disconnect before that point can cancel the request before usage is available.
The owner can decide whether this endpoint should adopt bounded drain behavior and the related slot and usage rules.
This is a feature difference from other native paths, not an established regression in the unchanged native System One path.

## Gemini Signature Rectifier

| ID | Area | Result and evidence |
| --- | --- | --- |
| R1 | Native normalization and recovery | Clean within static scope. `C:backend/internal/service/gemini_messages_compat_service.go:1132` and `:1391` retain the two-switch gate and policy-before-recovery order. |
| R2 | Settings and request builders | Clean within static scope. `C:backend/internal/service/setting_features.go:915`, `C:backend/internal/handler/admin/setting_handler_runtime.go:299`, and `C:frontend/src/views/admin/SettingsView.vue:634` retain the setting path. |

Only `backend/internal/service/gemini_messages_compat_service.go` changed upstream among the ten rectifier patch targets.
The upstream change adds subsecond 429 parsing and separates Claude system-text filtering from the Gemini converter.
The Antigravity converter passes no filter at `C:backend/internal/service/antigravity_gateway_compat.go:316`.
The native rectifier still runs before the four native request builders at `C:backend/internal/service/gemini_messages_compat_service.go:1139` and `:1191`.
The existing cleaner file is present and unchanged between the raw tags. The patch extends that file.
The recovery path still gives cached-content and configured error policy priority, then permits one signature resend at `C:backend/internal/service/gemini_messages_compat_service.go:1384` and `:1399`.

Upstream also expands Gemini thinking-tier suffix recognition in `U30:backend/internal/service/antigravity_gemini_thinking_variant.go:27`.
The shared thinking helper uses that recognition. The inspected diff adds no new native thought-signature request builder.
No change to the rectifier gate, native request builders, usage fields, or billing path was identified as an invariant break.

## Codex Candy Eval

| ID | Area | Result and evidence |
| --- | --- | --- |
| B1 | Shared embedded URL helper | Real regression. `P:plugins/codex-candy-eval/patches/0007-sub2api-integration.patch:176` changes the upstream invalid-input behavior. |
| G3 | Official API request identity | Optional owner decision. `C:backend/internal/service/account_test_service.go:975` differs from `C:backend/internal/service/account_codex_eval_service.go:378`. |
| C1 | Account metadata and routes | Clean within static scope. `C:backend/internal/service/admin_account.go:853`, `:1170`, and `C:frontend/src/router/index.ts:552` retain both changes. |
| C2 | Video capability and account eligibility | Clean within static scope. `C:backend/internal/service/account_codex_eval_service.go:23` checks account type, while the video capability is separate at `C:backend/internal/service/account.go:2131`. |
| C3 | Native and UI fixtures | Clean within static scope. The fixtures reference v0.2.30 and native APIs. They do not test the upstream URL helper contract. |

### Shared URL regression

The raw helper is identical between the tags at `U29:frontend/src/utils/embedded-url.ts:25` and `U30:frontend/src/utils/embedded-url.ts:25`.
The Candy patch adds the browser origin as a base URL in `C:frontend/src/utils/embedded-url.ts:25`.
The upstream test at `U30:frontend/src/utils/__tests__/embedded-url.spec.ts:59` requires an invalid input to return unchanged.
With a browser origin, the URL constructor resolves `not a url` as a relative path instead of rejecting it.
The helper then adds embedded parameters. A Node.js URL constructor check confirmed the resolution.
The existing upstream assertion would therefore fail in its configured browser environment. The test itself was not run.

Candy needs a same-origin `/codex-eval` URL with theme and language parameters at `C:frontend/src/views/admin/CodexEvalView.vue:23`.
The current plugin specification also requires that relative input at `P:.trellis/spec/backend/runtime-installation.md:200`.
The normal settings save validates absolute HTTP URLs for purchase and custom-menu entries at `C:backend/internal/handler/admin/setting_handler_update.go:1248` and `:1310`.
That validation limits the known impact for normally saved settings.
Scope relative resolution to Candy, or make it an explicit opt-in, while preserving existing callers and Candy parameters.
The owner should reconcile the chosen interface with the relative-input specification.

### Account transport and fixtures

For official OpenAI and Anthropic API keys, v0.2.30 uses standard account-connection probes at `C:backend/internal/service/account_test_service.go:350` and `:973`.
Candy evaluation retains Codex or Claude identity headers at `C:backend/internal/service/account_codex_eval_service.go:378` and `:550`.
The plugin specification requires evaluation identity and native 401/429 handling at `P:.trellis/spec/backend/runtime-installation.md:84` and `:89`.
If an official service accepts a standard probe but rejects the evaluation identity, the evaluation can fail.
For an OpenAI-path HTTP 401, the adapter also marks the account as erroneous at `C:backend/internal/service/account_codex_eval_service.go:435`.
No external service rejection was tested. The owner should decide how to preserve the evaluation identity and handle this account-state case.

The upstream account update invalidates the video opt-in cache. The composed patch also preserves the inspection-owned metadata keys.
The Candy route remains administrator-only and lazy-loaded at `C:frontend/src/router/index.ts:552`.
The video-read bridge and its capability check serve gateway video requests. The inspected Candy sender uses its own account-type eligibility check.
No direct conflict between those paths was found.

The native inspection fixture selects v0.2.30 binaries at `P:plugins/codex-candy-eval/tests/native_inspection_fixture.py:44`.
It also assumes a retained test container, native account and settings APIs, and a working health endpoint at `:80`, `:142`, `:184`, and `:207`.
The CJS fixture exercises evaluation and inspection page state at `P:plugins/codex-candy-eval/tests/test_ui.cjs:28` and `:270`.
Those checks do not exercise the upstream Vue URL helper assertion. Neither fixture was run for this audit.

### Public Candy fork status

| Item | Status |
| --- | --- |
| Local plugin HEAD | `6c18f3d`. The local repository reports an `origin` remote. |
| Merged release | Merge `6fc5b1fbd94359e2dde3dea86aa79452f9b8dc25` has upstream v0.4.7 commit `9682e76812c035e523a748620bba00c55c5970cb` as its second parent. |
| New upstream commit | `33d580559423cb0f2a6cf35bc2f3e0b1b5863416`, 2026-12-14, “Update the fingerprint bank for v0.4.8”. Public `main` points to it. |
| New release | v0.4.8, published 2026-12-14. Its annotated tag resolves to the new commit. |
| Sync rule | Use a separate two-parent merge if the owner chooses to sync. See `P:.trellis/spec/backend/quality-guidelines.md:112`. |

The public commit list shows one commit after the merged v0.4.7 commit.
The update concerns the fingerprint bank. This audit did not integrate or evaluate that update.

## Template and shared build kit

| ID | Check | Result |
| --- | --- | --- |
| T1 | Shared build kit | All six submodules match the parent for every listed file and the full installer directory. |
| T2 | Template and version text | The template has no top-level production patch. No `0.2.29` text match was found in the six plugin trees. |

The comparisons covered `scripts/build.py`, every file under `scripts/installer/`, `tests/support.py`, `tests/test_build.py`, `tests/test_installer_test.go`, and `.github/workflows/build.yml`.
All six workflow copies match the parent exactly. There is no unexpected standalone workflow drift in the inspected files.

| Submodule | Build files, tests, and installer | Workflow |
| --- | --- | --- |
| `codex-candy-eval` | Same as parent | Same as parent |
| `gemini-decisions` | Same as parent | Same as parent |
| `gemini-signature-rectifier` | Same as parent | Same as parent |
| `sub2api-mistral-provider` | Same as parent | Same as parent |
| `sub2api-plugin-template` | Same as parent | Same as parent |
| `sub2api-quota-extension` | Same as parent | Same as parent |

The text scan included patch files and excluded Git metadata and binary contents.
The template example and workflow default use v0.2.30 at `P:plugins/sub2api-plugin-template/README.md:17` and `P:plugins/sub2api-plugin-template/.github/workflows/build.yml:11`.
The build discovers only plugins with a top-level patch at `P:scripts/build.py:78`.

## Prioritized findings

| Severity | Plugin | Location | Evidence | Impact | Recommended action |
| --- | --- | --- | --- | --- | --- |
| P1 regression | Candy | `P:plugins/codex-candy-eval/patches/0007-sub2api-integration.patch:181` | `U30:frontend/src/utils/__tests__/embedded-url.spec.ts:59` expects unchanged invalid input. | Existing shared-helper contract changes. Normal saved settings reject invalid URLs. | Isolate or explicitly opt in to Candy relative URL resolution. Preserve the Candy iframe parameters. |
| P2 optional | Decisions | `C:backend/internal/service/gemini_decisions_service.go:189` | `C:backend/internal/service/ratelimit_service.go:1353` omits the new message parser. | Some 429 responses use the configured fallback instead of the reported hint. | Decide whether to adopt subsecond hints while preserving generic error policy. |
| P2 optional | Decisions | `C:backend/internal/handler/gemini_decisions_handler.go:285` | `C:backend/internal/handler/gateway_nonstream_drain.go:35` defines the newer drain behavior. | A disconnect before a complete response can prevent usage capture. | Decide whether to add bounded drain and slot handling to Decisions. |
| P2 optional | Candy | `C:backend/internal/service/account_codex_eval_service.go:378` | `C:backend/internal/service/account_test_service.go:973` uses a standard official API probe. | A rejected evaluation identity can fail evaluation and an OpenAI-path 401 can mark the account erroneous. | Decide the official API identity and account-state policy. Keep the existing evaluation contract in view. |
| Informational | Candy | Public fork v0.4.8 | Commit `33d580559423cb0f2a6cf35bc2f3e0b1b5863416` follows the merged v0.4.7 commit. | The local fingerprint bank predates the new release. | Review the release separately. Use the required two-parent merge if adopted. |

## Caveats and not found

This is a static source audit with one Node.js URL constructor check.
It did not run a Go command, build, browser check, or application test.
Patch application proves that the current patch files compose as text. It does not prove compilation or runtime compatibility.
The source comparison and version scan do not inspect Git metadata or binary contents for old version strings.
The public fork check used unauthenticated remote refs and public release metadata. It did not fetch or merge commits.
No claims about live provider behavior, deployed settings, or actual production failures follow from this audit.
