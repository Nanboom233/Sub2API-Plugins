# Verdict

**BLOCKED**

The prefixed ownership test passes all six cases.
The channel restriction test passes all 18 cases. The unchanged-key test passes all four cases.
The unfiltered five-package tests, vet, and both regression gates exit 0.

Two source findings remain: prefixed Composite billing keys and native Decisions alias forwarding.
The supplied tests do not execute either configuration below.

Review date: 2026-12-01, Asia/Shanghai.
Source locations refer to the applied pristine upstream checkout unless a path starts with `plugins/`.

# Blocking Bugs

## B1-C-P: requested pricing still checks a prefixed Composite key that usage removes

Use this supported configuration:

```text
group platform: Composite
account model_mapping: {"models/gemini-decision-1":"custom-decision-1"}
System One request model: models/gemini-decision-1
channel BillingModelSource: requested
channel RestrictModels: true
Gemini channel price cards: gemini-decision-1 only
```

The ownership key must remain prefixed. The billing key must use the bare model.
The new code preserves the ownership key correctly, but stores that same raw key for requested pricing.

The source trace is complete:

1. `handler/content_moderation_helper.go:32` returns the raw `RequestedPublicModelFromContext` value.
2. `handler/gemini_decisions_handler.go:162` stores that value as the bridge restriction's `requestedModel`.
3. `service/gemini_decisions_service.go:270` returns it unchanged for `requested` pricing.
4. Both scheduler modes call `checkChannelPricingRestriction` at `service/gateway_scheduling.go:124`.
5. The hook at `service/gateway_forward.go:992` therefore checks `models/gemini-decision-1`.
6. The channel only permits the bare price-card key, so selection fails before an upstream call.
7. Usage would remove the prefix at `handler/gemini_decisions_handler.go:325`.
8. `service/gateway_usage_billing.go:933` uses that bare `OriginalModel` for requested billing.

The new prefixed ownership test confirms the bare usage name, but it installs no restricted channel.
The 18 channel cases all use the unprefixed public alias `jev-latest`.
They therefore do not check this combination.

`channel_mapped` without a mapping also returns the raw requested key at `gemini_decisions_service.go:277`.
It can reject the same allowed bare-model configuration.

**Required correction:** keep the raw ownership key in Composite context and selection.
Store the normalized requested billing key separately in the bridge restriction.
Check this prefixed configuration with `requested` and unmapped `channel_mapped`, in both scheduler modes.

## NATIVE: alias canonicalization changes native Decisions forwarding

The task requires native `/v1beta/decisions` behavior to remain unchanged.
The new upstream helper applies the bridge's alias rule even when the request has no bridge context.

For example, send a native Decisions request for `gemini-decision-1` with this account mapping:

```json
{"model_mapping":{"gemini-decision-1":"jev-latest"}}
```

The native mapping contract forwards the configured target and lets the upstream validate its model name.
The new code instead ignores this configured target and sends `gemini-decision-1`.

- `service/gemini_decisions_service.go:86` defaults `channelMapped` to true for native requests.
- Line 90 calls `resolveDecisionsUpstreamModel` for both entry protocols.
- Line 246 resolves the configured target to `jev-latest`.
- Lines 255–258 replace that target with the effective canonical model, without a bridge-context check.

Native upstream restrictions retain their original mapping logic because the two hooks require bridge context.
They can therefore permit `jev-latest` while forwarding sends `gemini-decision-1`.
This changes native request behavior and can separate native restriction checks from forwarding.

**Required correction:** apply TypeSafe alias canonicalization only to a bridged request.
Preserve the native `account.GetMappedModel` target and target-prefix normalization.
Add the native mapping case to the existing service suite when correcting this scope leak.

# Remaining Redundancy / Bloat

No material structural redundancy remains in the reviewed changes.
The shared scheduling loop remains single.
The new service context carries three distinct model inputs needed by the two restriction hooks.
The shared upstream resolver removes separate forwarding and restriction implementations.
Its native scope needs the correction above.

The requested simplifications are present:

- `GeminiDecisionsOwnershipModel` returns the raw public key from the existing context accessor.
- The handler's duplicate `systemOneOwnershipModel` helper is gone.
- Public-key lookup has no extra `TrimSpace`, prefix removal, or redundant blank-key branch.
- `translateSystemOneQuestion` now returns only the wire question and error.
  Its caller reads `question.Type` at `pkg/geminidecisions/decisions.go:249`.
- Sorted traversal, one stream decode, one question error wrapper, and the removed `reqLog` parameter remain intact.
- N1 still projects only requested answers. N2 still requires a nonblank `block_reason` for a safety block.

# Verified Evidence

## Pristine base and patch composition

The unauthenticated clone and HEAD check exited 0:

```sh
git -c credential.helper= clone --depth 1 --branch v0.2.26 \
  https://github.com/Wei-Shaw/sub2api.git /tmp/sub2api-v026-bridge-recheck2-gpt
git -C /tmp/sub2api-v026-bridge-recheck2-gpt rev-parse HEAD
```

HEAD was `9494105c7e350937a61bd78b3f913a5a10867f58`.
Standalone checks exited 0:

