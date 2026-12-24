# Optimize Build Packaging Size

## Goal

Reduce the packaged size of the five cross-platform installer executables in the shared build kit while keeping the active delivery rules, raw server artifact uploads, single-file multi-mode installers, `README.md` asset table, and plugin internals unchanged.
Target total installer size decreases from `442,353,042 B` to approximately `265.5 MB` (about `40%` smaller), with identical shared build-kit files across the parent repository and all six plugin submodules.

## Deliverable Classification

- **Add-on A (UI, media, and document deliverables)**: Not applicable. This task does not change `README.md` tables or installer user-interface text.
- **Add-on B (Cross-platform, compiled, and external-runtime targets)**: Bound. This task covers compilation, payload compression and extraction, plaintext readiness checks, handle cleanup, and cross-platform behavior for `linux-amd64`, `linux-arm64`, `darwin-amd64`, `darwin-arm64`, and `windows-amd64`.

## Background and Confirmed Facts

Full upstream comparison, baseline measurements, and empirical probes live in:
- `research/packaging-evidence.md`
- `research/source-census.md`

Confirmed baseline facts:
1. The pinned upstream release `v0.2.32` (`.github/workflows/build.yml:11`) matches the latest release of `Wei-Shaw/sub2api` (`2026-12-22`), and upstream `main` has no newer packaging optimization. Both repositories already use identical Go and frontend build flags (`-tags=embed`, `CGO_ENABLED=0`, `-trimpath`, `-ldflags "-s -w"`, `pnpm run build`, and zero embedded sourcemaps).
2. The five published baseline installers total `442,353,042 B`: `darwin-amd64` `112,044,960 B`, `windows-amd64` `111,577,600 B`, `darwin-arm64` `104,767,154 B`, `linux-amd64` `59,437,216 B`, and `linux-arm64` `54,526,112 B`. Separate `gzip -9` server payloads account for `86%` to `93%` of each file, and the installer shell accounts for `7.56 MB` to `8.49 MB`.
3. Upstream `backend/go.mod:33` pins `github.com/klauspost/compress v1.20.2`. Its pure-Go decoder adds `490,144 B` to a minimal probe binary, and `scripts/build.py:118-131` automatically collects its root `LICENSE`.
4. The `zstd` CLI flag `--patch-from` is available starting in `zstd 1.5.0`. GitHub Actions `ubuntu-latest` runner image inventories (`24.04` and `26.04`) include `zstd 1.6.0`. Delta encoding reduces dual-payload sizes from `96.3–103.7 MB` to `51.5–54.7 MB` (`-46.5%` to `-47.7%`), and pure-Go decoding reproduces every byte identically.
5. Across all eight Go files in `scripts/installer/`, only `requestReady` (`scripts/installer/main.go:238-274`) imports `net/http`. All readiness probes hardcode `http://` (`main.go:241`) and have no TLS path. Removing `net/http` eliminates `crypto/` symbols (`0 B`) and reduces the five installer shells by `2.95 MB` to `3.41 MB` each (`-39.5%` to `-41.6%`).
6. The shared build kit is byte-identical across the parent repository and all six plugin submodules, and every submodule sits cleanly on branch `main`.

## Requirements

- **R1 — `zstd` CLI preflight and `klauspost/compress` version pinning (`scripts/build.py`)**:
  - Verify before frontend and Go compilation that `zstd` is executable and its version is at least `1.5.0`. Raise `RuntimeError` immediately if `zstd` is missing, exits non-zero, returns unparseable version output, or is below `1.5.0`.
  - Parse the required `github.com/klauspost/compress` version directly from upstream `backend/go.mod` inside `prepare_installer` (`scripts/build.py:108-132`). Raise `RuntimeError` if missing, and pass both `PTERM` and `github.com/klauspost/compress@<version>` to `go get` before `go mod tidy`.
