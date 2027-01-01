# `flexbuffers`

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/flexbuffers/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/flexbuffers/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/flexbuffers@v0.2.0`
> **Docs & Benchmarks:** [blood-libs.github.io/flexbuffers/](https://blood-libs.github.io/flexbuffers/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Data, Formats & Docs

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.057 ms | 0.061 ms | **Blood 1.06× faster** |
| WASM32 `Oz` gz | 11.8 KiB | 10.7 KiB | +10% |
| Native ELF / RSS | 160.2 KiB / 1856 KiB | 305.9 KiB / 2024 KiB | -48% ELF |
| LLVM Tests | 22/22 passed (1.18s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood (`v0.0.26`) implementation of **Google FlexBuffers** — the schema-less, zero-copy, random-access binary serialization format complementary to FlatBuffers.

- **100% Pure Blood:** `caps: []`, `0 unsafe`, `0 extern service`, zero OS/disk I/O, zero external dependencies (only `std`).
- **Targets:** Native LLVM, Blood BIR VM, and freestanding `wasm32-unknown-unknown`.
- **Zero-Copy & Zero-Allocation Reads:** `@derive(Copy)` `Reader`, `VectorReader`, and `MapReader` perform O(1) vector indexing and O(log N) binary-search map lookups directly over `[u8]` wire bytes, verified under `@budget(max_heap_allocs: 0)`.
- **Bit-for-Bit Wire Compatible:** Matches Google's `google/flatbuffers` FlexBuffers binary specification (minimum `BitWidth` compression, alignment, backward relative offsets, typed & fixed-length vectors, indirect scalars, and trailer layout).
- **Full Deduplication + JSON Bridge:** `Builder` deduplicates keys, strings, and map key vectors via HashDoS-safe `std.SecureMap`; `json.blood` converts directly between RFC 8259 JSON and FlexBuffers.

## Installation

Add `flexbuffers` to your `package.blood` via Git:

```sh
blood pkg add github:Blood-Libs/flexbuffers@v0.2.0
```

## Quick Start

### 1. Build a FlexBuffer and Query in O(log N) Without Deserializing

```blood
let b: flexbuffers.Builder = flexbuffers.Builder.new(flexbuffers.BuilderOptions.share_all())
b.map { mut m =>
    m.map_str("name", "Alice")?
    m.map_i64("id", 42i64)?
    m.map_f64_slice("coords", [1.0, 2.0, 3.0])?
    m.map_bool("active", true)?
}?
let wire: Vec<u8> = b.finish()?

// Zero-copy, zero-heap-allocation random access directly on `wire`:
let root: flexbuffers.MapReader = flexbuffers.get_root(wire.view_of())?.as_map()?
let id: i64 = root.idx("id")?.as_i64()?               // O(log N) binary search
let active: bool = root.idx("active")?.as_bool()?     // 0 heap allocations
let name_bytes: [u8] = root.idx("name")?.as_str_slice()?
let coords: flexbuffers.VectorReader = root.idx("coords")?.as_vector()?
let z: f64 = coords.idx(2u64)?.as_f64()?              // Fixed VectorFloat3, O(1)
```

### 2. RFC 8259 JSON <-> FlexBuffers Bridge

```blood
let wire: Vec<u8> = flexbuffers.json_to_flexbuffer("{\"b\":2,\"a\":[10,20,30]}")?
flexbuffers.validate_buffer(wire.view_of())?

// Direct O(log N) lookup on compiled JSON bytes:
let a1: i64 = flexbuffers.get_root(wire.view_of())?.as_map()?.idx("a")?.as_vector()?.idx(1u64)?.as_i64()?

