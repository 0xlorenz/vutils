# vfind

> **Experimental — not ready for production.**  
> `vfind` is an experimental, cross-platform, `fd`-compatible CLI file finder written in [Valk](https://valk-lang.dev).

## Highlights

- **Zero-copy in-place `getdents64` directory walk (`walk.valk`)**
  - Iterates directly over raw `getdents64` records in place with zero per-entry string copies or `stat()` calls when `d_type` is known.
  - Lock-free cache-line-padded Chase-Lev work-stealing deques with raw packed directory jobs, shared immutable run context, adaptive thread scaling, and direct path formatting into per-worker output buffers.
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

11-run medians on warm page cache (AMD Ryzen 5 7600X 6C/12T, Linux x64, `vfind` built with `--release --cpu native` vs `fd 10.5.2` and GNU `find 4.11.0`). Repo benchmarks run on the `valk` compiler repository (`-E .git`, 2,746 entries); all 12 parity checks matched `fd 10.5.2` output exactly.

| Benchmark | GNU `find` | `fd 10.5.2` | `vfind` | vs `find` | vs `fd` |
| :--- | ---: | ---: | ---: | ---: | ---: |
| 1. repo all | 103.09 ms | 6.03 ms | **1.69 ms** | 60.96x | **3.57x** |
| 2. repo `-t f` | 103.09 ms | 6.17 ms | **1.66 ms** | 61.96x | **3.71x** |
| 3. repo `-e valk` | 110.73 ms | 6.48 ms | **1.63 ms** | 67.91x | **3.97x** |
| 4. repo literal `'build'` | 113.51 ms | 6.40 ms | **2.21 ms** | 51.28x | **2.89x** |
| 5. repo regex `^ir-.*\.valk$` | 157.73 ms | 6.10 ms | **1.96 ms** | 80.59x | **3.11x** |
| 6. repo `-S +50k` | 157.53 ms | 7.57 ms | **3.28 ms** | 48.08x | **2.31x** |
| 7. 20k tree all | 7.60 ms | 7.44 ms | **2.50 ms** | 3.04x | **2.98x** |
| 8. 20k tree `-e valk` | 9.23 ms | 7.08 ms | **2.51 ms** | 3.67x | **2.82x** |
| 9. 20k tree literal | 10.13 ms | 6.85 ms | **2.09 ms** | 4.84x | **3.27x** |
| 10. 20k tree `-S +50k` | 22.49 ms | 11.33 ms | **4.72 ms** | 4.76x | **2.40x** |

**Binary size (Linux x64, stripped release):** `vfind` **503 KiB** vs `fd 10.5.2` **3.59 MiB** vs GNU `find` **267 KiB**.

## Project Layout

- `src/main.valk` — CLI entry point and exit-code handling
- `src/cli.valk` — `fd`-compatible option parser, size/date parsing, and help text
- `src/match.valk` — specialized literal/glob/regex matchers, extension/exclude filters, and template expansion
- `src/ignore.valk` — tiered `.gitignore`/`.ignore`/`.fdignore` matcher with Bloom filters
- `src/walk.valk` — zero-copy `getdents64` parallel work-stealing walker and `-x`/`-X` command runner
- `src/sys.valk` — platform I/O and OS syscall wrappers
- `src/vfind-tests.valk` — unit tests
