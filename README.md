# vutils

> **Experimental — not ready for production.**  
> This repository is an experimental playground for building high-performance CLI utilities in [Valk](https://valk-lang.dev). Interfaces, flags, and implementations are actively evolving and may break without notice.

## Utilities

| Utility | Description | Details |
| :--- | :--- | :--- |
| [`vgrep`](./vgrep) | Cross-platform, `ripgrep`-compatible SIMD text searcher | [vgrep/README.md](./vgrep/README.md) |
| [`vfind`](./vfind) | Cross-platform, `fd`-compatible parallel file finder | [vfind/README.md](./vfind/README.md) |

## Requirements

- [Valk](https://valk-lang.dev) (`nightly` / `0.12.2+`, required for 64-lane `$mask_bits`, `$target_avx512bw`, and `ZstdStreamDecoder` improvements)

## Building & Testing

```sh
# Build native release binaries (uses --cpu native)
valk make vgrep
valk make vfind

# Build portable release binaries
valk make vgrep-portable
valk make vfind-portable

# Run unit tests
valk make test
```

## Benchmarks

### `vgrep`

11-run medians on warm cache (AMD Ryzen 5 7600X, Linux x64, searching the `valk` compiler repo — 2,484 files — plus synthetic 158 MiB / 15 MiB test files). Output verified to match `rg 16.0.0` exactly across all tested modes.

| Workload | `rg 16.0.0` | `bgrep 0.1.9` | `vgrep` | vs `rg` | vs `bgrep` |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Repo `--files` | 4.97 ms | 1.81 ms | **1.66 ms** | 2.99x | 1.09x |
| Repo literal | 7.34 ms | 5.00 ms | **3.37 ms** | 2.18x | 1.48x |
| Repo multi-pattern (`-e` ×4) | 6.73 ms | 4.22 ms | **3.57 ms** | 1.89x | 1.18x |
| Repo regex | 7.15 ms | 4.00 ms | **3.39 ms** | 2.11x | 1.18x |
| 158 MiB file (`-n`, 1,900 hits) | 20.64 ms | 13.47 ms | **6.02 ms** | 3.43x | 2.24x |
| 15 MiB `.gz` (`-z -c`) | 5.39 ms | 7.24 ms | **2.54 ms** | 2.12x | 2.85x |
| 15 MiB `.zst` (`-z -c`) | 6.89 ms | 3.56 ms | **3.48 ms** | 1.98x | 1.02x |

**Binary size (Linux x64, stripped release):** `vgrep` **780 KiB** (portable: **747 KiB**) vs `rg 16.0.0` **3.47 MiB** vs `bgrep 0.1.9` **4.25 MiB**.

See [vgrep/README.md](./vgrep/README.md) for the full 21-case benchmark suite, architecture notes, and supported CLI flags.

### `vfind`

11-run medians on warm cache (AMD Ryzen 5 7600X, Linux x64). Output verified to match `fd 10.5.2` exactly across 12 tested modes.

| Workload | GNU `find` | `fd 10.5.2` | `vfind` | vs `find` | vs `fd` |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Repo all entries | 103.09 ms | 6.03 ms | **1.69 ms** | 60.96x | 3.57x |
| Repo `-e valk` | 110.73 ms | 6.48 ms | **1.63 ms** | 67.91x | 3.97x |
| Repo regex | 157.73 ms | 6.10 ms | **1.96 ms** | 80.59x | 3.11x |
| 20k tree all entries | 7.60 ms | 7.44 ms | **2.50 ms** | 3.04x | 2.98x |
| 20k tree `-S +50k` | 22.49 ms | 11.33 ms | **4.72 ms** | 4.76x | 2.40x |

**Binary size (Linux x64, stripped release):** `vfind` **503 KiB** vs `fd 10.5.2` **3.59 MiB** vs GNU `find` **267 KiB**.

See [vfind/README.md](./vfind/README.md) for the full benchmark table, architecture notes, and supported CLI flags.
