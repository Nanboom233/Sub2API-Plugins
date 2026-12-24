# Packaging Empirical Evidence

Verified read-only measurements collected on 2026-12-24 against `Wei-Shaw/sub2api` `v0.2.32` (and `main`), local `dist/build/*` artifacts, `zstd` CLI `1.6.0`, `go1.27.4` (`darwin/arm64`), and `github.com/klauspost/compress v1.20.2`.

## 1. Upstream Parity (`Wei-Shaw/sub2api`)

- Pinned tag `v0.2.32` (`.github/workflows/build.yml:11`) matches `GET https://api.github.com/repos/Wei-Shaw/sub2api/releases/latest` (published `2026-12-22T03:05:24Z`).
- Upstream `main` has no packaging or build-size commits after `v0.2.32` (`.goreleaser.yaml` last touched `2026-07-28`; `release.yml` and `Dockerfile` last touched `2026-12-11`).
- Upstream build flags (`.goreleaser.yaml:11-32`, `Dockerfile:93-98`, `frontend/vite.config.ts:87-151`) already match `scripts/build.py`: `-tags=embed`, `CGO_ENABLED=0`, `-trimpath`, `-ldflags "-s -w"`, `pnpm run build`, zero embedded `.js.map` sourcemaps, zero post-build stripping.
- Upstream `v0.2.32` extracted binaries: `linux/amd64` `130,879,648 B` (shipped as `41,516,713 B` `.tar.gz`), `darwin/arm64` `127,062,066 B` (shipped as `39,812,779 B` `.tar.gz`).
- Upstream `backend/go.mod:33` pins `\tgithub.com/klauspost/compress v1.20.2`.

## 2. Current Baseline vs Projected Sizes

Measured on `dist/build/<os>-<arch>/` (10 files, `1,194,349,652 B`):

| Target | Raw server | Current installer (`gzip -9`) | Current payload | Current shell | `zstd -19` / `--patch-from` payload | No-`net/http` shell delta | Projected installer (inference) | Projected delta |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `darwin-amd64` | `156,935,152` | `112,044,960` | `103,732,074` | `8,312,886` | `40,650,526 + 13,601,384 = 54,251,910` | `-3,411,840` | `59,643,100` | `-46.8%` |
| `windows-amd64` | `154,644,992` | `111,577,600` | `103,127,151` | `8,450,449` | `40,650,526 + 14,085,689 = 54,736,215` | `-3,374,592` | `60,302,216` | `-46.0%` |
| `darwin-arm64` | `147,605,394` | `104,767,154` | `96,278,069` | `8,489,085` | `37,035,426 + 14,452,289 = 51,487,715` | `-3,070,736` | `57,396,208` | `-45.2%` |
| `linux-amd64` | `151,646,368` | `59,437,216` | `51,258,819` | `8,178,397` | `40,650,526` | `-3,325,952` | `45,993,115` | `-22.6%` |
| `linux-arm64` | `141,164,704` | `54,526,112` | `46,962,404` | `7,563,708` | `37,035,426` | `-2,949,120` | `42,140,158` | `-22.7%` |
| **5 installers** | — | **`442,353,042`** | **`401,358,517`** | **`40,994,525`** | **`238,161,792`** | **`-16,132,240`** | **`265,474,797`** | **`-40.0%`** |

Note: Projected installer column computes `new_payload + current_shell + shell_delta + 490,144` (the measured `klauspost/compress/zstd` v1.20.2 decoder delta: `2,163,602 B` probe vs `1,673,458 B` gzip probe). Final exact sizes will be measured after Stage 2 builds.

## 3. `zstd -19 --patch-from` and Pure-Go Decode Probes

- **CLI version floor**: `--patch-from` was introduced in `zstd` `v1.5.0` (verified in upstream `zstd.1.md`: 0 occurrences in `v1.4.0`, 3 occurrences in `v1.5.0`, `v1.5.7`, `v1.6.0`). GitHub Actions `ubuntu-latest` runner image inventories (`Ubuntu2404-Readme.md` and `Ubuntu2604-Readme.md`) both include `zstd 1.6.0`.
- **Determinism & threading** (`linux-arm64 -> darwin-arm64`, `zstd 1.6.0`):
  - `--patch-from -19 -T1` (2 runs), `-T0`, `-T4` all produced byte-identical `14,452,289 B` (`sha256 ca1b1ca6...`); wall time `44.8 s` (`-T1`) vs `27.25 s` (`-T0`).
  - Standalone `-19 -T1` (2 runs) and `-T0` all produced byte-identical `39,011,489 B` (`sha256 6a2bad02...`); wall time `41.9 s` (`-T1`) vs `16.52 s` (`-T0`).
  - Default CLI checksum: XXH64 enabled (`Check: XXH64`) on both standalone and `--patch-from` frames.