```sh
git apply --binary --check /Users/minami/Code/S/Sub2API-Plugins/plugins/gemini-decisions/patches/gemini-decisions.patch
git apply --binary /Users/minami/Code/S/Sub2API-Plugins/plugins/gemini-decisions/patches/gemini-decisions.patch
git diff --check
```

A second pristine worktree accepted all patches in lexical plugin order:

```text
codex-candy-eval
gemini-decisions
gemini-signature-rectifier
sub2api-quota-extension
```

Each patch's `git apply --binary --check` and application exited 0.
Combined `git diff --check` exited 0.
Candy's existing vendor patch emitted three trailing-whitespace warnings during application. No hunk failed.

| Plugin | Patched files | Intersection with Decisions |
| --- | ---: | ---: |
| codex-candy-eval | 56 | 0 |
| gemini-decisions | 10 | — |
| gemini-signature-rectifier | 10 | 0 |
| sub2api-quota-extension | 32 | 0 |

The tenth Decisions file is `service/gateway_forward.go`.
Its diff contains seven additions: one comment and two three-line hooks.
`gateway_scheduling.go` has no diff against pristine upstream.
The existing route-coverage fixture adjustment remains in the patch.

## Formatting and exact line counts

`gofmt -l` exited 0 and printed no paths for all ten patched Go files and all five supplied business tests.
`wc -l` returned these applied file counts:

| Applied file under `backend/internal/` | Lines |
| --- | ---: |
| `handler/endpoint.go` | 371 |
| `handler/gemini_decisions_handler.go` | 404 |
| `pkg/geminidecisions/decisions.go` | 452 |
| `securityaudit/prompt_snapshot.go` | 761 |
| `server/routes/gateway.go` | 730 |
| `server/routes/prompt_audit_route_coverage_test.go` | 147 |
| `service/billing_service.go` | 2685 |
| `service/content_moderation_input.go` | 418 |
| `service/gateway_forward.go` | 1124 |
| `service/gemini_decisions_service.go` | 281 |

The patch has 1351 lines.
The five flat business tests have 1065 handler lines, 52 prompt-audit lines, 369 protocol lines, 456 route lines, and 473 service lines.

## Required Go gates

The five supplied flat test files were copied into the matching upstream packages.
This recheck wrote no additional test.
The following commands ran from the standalone checkout's `backend` directory:

```sh
go test -mod=readonly -tags=unit -count=1 \
  ./internal/pkg/geminidecisions ./internal/service ./internal/handler \
  ./internal/server/routes ./internal/securityaudit

go vet -mod=readonly -tags=unit \
  ./internal/pkg/geminidecisions ./internal/service ./internal/handler \
  ./internal/server/routes ./internal/securityaudit

go test -mod=readonly -tags=unit -count=1 ./internal/pkg/typesafe

go test -mod=readonly -tags=unit -count=1 -run SystemOne \
  ./internal/handler ./internal/service ./internal/server/routes
```

| Gate | Exit | Package times in command order |
| --- | ---: | --- |
| Unfiltered five-package tests | 0 | 1.280s, 270.810s, 69.908s, 14.364s, 3.964s |
| Five-package vet | 0 | No diagnostic |
| TypeSafe package | 0 | 1.455s |
| SystemOne regression | 0 | 1.002s, 1.089s, 0.923s |

Terminal `t2kx` printed all four exit markers as 0 and exited 0.
The command chain used `set -e`.
No full build script ran.

## B1-P and unchanged-key behavior

`plugins/gemini-decisions/tests/test_gemini_decisions_handler_test.go:866` exercises three targets under the exact prefixed public key:

```text
custom-decision-1
models/custom-decision-1
models/gemini-decision-1
```

All three targets pass both scheduler modes, for six executed subtests.
The fixture uses the production ownership resolver, real scheduler, account mapping, forwarding, and usage path.
It checks the account source, raw public key, HTTP 200, actual upstream model, response model, one call, cost, and usage model fields.

`GeminiDecisionsOwnershipModel` preserves the raw key at `service/gemini_decisions_service.go:236`.
Selection uses that key at handler line 158.
The upstream resolver looks up that raw key at service line 250 and normalizes its target value only.
This fixes the original B1-P selection failure.

The unchanged-key test at plugin handler-test line 973 passes four subtests.
It covers pure Gemini identity mapping and an explicit Composite route with canonical account mapping, under both scheduler modes.
The explicit test uses a real route resolver and models the middleware body rewrite.
Both cases check HTTP 200, forwarded model, canonical usage model, and the original requested alias.

## B1-C hook coverage and test limits

For the unprefixed tested models, both hooks use the bridge's effective inputs correctly.

| Path | Restriction entry | Verification |
| --- | --- | --- |
| Both scheduler modes | `gateway_scheduling.go:124` | Calls the precheck hook at `gateway_forward.go:991`. |
| `load_batch=false` | `gateway_scheduling.go:71` and `:2386` | Repeated precheck and mixed-scheduler per-account check retain the bridge context. |
| `load_batch=true` | `gateway_scheduling.go:249` | All candidate layers use the shared per-account closure. |
| Sticky checks | `gateway_forward.go:1069` | Delegate to the same per-account helper. The bridge passes an empty session key. |
| Routed legacy shortcuts | `gateway_scheduling.go:886` | Only Anthropic and OpenAI use these shortcuts. Gemini does not enter them. |

