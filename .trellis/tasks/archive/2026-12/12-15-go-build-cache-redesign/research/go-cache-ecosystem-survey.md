# Go Build Cache Upstream & CI Strategy Evidence

- **Date**: 2026-12-16
- **Verification**: Cross-verified across `grok-search` (`get_sources`), official GitHub documentation, `@actions/toolkit` source, and local Go `1.27.4` `GOROOT/src/cmd/go/internal/` source.

## 1. Upstream `golang/go` Issues & Native Toolchain Contracts

| Issue / Source | Status (Dec 2026) | Relevance to Design | Sources |
|---|---|---|---|
| **#59683** (`//go:embed` `GOCACHE` bloat) | Open proposal | Confirms `//go:embed` copying large changing binaries into `GOCACHE` is an unresolved upstream gap, motivating per-package cache opt-out for `scripts/installer`. | [Go #59683](https://github.com/golang/go/issues/59683) |
| **`work/buildid.go:696-714`** (`-gcflags=-buildid=`) | Native in Go `1.27.4` | When `-gcflags="-dwarf=false -buildid="` omits the compiler's build ID placeholder on the command-line package, `updateBuildID` returns early before `c.Put`, keeping the embedded installer archive out of `GOCACHE` while all dependencies stay cached normally. | Local Go `1.27.4` `GOROOT/src/cmd/go/internal/work/buildid.go:696-714`, `load/flag.go:43-100`, `load/test.go:207,291,323` |
| **#29561** (size-based `GOCACHE` trim) | Open (Go 1.28 milestone) | Stock Go `1.27` `DiskCache.Trim` trims entries unused for 5 days (`trimInterval=24h`, `trimLimit=5d`, `mtimeInterval=1h`) safely across concurrent Go processes (`cache/cache.go:36-72, 347-467`) without external deletion. | [Go #29561](https://github.com/golang/go/issues/29561), `cache/cache.go:347-467` |
| **#59719 / #64876** (`GOCACHEPROG`) | Shipped (Go 1.24+) | Because `-gcflags="-dwarf=false -buildid="` stops `c.Put` inside `cmd/go` before reaching the cache backend, it works identically with `DiskCache`, `GOENV`, and `GOCACHEPROG` without parsing cache paths in Python. | [Go #59719](https://github.com/golang/go/issues/59719), [#64876](https://github.com/golang/go/issues/64876) |

## 2. CI Cache Design & Key Rules

1. **Lifecycle-separated CI caches**:
   - Proven by [actions/cache Caching Strategies](https://github.com/actions/cache/blob/cf7a75e7b9330700f4a055e401fe624394469d0f/caching-strategies.md) and [GitHub Dependency Caching Reference](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching).
   - GitHub Actions default repository cache limit is `10 GB` across entries (configurable above 10 GB per [GitHub Changelog, 2025-11-20](https://github.blog/changelog/2025-11-20-github-actions-cache-size-can-now-exceed-10-gb-per-repository/)) with 7-day idle expiry and LRU eviction under pressure.
   - Applied in `.github/workflows/build.yml` by splitting lockfile-keyed `dependencies` (`GOMODCACHE` + `pnpm_config_store_dir`, no `github.sha`, no `scripts/build.py`) from rolling `gocache` (`GOCACHE`, with `go.mod`/`go.sum`/`scripts/build.py`, `github.sha`, and selected `platforms` in the primary key plus two-level prefix `restore-keys`).
2. **Verified `actions/cache` key validation rules**:
   - Primary + restore keys cannot exceed `10` keys total; each key has a `512`-character maximum and must not contain commas (`,`), while spaces are permitted (`@actions/toolkit` [packages/cache/src/cache.ts](https://raw.githubusercontent.com/actions/toolkit/main/packages/cache/src/cache.ts) `checkKey`, [GitHub Dependency Caching Reference](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching)).
   - The `gocache` primary key using `${{ steps.source.outputs.platforms }}` stays under `200` characters and contains only hyphenated platform names and single spaces (zero commas).
3. **Preserve `//go:embed` for cross-compiled `darwin/arm64` Mach-O signing**:
   - Go's linker writes `LC_CODE_SIGNATURE` at link time ([Go `cmd/internal/codesign`](https://github.com/golang/go/blob/go1.24.11/src/cmd/internal/codesign/codesign.go)), avoiding Apple `codesign` dependency on `ubuntu-latest`.
