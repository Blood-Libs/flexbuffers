# Changelog

All notable changes to `flexbuffers` are documented in this file.

## [0.1.0] - 2026-12-30

### Added
- **Core Wire Format & Error Model (`types.blood`, `error.blood`):**
  - `BitWidth` (`W8`/`W16`/`W32`/`W64`) with automatic minimum-width sizing for `u64`, `i64`, `f64`, and `f32`.
  - All 28 official `FlexBufferType` tags (`0..=26` plus `VectorBool = 36`), including `Null`, `Int`, `UInt`, `Float`, `Key`, `String`, `IndirectInt`/`UInt`/`Float`, `Map`, `Vector`, `VectorInt`/`UInt`/`Float`/`Key`/`VectorStringDeprecated`/`VectorBool`, fixed-length `Vector{Int,UInt,Float}{2,3,4}`, `Blob`, and `Bool`.
  - Exact packed-type byte codec `(flex_type << 2) | bit_width`, checked arithmetic, and bounds-checked little-endian wire I/O with zero `unsafe`.
  - Zero-allocation `@derive(Copy, Eq, Show)` `FlexError` with human-readable `.describe()`.
- **Zero-Copy Random-Access Reader (`reader.blood`):**
  - Lightweight `@derive(Copy)` `Reader`, `VectorReader`, and `MapReader` operating directly over borrowed `[u8]` buffers with zero heap allocations (`@budget(max_heap_allocs: 0)` verified).
  - `get_root` validating trailer width, packed type, alignment, and bounds.
  - Typed accessors (`as_i64`, `as_u64`, `as_f64`, `as_bool`, `as_null`, `as_str_slice`, `as_key_slice`, `as_blob_slice`, plus strict `get_*` variants) with transparent `f32 -> f64` widening, automatic dereferencing of `IndirectInt`/`IndirectUInt`/`IndirectFloat`, and strict length + NUL-terminator + UTF-8 verification.
  - O(1) `VectorReader.idx` across heterogeneous, typed, fixed-length, and legacy `VectorStringDeprecated` vectors.
  - O(log N) binary-search `MapReader.idx` / `get` / `index_key` / `contains_key` directly over sorted wire key tables without deserializing the map.
  - Zero-allocation recursive `validate_buffer` / `validate_buffer_with_options` enforcing `max_depth = 64`, `max_nodes` DAG amplification budget, sorted unique map keys, and UTF-8 / NUL invariants.
- **Deduplicating Builder (`builder.blood`):**
  - `Builder` and `BuilderOptions` (`share_keys`, `share_strings`, `share_key_vectors`) backed by HashDoS-safe `std.SecureMap` (`caps: []`, deterministic `SipKey` with optional custom key via `Builder.new_with_key`).
  - Automatic promotion of homogeneous vectors to typed vectors (`VectorInt`/`UInt`/`Float`/`Bool`/`Key`) and fixed-length vectors (`Vector{Int,UInt,Float}{2,3,4}`), indirect scalar helpers, direct slice pushers, lexicographically sorted maps with duplicate-key and interior-NUL rejection, and scoped closure helpers (`map`, `vector`, `map_map`, `map_vector`).
  - Bit-for-bit binary compatibility with `google/flatbuffers` FlexBuffers wire format.
- **Dynamic AST & RFC 8259 JSON Bridge (`value.blood`, `json.blood`):**
  - Owned `FlexValue` / `FlexEntry` AST with `to_value`, `from_value`, and `Builder.push_value`.
  - Direct RFC 8259 JSON bridge (`json_to_flexbuffer`, `json_bytes_to_flexbuffer`, `flexbuffer_to_json`, `reader_to_json`, `write_reader_json`, `value_to_json`) built on `std.json` and `std.json.Writer`.
- **Verification Suite:**
  - 22 tests across `wire_reader_builder_tests.blood`, `value_json_tests.blood`, and `property_tests.blood`, covering exact canonical binary vectors, Google `flexbuffers_test`, all 28 types, deduplication pools, `@budget(max_heap_allocs: 0)` proofs, adversarial malformed/cyclic/DAG-bomb inputs, and 4 seeded `std.Tape` property/fuzz test suites (verified up to 64 seeds each).
