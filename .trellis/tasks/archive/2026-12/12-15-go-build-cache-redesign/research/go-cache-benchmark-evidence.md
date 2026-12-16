# Real-Payload Build, Installer, and Unit-Test Cache Benchmark Evidence

- **Date**: 2026-12-16
- **Environments**: Local `darwin/arm64` SSD with `go1.27.4` and `go1.27.5`, isolated `GOENV=off GOCACHEPROG="" GOWORK=off` temp directories (all trashed via `/usr/bin/trash` after measurement; ambient host `GOCACHE` verified untouched).

## 1. Full 5-Target Build Verification (`v0.2.29`, `go1.27.5`)

Isolated working-tree copy running `scripts/build.py` (cold combined build with 5 active plugins, followed by warm standalone `sub2api-mistral-provider` build on the same `GOCACHE`):

| Metric | Cold Combined (`v0.2.29`) | Warm Standalone (`mistral`) | Delta |
|---|---:|---:|---:|
| Exit / Fresh executables | `0` / `10/10` | `0` / `10/10` | — |
| Wall time | `754.88s` | `471.44s` | — |
| `darwin/arm64` `codesign -vvvv` | `exit=0` | `exit=0` | — |
| `GOCACHE` regular files | `28,720` | `29,574` | `+854` |
| `GOCACHE` logical bytes | `6,511,791,246` (`6.06 GiB`) | `7,967,860,476` (`7.42 GiB`) | `+1.36 GiB` |
| `GOCACHE` `tar \| zstd -3` | **`1,362,696,901` (`1.27 GiB`)** | **`1,726,511,151` (`1.61 GiB`)** | `+347 MiB` |
| Positive installer payload controls | `16/16` matched | `16/16` matched | — |
| `GOCACHE` payload sample matches | **`0 / 28,720`** | **`0 / 29,574`** | `0` |

- **Compiler trace (`-x`) dependency reuse**:
  - 5-target server builds: `4,155` cold compiles -> `90` warm compiles (`4,966 / 5,061` = `98.1%` identical archives reused from `GOCACHE`).
  - 5-target installer builds: `97` cold compiles -> **`5`** warm compiles (`main` only; `1,190` identical dependencies reused including `1,075` stdlib and `15` PTerm; **`0`** stdlib/PTerm recompiles).

## 2. Installer Test Caching & Version Invalidation (`go1.27.4` & `go1.27.5`)

Tested real `tests/test_installer_test.go` with `-gcflags="-dwarf=false -buildid="` and `-ldflags="-X sub2api-plugins-installer.buildVersion=$SUB2API_BUILD_VERSION"` (`GODEBUG=gocachetest=1`):

| Version | Payload | Result | Exit |
|---|---|---|---|
| `0.2.29` | Combined (run 1) | Pass (`2.871s`) | `0` |
| `0.2.29` | Combined (run 2) | Pass `(cached)` | `0` |
| `0.2.30` | Combined | Re-run, pass (`1.787s`) | `0` |
| `bad` | Combined | Re-run, expected fail (`1.757s`) | `1` |
| `0.2.29` | Changed `linux-amd64.gz` | Re-run, pass (`1.793s`) | `0` |

- Both `go1.27.4` and `go1.27.5` `darwin/arm64` installers passed `codesign -vvvv` (`valid on disk`, `satisfies its Designated Requirement`) and matched baseline `v0.2.29` CLI smoke behavior.

## 3. Unit-Test Cache Footprint & `go test -x` Verification (`tests/test_build.py`, `go1.27.4`)

| Setup | Run #1 | Run #2 (Delta) | Run #3 (Delta) |
|---|---|---|---|
| Disposable per-run `TemporaryDirectory` `GOCACHE` | `17.897s`, `1,250` files, `58.80 MiB` (discarded) | `~18s`, `58.80 MiB` rebuilt & discarded | `~18s`, `58.80 MiB` rebuilt & discarded |
| Shared `GOCACHE` + hardcoded temp paths in `.go` | `18.627s`, `1,250` files, `58.80 MiB` | `14.424s`, `+194` files, **`+16.58 MiB`** (`92.1%` from 10 `go run` bins) | `13.874s`, `+194` files, **`+16.58 MiB`** |
| Shared `GOCACHE` + env-sourced `test_b.go` (`dirA` -> `dirB`, `-trimpath`) | `405` files, `23.82 MiB` | **`+0` files, `+0` bytes** (100% `go run` hit, writes `dirB` events) | **`+0` files, `+0` bytes** |
| Shared `GOCACHE` + env-sourced `fixture/internal/eval` `go test` (`dirA` -> `dirB`) | `1,062` files, `42.30 MiB` | **`+6` files, `+1,228` bytes** (`0` recompiles, re-runs for `dirB`) | **`+6` files, `+1,228` bytes** |

- **`go test -x` non-vacuous signal**:
  - With `-gcflags="-dwarf=false -buildid="` (cold, changed payload, OR warm unchanged): `stderr` emits `compile -o $WORK/bNNN/_pkg_.a ... -p <pkg> ... -dwarf=false -buildid=` and emits **zero** `cp $WORK/bNNN/_pkg_.a ` lines.
  - Without `-gcflags="-dwarf=false -buildid="`: cold/changed runs emit `cp $WORK/bNNN/_pkg_.a ...-d # internal`; warm unchanged runs skip `compile` altogether.
- **CI workflow validation**: 7/7 YAML parse (`13` steps), 28/28 `bash -n`, `115` chars (`dependencies`) and `142`–`194` chars (`gocache`, `0` commas, `3` keys `<= 10`).
