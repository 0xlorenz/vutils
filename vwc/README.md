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

11-run medians on warm cache (AMD Ryzen 5 7600X, Linux x64) on a 126 MiB ASCII file, a 161 MiB multilingual UTF-8 file (French, German, Japanese, Cyrillic, Emoji, NBSP), and 2,213 source files via `--files0-from`. Output verified **byte-for-byte identical** to GNU `wc 9.12` across all 9 workloads.

| Workload | GNU `wc 9.12` | `vwc` (1 thread) | `vwc` (auto) | 1T vs `wc` | Auto vs `wc` |
| :--- | ---: | ---: | ---: | ---: | ---: |
| 126M ASCII: default (`-lwc`) | 187.13 ms | 15.73 ms | **5.70 ms** | 11.89x | 32.86x |
| 126M ASCII: lines (`-l`) | 18.04 ms | 15.14 ms | **5.81 ms** | 1.19x | 3.11x |
| 126M ASCII: words (`-w`) | 186.60 ms | 15.65 ms | **5.54 ms** | 11.92x | 33.71x |
| 126M ASCII: chars (`-m`) | 190.15 ms | 15.13 ms | **5.49 ms** | 12.57x | 34.64x |
| 126M ASCII: bytes (`-c`) | 0.56 ms | 0.48 ms | **0.46 ms** | 1.16x | 1.21x |
| 126M ASCII: max-line (`-L`) | 188.35 ms | 20.76 ms | **5.92 ms** | 9.07x | 31.80x |
| 161M UTF-8: default (`-lwc`) | 382.79 ms | 36.15 ms | **8.45 ms** | 10.59x | 45.30x |
| 161M UTF-8: chars (`-m`) | 383.48 ms | 17.08 ms | **6.46 ms** | 22.45x | 59.38x |
| 2,213 files: `--files0-from` (`-lwc`) | 35.42 ms | 13.12 ms | **4.58 ms** | 2.70x | 7.73x |

**Binary size (Linux x64):** `vwc` **253 KiB** (portable: **222 KiB**) vs GNU `wc 9.12` **86 KiB**.

## Building & Testing

```sh
# From repository root
valk make vwc
valk make vwc-portable
valk build ./vwc --test --run
```