No third restriction hook is needed on the reachable Decisions bridge paths.
The per-account hook and forwarding both call `resolveDecisionsUpstreamModel` with the same effective model and channel-mapped flag.

The channel test at plugin handler-test line 896 has nine cases under both scheduler modes:

- Mapped `channel_mapped` admission.
- Unmapped `channel_mapped` admission and rejection.
- Mapped `response_model` admission.
- Identity `upstream` admission and rejection against the actual canonical model.
- Custom-claim `upstream` admission against the custom target.
- Pure-Gemini `requested` admission and rejection.

All 18 subtests pass.
Admission checks assert HTTP 200, actual outbound model, exact cost, and one upstream call.
Rejection checks assert HTTP 404 or 503, no upstream call, and no usage.
These are real scheduling and forwarding assertions, rather than helper-only checks.

Composite `requested` and channel-mapped `upstream` lack direct cases in this table.
The shared source paths cover their ordinary bare-key behavior.
For mapped `upstream`, both restriction and forwarding suppress the public-claim fallback and use the channel target, then account mapping.
The prefixed requested-key combination remains the blocking exception above.

## Non-bridge paths

Only `serveDecisions` with `req.systemOne=true` installs the typed bridge restriction context.
Native TypeSafe, Claude, OpenAI, and other Gemini entry points do not install it.
The two `gateway_forward.go` hooks retain their original behavior when this context is absent.
The native Decisions forwarding helper has the separate scope defect recorded above.

This command exited 0 with no diff:

```sh
git diff --exit-code -- \
  backend/internal/service/gateway_scheduling.go \
  backend/internal/handler/gateway_systemone.go \
  backend/internal/service/gateway_systemone.go \
  backend/internal/pkg/typesafe \
  backend/internal/service/account_test_service_typesafe.go
```

The stronger native TypeSafe forwarding, ambiguous ownership, and registered-route bridge tests also pass in the unfiltered gate.

## Binary freshness

The latest non-artifact plugin edit was `patches/gemini-decisions.patch`, at `2026-12-01T06:27:53.682850+08:00`.
All 20 expected binaries exist and have strictly later modification times.
The table gives local times on 2026-12-01, UTC+08:00.

| Build | Target | Server | Installer |
| --- | --- | --- | --- |
| Standalone | linux-amd64 | 06:39:31.813064 | 06:39:31.859005 |
| Standalone | linux-arm64 | 06:39:32.020782 | 06:39:32.169986 |
| Standalone | darwin-amd64 | 06:39:32.254307 | 06:39:32.334837 |
| Standalone | darwin-arm64 | 06:39:32.448927 | 06:39:32.985136 |
| Standalone | windows-amd64 | 06:39:33.058447 | 06:39:33.093794 |
| Combined | linux-amd64 | 06:47:30.810140 | 06:47:30.847492 |
| Combined | linux-arm64 | 06:47:30.897257 | 06:47:30.927665 |
| Combined | darwin-amd64 | 06:47:31.050790 | 06:47:31.123411 |
| Combined | darwin-arm64 | 06:47:31.628569 | 06:47:31.780878 |
| Combined | windows-amd64 | 06:47:31.853688 | 06:47:31.903539 |

Both commands exited 0 and printed `Sub2API 0.2.26`:

```sh
plugins/gemini-decisions/dist/build/darwin-arm64/sub2api-plugins-v0.2.26-darwin-arm64 -version
dist/build/darwin-arm64/sub2api-plugins-v0.2.26-darwin-arm64 -version
```

## Shared build-kit parity and workspace

Independent SHA-256 checks match across root, template, and all four plugin repositories for all 13 required files:

```text
.github/workflows/build.yml
scripts/build.py
scripts/installer/platform_unix.go
scripts/installer/native.go
scripts/installer/ui.go
scripts/installer/messages.go
scripts/installer/platform_windows.go
scripts/installer/executable.go
scripts/installer/apple.go
scripts/installer/main.go
tests/support.py
tests/test_build.py
tests/test_installer_test.go
```

Root HEAD remains `17fd7eda5637ae0563d0a54b15d447055a7ab3a8`.
The new plugin has zero commits on unborn `main`.
This recheck created zero commits and used no authenticated Git operation.
Root `README.md` has no diff.
This recheck did not edit `.vscode/`, `.trellis/spec/`, production code, or plugin tests.
Existing dirty entries in those paths predate this recheck.
The only project output is this report.

Both temporary checkouts moved to Trash:

```text
/Users/minami/.Trash/sub2api-v026-bridge-recheck2-gpt-20261201
/Users/minami/.Trash/sub2api-v026-bridge-recheck2-gpt-combined-20261201
```

`git worktree move`, `mv`, and `git worktree repair` exited 0.
Both original `/tmp` paths are absent.
