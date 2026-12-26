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
  - Unified cross-platform `fs.Dir` (`each_entry_in` + descriptor-relative `openat`/`fstatat`) traversal with zero `stat()` calls when entry kind is known.
  - Lock-free `sync.WorkDeque[imut GrepJob]` Chase-Lev work-stealing deques with shared immutable run context (`imut RunCtx`), `imut fs.MappedFile`, and automatic file-batch splitting for large flat directories.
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

11-run medians on warm page cache (AMD Ryzen 5 7600X 6C/12T, Linux x64, `vgrep` built with `--release --cpu native` vs `ripgrep 16.0.0` and `bgrep 0.1.9`). Repo benchmarks run on the `valk` compiler repository (`-g '!.git'`, 2,503 files); all 20 tested modes matched `rg` output exactly on both native and portable builds.

| Benchmark | `rg 16.0.0` | `bgrep 0.1.9` | `vgrep` | vs `rg` | vs `bgrep` |
| :--- | ---: | ---: | ---: | ---: | ---: |
| 1. repo `--files` | 5.32 ms | 2.24 ms | **2.04 ms** | 2.61x | 1.10x |
| 2. repo literal | 7.77 ms | 5.30 ms | **4.46 ms** | 1.74x | 1.19x |
| 3. repo literal `-c` | 7.67 ms | 5.46 ms | **4.69 ms** | 1.64x | 1.17x |
| 4. repo literal `-i` | 7.57 ms | 5.54 ms | **4.91 ms** | 1.54x | 1.13x |
| 5. repo literal `-l` | 8.46 ms | 5.71 ms | **5.07 ms** | 1.67x | 1.13x |
| 6. repo lit miss | 8.20 ms | 5.67 ms | **4.78 ms** | 1.72x | 1.19x |
| 7. repo multi-pattern (`-e` ×4) | 7.82 ms | 6.62 ms | **5.12 ms** | 1.53x | 1.29x |
| 8. repo regex alt (4 words) | 8.27 ms | 5.86 ms | **5.04 ms** | 1.64x | 1.16x |
| 9. repo regex lit+quant | 8.37 ms | 5.85 ms | **5.04 ms** | 1.66x | 1.16x |
| 10. repo regex 1-byte/range | 8.46 ms | 5.13 ms | **4.59 ms** | 1.84x | 1.12x |
| 11. repo `-r` replace | 7.82 ms | 4.90 ms | **4.68 ms** | 1.67x | 1.05x |
| 12. repo `--json` | 8.01 ms | 5.11 ms | **4.40 ms** | 1.82x | 1.16x |
| 13. repo `-j 1` literal | 20.90 ms | 17.82 ms | **13.50 ms** | 1.55x | 1.32x |
| 14. 10k files rare literal | 11.00 ms | **6.99 ms** | 7.13 ms | 1.54x | 0.98x |
| 15. 10k files `-c` | 9.69 ms | 8.04 ms | **6.72 ms** | 1.44x | 1.20x |
| 16. 158M miss | 22.18 ms | 12.14 ms | **7.31 ms** | 3.04x | 1.66x |
| 17. 158M `-c` | 22.65 ms | 10.01 ms | **6.69 ms** | 3.39x | 1.50x |
| 18. 158M `-n` (1,900 hits) | 23.93 ms | 15.20 ms | **6.90 ms** | 3.47x | 2.20x |
| 19. 158M regex | 55.55 ms | 11.95 ms | **6.67 ms** | 8.33x | 1.79x |
| 20. 15M `.gz -z -c` | 6.00 ms | 7.45 ms | **2.78 ms** | 2.16x | 2.68x |
| 21. 15M `.zst -z -c` | 8.00 ms | 3.86 ms | **3.77 ms** | 2.12x | 1.02x |

**Binary size (Linux x64):** `vgrep` **785 KiB** (`vgrep-portable`: **755 KiB**) vs `rg 16.0.0` **3.47 MiB** vs `bgrep 0.1.9` **4.25 MiB**.

## Project Layout

- `src/main.valk` — CLI entry point and exit-code handling
- `src/cli.valk` — argument parser, help text, and file-type table
- `src/simd.valk` — 64-lane SIMD, AVX2/AVX-512BW Teddy, and range-guard kernels
- `src/engine.valk` — literal, multi-literal, and regex search/emit engine
- `src/walk.valk` — parallel work-stealing `fs.Dir` directory walk and huge-file slicer
- `src/ignore.valk` — `.gitignore`/`.ignore`/`.rgignore` matcher with Bloom filters
- `src/zip.valk` — in-process `.gz` / `.zst` streaming decompression search
- `src/json.valk` — `ripgrep`-compatible JSON Lines serializer
- `src/uring.valk` — optional Linux `io_uring` batched small-file reader
- `src/vgrep-tests.valk` — unit tests
