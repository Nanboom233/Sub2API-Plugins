# Verdict

**PASS**

B1-C-P and NATIVE are fixed. The new regression cases and all required Go gates pass.
All 20 binaries pass the freshness check. Both Darwin arm64 servers report `Sub2API 0.2.26`.
All 13 shared build-kit files match across six repositories.

Review date: 2026-12-01, Asia/Shanghai.
Source locations below refer to the applied pristine upstream checkout.

# Blocking Bugs

None.

# Remaining Redundancy / Bloat

None material. The fixes add no helper or scheduling loop.
The handler keeps the raw ownership key separate from the bare billing key.
Native forwarding retains its direct account-mapping path.

# Verified Evidence

## B1-C-P

At `backend/internal/handler/gemini_decisions_handler.go:158`, selection still uses the raw `GeminiDecisionsOwnershipModel` value.
Line 163 removes one leading `models/` from the requested billing model.
Line 165 passes that bare model into `WithDecisionsBridgeRestriction`.
Lines 328 and 329 normalize both usage fields: `OriginalModel` and `ChannelMappedModel`.
The raw Composite ownership key remains available for exact account lookup.

`TestGeminiDecisionsSystemOneBridgeRestrictsTheBareRequestedModel`, at plugin handler-test line 1009, passes all six subtests:

| Restricted channel scenario | `load_batch=false` | `load_batch=true` |
| --- | --- | --- |
| `requested` permits the bare price key | PASS | PASS |
| `requested` rejects a prefixed-only price key | PASS | PASS |
| Unmapped `channel_mapped` permits the bare price key | PASS | PASS |

The cases use the real ownership resolver and scheduler with the prefixed public account claim.
Success checks include HTTP 200, the custom outbound model, $2.00 usage, and the bare requested usage model.
Rejection checks include HTTP 404 or 503, no upstream call, and no usage.

## NATIVE

`backend/internal/service/gemini_decisions_service.go:84` retains direct `account.GetMappedModel(model)` target resolution and target-prefix normalization.
Line 90 requires bridge context before calling `resolveDecisionsUpstreamModel`.
Native requests therefore keep their configured target without the bridge's alias canonicalization.

`TestGeminiDecisionsNativeForwardKeepsTheAccountMappingTarget`, at plugin service-test line 475, passes.
It uses no bridge context and configures `gemini-decision-1 -> jev-latest`.
It checks the actual outbound body and `result.UpstreamModel`, both containing `jev-latest`.

The earlier ownership, four-source restriction, unchanged-key, TypeSafe forwarding, and registered-route bridge tests also pass in the unfiltered gate.

## Pristine base, composition, and formatting

The unauthenticated clone and HEAD check exited 0:

```sh
git -c credential.helper= clone --depth 1 --branch v0.2.26 \
  https://github.com/Wei-Shaw/sub2api.git /tmp/sub2api-v026-bridge-recheck3-gpt
git -C /tmp/sub2api-v026-bridge-recheck3-gpt rev-parse HEAD
```

HEAD was `9494105c7e350937a61bd78b3f913a5a10867f58`.
Standalone `git apply --binary --check`, application, and `git diff --check` exited 0.
A second pristine worktree accepted all patches in this order:

```text
codex-candy-eval -> gemini-decisions -> gemini-signature-rectifier -> sub2api-quota-extension
```

Every patch check and application exited 0. Combined `git diff --check` exited 0.
Candy's existing vendor patch emitted three trailing-whitespace warnings during application. No hunk failed.
Decisions touches ten files. Its intersection with Candy's 56 files, rectifier's ten files, and quota's 32 files is empty.

`gofmt -l` exited 0 and printed no paths for all ten patched Go files and all five supplied business tests.
The patch has 1357 lines.
Applied handler, protocol, and service files contain 408, 452, and 283 lines respectively.
The flat handler, prompt-audit, protocol, route, and service suites contain 1110, 52, 369, 456, and 486 lines respectively.

This command exited 0 with no diff against pristine upstream:

```sh
git diff --exit-code -- \
  backend/internal/service/gateway_scheduling.go \
  backend/internal/handler/gateway_systemone.go \
  backend/internal/service/gateway_systemone.go \
  backend/internal/pkg/typesafe \
  backend/internal/service/account_test_service_typesafe.go
```

## Required Go gates

The five supplied flat tests were copied into their matching upstream packages.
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
| Unfiltered five-package tests | 0 | 0.370s, 267.028s, 66.727s, 11.609s, 0.940s |
| Five-package vet | 0 | No diagnostic |
| TypeSafe package | 0 | 0.533s |
| SystemOne regression | 0 | 1.058s, 1.097s, 0.919s |

Terminal `t2kz` printed all four exit markers as 0 and exited 0.
No additional test or full build script ran.

## Artifacts and shared files

Latest non-artifact plugin edit: `patches/gemini-decisions.patch`, `2026-12-01T07:03:15.286717+08:00`.
All ten standalone and ten combined binaries exist and have strictly later modification times.
Times below use 2026-12-01, UTC+08:00.

| Build | Target | Server | Installer |
| --- | --- | --- | --- |
| Standalone | linux-amd64 | 07:14:42.194942 | 07:14:42.231753 |
| Standalone | linux-arm64 | 07:14:42.273311 | 07:14:42.299360 |
| Standalone | darwin-amd64 | 07:14:42.405159 | 07:14:42.486000 |
| Standalone | darwin-arm64 | 07:14:43.004248 | 07:14:43.065071 |
| Standalone | windows-amd64 | 07:14:43.108324 | 07:14:43.154187 |
| Combined | linux-amd64 | 07:22:27.577265 | 07:22:27.614053 |
| Combined | linux-arm64 | 07:22:27.667914 | 07:22:27.705545 |
| Combined | darwin-amd64 | 07:22:27.882412 | 07:22:28.579130 |
| Combined | darwin-arm64 | 07:22:28.727303 | 07:22:28.805927 |
| Combined | windows-amd64 | 07:22:28.934144 | 07:22:29.000961 |

Both commands exited 0 and printed `Sub2API 0.2.26`:

```sh
plugins/gemini-decisions/dist/build/darwin-arm64/sub2api-plugins-v0.2.26-darwin-arm64 -version
dist/build/darwin-arm64/sub2api-plugins-v0.2.26-darwin-arm64 -version
```

Independent SHA-256 checks match across root, template, and all four plugin repositories for all 13 shared files:

```text
.github/workflows/build.yml
scripts/build.py
scripts/installer/{platform_unix,native,ui,messages,platform_windows,executable,apple,main}.go
tests/{support.py,test_build.py,test_installer_test.go}
```

## Workspace and cleanup

Root HEAD remains `17fd7eda5637ae0563d0a54b15d447055a7ab3a8`.
The new plugin remains on unborn `main` with zero commits. This recheck created zero commits.
Root `README.md` has no diff.
This recheck did not edit code, plugin tests, `.vscode/`, or `.trellis/spec/`.
Existing dirty entries predate this recheck. The only project output is this report.

Both temporary checkouts moved to Trash:

```text
/Users/minami/.Trash/sub2api-v026-bridge-recheck3-gpt-20261201
/Users/minami/.Trash/sub2api-v026-bridge-recheck3-gpt-combined-20261201
```

`git worktree move`, `mv`, and `git worktree repair` exited 0.
Both original `/tmp` paths are absent.
