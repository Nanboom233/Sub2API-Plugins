# Verdict

**BLOCKED**

The original bare `jev-latest` ownership cases now pass both scheduler modes.
The unfiltered five-package gate also passes. B2 is fixed.
Two ownership edge cases still prevent acceptance: prefixed public keys and channel restriction model selection.
Both findings below follow the applied source. The supplied tests do not execute these configurations.

Review date: 2026-12-01, Asia/Shanghai.
Source locations below use the applied pristine upstream tree, unless a path starts with `plugins/`.

# Blocking Bugs

## B1-P: prefix removal changes an exact public ownership key

Configure a Composite group with one Gemini API-key account:

```json
{"model_mapping":{"models/gemini-decision-1":"custom-decision-1"}}
```

Send a valid System One request with `model = models/gemini-decision-1`.
This model is an explicitly accepted bridge input.
The real resolver finds the exact account claim and selects Gemini.
The bridge then changes the ownership key before account selection.

The source establishes this failure:

1. `service/gateway_service.go:1672` checks the raw mapping key exactly.
2. `service/composite_route_resolver.go:155` retains the raw public model and upstream model in the account-owned decision.
3. `handler/gemini_decisions_handler.go:370` removes `models/` from that public ownership key.
4. `handler/gemini_decisions_handler.go:208` passes the bare key into the scheduler.
5. With `load_batch=false`, `service/composite_platform.go:236` replaces the scheduler's public model with that bare key.
6. `service/gateway_scheduling.go:2632` then rejects the account because it does not claim that bare key.
7. With `load_batch=true`, the original public context survives, but account support still checks the bare selection model.
8. `service/account.go:1006` does not remove `models/` during account lookup normalization.

Thus neither mode can select the only valid account. The request returns a selection error before an upstream call.
The fallback lookup has the same defect at `service/gemini_decisions_service.go:221`.
It also removes the prefix from the exact public key before `account.GetMappedModel`.

**Required correction:** preserve the exact public key for ownership checks and account lookup.
Normalize configured mapping targets and wire models separately.
The same correction applies to other accepted prefixed Composite public models.

## B1-C: channel restrictions check the ownership alias instead of the selected billing model

Configure these values:

```text
group platform: Composite
account model_mapping: {"jev-latest":"gemini-decision-1"}
channel mapping: gemini-decision-1 -> channel-decision-1
channel RestrictModels: true
channel BillingModelSource: channel_mapped
Gemini channel price cards: channel-decision-1 only
```

The handler resolves the canonical model to `channel-decision-1` at `handler/gemini_decisions_handler.go:150`.
It then replaces the selection model with the ownership alias `jev-latest` at line 158.
Both scheduler modes first call `checkChannelPricingRestriction` with this alias at `service/gateway_scheduling.go:124`.
The check resolves channel mapping again, now for `jev-latest`, at `service/gateway_forward.go:988`.
That lookup has no mapping, so the restriction check uses `jev-latest` instead of `channel-decision-1`.
`service/channel_service.go:651` rejects it because the channel only prices `channel-decision-1`.
An allowed, configured billing target therefore returns a selection error before forwarding.
The `response_model` precheck has the same defect because it also uses the mapped model at `service/gateway_forward.go:1004`.

The `upstream` source has a related mismatch even without channel mapping.
Use the supported identity account claim `{"jev-latest":"jev-latest"}`.
The scheduler checks `account.GetMappedModel("jev-latest")`, which returns `jev-latest`, at `service/gateway_forward.go:1033`.
The bridge deliberately forwards `gemini-decision-1` for that identity claim at `service/gemini_decisions_service.go:89`.
A channel that permits only the actual canonical model can reject the request.
A channel that permits only the alias can instead admit an unlisted actual upstream model.

The `requested` source correctly uses the public requested alias in this example.
The other sources need their own effective model, rather than the ownership lookup key.

**Required correction:** preserve ownership admission while making each channel restriction use the same model as its billing or forwarding path.
Cover both scheduler modes and all four billing sources in the existing ownership fixture.

# Remaining Redundancy / Bloat

