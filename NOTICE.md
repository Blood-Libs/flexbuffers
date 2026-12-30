# Third-Party Notices and Attribution

`flexbuffers` (`github:Blood-Libs/flexbuffers`) is an independent port of Google's FlexBuffers binary format and runtime library written in pure Blood `v0.0.26` (`caps: []`, zero `unsafe`, zero OS/disk I/O, zero external dependencies, compatible with native LLVM targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`).

## Upstream Reference Studied

- **Project:** Google FlatBuffers — FlexBuffers Rust Runtime (`rust/flexbuffers`)
- **Repository:** <https://github.com/google/flatbuffers>
- **Commit Studied:** `0eece1ac88cc05b524632552654a9c007227f90b`
- **Original License:** Apache License, Version 2.0 (`Apache-2.0`)
- **Original Copyright & Authors:**
  - Copyright 2019–2026 Google LLC
  - Casper Neo (`cneo@google.com`) and the FlatBuffers Maintainers
- **Specification Reference:** *FlexBuffers Internals* (<https://flatbuffers.dev/flexbuffers.html>)

## Notable Architectural Enhancements in This Pure Blood Port

- **Zero `unsafe`:** All little-endian wire loads/stores and map key sorting are implemented in safe Blood without raw pointer casts (upstream Rust used `unsafe` for `slice::align_to` and `slice::from_raw_parts_mut` during map sorting).
- **Full deduplication pools:** Implements all three sharing modes (`share_keys`, `share_strings`, and `share_key_vectors`) backed by HashDoS-resistant `std.SecureMap` (`caps: []`). Upstream `rust/flexbuffers` left `SHARE_STRINGS` and `SHARE_KEY_VECTORS` unimplemented.
- **Hardened reader & recursive validator:** Enforces root alignment, NUL-terminator validation on `String` and `Key`, map keys-vs-values length parity, strict lexicographical key sorting, `max_depth = 64`, and a node visit budget (`max_nodes`) to defeat cyclic and DAG-amplification payloads without traps or heap allocations.
- **Bug fixes relative to upstream `rust/flexbuffers`:** Uses true `BitWidth.n_bytes()` (`1/2/4/8`) in `width_in_vector` offset width calculation (matching C++ `flexbuffers.h`) and writes exact `width.n_bytes()` slots in `push_bool_slice` for `W16`/`W32`/`W64` boolean vectors.

## Trademarks

FlatBuffers and FlexBuffers are trademarks or project names of Google LLC. This project is an independent community port for the Blood programming language and is not affiliated with or endorsed by Google LLC.