- **R2 — Standalone `zstd -19` and `--patch-from` payload packaging (`scripts/build.py`)**:
  - Remove `gzip` payload compression from `scripts/build.py`.
  - In `embed_payloads` (`scripts/build.py:208-221`), compress each `linux-<arch>` binary to `payloads/linux-<arch>.zst` with `zstd -19 -T0 -q -f`, and compress each non-Linux `<system>-<arch>` binary against the uncompressed `linux-<arch>` binary to `payloads/<system>-<arch>.patch.zst` with `zstd -19 -T0 --patch-from=<linux-binary> -q -f`.
  - Cache compressed payloads in `workspace/payloads` via atomic `.tmp` rename during one build so repeated installers reuse `linux-<arch>.zst`, and clear `workspace/payloads` at the start of `prepare`.
  - Raise `RuntimeError` immediately if a caller passes a non-Linux target without its matching `linux-<arch>` base target.
- **R3 — Pure-Go `zstd` standalone and delta extraction (`scripts/installer/executable.go`, `scripts/installer/main.go`)**:
  - Replace `compress/gzip` with `github.com/klauspost/compress/zstd` using `WithDecoderConcurrency(1)` and the library default `512 MiB` max window.
  - Keep the signature of `extractPayload(system, arch)` (`executable.go:65-99`), the `"sub2api-plugins-payload-"` temporary directory prefix, `0755` exclusive file creation, the `.exe` suffix on `windows`, and file closure before directory cleanup on every error path.
  - Stream `payloads/linux-<arch>.zst` directly when `system == "linux"` (covering Linux native, Docker, and Apple container modes at low memory).
  - Decode `payloads/linux-<arch>.zst` to raw dictionary bytes and stream `payloads/<system>-<arch>.patch.zst` with `WithDecoderDictRaw(0, dict)` when `system != "linux"`. Rely on default XXH64 frame checksums to reject mismatched dictionaries or corrupt frames immediately.
- **R4 — Plaintext HTTP/1.0 readiness client without `net/http` (`scripts/installer/main.go`)**:
  - Remove the `net/http` import (`scripts/installer/main.go:12`) and rewrite `requestReady` (`main.go:238-274`) with direct TCP `net.Dialer.DialContext` and `bufio.Reader` using plaintext `HTTP/1.0` `GET`.
  - Preserve all existing behavior: `3 s` request timeout, immediate abort on parent context cancellation, direct connection without host proxy, redirect rejection (`HTTP %d` for any non-200 status), `/health` check (`status == "ok"`), and `/setup/status` check (`data.needs_setup == false`). Bound total response size, enforce valid `Content-Length` when present, and reject `Transfer-Encoding: chunked`.
- **R5 — Updated and expanded verification suites (`tests/test_build.py`, `tests/test_installer_test.go`)**:
  - Update the fixture `seed/backend/go.mod` (`tests/test_build.py:117`) and payload assertions (`:167-170`) to verify `.zst` and `.patch.zst` file sets, Zstandard magic bytes, deterministic output, `zstd` version gating, missing `backend/go.mod` dependency errors, `go get` version pinning, and payload cache reuse.
  - Add direct `extractPayload` unit tests in `tests/test_installer_test.go` covering standalone `.zst`, delta `.patch.zst`, `.exe` naming, wrong-dictionary and corrupt-frame errors, and temporary directory cleanup. Add `requestReady` unit tests covering `200`, non-200, `302` redirect rejection, `Content-Length` without server close, EOF without `Content-Length`, rejected chunked transfer, and cancellation or timeout.
- **R6 — Seven-repository shared build-kit parity**:
  - Replicate all five changed shared files (`scripts/build.py`, `scripts/installer/main.go`, `scripts/installer/executable.go`, `tests/test_build.py`, `tests/test_installer_test.go`) byte-for-byte across the parent repository and all six plugin submodules.

## Acceptance Criteria

