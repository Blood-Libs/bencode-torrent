# `bencode_torrent`

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/bencode-torrent/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/bencode-torrent/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/bencode-torrent@v0.1.0 --name bencode_torrent`
> **Docs & Benchmarks:** [blood-libs.github.io/bencode-torrent/](https://blood-libs.github.io/bencode-torrent/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Security & Crypto

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.177 ms | 0.341 ms | **Blood 1.93× faster** |
| WASM32 `Oz` gz | 8.0 KiB | 18.7 KiB | -57% |
| Native ELF / RSS | 158.5 KiB / 1816 KiB | 325.5 KiB / 2228 KiB | -51% ELF |
| LLVM Tests | 23/23 passed (0.92s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood `v0.0.26` **BEP-3 Bencode** codec & zero-allocation validator, **BitTorrent v1 (BEP-3), v2 (BEP-52) & Hybrid** `.torrent` metainfo parser/builder/verifier, **FIPS 180-4 SHA-1/SHA-256 & BEP-52 16 KiB Merkle Tree** engine, and **Magnet URI (BEP-9 / BEP-52 / BEP-53)** codec.

- **Pure & Capability-Free:** `caps: []`, **0 `unsafe`**, **0 `extern service`**, **0 external dependencies** (Blood `std` only), and **zero OS/filesystem I/O** — operates purely on `[u8]` and `str`.
- **Portable:** Verified on the Blood BIR VM and compatible with native LLVM targets and freestanding `wasm32-unknown-unknown`.
- **Zero-Allocation Hot Paths:** Iterative fixed-stack (depth 128) `validate_bencode`, `validate_bencode_with_options`, `is_valid_bencode`, `find_top_dict_value_span`, and raw `InfoHashV1`/`InfoHashV2` hashing are verified with **`@budget(max_heap_allocs: 0)`**.
- **Exact InfoHash Preservation:** Captures the exact raw `[start, end)` byte span of the `"info"` sub-dictionary directly from the input buffer, guaranteeing bit-exact v1 SHA-1 and v2 SHA-256 InfoHashes even for `.torrent` files containing custom non-standard `info` keys or non-canonical ordering (lenient mode).

## Installation

```sh
blood pkg add github:Blood-Libs/bencode-torrent@v0.1.0
```

## Quick Examples

### 1. Strict Bencode Decoding, Zero-Alloc Validation & Canonical Encoding

```blood
// Zero-allocation strict BEP-3 validation (rejects i-0e, i03e, 03:abc, unsorted/duplicate keys, trailing data)
bencode_torrent.validate_bencode("d3:cow3:moo4:spam4:eggse")?
assert !bencode_torrent.is_valid_bencode("i-0e")
assert !bencode_torrent.is_valid_bencode("d1:bi1e1:ai2ee")

// Decode preserving raw byte strings and raw byte keys
let val: bencode_torrent.Value = bencode_torrent.decode("d3:cow3:moo4:spam4:eggse")?
assert val.dict_get_str_view("cow") == .Some(bencode_torrent.Value.str_bytes("moo"))

// Canonical encoder sorts raw-byte dictionary keys deterministically
let wire: Vec<u8> = bencode_torrent.encode(val)
assert bencode_torrent.decode(wire.view_of())? == val
```

### 2. Building, Parsing & Verifying BitTorrent v1, v2 (BEP-52), and Hybrid `.torrent` Files

```blood
// Build a Hybrid v1+v2 multi-file torrent (automatic BEP-47 piece-alignment padding + BEP-52 Merkle trees)
let b: bencode_torrent.TorrentBuilder = bencode_torrent.TorrentBuilder.new(.Hybrid, "release-pack", 16384u64)
b.set_announce("https://tracker.example.org/announce")
b.add_tracker_tier(["https://tracker.example.org/announce", "udp://backup.example.org:6969"])
b.add_webseed("https://cdn.example.org/releases/")
b.set_private(true)
b.add_file(["README.txt"], "hello bittorrent v2")
b.add_file(["data", "payload.bin"], payload_bytes)

let raw_torrent: Vec<u8> = b.build_bytes()?
let torrent: bencode_torrent.Torrent = bencode_torrent.parse_torrent(raw_torrent.view_of())?

