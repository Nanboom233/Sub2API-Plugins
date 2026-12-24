# Technical Design: Optimize Installer Build Packaging

This design implements `prd.md` (Scope A + `zstd -19 --patch-from` + `requestReady` `net/http` removal) across the shared build kit (`scripts/build.py`, `scripts/installer/main.go`, `scripts/installer/executable.go`, `tests/test_build.py`, `tests/test_installer_test.go`) synchronized across the parent repository and all 6 submodules.

---

## 1. End-to-End Data-Flow Completeness

All paths cite primary source `file:line` verified in `research/source-census.md` and empirical evidence in `research/packaging-evidence.md`.

### Flow A: `zstd` Preflight and Dependency Pinning (`scripts/build.py`)

1. **Trigger & Owner**: `prepare(root, workspace, tag)` (`scripts/build.py:224-244`) calls `require_zstd()` before frontend build, Go compilation, or installer staging so missing or outdated `zstd` fails immediately before slow build steps.
2. **Preflight Transform**:
   - `require_zstd()` invokes `subprocess.run(["zstd", "--version"], text=True, capture_output=True, check=False)`.
   - `FileNotFoundError` / `OSError` or non-zero exit raises `RuntimeError` stating `zstd >= 1.5.0` is required.
   - Parses version tuple `(major, minor, patch)` from stdout/stderr via `r"v(\d+)\.(\d+)\.(\d+)"`. Unparseable output or tuple `< (1, 5, 0)` raises `RuntimeError` including observed version text.
   - `main()` (`scripts/build.py:334-336`) catches `RuntimeError`, prints `Build failed: ... No new outputs were published.`, and exits non-zero.
3. **Go Dependency Resolution (`prepare_installer`, `scripts/build.py:108-132`)**:
   - **Source**: `(tree / "backend/go.mod").read_text().splitlines()` (`:111`).
   - **Transform**:
     - Retain `go ` and `toolchain ` lines (`:112`).
     - Scan `require` statements (both single-line `require github.com/klauspost/compress vX.Y.Z` and entries inside `require ( ... )`, explicitly skipping `replace`/`exclude`/`retract` blocks and `//` comment lines) to extract the exact version string for `github.com/klauspost/compress` (currently `v1.20.2` at upstream `backend/go.mod:33`).
     - Missing version raises `RuntimeError("Missing github.com/klauspost/compress version in upstream backend/go.mod")`.
   - **Wire/Storage**: Writes `staging / "go.mod"`, then runs `run(["go", "get", PTERM, f"{ZSTD_MODULE}@{compress_version}"], staging, dependency_env)` followed by `run(["go", "mod", "tidy"], staging, dependency_env)`.
   - **License Propagation**: Existing `go list -m -json all` walk (`:118-131`) automatically copies `github.com/klauspost/compress@v1.20.2/LICENSE` into `staging/licenses/installer-dependencies/github.com/klauspost/compress/LICENSE`. No change to license logic needed.

### Flow B: Payload Compression, Caching, and Staging (`scripts/build.py`)

1. **Workspace Payload Cache Lifecycle**:
   - At the start of `prepare()` (`:224`), `shutil.rmtree(workspace / "payloads", ignore_errors=True)` clears any prior-run cache so a reused `SUB2API_BUILD_WORKSPACE` cannot serve stale payloads.
   - `resume()` (`:281-287`) runs `prepare()` once, builds non-common servers (`:283-284`), then calls `installer()` (`:285-286`) for each selected target.