- **Tiny, empty, and same-path edge cases**:
  - Standalone `-19`: `0 B -> 13 B`, `16 B -> 29 B`, `1 KB -> 280 B`.
  - `--patch-from`: empty dict -> 16 B (`29 B`), 1 KB -> identical bytes at different path (`23 B`), 1 KB -> different 1 KB (`280 B`).
  - Same-path refusal: `zstd --patch-from=X X` exits `1` (`cannot use <path> as an input file and dictionary`). Reference and target paths must always be distinct.
- **Pure-Go `klauspost/compress/zstd v1.20.2` decode verification** (all SHA256-verified byte-exact against originals, `WithDecoderConcurrency(1)`):
  - Standalone `linux-arm64`: `0.22 s`, `15.9 MB` peak RSS.
  - Patch `darwin-arm64` (`WithDecoderDictRaw(0, linuxBytes)`): `0.19 s`, `282.8 MB` peak RSS (frame window `141 MiB`).
  - Patch `darwin-amd64`: `0.26 s`, `280.8 MB` peak RSS (frame window `151 MiB`).
  - Patch `windows-amd64`: `0.20 s`, `299.2 MB` peak RSS (frame window `151 MiB`).
  - Synthetic fixtures (0 B, 16 B, 1 KB, identical copy, empty dict): all decoded byte-exact in `0.000 s`.
- **Decoder defaults and failure modes** (`github.com/klauspost/compress@v1.20.2/zstd/`):
  - `framedec.go:43`: `MaxWindowSize = 1 << 29` (`512 MiB`), seeded as default `maxWindowSize` at `decoder_options.go:35`.
  - `decoder_options.go:57-78`: `WithDecoderConcurrency` defaults to `min(4, GOMAXPROCS)`; pinning `WithDecoderConcurrency(1)` disables async block decoding and matches measured RSS.
  - Wrong dict -> `CRC check failed` (`ErrCRCMismatch`, `zstd.go:86`); missing dict -> match offset error; flipped bit -> block size / CRC error; truncated -> `unexpected EOF`.
- **Dependency pinning & license collection**:
  - Unpinned `go mod tidy` drifted to `v1.21.0` in cache; explicit `go get github.com/klauspost/compress@v1.20.2` before `go mod tidy` kept `v1.20.2`.
  - `github.com/klauspost/compress@v1.20.2` ships root `LICENSE` (`16,733 B`), automatically matched by `prepare_installer` (`scripts/build.py:127`).

## 4. Removing `net/http` from `requestReady` Probe

Measured across all 5 targets on staged `scripts/installer/*.go` (`CGO_ENABLED=0 -trimpath -gcflags='-dwarf=false -buildid=' -ldflags='-s -w'`):

| Target | With `net/http` | Without `net/http` | Measured delta |
| --- | ---: | ---: | ---: |
| `darwin/arm64` | `7,626,338 B` | `4,555,602 B` | `-3,070,736 B` (`-40.3%`) |
| `darwin/amd64` | `8,198,352 B` | `4,786,512 B` | `-3,411,840 B` (`-41.6%`) |
| `linux/arm64` | `7,471,264 B` | `4,522,144 B` | `-2,949,120 B` (`-39.5%`) |
| `linux/amd64` | `8,065,184 B` | `4,739,232 B` | `-3,325,952 B` (`-41.2%`) |
| `windows/amd64` | `8,333,824 B` | `4,959,232 B` | `-3,374,592 B` (`-40.5%`) |

- File-backed `crypto/` symbols dropped from `847,920 B` to `0 B`; `runtime.pclntab` dropped by `861,472 B`.
- `go vet ./...` passed (`rc 0`); `TestRequestReadyRejectsRedirect` (`tests/test_installer_test.go:422-439`) passed (`hits == 1`, `redirectedHits == 0`, `err != nil`).
- `scripts/installer/main.go:241` hardcodes `"http://"` and `endpoint()` (`main.go:196-225`) returns `net.JoinHostPort` only; no TLS code path exists anywhere in the installer.