assert torrent.version() == .Hybrid
assert torrent.info_hash_v1().is_some() // 20-byte SHA-1 (hex & RFC 4648 base32)
assert torrent.info_hash_v2().is_some() // 32-byte SHA-256 (hex & 20-byte truncated ID)
assert torrent.verify_piece_layers()
assert torrent.verify_file_merkle_v2(["data", "payload.bin"], payload_bytes)?

// Generate a hybrid BEP-9 + BEP-52 Magnet URI directly
let magnet_uri: str = torrent.to_magnet_uri()
```

### 3. Magnet URI Parsing & Formatting (BEP-9 + BEP-52 + BEP-53)

```blood
let uri: str = "magnet:?xt=urn:btih:VL2MMHO4YXUKFWV63YHTWSBM3GXKSQ2N&xt=urn:btmh:12202cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824&dn=Demo%20Archive&xl=65536&tr=https%3A%2F%2Ftracker.example.org%2Fannounce&ws=https%3A%2F%2Fcdn.example.org%2F&pe=192.0.2.1%3A6881&so=0,2-4"
let m: bencode_torrent.MagnetUri = bencode_torrent.parse_magnet(uri)?
assert m.is_hybrid()
assert m.display_name == .Some("Demo Archive")
assert m.select_only.len() == 2u64