2. **Producer (`embed_payloads(workspace, staging, tag, targets)`, `scripts/build.py:208-221`)**:
   - Callers (unchanged): `prepare` (`:243`) with `common_targets()` (all `linux-*`), and `installer` (`:250`) with `(target, f"linux-{arch}")`.
   - Removes and recreates `staging / "payloads"` (`:209-212`).
   - Computes `unique_targets = sorted(set(targets))` (`:213`).
   - Creates `cache = workspace / "payloads"` (`mkdir(exist_ok=True)`).
   - For each `target` in `unique_targets`:
     - Split `system, arch = target.split("-")`.
     - Input binary: `binary = workspace / "binaries" / artifact_name(system, arch, tag)`.
     - **Branch 1 (`system == "linux"`)**:
       - Payload name: `f"linux-{arch}.zst"`.
       - Cache path: `cached = cache / payload_name`.
       - On cache miss: compress to sibling temp file `tmp = cache / (payload_name + ".tmp")` via `run(["zstd", "-19", "-T0", "-q", "-f", "-o", str(tmp), str(binary)], workspace)`, then atomic `tmp.replace(cached)`. Clean `tmp` on error.
     - **Branch 2 (`system != "linux"`)**:
       - Invariant check: `base_target = f"linux-{arch}"`; if `base_target not in unique_targets`, raise `RuntimeError(f"Missing base Linux target {base_target} for {target}")`.
       - Base input: `base_binary = workspace / "binaries" / artifact_name("linux", arch, tag)`.
       - Note: `base_binary != binary` is structurally guaranteed because `system != "linux"`, satisfying `zstd --patch-from`'s distinct-path constraint.
       - Payload name: `f"{system}-{arch}.patch.zst"`.
       - Cache path: `cached = cache / payload_name`.
       - On cache miss: compress to `tmp = cache / (payload_name + ".tmp")` via `run(["zstd", "-19", "-T0", f"--patch-from={base_binary}", "-q", "-f", "-o", str(tmp), str(binary)], workspace)`, then `tmp.replace(cached)`. Clean `tmp` on error.
     - Copy `shutil.copyfile(cached, payloads / payload_name)` into `staging / "payloads"`.
3. **Wire Format (Embedded `payloads/` Contract)**:
   - Linux installers embed: `payloads/linux-<arch>.zst` (1 file).
   - macOS / Windows installers embed: `payloads/linux-<arch>.zst` + `payloads/<system>-<arch>.patch.zst` (2 files).
   - Both files are standard Zstandard frames with XXH64 content checksums (CLI default) and exact `Frame_Content_Size` headers. Patch frames carry `DictID: 0` and window size equal to target binary size (`~141–157 MiB`, well within `klauspost` default `512 MiB` window).

### Flow C: Payload Extraction and Verification (`scripts/installer/executable.go`, `main.go`, `native.go`)

1. **Callers (unchanged)**:
   - `main.go:591`: `extractPayload("linux", i.arch)` for Docker/Compose (menu 1) and Apple container (menu 3).
   - `native.go:61`: `extractPayload(runtime.GOOS, runtime.GOARCH)` for Native install (menu 2).
