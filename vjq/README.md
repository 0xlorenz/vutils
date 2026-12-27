# vjq

> **Experimental — not ready for production.**

A cross-platform, SIMD JSON processor written in [Valk](https://valk-lang.dev), inspired by `jq` and `jaq`.

## Features

- **Flat 24-byte arena JSON representation**:
  - Contiguous node, child-index, and string pools — zero per-value heap allocations during parsing.
  - Singleton constant nodes for `null`, `false`, and `true`.
  - Zero-copy raw slices into the input buffer for escape-free strings and untouched numbers (exact JSON number preservation without `dtoa` round-trips).
  - Lazy open-addressed hash tables for large objects (`> 24` keys) while keeping reverse linear scan for small objects (`O(1)` lookup with zero parsing overhead on unqueried objects).
- **64-lane SIMD scanning, radix sorting & fast evaluation**:
  - 64-byte SIMD whitespace skipping (`simd_skip_ws`) and string scanning (`simd_find_str_special`) for `"`, `\`, and control bytes.
  - Full UTF-16 surrogate pair (`\uD800..\uDBFF\uDC00..\uDFFF`) decoding to UTF-8.
  - Fast exact IEEE-754 double parsing for common decimal floats without locale-aware `strtod` overhead.
  - Prefix-encoded LSD radix sort + stable merge sort for `sort`, `sort_by`, `group_by`, `unique`, `keys`, and `-S`.
  - Zero-allocation register fast paths (`eval_i64_fast` / `eval_bool_fast` / `eval_one_fast`) for arithmetic, `select(...)`, pipelines, string interpolation, and object construction.
- **Streaming direct-byte projection pushdown**:
  - Queries of the form `[.prefix]?[] | [select(...)]? | (.field | {k: .v, ...})` and `[.prefix] | length` stream directly over raw JSON bytes using a 64-lane SIMD value skipper and 1-cycle key-length pre-filter — avoiding full-file DOM construction and cutting peak RSS by ~7–10× while preserving exact `jq` semantics (duplicate keys keep the last value; escaped keys or non-object elements fall back cleanly to the full DOM evaluator).
  - General `.[] | <expr>` / `.prefix[] | <expr>` queries stream one element at a time on a reusable arena.
- **Parallel NDJSON processing**:
  - Automatically detects large newline-delimited JSON files (`>= 256 KiB`) and partitions them across worker threads on newline boundaries, emitting output in exact input order.
- **`jq`-compatible filter language & 40+ builtins**:
  - Navigation: `.`, `.foo`, `."foo"`, `.foo?`, `.[i]`, `.[a:b]`, `.[]`, `..`
  - Composition: `|`, `,`, `[...]`, `{k, a: expr, (expr): expr}`, `\(expr)` string interpolation, `$var`, `expr as $x | ...`
  - Operators & control flow: `+`, `-`, `*`, `/`, `%`, `==`, `!=`, `<`, `<=`, `>`, `>=`, `and`, `or`, `not`, `//`, `if ... then ... elif ... else ... end`, `try ... catch ...`, `=`, `|=`, `+=`, `-=`, `del(.field)`
  - Builtins: `length`, `keys`, `keys_unsorted`, `values`, `type`, `empty`, `select`, `map`, `map_values`, `has`, `contains`, `add`, `any`, `all`, `reverse`, `sort`, `sort_by`, `unique`, `unique_by`, `group_by`, `min`, `max`, `min_by`, `max_by`, `flatten`, `first`, `last`, `nth`, `limit`, `range`, `to_entries`, `from_entries`, `with_entries`, `tostring`, `tonumber`, `tojson`, `fromjson`, `ascii_downcase`, `ascii_upcase`, `startswith`, `endswith`, `ltrimstr`, `rtrimstr`, `split`, `join`, `test`, `floor`, `ceil`, `round`, `fabs`, `error`.

## Usage

```sh
vjq [OPTIONS] [FILTER] [FILES...]
```

### Common Flags

| Flag | Description |
| :--- | :--- |
| `-c`, `--compact-output` | Compact output instead of pretty-printed JSON |
| `-r`, `--raw-output` | Output raw strings without JSON quotes |
| `-j`, `--join-output` | Like `-r` without trailing newlines |
| `-s`, `--slurp` | Read entire input stream into a single array |
| `-n`, `--null-input` | Use `null` as single input value |
| `-R`, `--raw-input` | Read each input line as a JSON string |
| `-S`, `--sort-keys` | Sort object keys alphabetically on output |
| `-e`, `--exit-status` | Set exit code based on output (`1` for `false`/`null`, `4` for empty) |
| `-C`, `-M` | Force (`-C`) or disable (`-M`) ANSI color output |
| `--tab`, `--indent <N>` | Tab indentation or `N`-space indentation (default: `2`) |
| `-f`, `--from-file <FILE>` | Read filter expression from file |
| `--arg <NAME> <VAL>` | Bind `$NAME` to string `VAL` |
| `--argjson <NAME> <JSON>` | Bind `$NAME` to parsed JSON value |
| `--threads <N>` | Worker threads for large NDJSON files (`0` = auto) |

## Benchmarks

11-run medians on warm cache (AMD Ryzen 5 7600X, Linux x64) across real-world JSON datasets (15.0 MiB GitHub REST OpenAPI spec, 20.0 MiB VSCode localization bundle, 25.0 MiB GitHub Archive NDJSON), a 14.3 MiB top-level JSON array (145,000 objects), an 8.9 MiB log NDJSON stream (100,000 lines), and pure compute workloads (`-n`). Output verified **byte-for-byte identical** to `jq 1.8.2` and `jaq 3.2.0` across all 13 cases.

| Workload | `jq 1.8.2` | `jaq 3.2.0` | `vjq` | vs `jq` | vs `jaq` |
| :--- | ---: | ---: | ---: | ---: | ---: |
| 14.3M array: `.[] \| select(.status >= 500) \| .id` (`-r`) | 203.01 ms | 337.53 ms | **11.56 ms** | 17.56x | 29.19x |
| 15.0M OpenAPI: `.paths \| to_entries \| map(...)` | 131.50 ms | 69.20 ms | **14.06 ms** | 9.36x | 4.92x |
| 15.0M OpenAPI: compact identity (`-c .`) | 182.64 ms | 81.57 ms | **14.30 ms** | 12.77x | 5.70x |
| 15.0M OpenAPI: sorted keys (`-c -S .`) | 207.17 ms | 87.12 ms | **23.48 ms** | 8.82x | 3.71x |
| 20.0M i18n JSON: pretty identity (`.`) | 220.51 ms | 71.79 ms | **11.84 ms** | 18.63x | 6.06x |
| 25.0M GitHub NDJSON: `group_by(.repo.name)` (`-s`) | 240.77 ms | 257.83 ms | **28.63 ms** | 8.41x | 9.01x |
| 25.0M GitHub NDJSON: `.repo.name` (`-r`) | 140.46 ms | 87.27 ms | **3.30 ms** | 42.61x | 26.48x |
| 25.0M GitHub NDJSON (`--threads 1`): `.repo.name` (`-r`) | 140.46 ms | 87.27 ms | **12.15 ms** | 11.56x | 7.18x |
| 25.0M GitHub NDJSON: PushEvent commits (`-r`) | 143.91 ms | 94.89 ms | **3.53 ms** | 40.72x | 26.85x |
| 25.0M GitHub NDJSON (`--threads 1`): PushEvent commits (`-r`) | 143.91 ms | 94.89 ms | **12.38 ms** | 11.62x | 7.66x |
| 8.9M log NDJSON: `select(.status == 500) \| {ts, service, path}` (`-c`) | 101.41 ms | 154.47 ms | **2.65 ms** | 38.26x | 58.28x |
| Compute (`-n`): `sort` 50k ints | 25.99 ms | 13.35 ms | **3.55 ms** | 7.32x | 3.76x |
| Compute (`-n`): `group_by` 50k objects | 76.43 ms | 58.70 ms | **8.35 ms** | 9.15x | 7.03x |

**Peak RSS on 14.3 MiB array:** `vjq` **19.2 MiB** vs `jq 1.8.2` **128.9 MiB** vs `jaq 3.2.0` **175.4 MiB**.

**Binary size (Linux x64):** `vjq` **688 KiB** (portable: **672 KiB**) vs `jq 1.8.2` **1.1 MiB** (`30 KiB` + `libjq` `423 KiB` + `libonig` `681 KiB`) vs `jaq 3.2.0` **4.3 MiB**.

## Building & Testing

```sh
# From repository root
valk make vjq
valk make vjq-portable
valk build ./vjq --test --run
```
