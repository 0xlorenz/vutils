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

11-run medians on warm cache (AMD Ryzen 5 7600X, Linux x64) on a 9.2 MiB single JSON file (50,000 nested objects) and a 10.1 MiB NDJSON stream (100,000 log lines). Output verified **byte-for-byte identical** to `jq 1.8.2` across all 8 queries.

| Workload | `jq 1.8.2` | `jaq 3.2.0` | `vjq` | vs `jq` | vs `jaq` |
| :--- | ---: | ---: | ---: | ---: | ---: |
| 9.2M JSON: `.events \| length` | 134.06 ms | 241.48 ms | **24.68 ms** | 5.43x | 9.78x |
| 9.2M JSON: `.events[] \| select(.score > 950) \| .email` (`-r`) | 157.22 ms | 237.01 ms | **26.83 ms** | 5.86x | 8.83x |
| 9.2M JSON: `map(select(...) \| {id, user, region})` (`-c`) | 163.38 ms | 278.07 ms | **27.64 ms** | 5.91x | 10.06x |
| 9.2M JSON: compact identity (`-c .`) | 238.56 ms | 302.38 ms | **37.07 ms** | 6.44x | 8.16x |
| 9.2M JSON: pretty identity (`.`) | 279.88 ms | 330.98 ms | **46.78 ms** | 5.98x | 7.08x |
| 10.1M NDJSON: `select(.status == 500) \| {ts, service, path}` (`-c`) | 128.15 ms | 188.72 ms | **6.22 ms** | 20.62x | 30.36x |
| 10.1M NDJSON: `.service` (`-r`) | 97.43 ms | 152.64 ms | **6.08 ms** | 16.03x | 25.11x |
| 10.1M NDJSON: compact identity (`-c .`) | 184.02 ms | 198.82 ms | **12.37 ms** | 14.87x | 16.07x |

**Binary size (Linux x64, stripped release):** `vjq` **515 KiB** (portable: **482 KiB**) vs `jq 1.8.2` **1.1 MiB** (`31 KiB` + `libjq` `423 KiB` + `libonig` `681 KiB`) vs `jaq 3.2.0` **4.3 MiB**.

## Building & Testing

```sh
# From repository root
valk make vjq
valk make vjq-portable
valk build ./vjq --test --run
```
