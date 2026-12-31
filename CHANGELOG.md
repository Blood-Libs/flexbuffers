# Changelog

All notable changes to `flexbuffers` are documented in this file.

## [0.2.0] - 2026-12-31

### Performance
- **Zero-`sret`, SWAR binary-search `MapReader` (`reader.blood`):** replaced per-probe `deref_offset` + `find_byte(0)` + `std.bytes.cmp` with register-only `MapReader.find_key_code` featuring hoisted `W16`/`W8` specialized binary-search loops, branchless-friendly `b0 != t0` 1-byte rejection, inline 2-byte LE loads (eliminating bounds-checked `load_u16_le` calls), and 8-byte / 4-byte SWAR `cmp_cstr_tail` (`0 traps, 0 memcpys, 0 calls`).
- **Precomputed container metadata & single-dispatch slot decoding (`reader.blood`, `types.blood`):** cached `types_address`, `values_shift`, `keys_shift` in `MapReader` and `kind`, `elem_type`, `width_shift`, `types_address` in `VectorReader` with single-switch `Reader.get_map` and `Reader.get_vector`; added `@inline(always)` `Reader.from_packed_slot_trusted` and `from_packed_ref_slot` eliminating nested `sret(40)` copies on every map/vector lookup.
- **Inline scalar, string, and blob accessors (`reader.blood`):** inlined `match r.fxb_type` + `match r.width` in `get_bool`, `get_i64`, `get_u64`, `get_f64`, `get_str_slice`, and `get_blob_slice` (eliminating `read_u64_le` `sret` and `Eq` calls); added 8-byte + 4-byte SWAR ASCII fast path in `is_valid_utf8_fast`; marked `BitWidth` / `FlexBufferType` wire helpers `@inline(always)`.
- **Verification:** `blood profile flexbuffers --prove` improved from `127 proved, 71 checked (76.3% loop-proved)` to `339 proved, 38 checked (83.2% loop-proved)` with `0 CHECKED` traps in every hot reader function; VM BIR benchmark steps reduced `8.07M → 3.67M` (`2.20×` total) with bit-exact parity; 0 `unsafe`, `caps: []`, 22/22 tests passing.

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
