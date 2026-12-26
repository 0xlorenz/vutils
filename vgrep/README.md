# vgrep

> **Experimental — not ready for production.**  
> `vgrep` is an experimental, cross-platform, `ripgrep`-compatible CLI text searcher written in [Valk](https://valk-lang.dev).

## Highlights

- **Wide SIMD search kernels (`simd.valk`, `engine.valk`)**
  - 256-byte/iter unrolled 64-lane (`u8x64`) rare-byte two-probe literal, ASCII case-insensitive, newline, NUL, and byte-range scans.
  - Carry-propagating bitmask line counting for 1-byte `-c` searches.
  - Common-prefix/suffix AVX-512 prefiltering and rarest-offset 3-byte Teddy (`vpshufb zmm` via `$target_avx512bw` with runtime `core.cpu_has(.avx512bw)` / `.avx2` dispatch) for multi-literal (`-e` / `a|b|c`) patterns.
  - Regex literal/byte-range prefiltering with fused neighbor-byte SIMD guards and lazy per-worker regex DFA cloning.
- **Lock-free parallel directory walk (`walk.valk`, `ignore.valk`)**
  - Direct Linux `getdents64` + descriptor-relative `openat` traversal with zero `stat()` calls when `d_type` is known.
  - Cache-line-padded Chase-Lev work-stealing deques with raw packed directory and file-batch jobs, shared immutable run context, and automatic splitting of large flat directories.
  - Tiered `.gitignore` / `.ignore` / `.rgignore` / global-ignore / `.git/info/exclude` matcher with 256-bit 3-hash Bloom filters and lazy relative-path construction.
  - Optional Linux `io_uring` batched direct-descriptor reads (`--uring`) for cold or high-latency storage.
- **Parallel huge-file search (`walk.valk`)**
  - Splits explicit regular files `>= 2 MiB` along newline boundaries across CPU cores using `mmap` (`MADV_SEQUENTIAL` + `MADV_HUGEPAGE`) or `pread` (`--no-mmap`), with single-pass parallel line collection for `-n`.
- **In-process compressed search (`zip.valk`)**
  - `-z` / `--search-zip` streams `.gz` and `.zst` files directly in-process via `valk.compress` with no subprocess spawning.
- **Structured output & replacements (`json.valk`, `engine.valk`)**
  - Supports `--json` (`ripgrep` JSON Lines format) and `-r` / `--replace`.

## Usage

```sh
vgrep [OPTIONS] PATTERN [PATH ...]
vgrep --files [PATH ...]
```

### Common Flags

| Category | Flags |
| :--- | :--- |
| **Pattern** | `-e PATTERN`, `-f FILE`, `-F` (`--fixed-strings`), `-i` (`--ignore-case`), `-s` (`--case-sensitive`), `-S` (`--smart-case`), `-w` (`--word-regexp`), `-x` (`--line-regexp`), `-v` (`--invert-match`), `--crlf` |
| **Output** | `-c` (`--count`), `--count-matches`, `--include-zero`, `-l` (`--files-with-matches`), `--files-without-match`, `--files`, `-o` (`--only-matching`), `-q` (`--quiet`), `-n` / `-N`, `--column`, `-b` (`--byte-offset`), `-H` / `-I`, `--heading` / `--no-heading`, `-0` (`--null`), `--vimgrep`, `--json`, `-r TEXT` (`--replace`), `-A N`, `-B N`, `-C N`, `-m N` (`--max-count`), `--color auto\|always\|never`, `--stats` |
| **Filtering & Walk** | `-.` (`--hidden`), `--no-ignore`, `--no-ignore-vcs`, `--no-ignore-parent`, `--no-ignore-dot`, `--no-ignore-exclude`, `--no-ignore-global`, `-u` / `-uu` / `-uuu`, `-L` (`--follow`), `--one-file-system`, `-a` (`--text`), `--binary`, `-d N` (`--max-depth`), `--max-filesize SIZE`, `-g GLOB` (`--glob`), `--iglob`, `-t TYPE` / `-T TYPE`, `--type-list`, `--ignore-file PATH`, `--sort path`, `--sortr path` |
| **Compression & I/O** | `-z` (`--search-zip`), `-j N` (`--threads`), `--mmap`, `--no-mmap`, `--uring`, `--no-messages` |

## Build & Test

From the repository root:

```sh
# Native release build (--release --cpu native)
valk make vgrep

# Portable release build (--release, runtime AVX2 / AVX-512BW dispatch)
valk make vgrep-portable

# Debug build
valk make vgrep-debug

# Lint & unit tests
valk check vgrep/src/main.valk --deny-warnings
valk make test
```

## Full Benchmarks

11-run medians on warm page cache (AMD Ryzen 5 7600X 6C/12T, Linux x64, `vgrep` built with `--release --cpu native` vs `ripgrep 16.0.0` and `bgrep 0.1.9`). Repo benchmarks run on the `valk` compiler repository (`-g '!.git'`, 2,484 files); all 20 tested modes matched `rg` output exactly.

| Benchmark | `rg 16.0.0` | `bgrep 0.1.9` | `vgrep` | vs `rg` | vs `bgrep` |
| :--- | ---: | ---: | ---: | ---: | ---: |
| 1. repo `--files` | 4.97 ms | 1.81 ms | **1.66 ms** | 2.99x | 1.09x |
| 2. repo literal | 7.34 ms | 5.00 ms | **3.37 ms** | 2.18x | 1.48x |
| 3. repo literal `-c` | 6.84 ms | 4.02 ms | **3.37 ms** | 2.03x | 1.19x |
| 4. repo literal `-i` | 7.25 ms | 3.81 ms | **3.48 ms** | 2.08x | 1.10x |
| 5. repo literal `-l` | 6.86 ms | 3.63 ms | **3.42 ms** | 2.01x | 1.06x |
| 6. repo lit miss | 7.10 ms | 3.66 ms | **3.50 ms** | 2.03x | 1.05x |
| 7. repo multi-pattern (`-e` ×4) | 6.73 ms | 4.22 ms | **3.57 ms** | 1.89x | 1.18x |
| 8. repo regex alt (4 words) | 7.14 ms | 4.01 ms | **3.51 ms** | 2.03x | 1.14x |
| 9. repo regex lit+quant | 7.15 ms | 4.00 ms | **3.39 ms** | 2.11x | 1.18x |
| 10. repo regex 1-byte/range | 7.69 ms | 4.32 ms | **3.70 ms** | 2.08x | 1.17x |
| 11. repo `-r` replace | 7.04 ms | 3.98 ms | **3.74 ms** | 1.88x | 1.07x |
| 12. repo `--json` | 7.06 ms | 4.08 ms | **3.52 ms** | 2.00x | 1.16x |
| 13. repo `-j 1` literal | 19.28 ms | 15.83 ms | **11.98 ms** | 1.61x | 1.32x |
| 14. 10k files rare literal | 8.46 ms | **5.00 ms** | 5.18 ms | 1.63x | 0.97x |
| 15. 10k files `-c` | 8.58 ms | 6.39 ms | **4.97 ms** | 1.73x | 1.28x |
| 16. 158M miss | 17.58 ms | 8.48 ms | **5.19 ms** | 3.39x | 1.64x |
| 17. 158M `-c` | 19.32 ms | 7.97 ms | **5.29 ms** | 3.65x | 1.51x |
| 18. 158M `-n` (1,900 hits) | 20.64 ms | 13.47 ms | **6.02 ms** | 3.43x | 2.24x |
| 19. 158M regex | 53.47 ms | 10.67 ms | **5.77 ms** | 9.26x | 1.85x |
| 20. 15M `.gz -z -c` | 5.39 ms | 7.24 ms | **2.54 ms** | 2.12x | 2.85x |
| 21. 15M `.zst -z -c` | 6.89 ms | 3.56 ms | **3.48 ms** | 1.98x | 1.02x |

**Binary size (Linux x64, stripped release):** `vgrep` **780 KiB** (`vgrep-portable`: **747 KiB**) vs `rg 16.0.0` **3.47 MiB** vs `bgrep 0.1.9` **4.25 MiB**.

## Project Layout

- `src/main.valk` — CLI entry point and exit-code handling
- `src/cli.valk` — argument parser, help text, and file-type table
- `src/simd.valk` — 64-lane SIMD, AVX2/AVX-512BW Teddy, and range-guard kernels
- `src/engine.valk` — literal, multi-literal, and regex search/emit engine
- `src/walk.valk` — parallel work-stealing directory walk and huge-file slicer
- `src/ignore.valk` — `.gitignore`/`.ignore`/`.rgignore` matcher with Bloom filters
- `src/zip.valk` — in-process `.gz` / `.zst` streaming decompression search
- `src/json.valk` — `ripgrep`-compatible JSON Lines serializer
- `src/uring.valk` — Linux `io_uring` batched small-file reader
- `src/sys.valk` — platform I/O and OS syscall wrappers
- `src/vgrep-tests.valk` — unit tests
