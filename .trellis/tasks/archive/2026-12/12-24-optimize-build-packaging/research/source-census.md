# Source and Repository Census

Read-only inspection of the repository root on 2026-12-24. All line numbers verified verbatim against HEAD.

## 1. Shared Build Kit Consistency (7 Clean Repositories)

Byte-identical across root and all 6 submodules (all on branch `main`, 0 dirty files):
- Root (`.`)
- `plugins/codex-candy-eval` (`889d475`)
- `plugins/gemini-decisions` (`5da806c`)
- `plugins/gemini-signature-rectifier` (`a7b5e81`)
- `plugins/sub2api-mistral-provider` (`af97aba`)
- `plugins/sub2api-plugin-template` (`e3951b2`)
- `plugins/sub2api-quota-extension` (`5548d51`)

Identical files across all 7 repos: `scripts/build.py`, `.github/workflows/build.yml`, `scripts/installer/*.go` (8 files), `tests/support.py`, `tests/test_build.py`, `tests/test_installer_test.go`.

## 2. `scripts/build.py` (341 lines)

- **Imports (`:4-16`)**: `argparse, gzip, json, os, platform, pathlib, re, runpy, shutil, subprocess, sys, tempfile, urllib.request`. `gzip` (`:5`) is used only in `embed_payloads`.
- **Typing posture**: Zero parameter/return annotations; no `pyproject.toml`, `pyrightconfig.json`, `mypy.ini`, or `ruff.toml` exists in the repo. `tests/test_build.py` is the Python verification gate.
- **Constants (`:20-29`)**: `ROOT`, `UPSTREAM`, `PNPM`, `TARGETS` (5 pairs: `linux-amd64`, `linux-arm64`, `darwin-amd64`, `darwin-arm64`, `windows-amd64`), `PTERM = "github.com/pterm/pterm@v0.12.84"`, `GO_BUILD_FLAGS = "-trimpath -gcflags=all=-dwarf=false"`, `INSTALLER_GCFLAGS = "-dwarf=false -buildid="`.
- **Command execution (`:56-58`)**: `run(argv, cwd, env=None)` prints `+ <argv>` and executes `subprocess.run(argv, cwd=cwd, env=env, check=True)`. Errors raise `RuntimeError` (`:43`, `:46`, `:77`, `:87`, `:164`, `:309`, `:320`) or `subprocess.CalledProcessError`/`OSError`, caught by `main()` (`:334-336`).
- **`prepare_installer(workspace, tree, root, plugins, env)` (`:108-132`)**:
  - Copies `scripts/installer` to `workspace / "installer"` (`:109-110`).
  - Reads `(tree / "backend/go.mod").read_text().splitlines()` (`:111`), keeps `go `/`toolchain ` lines (`:112`), writes `staging / "go.mod"` (`:113`).
  - Runs `go get PTERM` (`:115`) and `go mod tidy` (`:116`) with `GOFLAGS="-mod=mod {GO_BUILD_FLAGS}"` (`:114`).
  - Collects project licenses (`:117`) and dependency `LICENSE`/`COPYING`/`NOTICE` files from `go list -m -json all` (`:118-131`).
- **`server(workspace, tag, target)` (`:199-205`)**: builds `workspace / "binaries" / artifact_name(system, arch, tag)` with `-tags=embed -trimpath -ldflags="-s -w -X main.Version=... -X main.BuildType=release"`.
- **`embed_payloads(workspace, staging, tag, targets)` (`:208-221`)**:
  - Removes and recreates `staging / "payloads"` (`:209-212`).
  - Iterates `sorted(set(targets))` (`:213`), currently gzip-compressing `workspace/binaries/<name>` to `staging/payloads/<target>.gz` with `mtime=0`.
  - **Callers (2 total)**: `prepare` at `:243` with `common_targets()` (`{linux-amd64, linux-<host_arch>}`), and `installer` at `:250` with `(target, f"linux-{arch}")`.