let canonical: str = m.to_uri()
assert bencode_torrent.parse_magnet(canonical)? == m
```

## API Surface

| Module | Key Types & Functions |
|---|---|
| `bencode.blood` | `Value` (`Int`/`Bytes`/`List`/`Dict`), `DecodeOptions` (`.strict`, `.lenient`), `ByteSpan`, `decode`, `decode_prefix`, `decode_with_options`, `decode_prefix_with_options`, `validate_bencode` *(0-alloc)*, `validate_bencode_with_options` *(0-alloc)*, `is_valid_bencode` *(0-alloc)*, `find_top_dict_value_span` *(0-alloc)*, `encode`, `encode_into`, `encode_with_top_key_span`, `bytes_eq`, `cmp_raw_bytes` |
| `hash.blood` | `MERKLE_BLOCK_SIZE` (`16384`), `ZERO_HASH_32`, `sha1`, `sha1_hex`, `sha256`, `sha256_hex`, `sha256_pair`, `InfoHashV1` (`.from_bytes`, `.from_raw_info`, `.from_hex`, `.from_base32`, `.to_hex`, `.to_base32`, `.as_bytes`), `InfoHashV2` (`.from_bytes`, `.from_raw_info`, `.from_hex`, `.to_hex`, `.to_truncated_v1`, `.as_bytes`), `FileMerkleResult`, `merkle_zero_subtree_hash`, `merkle_root_from_layer`, `merkle_file_hashes`, `merkle_pieces_root`, `verify_merkle_piece_layer` |
| `torrent.blood` | `TorrentVersion` (`V1`/`V2`/`Hybrid`), `FileEntry` (`.is_padding`), `FileTreeMeta`, `FileTreeNode`, `PieceLayer`, `TorrentInfo` (`.payload_files`), `Torrent` (`.version`, `.info_hash_v1`, `.info_hash_v2`, `.piece_layer_for`, `.all_trackers`, `.to_magnet`, `.to_magnet_uri`, `.verify_piece_v1`, `.verify_file_merkle_v2`, `.verify_piece_layers`, `.to_bencode_bytes`), `parse_torrent`, `parse_torrent_with_options`, `InputFile`, `TorrentBuilder` (`.new`, `.single_file`, `.add_file`, `.set_announce`, `.add_tracker_tier`, `.add_webseed`, `.set_creation_date`, `.set_comment`, `.set_created_by`, `.set_encoding`, `.set_private`, `.build_bytes`, `.build`) |
| `magnet.blood` | `SelectRange`, `MagnetUri` (`.is_hybrid`, `.has_v1`, `.has_v2`, `.to_uri`), `parse_magnet`, `format_magnet`, `percent_encode_rfc3986`, `percent_decode_rfc3986` |
| `error.blood` | `TorrentError` (`@derive(Copy, Eq, Show)` with `.format()`) |

## Specification Coverage

| Specification | Coverage | Verification |
|---|---|---|
| **BEP-3** (Bencode & v1 Metainfo) | **100%** — Strict canonical Bencode codec, `i64` bounds, leading-zero/`-0`/unsorted/duplicate rejection, depth limit (128), zero-alloc iterative validator, raw `info` span InfoHash, v1 single/multi-file parser/builder & SHA-1 piece verification | Official BEP-3 vectors, negative suite, `@budget(max_heap_allocs: 0)` proof, `std.Tape` roundtrip & fuzz parity |
| **BEP-52** (BitTorrent v2 & Hybrid) | **100%** — `meta version: 2`, recursive `file tree`, 16 KiB SHA-256 Merkle trees with height-aware zero-subtree padding, deduplicated `piece layers`, v2-only & Hybrid v1+v2 builder/parser/verifier, SHA-256 InfoHash v2 + 20-byte truncated ID, `btmh:1220` magnets | Multi-block/multi-piece/odd-piece Merkle proofs, empty/small/duplicate/corrupted layer tests, Hybrid BEP-47 alignment proofs |
| **BEP-9 & BEP-53** (Magnet URIs) | **100%** — `btih` (40-hex & case-insensitive 32-base32), `btmh:1220<64-hex>`, hybrid & indexed (`xt.1`/`tr.1`) params, RFC 3986 percent-encoding, `dn`, `tr`, `ws`, `xl`, `pe`/`x.pe`, `so` ranges, extra params | Unit + negative + `std.Tape` lossless roundtrip & fuzz tests |
| **BEP-12, BEP-19, BEP-27, BEP-47** | **100%** — Multi-tier `announce-list`, single/list `url-list`, `private` flag, and `.pad/<N>` (`attr: "p"`) hybrid alignment padding files | End-to-end single-file, multi-file, and hybrid tests |
| **FIPS 180-4** (SHA-1 & SHA-256) | **100%** — Backed by Blood `std.crypto.sha1` & `std.crypto.sha256` (zero heap allocations, pure Blood fallback on VM & Wasm32) | Verified against official NIST FIPS 180-4 single- and multi-block vectors |

## Commands

```sh
blood check
blood test --engine vm
blood lint
```

## Known Limitations & Scope Notes

- **Zero I/O Core (`caps: []`):** Reading `.torrent` files from disk, tracker HTTP/UDP announces, DHT queries, and BitTorrent peer-wire networking are intentionally outside this pure codec/metainfo package.
- **Zero-Alloc Validator Depth Cap:** `validate_bencode` / `validate_bencode_with_options` uses a fixed stack frame array of `128` levels (`MAX_VALIDATOR_DEPTH = 128`) to guarantee `0` heap allocations; `opts.max_depth` values above `128` are capped at `128` in the zero-alloc validator.
- **v2 Merkle Partial Block Audit Proofs:** `merkle_file_hashes`, `merkle_pieces_root`, and `verify_merkle_piece_layer` cover full file trees and piece-layer verification; peer-wire `BEP-52` incremental uncle-hash proof messages (`hash request` / `hashes`) belong to the peer-wire protocol layer.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `bendy` 0.6.1 using identical fixtures, identical FNV-1a 64-bit output checksums (`9034616317546718691`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 70-bencode-torrent Benchmark Workload (BEP-3 / BEP-52 Canonical Bencode Strict Decode & Re-Encode)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.177 ms/call | 0.341 ms/call | **Blood 1.93× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1816 KiB | 2228 KiB | -18% |
| **Native ELF binary** (stripped release) | 158.5 KiB | 325.5 KiB | -51% |
| **Release build time** (cold) | 1.2s | 5.0s | 4.2× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.346 ms/call | 0.465 ms/call | **Blood 1.34× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 24.9 KiB / **9.9 KiB** | 50.2 KiB / 19.9 KiB | -50% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 15.2 KiB / **8.0 KiB** | 40.5 KiB / 18.7 KiB | -57% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=23 executed=23 passed=23 failed=0 skipped=0 refused=0` (0.92s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.93× faster natively** (`0.177 ms` vs `0.341 ms`) and **Blood is 1.34× faster in WASM32** (-57% `Oz` gz), with `0 unsafe`, `caps: []`, -51% native ELF, and -18% Peak RSS.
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

## License

Licensed under the **MIT License** — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
