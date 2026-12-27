# vutils

> **Experimental — not ready for production.**  
> This repository is an experimental playground for building high-performance CLI utilities in [Valk](https://valk-lang.dev). Interfaces, flags, and implementations are actively evolving and may break without notice.

## Utilities

| Utility | Description | Details |
| :--- | :--- | :--- |
| [`vgrep`](./vgrep) | Cross-platform, `ripgrep`-compatible SIMD text searcher | [vgrep/README.md](./vgrep/README.md) |
| [`vfind`](./vfind) | Cross-platform, `fd`-compatible parallel file finder | [vfind/README.md](./vfind/README.md) |
| [`vloc`](./vloc) | Cross-platform, `tokei`/`scc`-inspired SIMD lines-of-code counter | [vloc/README.md](./vloc/README.md) |
| [`vdu`](./vdu) | Cross-platform, `dua`/`dust`-inspired parallel disk usage analyzer | [vdu/README.md](./vdu/README.md) |
| [`vjq`](./vjq) | Cross-platform, `jq`-inspired SIMD JSON processor | [vjq/README.md](./vjq/README.md) |
| [`vwc`](./vwc) | Cross-platform, GNU `wc`-compatible SIMD line/word/char/byte counter | [vwc/README.md](./vwc/README.md) |

## Requirements

- [Valk](https://valk-lang.dev) (`0.12.2+`)
- `vman` `0.3.6+` (for installing individual tools globally)

## Installing

```sh
# Install one or more utilities globally
vman global install github.com/0xlorenz/vutils --select vgrep
vman global install github.com/0xlorenz/vutils --select vgrep,vfind,vjq

# Or install all utilities
vman global install github.com/0xlorenz/vutils --all
```

## Building & Testing

```sh
# Build native release binaries (uses --cpu native)
valk make vgrep
valk make vfind
valk make vloc
valk make vdu
valk make vjq
valk make vwc

# Build portable release binaries
valk make vgrep-portable
valk make vfind-portable
valk make vloc-portable
valk make vdu-portable
valk make vjq-portable
valk make vwc-portable

# Run unit tests
valk make test
```

## Benchmarks

### `vgrep`

11-run medians on warm cache (AMD Ryzen 5 7600X, Linux x64, searching the `valk` compiler repo — 2,503 files — plus synthetic 158 MiB / 15 MiB test files). Output verified to match `rg 16.0.0` exactly across all tested modes.

| Workload | `rg 16.0.0` | `bgrep 0.1.9` | `vgrep` | vs `rg` | vs `bgrep` |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Repo `--files` | 5.32 ms | 2.24 ms | **2.04 ms** | 2.61x | 1.10x |
| Repo literal | 7.77 ms | 5.30 ms | **4.46 ms** | 1.74x | 1.19x |
| Repo multi-pattern (`-e` ×4) | 7.82 ms | 6.62 ms | **5.12 ms** | 1.53x | 1.29x |
| Repo regex | 8.37 ms | 5.85 ms | **5.04 ms** | 1.66x | 1.16x |
| 158 MiB file (`-n`, 1,900 hits) | 23.93 ms | 15.20 ms | **6.90 ms** | 3.47x | 2.20x |
| 15 MiB `.gz` (`-z -c`) | 6.00 ms | 7.45 ms | **2.78 ms** | 2.16x | 2.68x |
| 15 MiB `.zst` (`-z -c`) | 8.00 ms | 3.86 ms | **3.77 ms** | 2.12x | 1.02x |

**Binary size (Linux x64):** `vgrep` **785 KiB** (portable: **755 KiB**) vs `rg 16.0.0` **3.47 MiB** vs `bgrep 0.1.9` **4.25 MiB**.

See [vgrep/README.md](./vgrep/README.md) for the full 21-case benchmark suite, architecture notes, and supported CLI flags.

### `vfind`

11-run medians on warm cache (AMD Ryzen 5 7600X, Linux x64). Output verified to match `fd 10.5.2` exactly across 11 tested modes.

| Workload | GNU `find` | `fd 10.5.2` | `vfind` | vs `find` | vs `fd` |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Repo all entries | 92.37 ms | 6.44 ms | **1.85 ms** | 49.96x | 3.48x |
| Repo `-e valk` | 98.60 ms | 6.33 ms | **1.88 ms** | 52.51x | 3.37x |
| Repo regex | 142.61 ms | 6.40 ms | **2.06 ms** | 69.39x | 3.12x |
| 20k tree all entries | 8.24 ms | 8.25 ms | **3.60 ms** | 2.29x | 2.29x |
| 20k tree `-S +50k` | 23.39 ms | 12.09 ms | **4.93 ms** | 4.74x | 2.45x |

**Binary size (Linux x64):** `vfind` **508 KiB** (portable: **476 KiB**) vs `fd 10.5.2` **3.59 MiB** vs GNU `find` **267 KiB**.

See [vfind/README.md](./vfind/README.md) for the full benchmark table, architecture notes, and supported CLI flags.

### `vloc`

11-run medians on warm cache (AMD Ryzen 5 7600X, Linux x64). Counts verified identical to `scc 4.1.0` across all 6 tested languages.

| Workload | `tokei 12.1.2` | `scc 4.1.0` | `vloc` | vs `tokei` | vs `scc` |
| :--- | ---: | ---: | ---: | ---: | ---: |
| 3k multi-lang (14 MiB) | 17.10 ms | 16.22 ms | **3.25 ms** | 5.26x | 4.99x |
| 3k JSON output | 27.50 ms | 17.71 ms | **3.55 ms** | 7.75x | 4.99x |
| 12k multi-lang (56 MiB) | 59.73 ms | 44.69 ms | **9.38 ms** | 6.37x | 4.76x |
| 64×500 KiB C files (32 MiB) | 16.99 ms | 20.22 ms | **3.85 ms** | 4.41x | 5.25x |

**Binary size (Linux x64):** `vloc` **406 KiB** (portable: **376 KiB**) vs `tokei 12.1.2` **5.9 MiB** vs `scc 4.1.0` **17.2 MiB**.

See [vloc/README.md](./vloc/README.md) for the full benchmark table, supported languages, and CLI flags.

### `vdu`

11-run medians on warm cache (AMD Ryzen 5 7600X, Linux x64). Exact byte-for-byte parity verified against GNU `du 9.12` on both allocated blocks and apparent size across 67,150 files (6.4 GiB).

| Workload | GNU `du 9.12` | `dua 3.2.0` | `dust 1.2.8` | `vdu` | vs `du` | vs `dua` | vs `dust` |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 67k repo (`-s` summary) | 135.29 ms | 82.31 ms | 41.95 ms | **20.77 ms** | 6.51x | 3.96x | 2.02x |
| 67k repo (`-t -d 3` tree) | 136.70 ms | 78.70 ms | 51.63 ms | **20.66 ms** | 6.62x | 3.81x | 2.50x |
| 67k repo (`-s -A` apparent) | 137.26 ms | 78.66 ms | 42.63 ms | **19.83 ms** | 6.92x | 3.97x | 2.15x |
| 30k tree (`-s` summary) | 32.94 ms | 26.59 ms | 11.44 ms | **5.49 ms** | 6.00x | 4.84x | 2.08x |

**Binary size (Linux x64):** `vdu` **318 KiB** (portable: **286 KiB**) vs `dust 1.2.8` **2.8 MiB** vs `dua 3.2.0` **5.2 MiB** vs GNU `du 9.12` **142 KiB**.

See [vdu/README.md](./vdu/README.md) for the full benchmark table, architecture notes, and supported CLI flags.

### `vjq`

11-run medians on warm cache (AMD Ryzen 5 7600X, Linux x64). Output verified byte-for-byte identical to `jq 1.8.2` and `jaq 3.2.0` across all 13 tested queries.

| Workload | `jq 1.8.2` | `jaq 3.2.0` | `vjq` | vs `jq` | vs `jaq` |
| :--- | ---: | ---: | ---: | ---: | ---: |
| 14.3M array: `.[] \| select(.status >= 500) \| .id` (`-r`) | 203.01 ms | 337.53 ms | **11.56 ms** | 17.56x | 29.19x |
| 15.0M OpenAPI: `.paths \| to_entries \| map(...)` | 131.50 ms | 69.20 ms | **14.06 ms** | 9.36x | 4.92x |
| 20.0M i18n JSON: pretty identity (`.`) | 220.51 ms | 71.79 ms | **11.84 ms** | 18.63x | 6.06x |
| 25.0M GitHub NDJSON: `group_by(.repo.name)` (`-s`) | 240.77 ms | 257.83 ms | **28.63 ms** | 8.41x | 9.01x |
| 25.0M GitHub NDJSON: `.repo.name` (`-r`) | 140.46 ms | 87.27 ms | **3.30 ms** | 42.61x | 26.48x |

**Binary size (Linux x64):** `vjq` **688 KiB** (portable: **672 KiB**) vs `jq 1.8.2` **1.1 MiB** (`jq` + `libjq` + `libonig`) vs `jaq 3.2.0` **4.3 MiB**.

See [vjq/README.md](./vjq/README.md) for the full 13-case benchmark table (including single-threaded NDJSON and pure compute), supported filter syntax/builtins, and CLI flags.

### `vwc`

11-run medians on warm cache (AMD Ryzen 5 7600X, Linux x64). Output verified byte-for-byte identical to GNU `wc 9.12` across all 9 tested workloads.

| Workload | GNU `wc 9.12` | `vwc` (1T) | `vwc` | 1T vs `wc` | vs `wc` |
| :--- | ---: | ---: | ---: | ---: | ---: |
| 126M ASCII (`-lwc`) | 187.13 ms | 15.73 ms | **5.70 ms** | 11.89x | 32.86x |
| 126M ASCII (`-L` max line) | 188.35 ms | 20.76 ms | **5.92 ms** | 9.07x | 31.80x |
| 161M UTF-8 (`-lwc`) | 382.79 ms | 36.15 ms | **8.45 ms** | 10.59x | 45.30x |
| 161M UTF-8 (`-m` chars) | 383.48 ms | 17.08 ms | **6.46 ms** | 22.45x | 59.38x |
| 2,213 files (`--files0-from`) | 35.42 ms | 13.12 ms | **4.58 ms** | 2.70x | 7.73x |

**Binary size (Linux x64):** `vwc` **253 KiB** (portable: **222 KiB**) vs GNU `wc 9.12` **86 KiB**.

See [vwc/README.md](./vwc/README.md) for the full 9-case benchmark table, SIMD architecture notes, and supported CLI flags.

## Notes

- **Binary sizes:** `valk --release` strips debug symbols out of the box without any extra flags or post-processing. Along with a small runtime and minimal dependencies, this is partially why the binaries are smaller than typical Rust or Go CLI releases (all compared binaries are their standard published/system release builds).