The applied production files contain 452 protocol lines, 415 handler lines, and 230 service lines.
The shared scheduling loop remains single and contains the required billing, concurrency, failover, and usage paths.
Those paths explain most of the handler size.

| Location | Remaining cut | Effect |
| --- | --- | --- |
| `pkg/geminidecisions/decisions.go:244` and `:255` | Return the wire question and error. Read `question.Type` at line 249. | Removes the duplicate type return value from the signature and every return. No material physical line reduction. |
| `service/gemini_decisions_service.go:222` | After the empty-context guard, `publicModel == ""` repeats the context accessor's nonblank guarantee. | Removes one redundant condition once B1-P preserves the raw key. |
| Both ownership helpers | The context accessor already trims whitespace. | Remove duplicate `TrimSpace` operations while fixing B1-P. |

`accountClaimedModel` also checks `publicModel == model`.
Its caller already attempted `GetMappedModel(model)` and only calls the helper for an empty or unchanged result.
This condition saves no successful mapping lookup. It can leave with the other small cuts.
Keep the source-account guard: explicit routes and native Gemini requests must not use this fallback.
Keep the identity-alias exclusion: Google must receive the concrete canonical model.

The requested cuts are present:

- `sortedKeys` and manual sort blocks are gone. Five loops use `slices.Sorted(maps.Keys(...))`.
- `systemOneWireQuestion` replaces the per-question map representation.
- `checkSystemOneStream` contains one JSON decode at `decisions.go:202`.
- The question error has one `question %q: %w` wrapper at `decisions.go:246`.
- `serveDecisions` has no `reqLog` parameter. Entry handlers retain their required request loggers.

# Verified Evidence

## Pristine base, patch application, and formatting

The unauthenticated clone completed with exit 0:

```sh
git -c credential.helper= clone --depth 1 --branch v0.2.26 \
  https://github.com/Wei-Shaw/sub2api.git /tmp/sub2api-v026-bridge-recheck-gpt
git -C /tmp/sub2api-v026-bridge-recheck-gpt rev-parse HEAD
```

HEAD was `9494105c7e350937a61bd78b3f913a5a10867f58`.
Standalone `git apply --binary --check`, `git apply --binary`, and `git diff --check` all exited 0.
The patch path was `/Users/minami/Code/S/Sub2API-Plugins/plugins/gemini-decisions/patches/gemini-decisions.patch`.

The second pristine worktree accepted all four plugins in this order:

```text
codex-candy-eval
gemini-decisions
gemini-signature-rectifier
sub2api-quota-extension
```

Each apply check and application exited 0. Combined `git diff --check` exited 0.
Candy's existing vendor patch emitted three trailing-whitespace warnings during application. No hunk failed.
Decisions touches nine files. Its intersection with Candy's 56 files, rectifier's 10 files, and quota's 32 files is empty.

The ninth Decisions file is the existing upstream `server/routes/prompt_audit_route_coverage_test.go`.
Its fixture now lists both System One handlers and the new `/decisions` route.
This directly fixes the unfiltered route-coverage failure.

`gofmt -l` printed no paths and exited 0 for all nine patched Go files and all five supplied business tests.
The route-coverage fixture received its own final formatting check:

```sh
gofmt -l backend/internal/server/routes/prompt_audit_route_coverage_test.go
```

## Required Go gates

The five flat supplied test files were copied into their matching upstream packages.
No additional test was written or changed for this recheck.
The following commands ran from the standalone checkout's `backend` directory:

```sh
go test -mod=readonly -tags=unit -count=1 \
  ./internal/pkg/geminidecisions ./internal/service ./internal/handler \
  ./internal/server/routes ./internal/securityaudit

go vet -mod=readonly -tags=unit \
  ./internal/pkg/geminidecisions ./internal/service ./internal/handler \
  ./internal/server/routes ./internal/securityaudit

go test -mod=readonly -tags=unit -count=1 ./internal/pkg/typesafe

go test -mod=readonly -tags=unit -count=1 -run 'SystemOne' \
  ./internal/handler ./internal/service ./internal/server/routes
```