2. **Consumer (`extractPayload(system, arch string) (string, func(), error)`, `executable.go:65-99`)**:
   - Creates temp dir `os.MkdirTemp("", "sub2api-plugins-payload-")` (`:66`) and `cleanup := func() { os.RemoveAll(directory) }` (`:70`).
   - Output path: `filepath.Join(directory, "sub2api")` (appending `".exe"` when `system == "windows"`, `:71-75`).
   - Inside inner closure (ensuring all file/decoder handles close BEFORE `cleanup()` on Windows):
     - **Branch 1 (`system == "linux"`)**:
       - Opens `"payloads/linux-" + arch + ".zst"` from `assets`, `defer compressed.Close()`.
       - Creates `decoder, err := zstd.NewReader(compressed, zstd.WithDecoderConcurrency(1))`, `defer decoder.Close()`.
       - Opens output file `os.OpenFile(path, os.O_WRONLY|os.O_CREATE|os.O_EXCL, 0755)`.
       - Streams `io.Copy(f, decoder)` and returns `errors.Join(copyErr, f.Close())`.
       - Peak RSS `~16 MB`, wall time `~0.22 s`.
     - **Branch 2 (`system != "linux"`)**:
       - Reads `"payloads/linux-" + arch + ".zst"` via `assets.ReadFile(...)`.
       - Decodes base Linux binary into `dict []byte` via `baseDecoder, err := zstd.NewReader(nil, zstd.WithDecoderConcurrency(1))` -> `dict, err := baseDecoder.DecodeAll(baseCompressed, nil)` -> `baseDecoder.Close()`. (Pre-allocates exact `Frame_Content_Size`, validates base XXH64 checksum, frees `baseDecoder` immediately.)
       - Opens `"payloads/" + system + "-" + arch + ".patch.zst"` from `assets`, `defer compressed.Close()`.
       - Creates `decoder, err := zstd.NewReader(compressed, zstd.WithDecoderConcurrency(1), zstd.WithDecoderDictRaw(0, dict))`, `defer decoder.Close()`.
       - Opens output file `os.OpenFile(path, os.O_WRONLY|os.O_CREATE|os.O_EXCL, 0755)`.
       - Streams `io.Copy(f, decoder)` and returns `errors.Join(copyErr, f.Close())`.
       - Peak RSS `~281–299 MB` (macOS/Windows desktop native mode only), wall time `~0.2–0.3 s`; once the closure returns and `decoder.Close()` runs, `dict` references are dropped so Go garbage collection can reclaim the memory (exact OS RSS return follows Go runtime GC pacing).
   - On any error (`err != nil`): calls `cleanup()` after `f.Close()`, returns `"", nil, err`.
   - Downstream verification (unchanged): caller invokes `checkProgram` (`executable.go:54-63`, validating ELF/Mach-O/PE + arch) and `-version` probe (`main.go:406+`), then `defer cleanup()`.

### Flow D: Plaintext HTTP/1.0 Readiness Probe (`scripts/installer/main.go`)

1. **Callers (unchanged)**:
   - `readiness()` (`main.go:311-314`) and `nativeReadiness()` (`native.go:255-260`), both passing `address` (`host:port` via `net.JoinHostPort` or validated `net.SplitHostPort`) and `path` (`"/health"` or `"/setup/status"`).
2. **Lifecycle, Cancellation, and Wire Contract (`requestReady(ctx, address, path)`, `main.go:238-274`)**:
   - Derives `ctx, cancel := context.WithTimeout(ctx, 3*time.Second)`, `defer cancel()`.
   - Connects directly via `var dialer net.Dialer; conn, err := dialer.DialContext(ctx, "tcp", address)` (zero host proxy, zero TLS), `defer conn.Close()`.
   - Registers `stop := context.AfterFunc(ctx, func() { _ = conn.Close() })`, `defer stop()`, and sets `conn.SetDeadline(deadline)` from `ctx.Deadline()` so cancellation or timeout aborts blocked I/O on all OSes.
   - Writes `fmt.Fprintf(conn, "GET %s HTTP/1.0\r\nHost: %s\r\nConnection: close\r\n\r\n", path, address)`.
   - Wraps `conn` in `bufio.NewReader(io.LimitReader(conn, 1<<20))` (1 MiB hard cap across status line, headers, and body combined).
   - **Status Line Parsing**: Reads first `\n`-terminated line, trims `\r\n`, verifies `"HTTP/"` prefix and 3-digit decimal status code (`len(fields) >= 2 && len(fields[1]) == 3`). Malformed status line returns an explicit error. Any `statusCode != 200` (including `301`/`302`/`307`/`308` redirects) returns `fmt.Errorf("HTTP %d", statusCode)` immediately without issuing another request.
   - **Header Parsing**: Loops `reader.ReadString('\n')` until empty line (`""`). Splits each line on first `":"`:
     - If header name matches `"Transfer-Encoding"` (case-insensitive) and lowercased value contains `"chunked"`, returns `errors.New("unsupported chunked response")`.
     - If header name matches `"Content-Length"` (case-insensitive), parses base-10 non-negative `int64`; rejects negative, non-numeric, or conflicting duplicate `Content-Length` values with explicit error.
   - **Body Decoding & Domain Validation**:
     - Sets `var body io.Reader = reader`; if `hasContentLength`, wraps `body = io.LimitReader(reader, contentLength)` (prevents hanging if a server omits closing the socket after sending `Content-Length` bytes).
     - Decodes JSON `{Status string; Data struct { NeedsSetup *bool "json:\"needs_setup\"" }}` via `json.NewDecoder(body).Decode(&data)`.
     - Preserves exact `/health` (`data.Status != "ok"`) and `/setup/status` (`data.Data.NeedsSetup == nil || *data.Data.NeedsSetup`) checks and localized error strings (`main.go:267-272`).

