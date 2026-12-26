# vjq

> **Experimental — not ready for production.**

A cross-platform, SIMD JSON processor written in [Valk](https://valk-lang.dev), inspired by `jq` and `jaq`.

## Features

- **Flat 24-byte arena JSON representation**:
  - Contiguous node, child-index, and string pools — zero per-value heap allocations during parsing.
  - Singleton constant nodes for `null`, `false`, and `true`.
  - Zero-copy raw slices into the input buffer for escape-free strings and untouched numbers (exact JSON number preservation without `dtoa` round-trips).
- **64-lane SIMD scanning & fast serialization**:
  - 64-byte SIMD whitespace skipping (`simd_skip_ws`) and string scanning (`simd_find_str_special`) for `"`, `\`, and control bytes.
  - Full UTF-16 surrogate pair (`\uD800..\uDBFF\uDC00..\uDFFF`) decoding to UTF-8.
  - Fast exact IEEE-754 double parsing for common decimal floats without locale-aware `strtod` overhead.
  - Zero-allocation register fast paths (`eval_bool_fast` / `eval_one_fast`) for `select(...)`, pipelines, and object projections.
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

11-run medians on warm cache (AMD Ryzen 5 7600X, Linux x64) across a 14.9 MiB top-level JSON array (145,000 objects), a 9.2 MiB nested JSON file (50,000 objects), and a 10.1 MiB NDJSON stream (100,000 log lines). Output verified **byte-for-byte identical** to `jq 1.8.2` across all 9 workloads.

| Workload | `jq 1.8.2` | `jaq 3.2.0` | `vjq` | vs `jq` | vs `jaq` |
| :--- | ---: | ---: | ---: | ---: | ---: |
| 14.9M array: `.[] \| select(.status >= 500) \| .id` (`-r`) | 218.27 ms | 437.14 ms | **17.82 ms** | 12.25x | 24.53x |
| 9.2M JSON: `.events \| length` | 135.64 ms | 199.43 ms | **16.12 ms** | 8.42x | 12.37x |
| 9.2M JSON: `.events[] \| select(.score > 950) \| .email` (`-r`) | 156.21 ms | 253.78 ms | **12.12 ms** | 12.89x | 20.95x |
| 9.2M JSON: `map(select(...) \| {id, user, region})` (`-c`) | 162.94 ms | 276.12 ms | **31.53 ms** | 5.17x | 8.76x |
| 9.2M JSON: compact identity (`-c .`) | 242.24 ms | 306.79 ms | **34.99 ms** | 6.92x | 8.77x |
| 10.1M NDJSON: `select(.status == 500) \| {ts, service, path}` (`-c`) | 121.33 ms | 186.14 ms | **4.41 ms** | 27.50x | 42.19x |
| 10.1M NDJSON: `.service` (`-r`) | 98.30 ms | 153.06 ms | **3.49 ms** | 28.15x | 43.84x |
| 10.1M NDJSON (`--threads 1`): `select(.status == 500) \| {...}` (`-c`) | 122.65 ms | 191.09 ms | **11.45 ms** | 10.71x | 16.69x |
| 10.1M NDJSON (`--threads 1`): `.service` (`-r`) | 99.41 ms | 158.00 ms | **9.70 ms** | 10.25x | 16.29x |

**Peak RSS on 14.9 MiB array:** `vjq` **19.3 MiB** vs `jq 1.8.2` **134.0 MiB** vs `jaq 3.2.0` **198.3 MiB**.

**Binary size (Linux x64):** `vjq` **644 KiB** (portable: **622 KiB**) vs `jq 1.8.2` **1.1 MiB** (`30 KiB` + `libjq` `423 KiB` + `libonig` `681 KiB`) vs `jaq 3.2.0` **4.2 MiB**.

## Building & Testing

```sh
# From repository root
valk make vjq
valk make vjq-portable
valk build ./vjq --test --run
```
