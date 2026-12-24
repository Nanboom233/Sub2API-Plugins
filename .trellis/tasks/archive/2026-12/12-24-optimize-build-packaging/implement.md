# Implementation Plan: Optimize Installer Build Packaging

Follow `prd.md` and the frozen contract in `design.md` strictly. Do not modify `.github/workflows/build.yml`, `README.md`, `.trellis/spec/**`, or any plugin `patches/`/`assets/`.

## Ordered Implementation Checklist

1. **Update `scripts/build.py`**
   - Remove `import gzip`; add `ZSTD_MODULE = "github.com/klauspost/compress"` and `MIN_ZSTD_VERSION = (1, 5, 0)`.
   - Add `require_zstd()` verifying `zstd --version` exists, exits `0`, and parses `>= 1.5.0`, raising `RuntimeError` otherwise.
   - Update `prepare()` (`:224-244`) to call `require_zstd()` at entry and clear `workspace / "payloads"` before building.
   - Update `prepare_installer()` (`:108-132`) to parse `ZSTD_MODULE` version inline from `tree / "backend/go.mod"` (respecting `require` scope, skipping comments and `replace`/`exclude`/`retract` blocks, raising `RuntimeError` if missing), then run `go get` with both `PTERM` and `f"{ZSTD_MODULE}@{compress_version}"` before `go mod tidy`.
   - Update `embed_payloads()` (`:208-221`) to compress `linux-<arch>` to cached `workspace/payloads/linux-<arch>.zst` (`zstd -19 -T0 -q -f`) and non-Linux `<system>-<arch>` to cached `workspace/payloads/<system>-<arch>.patch.zst` (`zstd -19 -T0 --patch-from=<linux-binary> -q -f`, failing fast with `RuntimeError` if `linux-<arch>` is missing from `targets`), using atomic `.tmp` rename and copying only the requested target payloads into `staging/payloads`.

2. **Update `scripts/installer/executable.go` and `scripts/installer/main.go`**
   - In `scripts/installer/main.go`:
     - Replace `var assets embed.FS` with `var embeddedAssets embed.FS` and `var assets fs.ReadFileFS = embeddedAssets` (importing `"io/fs"` and `"bufio"`, removing `"net/http"`).
     - Rewrite `requestReady(ctx, address, path)` (`:238-274`) per `design.md` Flow D (direct TCP `net.Dialer.DialContext`, 3 s timeout, `context.AfterFunc` cancel close, `conn.SetDeadline`, `HTTP/1.0` + `Host` + `Connection: close`, 1 MiB response cap, strict 3-digit status code check, reject `Transfer-Encoding: chunked`, validate/enforce `Content-Length`, preserve `/health` and `/setup/status` JSON and localized error semantics).
   - In `scripts/installer/executable.go`:
     - Replace `"compress/gzip"` with `"github.com/klauspost/compress/zstd"`.
     - Update `extractPayload(system, arch)` (`:65-99`) per `design.md` Flow C (`WithDecoderConcurrency(1)`; single-frame stream for `linux`; `DecodeAll` base Linux dict + `WithDecoderDictRaw(0, dict)` patch stream for non-Linux; preserve temp prefix, `0755` `O_EXCL`, `.exe` suffix, and close-before-cleanup error order).
   - Run `gofmt -w scripts/installer/main.go scripts/installer/executable.go`.

3. **Update `tests/test_build.py` and `tests/test_installer_test.go`**
   - In `tests/test_build.py`:
     - Add `require github.com/klauspost/compress v1.20.2` to the fixture `seed/backend/go.mod` (`:117`).
     - Update payload assertions (`:167-170`) to verify exact `.zst` / `.patch.zst` file sets, Zstandard frame magic (`b"\x28\xb5\x2f\xfd"`), and deterministic output across calls; verify `go get` pins `github.com/klauspost/compress@v1.20.2` and `linux-<arch>.zst` is cached rather than re-encoded on repeated `embed_payloads` calls.
     - Add unit tests for `require_zstd` (missing binary, version `1.4.9`, unparseable output, valid `1.5.0`/`1.6.0`), missing `github.com/klauspost/compress` in `backend/go.mod`, and non-Linux `embed_payloads` missing its `linux-<arch>` base.
   - In `tests/test_installer_test.go`:
     - Add direct `extractPayload` unit tests (substituting `assets` with `fstest.MapFS` via `t.Cleanup` restore) covering: standalone `linux` `.zst` extraction + `0755` mode, non-Linux `.patch.zst` extraction + `.exe` naming on `windows`, wrong dict / corrupted bytes failure with temp dir cleanup, and missing payload error with temp dir cleanup.
     - Add `requestReady` unit tests covering: `/health` OK & non-ok, `/setup/status` ready & incomplete, non-200 status, `302` redirect rejection (existing `TestRequestReadyRejectsRedirect`), response with `Content-Length` without server close, response without `Content-Length` closing at EOF, rejected `Transfer-Encoding: chunked`, and context cancellation / timeout.
   - Run `gofmt -w tests/test_installer_test.go`.