---

## 2. Abstraction and Boundary Census

### Added / Changed Items

| Item | Kind | Owner | Lifetime / Signature | Responsibility & Justification |
| --- | --- | --- | --- | --- |
| `ZSTD_MODULE` | Constant (added) | `scripts/build.py` | Module constant (`"github.com/klauspost/compress"`) | Shared module path key used for `backend/go.mod` version lookup and `go get` pinning; prevents silent spelling mismatch alongside `PTERM`. |
| `MIN_ZSTD_VERSION` | Constant (added) | `scripts/build.py` | Module constant (`(1, 5, 0)`) | Minimum `zstd` version supporting `--patch-from`; single source of truth for preflight gate and error message. |
| `require_zstd` | Function (added) | `scripts/build.py` | `def require_zstd() -> tuple[int, int, int]:` | Verifies `zstd` CLI is executable and `>= 1.5.0`, raising `RuntimeError` otherwise. Separate public function because it is called by `prepare()` and directly tested across failure modes in `tests/test_build.py`. |
| `prepare_installer` | Function (changed) | `scripts/build.py:108-132` | Signature unchanged; adds type annotations on touched/added signatures per `.trellis/spec/languages/python.md` (`require_zstd`, `prepare_installer`, `embed_payloads`, `prepare`) without unrelated rewrites | Reads `ZSTD_MODULE` version inline from `backend/go.mod` (no 1-caller private helper per `python.md:24`) and passes it with `PTERM` to `go get` before `go mod tidy`. |
| `embed_payloads` | Function (changed) | `scripts/build.py:208-221` | Signature unchanged: `(workspace, staging, tag, targets)` | Replaces `gzip.GzipFile` with cached `zstd -19 -T0` standalone and `--patch-from` compression into `workspace/payloads` + copy to `staging/payloads`. |
| `prepare` | Function (changed) | `scripts/build.py:224-244` | Signature unchanged: `(root, workspace, tag)` | Adds `require_zstd()` preflight and clears `workspace / "payloads"` at start of `prepare()`. |
| `embeddedAssets` / `assets` | Package vars (changed) | `scripts/installer/main.go:28-29` | `//go:embed payloads licenses` `var embeddedAssets embed.FS`; `var assets fs.ReadFileFS = embeddedAssets` | Exposes stdlib `io/fs.ReadFileFS` at the existing asset boundary so Go unit tests can substitute `fstest.MapFS` without adding test-only parameters or hooks to `extractPayload` (`testing.md:26,37`). Zero new custom interface. |
| `extractPayload` | Function (changed) | `scripts/installer/executable.go:65-99` | Signature unchanged: `func extractPayload(system, arch string) (string, func(), error)` | Decodes standalone `linux-<arch>.zst` or `--patch-from` `<system>-<arch>.patch.zst` (using decoded `linux-<arch>.zst` raw dict) with `klauspost/compress/zstd` (`WithDecoderConcurrency(1)`). |
| `requestReady` | Method (changed) | `scripts/installer/main.go:238-274` | Signature unchanged: `func (i *installer) requestReady(ctx context.Context, address, path string) error` | Replaces `net/http` client with raw `net.Dialer` + `bufio.Reader` plaintext HTTP/1.0 GET, removing `net/http` and eliminating `crypto/*` from installer binaries. |

