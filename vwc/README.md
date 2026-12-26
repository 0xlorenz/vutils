# vwc

> **Experimental — not ready for production.**

A cross-platform, GNU `wc`-compatible SIMD line, word, character, byte, and max-line-length counter written in [Valk](https://valk-lang.dev).

## Features

- **Exact GNU `wc` compatibility**:
  - `-l` (`--lines`), `-w` (`--words`), `-m` (`--chars`), `-c` (`--bytes`), `-L` (`--max-line-length`), `--files0-from=FILE`, `--total=auto|always|only|never`, plus `-j`/`--threads`.
  - Default mode (`-lwc`), exact column alignment, tab-stop width 8 for `-L`, and Unicode whitespace word boundaries (`U+00A0`, `U+1680`, `U+2000..U+200A`, `U+2028`, `U+2029`, `U+202F`, `U+205F`, `U+3000`).
- **Specialized 64-lane SIMD kernels**:
  - **Bytes-only (`-c`)**: O(1) `fstat` fast path on regular files (zero reads).
  - **Lines (`-l`)**: 4×64B (256 bytes/iter) SIMD newline counter using native popcount.
  - **Chars (`-m`)**: 4×64B (256 bytes/iter) UTF-8 continuation-byte counter (`(b & 0xC0) == 0x80`).
  - **Lines + Words (`-lwc` / `-w`)**: branchless 2×64B (128 bytes/iter) SIMD bitmask transition counter (`(~ws) & ((ws << 1) | prev_ws)`), with bitmask-level Unicode whitespace patching so even dense multilingual UTF-8 stays vectorized.
  - **Max line length (`-L`)**: 64-lane SIMD printable-ASCII fast skip with `trailing_zeros()` jumping between `\n`, `\t`, and multibyte characters.
- **Automatic parallelism**:
  - Single large regular files (`>= 2 MiB`): `mmap` (`MADV_SEQUENTIAL` + `MADV_HUGEPAGE`) split across worker threads with exact associative chunk boundaries (no UTF-8 splits, exact `prev_ws` carryover, newline-aligned for `-L`).
  - Multiple files (`>= 4` files or `--files0-from`): dynamic work-stealing file pool preserving exact input order.
  - Streaming 128 KiB reads for stdin/pipes.

## Usage

```sh
vwc [OPTIONS] [FILES...]
```

### Common Flags

| Flag | Description |
| :--- | :--- |
| `-l`, `--lines` | Print newline counts |
| `-w`, `--words` | Print word counts |
| `-m`, `--chars` | Print UTF-8 character (codepoint) counts |
| `-c`, `--bytes` | Print byte counts |
| `-L`, `--max-line-length` | Print maximum display width of any line |
| `--files0-from=FILE` | Read NUL-terminated file paths from `FILE` (`-` for stdin) |
| `--total=WHEN` | Print total line: `auto` (default), `always`, `only`, `never` |
| `-j`, `--threads <N>` | Worker threads for large/multiple files (`0` = auto) |

## Benchmarks

11-run medians on warm cache (AMD Ryzen 5 7600X, Linux x64) on a 126 MiB ASCII file, a 161 MiB multilingual UTF-8 file (French, German, Japanese, Cyrillic, Emoji, NBSP), and 2,194 source files via `--files0-from`. Output verified **byte-for-byte identical** to GNU `wc 9.12` across all 9 workloads.

| Workload | GNU `wc 9.12` | `vwc` (1 thread) | `vwc` (auto) | 1T vs `wc` | Auto vs `wc` |
| :--- | ---: | ---: | ---: | ---: | ---: |
| 126M ASCII: default (`-lwc`) | 185.10 ms | 10.90 ms | **6.29 ms** | 16.98x | 29.45x |
| 126M ASCII: lines (`-l`) | 15.68 ms | 14.77 ms | **6.08 ms** | 1.06x | 2.58x |
| 126M ASCII: words (`-w`) | 183.97 ms | 11.87 ms | **6.40 ms** | 15.50x | 28.76x |
| 126M ASCII: chars (`-m`) | 183.02 ms | 14.00 ms | **6.36 ms** | 13.08x | 28.79x |
| 126M ASCII: bytes (`-c`) | 0.44 ms | 0.37 ms | **0.38 ms** | 1.18x | 1.15x |
| 126M ASCII: max-line (`-L`) | 183.78 ms | 16.40 ms | **6.90 ms** | 11.21x | 26.62x |
| 161M UTF-8: default (`-lwc`) | 375.26 ms | 34.78 ms | **9.81 ms** | 10.79x | 38.24x |
| 161M UTF-8: chars (`-m`) | 373.78 ms | 17.42 ms | **7.98 ms** | 21.46x | 46.83x |
| 2,194 files: `--files0-from` (`-lwc`) | 32.64 ms | 10.24 ms | **2.70 ms** | 3.19x | 12.08x |

**Binary size (Linux x64, stripped release):** `vwc` **236 KiB** (portable: **205 KiB**) vs GNU `wc 9.12` **87 KiB**.

## Building & Testing

```sh
# From repository root
valk make vwc
valk make vwc-portable
valk build ./vwc --test --run
```
