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
  - Unified cross-platform `fs.Dir` traversal with root-directory pre-walk, round-robin work seeding, and `sync.WorkDeque[imut DuJob]` work-stealing deques.
  - Zero-allocation inline `fstatat` for normal directories with automatic file-batch sharding for huge flat directories (`> 128` files).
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

11-run medians on warm cache (AMD Ryzen 5 7600X, Linux x64). Exact byte-for-byte parity verified against GNU `du 9.12` on both allocated disk blocks (`-B 1`) and apparent size (`-b`) across `/home/ctx/www/valk` (67,150 files, 6.4 GiB).

| Workload | GNU `du 9.12` | `dua 3.2.0` | `dust 1.2.8` | `vdu` | vs `du` | vs `dua` | vs `dust` |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `valk` repo (`-s`, 67k files) | 135.29 ms | 82.31 ms | 41.95 ms | **20.77 ms** | 6.51x | 3.96x | 2.02x |
| `valk` repo (`-d 1` top-level) | 139.75 ms | 82.42 ms | 43.16 ms | **19.98 ms** | 7.00x | 4.13x | 2.16x |
| `valk` repo (`-t -d 3` tree) | 136.70 ms | 78.70 ms | 51.63 ms | **20.66 ms** | 6.62x | 3.81x | 2.50x |
| `valk` repo (`-s -A` apparent) | 137.26 ms | 78.66 ms | 42.63 ms | **19.83 ms** | 6.92x | 3.97x | 2.15x |
| 30k tree (`-s` summary) | 32.94 ms | 26.59 ms | 11.44 ms | **5.49 ms** | 6.00x | 4.84x | 2.08x |
| 30k tree (`-t -d 3` tree) | 34.10 ms | 25.54 ms | 15.68 ms | **6.38 ms** | 5.34x | 4.00x | 2.46x |
| 30k tree (`-s -A` apparent) | 32.99 ms | 26.26 ms | 11.69 ms | **6.61 ms** | 4.99x | 3.97x | 1.77x |

**Binary size (Linux x64):** `vdu` **318 KiB** (portable: **286 KiB**) vs `dust 1.2.8` **2.8 MiB** vs `dua 3.2.0` **5.2 MiB** vs GNU `du 9.12` **142 KiB**.

## Building & Testing

```sh
# From repository root
valk make vdu
valk make vdu-portable
valk build ./vdu --test --run
```