### Removed Items

| Item | Former Location | Replacement / Deletion Reason |
| --- | --- | --- |
| `import gzip` | `scripts/build.py:5` | Replaced by `zstd` CLI in `embed_payloads`. |
| `import "compress/gzip"` | `scripts/installer/executable.go:4` | Replaced by `github.com/klauspost/compress/zstd`. |
| `import "net/http"` | `scripts/installer/main.go:12` | Replaced by stdlib `net` + `bufio` inside `requestReady`; drops `crypto/*` (~3.0–3.4 MB per installer). |
| Gzip `.gz` mtime `bytes[4:8]` assertion | `tests/test_build.py:168-170` | Replaced by `.zst` / `.patch.zst` naming, Zstandard magic (`\x28\xb5\x2f\xfd`), and repeatability/decode assertions. |

### Kept Unchanged Items (Boundaries Preserved)

| Item | Location | Owner | Why It Stays Unchanged |
| --- | --- | --- | --- |
| `run(argv, cwd, env=None)` | `scripts/build.py:56-58` | `scripts/build.py` | Existing command runner seam intercepted by `tests/test_build.py`; reused for `zstd` compression calls. |
| `collect_licenses` & module license walk | `scripts/build.py:95-105`, `:118-131` | `scripts/build.py` | Already collects `klauspost/compress/LICENSE` verbatim without modification. |
| `server`, `installer`, `publish`, `publish_outputs`, `resume` | `scripts/build.py:135-155`, `:199-205`, `:247-287` | `scripts/build.py` | Existing compilation, atomic publish, and artifact naming contracts remain valid. |
| `installer` | `scripts/installer/main.go:53-63` | `scripts/installer` | Receiver type for `requestReady` (`main.go:238`), `checkProgram`, and container/native workflows; retains existing state and UI wiring without new fields. |
| `container` | `scripts/installer/main.go:36-51` | `scripts/installer` | Docker and Apple inspect record consumed by `endpoint()` (`main.go:196-225`) to supply `host:port` addresses to `requestReady`; wire contract unchanged. |
| `nativeTarget` | `scripts/installer/native.go:18-21` | `scripts/installer` | Native install target descriptor consumed by `installNative` (`native.go:61`) and `nativeReadiness` (`native.go:255`); keeps Flow C and Flow D caller state unchanged. |
| `versionResult` | `scripts/installer/main.go:370-373` | `scripts/installer` | Parsed `-version` probe result consumed after `extractPayload` and `checkProgram`; downstream verification contract unchanged. |
| `checkExecutable`, `checkProgram` | `scripts/installer/executable.go:15-63` | `scripts/installer` | Post-extraction ELF/Mach-O/PE validation contract unchanged. |
| `native.go`, `apple.go`, `ui.go`, `messages.go`, `platform_*.go` | `scripts/installer/` | `scripts/installer` | Callers `main.go:591` and `native.go:61` invoke unchanged `extractPayload` signature; `native.go:255` invokes unchanged `requestReady` signature. |
| `tests/support.py` | `tests/support.py:1-73` | `tests/` | Test discovery and installer build-flag injection remain identical. |
| `.github/workflows/build.yml` | `.github/workflows/build.yml` | CI | `ubuntu-latest` runner image inventories (`24.04` and `26.04`) preinstall `zstd 1.6.0`; zero `.gz` coupling. |

---

## 3. Freeze-Ready Contract