- [ ] **AC1 (Build and tests pass)**: `python3 -m unittest tests/test_build.py` and `UPSTREAM_TAG=v0.2.32 python3 scripts/build.py` pass all Python tests, `go vet`, plugin tests, and Go installer tests, including the new `extractPayload` and `requestReady` unit tests.
- [ ] **AC2 (Measured installer size targets)**: Freshly built installers under `dist/build/<os>-<arch>/sub2api-plugins-installer-*` meet these byte limits compared to the `442,353,042 B` baseline:
  - `darwin-amd64` `<= 67,226,976 B` (`>= 40%` reduction from `112,044,960 B`)
  - `windows-amd64` `<= 66,946,560 B` (`>= 40%` reduction from `111,577,600 B`)
  - `darwin-arm64` `<= 62,860,292 B` (`>= 40%` reduction from `104,767,154 B`)
  - `linux-amd64` `<= 47,549,772 B` (`>= 20%` reduction from `59,437,216 B`)
  - `linux-arm64` `<= 43,620,889 B` (`>= 20%` reduction from `54,526,112 B`)
  - Five-installer total `<= 287,529,477 B` (`>= 35%` reduction from `442,353,042 B`)
- [ ] **AC3 (Zero `net/http` import and license compliance)**: Production files under `scripts/installer/*.go` contain zero `net/http` imports. `go version -m` on the built installer reports `github.com/klauspost/compress v1.20.2`. `licenses/installer-dependencies/github.com/klauspost/compress/LICENSE` embeds cleanly and passes `TestEntryAndEmbeddedPayload`.
- [ ] **AC4 (Cross-platform build and compiled-artifact smoke — Add-on B)**: All five targets compile to valid platform executables (`ELF`, `Mach-O`, `PE`). On the `darwin/arm64` host, launching the compiled `dist/build/darwin-arm64/sub2api-plugins-installer-v0.2.32-darwin-arm64` binary in isolated temporary directories passes two real end-to-end smoke checks without production test hooks or new CLI flags:
  - **Native mode (menu `2`)** against an isolated temporary target copy and localhost HTTP readiness stub exits `0`, writes a binary whose SHA256 matches `dist/build/darwin-arm64/sub2api-plugins-v0.2.32-darwin-arm64`, leaves that installed server binary returning exit `0` and `Sub2API 0.2.32 (...)` on `-version`, and leaves zero `sub2api-plugins-payload-*` directories in `TMPDIR`.
  - **Docker mode (menu `1`)** against an isolated temporary `docker` shim on `PATH` and the same localhost HTTP readiness stub exits `0`, captures the staged `docker cp` payload whose SHA256 matches `dist/build/linux-arm64/sub2api-plugins-v0.2.32-linux-arm64`, and leaves zero `sub2api-plugins-payload-*` directories in `TMPDIR`.
- [ ] **AC5 (Seven-repository parity)**: All five modified shared files have identical SHA256 hashes across the parent repository and all six submodules, with no unrelated modifications.

## Out of Scope and Accepted Limits

- **CI and Release raw server uploads**: Keep uploading the five uncompressed server executables under `.trellis/spec/plugins/delivery-and-patches.md` (`skipArchive: true`). Do not modify `.github/workflows/build.yml`, `README.md`, or any file under `.trellis/spec/`.
- **Installer asset matrix and plugin internals**: Keep the existing five single-file multi-mode installers. Do not modify any plugin `patches/` or `assets/` (including `codex-candy-eval` `shared_detector.bin`).
- **Build-host `zstd` requirement**: Build hosts must provide `zstd >= 1.5.0` on `PATH` (GitHub Actions `ubuntu-latest` runner inventories provide `zstd 1.6.0`). Missing or older `zstd` fails fast with `RuntimeError`; no silent fallback format is added.
- **Runtime extraction memory budget**: Linux installers and macOS or Windows container modes keep streaming extraction at about `16 MB` peak RSS. macOS and Windows native mode loads the matching Linux server binary as an in-memory raw dictionary during patch extraction (`~280–300 MB` peak RSS for `~0.2–0.3 s`), after which references become eligible for Go garbage collection.
- **Cross-version compressor determinism**: Same-host repeated runs under the same `zstd` version are byte-deterministic. Cross-version compressed frame byte identity (for example `zstd 1.5.x` vs `1.6.x`) is not promised; decoded output is always byte-identical.
- **Readiness protocol scope**: `requestReady` supports plaintext `http://` only (matching current behavior) and rejects `Transfer-Encoding: chunked`. The existing `native.go:53` address-validation behavior for scheme-without-port input stays out of scope.