// Stream directly back to compact RFC 8259 JSON (no intermediate DOM):
let json: str = flexbuffers.flexbuffer_to_json(wire.view_of())? // "{\"a\":[10,20,30],\"b\":2}"
```

### 3. Dynamic `FlexValue` AST

```blood
let root: flexbuffers.Reader = flexbuffers.get_root(wire.view_of())?
let ast: flexbuffers.FlexValue = flexbuffers.to_value(root)?
let reencoded: Vec<u8> = flexbuffers.from_value(ast)?
```

## Module Overview

| File | Responsibility |
|---|---|
| `error.blood` | `@derive(Copy, Eq, Show)` `FlexError` (zero heap allocations on error paths) + `.describe()`. |
| `types.blood` | `BitWidth`, all 28 official `FlexBufferType` codes (`0..=26`, `36`), `pack_type`/`unpack_type`, `ValidateOptions`, safe LE wire I/O. |
| `reader.blood` | `@derive(Copy)` `Reader`, `VectorReader`, `MapReader` (O(log N) binary search), `get_root`, and zero-alloc recursive `validate_buffer`. |
| `builder.blood` | `Builder`, `BuilderOptions` (`share_keys`, `share_strings`, `share_key_vectors` via `std.SecureMap`), typed/fixed vector promotion, indirect scalars, sorted maps. |
| `value.blood` | Owned `FlexValue` & `FlexEntry` AST (`to_value`, `from_value`, `Builder.push_value`). |
| `json.blood` | RFC 8259 JSON bridge (`json_to_flexbuffer`, `flexbuffer_to_json`, `reader_to_json`, `write_reader_json`, `value_to_json`). |

## Parity vs Upstream (`google/flatbuffers` `rust/flexbuffers`)

| Feature | Upstream `rust/flexbuffers` | Blood `flexbuffers` (`v0.1.0`) |
|---|---|---|
| `BitWidth` (`W8`/`W16`/`W32`/`W64`) + min-width packing | Yes | Yes |
| All 28 `FlexBufferType` tags (`0..=26` + `VectorBool = 36`) | Yes | Yes |
| Zero-copy `Reader`, `VectorReader`, `MapReader` | Yes | Yes (`@budget(max_heap_allocs: 0)` proved) |
| O(log N) binary-search `MapReader` lookup | Yes | Yes (with strict NUL & UTF-8 checks) |
| `IndirectInt` / `IndirectUInt` / `IndirectFloat` | Yes (unaligned write) | Yes (aligned per C++ spec) |
| Fixed-length typed vectors (`*2`/`*3`/`*4`) & typed vectors | Yes | Yes |
| Legacy `VectorStringDeprecated` (tag `15`) reader | Yes | Yes |
| `BuilderOptions`: `share_keys` | Yes (sorted `Vec`) | Yes (`std.SecureMap`, HashDoS-safe) |
| `BuilderOptions`: `share_strings` | Not implemented | Yes (`std.SecureMap`) |
| `BuilderOptions`: `share_key_vectors` | Not implemented | Yes (`std.SecureMap`) |
| Full recursive `validate_buffer` (`max_depth` + DAG guard) | Not provided | Yes (`max_depth = 64`, `max_nodes`, 0 allocs) |
| Dynamic AST (`FlexValue`) | Via Serde | Yes (native `FlexValue` / `FlexEntry`) |
| RFC 8259 JSON bridge (`json_to_flexbuffer` / `flexbuffer_to_json`) | Via `serde_json` | Yes (native via `std.json` + `std.json.Writer`) |
| `0 unsafe` across entire codebase | No (`align_to`, `from_raw_parts_mut`) | Yes (`0 unsafe`, `caps: []`) |
| Struct-level derive serialization (`Serde`) | Yes | Not in `v0.1.0` (use `Builder` or `std.json` bridge) |

## Known Limitations

- **No `@derive` codec macro in `v0.1.0`:** Unlike Rust's `serde::Serialize`/`Deserialize` derive integration, Blood structs should currently be encoded via `Builder` (or via `std.json.encode` + `json_to_flexbuffer`).
- **Map key NUL restriction:** By the FlexBuffers specification, map keys are NUL-terminated C-strings and cannot contain interior `0x00` bytes (`FlexError.KeyContainsNull`). `String` values *do* support interior `0x00` bytes via their explicit length prefix.
- **No 8-bit or 16-bit floats:** Matches Google's FlexBuffers specification (`W32` `f32` and `W64` `f64` only; `W8`/`W16` floats fail `FlexError.InvalidFloatWidth`).

## Verification

```sh
blood check
blood test --engine vm
blood lint
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.2.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `flexbuffers` 26.12.11 using identical fixtures, identical FNV-1a 64-bit output checksums (`12388302494672152919`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 81-flexbuffers Benchmark Workload (Google FlexBuffers Zero-Copy Random Access & Binary Search)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.057 ms/call | 0.061 ms/call | **Blood 1.06× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1856 KiB | 2024 KiB | -8% |
| **Native ELF binary** (stripped release) | 160.2 KiB | 305.9 KiB | -48% |
| **Release build time** (cold) | 1.3s | 5.4s | 4.2× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.082 ms/call | 0.112 ms/call | **Blood 1.35× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 35.0 KiB / **13.8 KiB** | 25.9 KiB / 10.8 KiB | +29% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 26.6 KiB / **11.8 KiB** | 23.6 KiB / 10.7 KiB | +10% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=22 executed=22 passed=22 failed=0 skipped=0 refused=0` (1.18s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.06× faster natively** (`0.057 ms` vs `0.061 ms`) and **Blood is 1.35× faster in WASM32** (+10% `Oz` gz), with `0 unsafe`, `caps: []`, -48% native ELF, and -8% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License & Credits

Licensed under the **Apache License, Version 2.0** ([LICENSE](LICENSE)).
See [NOTICE.md](NOTICE.md) for upstream attribution to Google LLC and `google/flatbuffers`.