| Gate | Result | Package times |
| --- | --- | --- |
| Unfiltered five-package test | PASS, all five packages `ok` | 1.303s, 269.738s, 68.606s, 12.034s, 1.406s |
| Five-package vet | Exit 0, no diagnostic | Direct process `t2kv` |
| TypeSafe package | PASS, package `ok` | 1.395s |
| SystemOne regression | PASS, all three packages `ok` | 0.956s, 1.064s, 0.878s |

The initial shell wrapper expanded its status variables too early, so its status labels are blank.
The test results above use each complete Go package result, not the wrapper's exit 0.
Vet ran once more as a direct process to obtain its independent exit code 0.
No full build script ran.

## Ownership coverage and limits

`plugins/gemini-decisions/tests/test_gemini_decisions_handler_test.go:749` uses the real ownership resolver and scheduler.
It executes three claim targets with both `load_batch=false` and `load_batch=true`:

| Exact `jev-latest` target | Actual upstream model | Evidence |
| --- | --- | --- |
| `gemini-decision-1` | `gemini-decision-1` | Executed, both modes pass |
| `custom-decision-1` | `custom-decision-1` | Executed, both modes pass |
| `jev-latest` | `gemini-decision-1` | Executed, both modes pass |
| `models/custom-decision-1` | `custom-decision-1` | Source trace only. Selection uses the same public key. The service strips the target prefix. |

The executed cases assert HTTP 200, one upstream call, response model, usage cost, requested model, canonical billing model, and actual upstream model.
The prefixed target case is absent from the supplied tests.

Source inspection also confirms these unchanged-key paths:

- Pure Gemini with `{"gemini-decision-1":"gemini-decision-1"}` keeps canonical selection and forwarding.
- Composite explicit `jev-latest -> gemini-decision-1` with that account mapping keeps canonical selection.
- Neither path enters the account-ownership fallback. This holds in both scheduler modes.
- A missing or blank public context makes both ownership helpers return an empty result.
  Production `WithCompositeRouteDecision` supplies the nonblank public key for account-owned routes.

The narrow pure-Gemini and explicit-route configurations above lack direct supplied test cases.
The current Composite handler tests use unrestricted mappings and omit an explicit source value.
The current pricing-policy tests use pure Gemini groups. They do not cover account ownership combined with channel mapping or restrictions.

## N1, N2, TypeSafe, and stronger tests

N1 passes. `pkg/geminidecisions/decisions.go:387` projects only requested question IDs.
The protocol suite includes an extra upstream answer and expects its removal.

N2 passes. `decisions.go:422` requires a nonblank string `block_reason` before returning `ErrDecisionsPromptBlocked`.
An empty feedback object therefore reaches the missing-answer error.
The handler test at plugin handler-test line 657 checks HTTP 502, one `response_error`, mandatory usage, and no replay.
It also checks that the error is not request-scoped.
The nonblank safety-block test at line 640 retains HTTP 400 and request-scoped handling.

These upstream paths have no diff against pristine v0.2.26:

```text
backend/internal/handler/gateway_systemone.go
backend/internal/service/gateway_systemone.go
backend/internal/pkg/typesafe/*
backend/internal/service/account_test_service_typesafe.go
```

The stronger tests pass as part of the unfiltered gate:

- Route-test line 260 adds ambiguous exact ownership claims from both platforms and verifies native TypeSafe dispatch.
- Route-test line 399 uses `RegisterGatewayRoutes`, authentication, real scheduling, billing, and an HTTP test upstream.
  It checks bridge HTTP 200, complete translation, one upstream call, one usage record, and endpoint metadata.
- Handler-test line 597 forwards five native TypeSafe shapes through the real native service.
  It checks HTTP 200, `/v1/systemone`, byte-exact request bodies, response JSON, and requested-model usage.

## Binary freshness

The latest non-artifact plugin edit was `patches/gemini-decisions.patch` at `2026-12-01T05:40:28.657831+08:00`.
All 20 expected server and installer binaries exist and have strictly later modification times.
The table gives local times on 2026-12-01, UTC+08:00.