1. **Tooling Gate**: `scripts/build.py` must verify `zstd >= 1.5.0` via `require_zstd()` at the start of `prepare()` and fail fast with `RuntimeError` if missing, non-zero exit, unparseable, or `< 1.5.0`.
2. **Dependency Pinning**: `prepare_installer` must parse `github.com/klauspost/compress` version from upstream `backend/go.mod` (raising `RuntimeError` if absent), pass both `PTERM` and `github.com/klauspost/compress@<version>` to `go get`, then run `go mod tidy`. No version literal for `klauspost/compress` may be hardcoded in `scripts/build.py`.
3. **Payload Format & Caching**:
   - `linux-<arch>` compresses to `payloads/linux-<arch>.zst` via `zstd -19 -T0 -q -f -o <tmp> <binary>` with atomic rename into `workspace/payloads/`.
   - Non-Linux `<system>-<arch>` requires `linux-<arch>` in the same `targets` set (else `RuntimeError`) and compresses to `payloads/<system>-<arch>.patch.zst` via `zstd -19 -T0 --patch-from=<linux-binary> -q -f -o <tmp> <binary>` with atomic rename into `workspace/payloads/`.
   - `prepare()` clears `workspace/payloads` before building; `embed_payloads` always recreates `staging/payloads` and copies only the requested target payloads.
4. **Installer Extraction**:
   - `extractPayload(system, arch)` keeps its exact signature, `"sub2api-plugins-payload-"` temp prefix, `0755` `O_EXCL` file creation, `.exe` suffix on Windows, and file-close-before-cleanup error ordering.
   - Uses `klauspost/compress/zstd` with `WithDecoderConcurrency(1)` and default `512 MiB` max window.
   - `system == "linux"` streams `payloads/linux-<arch>.zst`; `system != "linux"` decodes `payloads/linux-<arch>.zst` via `DecodeAll`, closes base decoder, then streams `payloads/<system>-<arch>.patch.zst` with `WithDecoderDictRaw(0, dict)`.
5. **Installer Readiness Probe**:
   - `scripts/installer/*.go` must have zero `net/http` imports.
   - `requestReady` uses direct TCP `net.Dialer.DialContext` with 3 s timeout, `context.AfterFunc` cancel hook, `conn.SetDeadline`, `HTTP/1.0` + `Host` + `Connection: close`, 1 MiB total response limit, strict 3-digit status-line parsing (returning `HTTP %d` for any non-200 including `3xx` redirects), rejection of `Transfer-Encoding: chunked`, validation and enforcement of `Content-Length` when present, and exact preservation of `/health` and `/setup/status` JSON and localized error semantics.
6. **Code Style & Hygiene**:
   - Follow `.trellis/spec/languages/python.md` on all newly added/modified Python signatures in `scripts/build.py` (clean stdlib type annotations on touched functions without unrelated rewrites; inline 1-caller helpers) and `.trellis/spec/languages/go.md` (`gofmt -w`) on Go files.
   - Zero test-only branches, hooks, or parameters in production code (`testing.md:26`). `assets` uses stdlib `fs.ReadFileFS` backed by `embeddedAssets`.
