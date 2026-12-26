# vfind

> **Experimental — not ready for production.**  
> `vfind` is an experimental, cross-platform, `fd`-compatible CLI file finder written in [Valk](https://valk-lang.dev).

## Highlights

- **Zero-allocation parallel directory walk (`walk.valk`)**
  - Unified cross-platform `fs.Dir` (`each_entry_in` + `fstatat`) traversal with zero per-entry string copies or `stat()` calls when entry kind is known.
  - Lock-free `sync.WorkDeque[imut FindJob]` Chase-Lev work-stealing deques with shared immutable run context (`imut RunCtx`), adaptive thread scaling, and direct path formatting into per-worker output buffers.
- **Fast specialized pattern matching (`match.valk`)**
  - Smart-case by default (case-insensitive unless the pattern contains uppercase ASCII).
  - Specializes literal substrings, exact names, prefix/suffix globs (`*.valk`, `test_*`), and anchored literal regexes (`^foo`, `bar$`) without invoking the regex VM; falls back to lazily cloned per-worker `valk.regex.Regex` for full regexes.
  - Zero-allocation case-insensitive extension (`-e`) and exclude (`-E`) filters.
- **Tiered ignore engine (`ignore.valk`)**
  - Respects `.gitignore`, `.ignore`, `.fdignore`, `.git/info/exclude`, parent ignore files, and global gitignore, accelerated with 256-bit 3-hash Bloom filters and lazy relative-path construction.
- **Rich filtering, templates & command execution (`cli.valk`, `walk.valk`)**
  - Supports `-t` type filters (`f`, `d`, `l`, `x`, `e`, `s`, `p`, `c`, `b`), `-S` size filters (`+10k`, `-2Mi`), `--changed-within` / `--changed-before` duration & ISO date filters, `--format` placeholders (`{}`, `{/}`, `{//}`, `{.}`, `{/.}`), `-1`/`--max-results`, `-q`, `-x` parallel exec, and `-X` batched exec.

## Usage

```sh
vfind [OPTIONS] [pattern] [path]...
```

### Common Flags

| Category | Flags |
| :--- | :--- |
| **Matching** | `-s` (`--case-sensitive`), `-i` (`--ignore-case`), `-g` (`--glob`), `--regex`, `-F` (`--fixed-strings`), `--exact`, `--and PATTERN`, `-p` (`--full-path`) |
| **Filtering** | `-t TYPE` (`f`/`d`/`l`/`x`/`e`/`s`/`p`/`c`/`b`), `-e EXT` (`--extension`), `-E GLOB` (`--exclude`), `-S SIZE` (`--size`), `--changed-within`, `--changed-before`, `-d N` (`--max-depth`), `--min-depth`, `--exact-depth`, `--prune` |
| **Ignore & Walk** | `-H` (`--hidden`), `-I` (`--no-ignore`), `--no-ignore-vcs`, `--no-ignore-parent`, `--no-require-git`, `-u` (`--unrestricted`), `-L` (`--follow`), `--one-file-system`, `--ignore-file PATH`, `--ignore-contain NAME` |
| **Output & Exec** | `-a` (`--absolute-path`), `-0` (`--print0`), `-c auto\|always\|never`, `--strip-cwd-prefix`, `--format TPL`, `-1` / `--max-results N`, `-q` (`--quiet`), `-x CMD... ;`, `-X CMD... ;`, `--batch-size N`, `-j N` (`--threads`) |

## Build & Test

From the repository root:

```sh
# Native release build (--release --cpu native)
valk make vfind

# Portable release build (--release)
valk make vfind-portable

# Lint & unit tests
valk check ./vfind --test --deny-warnings
valk make test
```

## Full Benchmarks

11-run medians on warm page cache (AMD Ryzen 5 7600X 6C/12T, Linux x64, `vfind` built with `--release --cpu native` vs `fd 10.5.2` and GNU `find 4.11.0`). Repo benchmarks run on the `valk` compiler repository (`-E .git`, 2,765 entries); all 11 parity checks matched `fd 10.5.2` output exactly on both native and portable builds.

| Benchmark | GNU `find` | `fd 10.5.2` | `vfind` | vs `find` | vs `fd` |
| :--- | ---: | ---: | ---: | ---: | ---: |
| 1. repo all | 92.37 ms | 6.44 ms | **1.85 ms** | 49.96x | **3.48x** |
| 2. repo `-t f` | 92.65 ms | 6.21 ms | **1.78 ms** | 52.13x | **3.49x** |
| 3. repo `-e valk` | 98.60 ms | 6.33 ms | **1.88 ms** | 52.51x | **3.37x** |
| 4. repo literal `'build'` | 99.51 ms | 6.06 ms | **1.66 ms** | 59.93x | **3.65x** |
| 5. repo regex `^ir-.*\.valk$` | 142.61 ms | 6.40 ms | **2.06 ms** | 69.39x | **3.12x** |
| 6. repo `-S +50k` | 139.57 ms | 7.72 ms | **3.60 ms** | 38.82x | **2.15x** |
| 7. 20k tree all | 8.24 ms | 8.25 ms | **3.60 ms** | 2.29x | **2.29x** |
| 8. 20k tree `-e valk` | 9.80 ms | 8.25 ms | **3.94 ms** | 2.49x | **2.09x** |
| 9. 20k tree literal | 10.92 ms | 7.35 ms | **2.67 ms** | 4.09x | **2.75x** |
| 10. 20k tree `-S +50k` | 23.39 ms | 12.09 ms | **4.93 ms** | 4.74x | **2.45x** |

**Binary size (Linux x64):** `vfind` **508 KiB** (`vfind-portable`: **476 KiB**) vs `fd 10.5.2` **3.59 MiB** vs GNU `find` **267 KiB**.

## Project Layout

- `src/main.valk` — CLI entry point and exit-code handling
- `src/cli.valk` — `fd`-compatible option parser, size/date parsing, and help text
- `src/match.valk` — specialized literal/glob/regex matchers, extension/exclude filters, and template expansion
- `src/ignore.valk` — tiered `.gitignore`/`.ignore`/`.fdignore` matcher with Bloom filters
- `src/walk.valk` — parallel work-stealing `fs.Dir` directory walker and `-x`/`-X` command runner
- `src/vfind-tests.valk` — unit tests
