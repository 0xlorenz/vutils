# vloc

> **Experimental — not ready for production.**

A cross-platform, parallel lines-of-code counter written in [Valk](https://valk-lang.dev), inspired by `tokei` and `scc`.

## Features

- **60 built-in languages**: Valk, C, C Header, C++, C++ Header, Rust, Go, Zig, JavaScript, JSX, TypeScript, TSX, Python, Java, Kotlin, Swift, C#, PHP, Ruby, Shell, Fish, PowerShell, Lua, SQL, HTML, XML, SVG, CSS, SCSS, Vue, Svelte, JSON, JSONC, YAML, TOML, Markdown, Plain Text, Makefile, Dockerfile, CMake, Assembly, Haskell, Elixir, Erlang, Clojure, Dart, Scala, Perl, R, Nix, Protobuf, GraphQL, GLSL, WGSL, Solidity, INI, TeX, Diff, Objective-C, Batch.
- **Zero-allocation language detection** directly from directory-entry filenames before opening any file (non-source files are skipped with zero `openat` syscalls).
- **64-lane SIMD line classification**:
  - Branchless 64-byte bitmask fast paths for comment-free formats (JSON, Markdown, Plain Text, Diff), single-line comments (`#`, `;`, `%`), and trigger-free chunks of C-style source files.
  - Full string/character literal awareness (`"//"`, `"/* */"` never false-trigger comments), nested block comments (`/* /* ... */ */` for Rust/Kotlin/Swift/Scala), Rust lifetime handling (`'a`), Python triple-quoted docstrings, HTML `<!-- ... -->`, SQL `--`/`/* */`, Lua `--`/`--[[ ]]`, Haskell `--`/`{- -}`.
  - 512-byte/iteration SIMD binary NUL detection.
- **Lock-free work-stealing parallel traversal**:
  - Unified cross-platform `fs.Dir` traversal with root-directory pre-walk, round-robin work seeding, `sync.WorkDeque[imut LocJob]` work-stealing deques, `fs.mmap` for large files (`>= 64 KiB`), and automatic file-batch splitting for large directories.
  - Per-worker cache-local language total arrays merged once on completion (zero lock contention during counting).
  - Bloom-filtered `.gitignore`, `.ignore`, and `.vlocignore` support.
- **Multiple output formats**: aligned ANSI `table` (default), `compact`, `json`, and `csv`, plus per-file breakdowns (`-f`) and flexible sorting (`-s`).

## Usage

```sh
vloc [OPTIONS] [PATHS...]
```

### Common Flags

| Flag | Description |
| :--- | :--- |
| `-f`, `--files` | Print per-file breakdown under each language |
| `-s`, `--sort <COL>` | Sort by `code` (default), `lines`, `comments`, `blanks`, `files`, `bytes`, `name` |
| `-o`, `--output <FMT>` | Output format: `table` (default), `compact`, `json`, `csv` |
| `-t`, `--type <LANG>` | Filter to language(s) (repeatable or comma-separated, e.g. `-t valk,rs`) |
| `-e`, `--exclude <GLOB>` | Exclude files/directories matching glob (repeatable) |
| `-H`, `--hidden` | Include hidden files and directories |
| `-I`, `--no-ignore` | Do not respect `.gitignore`, `.ignore`, `.vlocignore` |
| `--no-ignore-vcs` | Do not respect `.gitignore` |
| `--no-ignore-parent` | Do not respect ignore files in parent directories |
| `-L`, `--follow` | Follow symbolic links |
| `-d`, `--max-depth <N>` | Maximum directory traversal depth |
| `-j`, `--threads <N>` | Worker thread count (`0` = auto) |
| `--color <WHEN>` | Color mode: `auto`, `always`, `never` (`--no-color`) |
| `--languages` | List all supported languages |

## Benchmarks

11-run medians on warm cache (AMD Ryzen 5 7600X, Linux x64). Line, code, comment, and blank counts verified identical to `scc 4.1.0` across all 6 synthetic languages (3,000 files / 536,000 lines and 64×500 KiB C files / 1,376,256 lines) and identical to `tokei 12.1.2` on C, Rust, TypeScript, Shell, and JSON (`tokei` excludes Python docstrings from comments by default).

| Workload | `tokei 12.1.2` | `scc 4.1.0` | `vloc` | vs `tokei` | vs `scc` |
| :--- | ---: | ---: | ---: | ---: | ---: |
| 3k multi-lang (14 MiB) | 17.10 ms | 16.22 ms | **3.25 ms** | 5.26x | 4.99x |
| 3k JSON output (`-o json`) | 27.50 ms | 17.71 ms | **3.55 ms** | 7.75x | 4.99x |
| 3k per-file (`-f`) | 18.71 ms | 25.20 ms | **5.57 ms** | 3.36x | 4.53x |
| 12k multi-lang (56 MiB) | 59.73 ms | 44.69 ms | **9.38 ms** | 6.37x | 4.76x |
| 12k per-file (`-f`) | 64.35 ms | 72.61 ms | **18.21 ms** | 3.53x | 3.99x |
| 64×500 KiB C files (32 MiB) | 16.99 ms | 20.22 ms | **3.85 ms** | 4.41x | 5.25x |
| `valk` repo (2,429 files*) | 25.02 ms | 14.35 ms | **5.22 ms** | 4.80x | 2.75x |

*\*On the `valk` repo, `vloc` reads and parses all 2,223 `.valk` source files (362,511 total lines), whereas `tokei` and `scc` do not recognize `.valk` and skip them.*

**Binary size (Linux x64):** `vloc` **406 KiB** (portable: **376 KiB**) vs `tokei 12.1.2` **5.9 MiB** vs `scc 4.1.0` **17.2 MiB**.

## Building & Testing

```sh
# From repository root
valk make vloc
valk make vloc-portable
valk build ./vloc --test --run
```