| Build | Target | Server | Installer |
| --- | --- | --- | --- |
| Standalone | linux-amd64 | 05:53:50.837175 | 05:53:50.865417 |
| Standalone | linux-arm64 | 05:53:50.932375 | 05:53:51.015656 |
| Standalone | darwin-amd64 | 05:53:51.217876 | 05:53:51.305930 |
| Standalone | darwin-arm64 | 05:53:51.427337 | 05:53:51.563728 |
| Standalone | windows-amd64 | 05:53:51.716902 | 05:53:51.793396 |
| Combined | linux-amd64 | 06:02:49.208434 | 06:02:49.261378 |
| Combined | linux-arm64 | 06:02:49.344449 | 06:02:49.375280 |
| Combined | darwin-amd64 | 06:02:49.526973 | 06:02:49.638086 |
| Combined | darwin-arm64 | 06:02:49.801904 | 06:02:50.146011 |
| Combined | windows-amd64 | 06:02:50.232054 | 06:02:50.276279 |

Both commands exited 0 and printed `Sub2API 0.2.26`:

```sh
plugins/gemini-decisions/dist/build/darwin-arm64/sub2api-plugins-v0.2.26-darwin-arm64 -version
dist/build/darwin-arm64/sub2api-plugins-v0.2.26-darwin-arm64 -version
```

## Shared build-kit parity

All 13 required files have equal SHA-256 values across root, template, and all four plugin repositories.

| Shared file | SHA-256 |
| --- | --- |
| `.github/workflows/build.yml` | `f6e102305bd5293a750f8583000252f95d78702fc89eba003bcaf7ca40869ef9` |
| `scripts/build.py` | `70ab4b4fc98bb281adc984a0d8b1f9cf08b489758d6af9a63a259da1b5951064` |
| `scripts/installer/platform_unix.go` | `c52d2605c6aa7adeccc56f9ab271c391fbbb42c3b167ed7dcb73031d28d1cdfd` |
| `scripts/installer/native.go` | `5bdfb556126c724e13a1c13db1985b6b41fc94283286eb2181b67b958049262c` |
| `scripts/installer/ui.go` | `5d32b0003c48c7ae1632e33104938ac8400b41478afd222171eeb6ee59dcab5c` |
| `scripts/installer/messages.go` | `32ed10be109c44518483ac8f6158e43279afad49de77888b856e2fc19613afbf` |
| `scripts/installer/platform_windows.go` | `18a267d4af388dd5bc0b7cebb602e71cab6635a7b1e2b94d6d70f2cb2a5dd6aa` |
| `scripts/installer/executable.go` | `59635347bbe28abdccc3a6922c136b4c938b0a56e3472052e8355fcfc4fa7f21` |
| `scripts/installer/apple.go` | `136504568baee4067260a4fa83d4f6a077c5414077f2480e864c460e2aef9d86` |
| `scripts/installer/main.go` | `2b2b26ea1fd66a61489cd0f0371b04a52c4c2e8e8cbf7249ea1c645befc1a9f6` |
| `tests/support.py` | `5b2f2bc1980e64686d2b30c2e3529c67e8fe6afb7f2497ddd1f32455e6c5a575` |
| `tests/test_build.py` | `cdac9ee418eae52cf29cc4c585d9306dcf8079747469ea6d999d67f691e21f84` |
| `tests/test_installer_test.go` | `9ad228bd5ba0c5a04c4d01725bce85306102a08d697132a7b916d14dcf44e95e` |

## Workspace and temporary trees

Root HEAD remains `17fd7eda5637ae0563d0a54b15d447055a7ab3a8`.
The new plugin remains on unborn `main` with zero commits.
This recheck created zero commits and used no authenticated Git operation.
Root `README.md` has no diff.
Existing `.vscode/` and `.trellis/spec/` changes predate this recheck. This recheck did not edit them.
The only project output from this recheck is this report.

Both temporary trees moved to Trash:

```text
/Users/minami/.Trash/sub2api-v026-bridge-recheck-gpt-20261201
/Users/minami/.Trash/sub2api-v026-bridge-recheck-gpt-combined-20261201
```

`git worktree move`, the primary checkout's `mv`, and `git worktree repair` all exited 0.
Both original `/tmp` paths are absent.