- **`prepare(root, workspace, tag)` (`:224-244`)**: frontend build (`:229-236`), plugin tests (`:237-238`), `go vet` (`:239`), `prepare_installer` (`:240`), common servers (`:241-242`), `embed_payloads` (`:243`), common/installer tests (`:244`).
- **`installer(workspace, tag, target)` (`:247-255`)**: calls `embed_payloads(workspace, staging, tag, (target, f"linux-{arch}"))` (`:250`), compiles `workspace / "installers" / ...` with `INSTALLER_GCFLAGS` and `-ldflags="-s -w -X main.buildVersion=..."` (`:254`).
- **`resume(root, workspace, tag, selected)` (`:281-287`)**: calls `prepare` (`:282`), builds remaining `required_servers(selected)` (`:283-284`), builds each `installer` (`:285-286`), calls `publish` (`:287`).

## 3. `scripts/installer/` (8 files, 1,434 lines)

- `main.go` (607 lines):
  - `:12`: sole `net/http` import across all 8 files.
  - `:28-29`: `//go:embed payloads licenses` / `var assets embed.FS`.
  - `:238-274`: `func (i *installer) requestReady(ctx context.Context, address, path string) error` — 3 s timeout (`:239`), hardcoded `"http://"+address+path` (`:241`), direct connection with no host proxy and `DisableKeepAlives: true` (`:245-247`), no redirects (`:248`), returns `fmt.Errorf("HTTP %d", statusCode)` on non-200 (`:255-256`), decodes JSON `{Status string; Data struct { NeedsSetup *bool "json:\"needs_setup\"" }}` (`:258-266`), validates `/health` (`Status == "ok"`, `:267-269`) and `/setup/status` (`NeedsSetup != nil && !*NeedsSetup`, `:270-272`).
  - `:590-591`: caller #1 of `extractPayload("linux", i.arch)` (Docker mode and Apple container mode).
- `executable.go` (99 lines):
  - `:15-52`: `checkExecutable(path, system, arch string) error` (ELF / Mach-O / PE check).
  - `:54-63`: `(i *installer) checkProgram(path, system, arch string) error`.
  - `:65-99`: `extractPayload(system, arch string) (string, func(), error)` — creates temp dir with prefix `"sub2api-plugins-payload-"` (`:66`), chooses `"sub2api"` or `"sub2api.exe"` (`:71-74`), opens `"payloads/" + system + "-" + arch + ".gz"` (`:77`), creates `0755` `O_EXCL` output file (`:87`), copies and joins `f.Close()` (`:91-92`), cleans up temp dir on every error (`:94-97`).
- `native.go` (277 lines): caller #2 of `extractPayload(runtime.GOOS, runtime.GOARCH)` at `:61`; calls `requestReady` via `nativeReadiness` at `:255-260`.
- `apple.go` (104 lines), `ui.go` (205 lines), `messages.go` (73 lines), `platform_windows.go` (46 lines), `platform_unix.go` (23 lines): untouched by this task.

## 4. Tests and CI

- `tests/test_build.py` (406 lines):
  - `:117`: fixture writes `seed/backend/go.mod` = `"module fixture\n\ngo 1.27.0\n"` (must add `require github.com/klauspost/compress v1.20.2` for the new `go.mod` parser).
  - `:162-163`: `runner` intercepts `["go", "get"]` and `["go", "mod"]` as no-ops.
  - `:167-170`: asserts `payloads/` filenames equal `{GOOS-GOARCH.gz, linux-GOARCH.gz}` and gzip mtime bytes `4:8 == b"\x00\x00\x00\x00"`.
  - `:190-195`: unintercepted commands (such as `zstd`) execute via `real_run`.
- `tests/test_installer_test.go` (897 lines):
  - `:15-16`: imports `net/http` and `net/http/httptest` (test-side only).
  - `:422-439`: `TestRequestReadyRejectsRedirect` verifies `err != nil`, `hits == 1`, `redirectedHits == 0`.
  - `:571-601`: `TestEntryAndEmbeddedPayload` verifies `payload-` temp dir cleanup (`:577-583`) and `assets.ReadFile` license parity (`:584-597`).
  - No direct unit tests for `extractPayload` exist yet.
- `tests/support.py` (73 lines): runs `go test -tags=unit -failfast` with `INSTALLER_GCFLAGS` and `-ldflags=-X ...`; untouched.
- `.github/workflows/build.yml`: no `.gz` or payload coupling; `ubuntu-latest` runner image inventories (`24.04` and `26.04`) preinstall `zstd 1.6.0`; untouched.
