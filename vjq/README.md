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
| 14.9M array: `.[] \| select(.status >= 500) \| .id` (`-r`) | 216.11 ms | 425.15 ms | **16.92 ms** | 12.77x | 25.13x |
| 9.2M JSON: `.events \| length` | 129.29 ms | 213.68 ms | **15.56 ms** | 8.31x | 13.73x |
| 9.2M JSON: `.events[] \| select(.score > 950) \| .email` (`-r`) | 150.78 ms | 240.52 ms | **12.05 ms** | 12.51x | 19.96x |
| 9.2M JSON: `map(select(...) \| {id, user, region})` (`-c`) | 155.29 ms | 257.62 ms | **28.96 ms** | 5.36x | 8.89x |
| 9.2M JSON: compact identity (`-c .`) | 237.45 ms | 331.78 ms | **40.79 ms** | 5.82x | 8.13x |
| 10.1M NDJSON: `select(.status == 500) \| {ts, service, path}` (`-c`) | 122.11 ms | 193.16 ms | **3.95 ms** | 30.89x | 48.87x |
| 10.1M NDJSON: `.service` (`-r`) | 98.11 ms | 158.68 ms | **4.00 ms** | 24.50x | 39.62x |
| 10.1M NDJSON (`--threads 1`): `select(.status == 500) \| {...}` (`-c`) | 124.67 ms | 192.83 ms | **10.68 ms** | 11.67x | 18.05x |
| 10.1M NDJSON (`--threads 1`): `.service` (`-r`) | 98.46 ms | 159.43 ms | **10.01 ms** | 9.84x | 15.93x |

**Peak RSS on 14.9 MiB array:** `vjq` **19.4 MiB** vs `jq 1.8.2` **133.8 MiB** vs `jaq 3.2.0` **195.2 MiB**.

**Binary size (Linux x64, stripped release):** `vjq` **558 KiB** (portable: **533 KiB**) vs `jq 1.8.2` **1.1 MiB** (`31 KiB` + `libjq` `423 KiB` + `libonig` `681 KiB`) vs `jaq 3.2.0` **4.3 MiB**.

## Building & Testing

```sh
# From repository root
valk make vjq
valk make vjq-portable
valk build ./vjq --test --run
```