7. **7-Repository Parity**: The 5 modified files (`scripts/build.py`, `scripts/installer/main.go`, `scripts/installer/executable.go`, `tests/test_build.py`, `tests/test_installer_test.go`) must be byte-identical across root and all 6 submodules under `plugins/`.
8. **Verification Entry Points & Acceptance**:
   - Python tests: `python3 -m unittest -v tests/test_build.py`
   - Full build, vet, Go installer tests, and 5-platform packaging: `UPSTREAM_TAG=v0.2.32 python3 scripts/build.py` (confirming all 5 targets compile cleanly)
   - Static & artifact checks (`AC2`, `AC3`): verify zero `net/http` imports in `scripts/installer/*.go`, record byte sizes of all 5 installers against the `AC2` integer byte ceilings, and verify `go version -m` reports `github.com/klauspost/compress v1.20.2`.
   - Compiled-artifact end-to-end host smoke (`AC4`, Add-on B) launching the real compiled `dist/build/darwin-arm64/sub2api-plugins-installer-v0.2.32-darwin-arm64` inside a fresh `/tmp` directory (`LC_ALL=C`, isolated `TMPDIR=/tmp/<run>/tmp`) with a local plaintext HTTP readiness stub (`127.0.0.1:<port>` returning `200 {"status":"ok"}` on `/health` and `200 {"data":{"needs_setup":false}}` on `/setup/status`), adding zero production flags or test hooks:
     - **Native path (menu `2`)**: stage a copy of `dist/build/darwin-arm64/sub2api-plugins-v0.2.32-darwin-arm64` at `/tmp/<run>/target/sub2api`, feed piped stdin `2\n/tmp/<run>/target/sub2api\n127.0.0.1:<port>\nyes\nyes\n` (matching plain-input mode in `ui.go:65-70,169-177` and manual stop/start confirmations in `native.go:129-153` when candidate versions match); assert exit `0`, SHA256 of `/tmp/<run>/target/sub2api` equals `dist/build/darwin-arm64/sub2api-plugins-v0.2.32-darwin-arm64`, executing `/tmp/<run>/target/sub2api -version` exits `0` and outputs `Sub2API 0.2.32 (...)`, and zero `sub2api-plugins-payload-*` directories remain in `TMPDIR`.
     - **Docker path (menu `1`)**: place an isolated temporary `docker` shim at `/tmp/<run>/bin/docker` ahead of `PATH` that handles `ps`, `inspect` (returning the localhost HTTP stub address), `cp` (capturing the extracted source payload file to `/tmp/<run>/captured-linux-arm64` and serving a valid Linux ELF copy for backup reads), `exec`, and `restart`; feed `1\n1\n` on stdin; assert exit `0`, SHA256 of `/tmp/<run>/captured-linux-arm64` equals `dist/build/linux-arm64/sub2api-plugins-v0.2.32-linux-arm64`, and zero `sub2api-plugins-payload-*` directories remain in `TMPDIR`.
     - Delete `/tmp/<run>` after recording command verdicts and hashes.
   - Parity check (`AC5`): `shasum -a 256` / `cmp` across all 7 repos for all 5 modified files.

---

## 4. Conditional Add-on B: Cross-Platform Compatibility Matrix

| Concern | `linux/amd64` & `linux/arm64` | `darwin/amd64` & `darwin/arm64` | `windows/amd64` |
| --- | --- | --- | --- |
| Embedded payloads | `linux-<arch>.zst` | `linux-<arch>.zst` + `darwin-<arch>.patch.zst` | `linux-amd64.zst` + `windows-amd64.patch.zst` |
| Docker / Apple container extraction | Single-frame stream (`~16 MB` RSS) | Single-frame stream (`~16 MB` RSS) | Single-frame stream (`~16 MB` RSS) |
| Native extraction | Single-frame stream (`~16 MB` RSS) | Base `DecodeAll` + patch stream (`~281–283 MB` RSS) | Base `DecodeAll` + patch stream (`~299 MB` RSS) |
| File handle & temp cleanup | `f.Close()` before `RemoveAll`; `0755` exec mode | `f.Close()` before `RemoveAll`; `0755` exec mode | `f.Close()` guaranteed before `os.RemoveAll` (Windows lock safety); `.exe` suffix preserved |
| `zstd` path quoting in `build.py` | List argv (no shell) | List argv (no shell) | List argv handles spaces & backslashes cleanly |
| `requestReady` socket cancel/timeout | `SetDeadline` + `AfterFunc(Close)` | `SetDeadline` + `AfterFunc(Close)` | `SetDeadline` + `AfterFunc(Close)` unblocks Winsock reads |
| Uncompiled local platform audit | Compiled via `GOOS=linux` cross-build | Compiled via `GOOS=darwin` cross-build | Compiled via `GOOS=windows` cross-build + audit `platform_windows.go` unchanged |

## 5. Rollback Shape

All changes are confined to the 5 shared build-kit files (no SQL migrations, no persistent runtime state changes, no external artifact filename changes). Rollback is a clean revert of those 5 files across root and the 6 submodules; old installers continue working independently because payload encoding is strictly internal to each self-contained installer binary.
