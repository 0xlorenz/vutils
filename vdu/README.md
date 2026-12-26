# vdu

> **Experimental — not ready for production.**

A cross-platform, parallel disk usage analyzer written in [Valk](https://valk-lang.dev), inspired by `dua`, `dust`, and GNU `du`.

## Features

- **Exact GNU `du` accounting**:
  - Default mode counts allocated 512-byte disk blocks (`st_blocks * 512`), matching GNU `du`, `dua`, and `dust`.
  - `-A` / `--apparent-size` and `-b` / `--bytes` count exact file byte lengths (`st_size`, excluding directory metadata sizes to match GNU `du 9.2+`).
  - Automatic hardlink deduplication by `(st_dev, st_ino)` whenever `st_nlink > 1` (disable with `-l` / `--count-links`).
  - Optional mount-boundary guard (`-x` / `--one-file-system`) and cycle-safe symlink following (`-L` / `--dereference`).
- **Lock-free parallel traversal & zero-contention aggregation**:
  - Root-directory pre-walk with round-robin work seeding and Chase-Lev lock-free work-stealing deques.
  - Zero-allocation inline `fstatat` for normal directories with automatic `RawStatBatchJob` sharding for huge flat directories (`> 128` files).
  - Flat per-worker bucket accumulators for displayed depths (`<= --max-depth`) with single-pass post-walk tree rollup (zero shared tree locks during traversal).
  - Hardlink deduplication hash set is only locked when `st_nlink > 1` (zero lock contention on normal files).
- **Rich output modes**:
  - `table` (default): `dua`-inspired sorted breakdown with proportional bars, percentages, and totals.
  - `tree` (`-t` / `--tree`): `dust`-style hierarchical tree with proportional bars and percentages.
  - `plain` (`-o plain`): GNU `du`-compatible `<size>\t<path>` output.
  - `json` and `csv` for scripting and automation.

## Usage

```sh
vdu [OPTIONS] [PATHS...]
```

### Common Flags

| Flag | Description |
| :--- | :--- |
| `-s`, `--summarize` | Display only a total for each argument |
| `-d`, `--max-depth <N>` | Show directory totals down to depth `N` (default: `1`, or `3` with `-t`) |
| `-t`, `--tree` | Render a visual directory tree with bars and percentages |
| `-a`, `--all` | Include individual files at all shown depths |
| `-n`, `--limit <N>` | Show at most `N` largest entries |
| `-r`, `--reverse` | Reverse sort order (smallest first) |
| `--sort <COL>` | Sort by `size` (default), `name`, or `files` |
| `--files` | Show file/item count column |
| `-o`, `--output <FMT>` | Output format: `table` (default), `tree`, `plain`, `json`, `csv` |
| `-A`, `--apparent-size` | Print apparent sizes rather than allocated disk usage |
| `-b`, `--bytes` | Equivalent to `--apparent-size` with exact byte output |
| `-k`, `-m`, `-B <UNIT>` | Display in KiB, MiB, or explicit block size (`1`, `K`, `M`, `G`) |
| `-H`, `--si` | Use powers of 1000 (`KB`/`MB`/`GB`) instead of 1024 |
| `--min-size <SIZE>` | Hide entries smaller than `SIZE` (e.g. `1M`, `500K`) |
| `-x`, `--one-file-system` | Skip directories on different filesystems |
| `-L`, `--dereference` | Follow symbolic links (with directory cycle detection) |
| `-l`, `--count-links` | Count hardlinked files multiple times |
| `-X`, `--exclude <GLOB>` | Exclude entries matching glob (repeatable) |
| `-j`, `--threads <N>` | Worker thread count (`0` = auto) |
| `--color <WHEN>` | Color mode: `auto`, `always`, `never` (`--no-color`) |

## Benchmarks

11-run medians on warm cache (AMD Ryzen 5 7600X, Linux x64). Exact byte-for-byte parity verified against GNU `du 9.12` on both allocated disk blocks (`-B 1`) and apparent size (`-b`) across `/home/ctx/www/valk` (75,653 files, 8.7 GiB).

| Workload | GNU `du 9.12` | `dua 3.2.0` | `dust 1.2.8` | `vdu` | vs `du` | vs `dua` | vs `dust` |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `valk` repo (`-s`, 75k files) | 147.62 ms | 85.57 ms | 42.86 ms | **19.51 ms** | 7.57x | 4.39x | 2.20x |
| `valk` repo (`-d 1` top-level) | 148.37 ms | 85.21 ms | 45.47 ms | **18.98 ms** | 7.82x | 4.49x | 2.40x |
| `valk` repo (`-t -d 3` tree) | 148.88 ms | 84.40 ms | 51.15 ms | **20.05 ms** | 7.43x | 4.21x | 2.55x |
| `valk` repo (`-s -A` apparent) | 149.01 ms | 85.39 ms | 42.67 ms | **17.70 ms** | 8.42x | 4.82x | 2.41x |
| 30k tree (`-s` summary) | 31.84 ms | 24.25 ms | 10.22 ms | **5.28 ms** | 6.03x | 4.59x | 1.94x |
| 30k tree (`-t -d 3` tree) | 32.28 ms | 24.57 ms | 12.90 ms | **5.65 ms** | 5.71x | 4.34x | 2.28x |
| 30k tree (`-s -A` apparent) | 32.19 ms | 24.44 ms | 10.30 ms | **5.15 ms** | 6.25x | 4.74x | 2.00x |

**Binary size (Linux x64, stripped release):** `vdu` **307 KiB** (portable: **262 KiB**) vs `dust 1.2.8` **2.8 MiB** vs `dua 3.2.0` **5.3 MiB** vs GNU `du 9.12` **143 KiB**.

## Building & Testing

```sh
# From repository root
valk make vdu
valk make vdu-portable
valk build ./vdu --test --run
```