4. **Synchronize Shared Build Kit Across All 6 Submodules**
   - Copy the 5 finalized files (`scripts/build.py`, `scripts/installer/main.go`, `scripts/installer/executable.go`, `tests/test_build.py`, `tests/test_installer_test.go`) verbatim into:
     - `plugins/codex-candy-eval`
     - `plugins/gemini-decisions`
     - `plugins/gemini-signature-rectifier`
     - `plugins/sub2api-mistral-provider`
     - `plugins/sub2api-plugin-template`
     - `plugins/sub2api-quota-extension`
   - Verify byte-for-byte identity across all 7 copies using `cmp` / `shasum -a 256`.

## Validation Commands

1. Fast Python unit tests:
   ```bash
   python3 -m unittest -v tests/test_build.py
   ```
2. Full 5-platform build, Go vet, plugin tests, and Go installer tests (through the sole sanctioned entrypoint):
   ```bash
   UPSTREAM_TAG=v0.2.32 python3 scripts/build.py
   ```
3. Static & artifact checks (Add-on B + AC2/AC3/AC4/AC5):
   - Verify zero `net/http` imports in `scripts/installer/*.go`.
   - Record exact byte sizes of all 5 installers under `dist/build/<os>-<arch>/` vs baseline (`442,353,042 B`) and verify `go version -m` shows `github.com/klauspost/compress v1.20.2`.
   - Verify real runtime smoke (`AC4`) by launching the freshly built `dist/build/darwin-arm64/sub2api-plugins-installer-v0.2.32-darwin-arm64` inside an isolated `/tmp/<run>` workspace (`LC_ALL=C`, `TMPDIR=/tmp/<run>/tmp`) against a local plaintext HTTP readiness stub (`127.0.0.1:<port>` serving `/health` and `/setup/status`):
     - Native menu `2` against staged `/tmp/<run>/target/sub2api` with piped stdin `2\n/tmp/<run>/target/sub2api\n127.0.0.1:<port>\nyes\nyes\n`: assert exit `0`, SHA256 match with `dist/build/darwin-arm64/sub2api-plugins-v0.2.32-darwin-arm64`, `/tmp/<run>/target/sub2api -version` exits `0` with `Sub2API 0.2.32 (...)`, and zero leftover `sub2api-plugins-payload-*` directories in `TMPDIR`.
     - Docker menu `1` with an isolated temporary `docker` shim on `PATH` capturing the `docker cp` payload to `/tmp/<run>/captured-linux-arm64`: assert exit `0`, SHA256 match with `dist/build/linux-arm64/sub2api-plugins-v0.2.32-linux-arm64`, and zero leftover `sub2api-plugins-payload-*` directories in `TMPDIR`.
     - Clean up `/tmp/<run>` after recording evidence.
   - Verify 7-repo SHA256 parity across all 5 shared files and `git status` cleanliness in root + 6 submodules.

## Review Gates and Rollback Points

- **Gate 1 (Stage 1)**: Independent Codex (`gpt-6.1-sol`, `xhigh`) review of `prd.md`, `design.md`, `implement.md`, manifests, and `research/` before `task.py start`.
- **Gate 2 (Stage 2)**: Independent code & structure review (`trellis-check` or approved reviewer) after implementation and tests pass.
- **Gate 3 (Stage 3)**: Fresh zero-context full-scope final audit after live verification and Phase 3.3 spec review, before any `git-commit` or `task.py archive`.
- **Rollback**: Revert the 5 shared files in root and the 6 submodules if any unresolvable regression surfaces; `dist/build/` atomic publication guarantees no partial artifacts are published on failure.
