# Changelog

All notable changes to `bencode_torrent` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0] - 2026-12-30

### Added
- **BEP-3 Bencode Codec (`bencode.blood`):**
  - Raw-byte-preserving `Value` AST (`Int(i64)`, `Bytes(Vec<u8>)`, `List(Vec<Value>)`, `Dict(Vec<(Vec<u8>, Value)>)`).
  - Strict & lenient decoders (`decode`, `decode_prefix`, `decode_with_options`, `decode_prefix_with_options`) with `max_depth = 128`, `i64` bounds checks, and rejection of leading zeros, `-0`, duplicate/unsorted dict keys, and trailing data.
  - Zero-allocation iterative stack validator (`validate_bencode`, `validate_bencode_with_options`, `is_valid_bencode`) and raw top-level value span locator (`find_top_dict_value_span`) verified with `@budget(max_heap_allocs: 0)` up to depth 128.
  - Canonical BEP-3 encoder (`encode`, `encode_into`, `encode_with_top_key_span`) with deterministic raw-byte lexicographical key sorting.
- **FIPS 180-4 SHA-1 / SHA-256 & BEP-52 Merkle Trees (`hash.blood`):**
  - Pure `std.crypto`-backed `sha1`, `sha1_hex`, `sha256`, `sha256_hex`, and `sha256_pair`, verified against official NIST FIPS 180-4 vectors.
  - `InfoHashV1` (20 bytes, hex, case-insensitive RFC 4648 base32) and `InfoHashV2` (32 bytes, hex, 20-byte truncated tracker/DHT ID).
  - BEP-52 16 KiB block Merkle tree builder & verifier (`merkle_file_hashes`, `merkle_pieces_root`, `merkle_zero_subtree_hash`, `merkle_root_from_layer`, `verify_merkle_piece_layer`).
- **BitTorrent v1, v2 & Hybrid Metainfo (`torrent.blood`):**
  - Parser (`parse_torrent`, `parse_torrent_with_options`) supporting BEP-3 v1, BEP-52 v2 (`meta version: 2`, recursive `file tree`, `piece layers`), Hybrid v1+v2, BEP-12 `announce-list`, BEP-19 `url-list` (string or list), BEP-27 `private`, BEP-47 padding files, and exact raw `info` byte-span InfoHash computation.
  - `TorrentBuilder` for building canonical single-file and multi-file v1, v2, and Hybrid `.torrent` files (including BEP-47 piece-alignment `.pad/<N>` files for multi-file hybrids).
  - Integrity verifiers (`verify_piece_v1`, `verify_file_merkle_v2`, `verify_piece_layers`), canonical re-encoding (`to_bencode_bytes`), and direct Magnet URI export (`to_magnet`, `to_magnet_uri`).
- **Magnet URI Codec (`magnet.blood`):**
  - BEP-9 + BEP-52 + BEP-53 parser & canonical formatter (`parse_magnet`, `format_magnet`) supporting `btih` (hex & base32), `btmh:1220<64-hex>`, hybrid/indexed keys (`xt.1`, `tr.1`, etc.), RFC 3986 percent-encoding, `dn`, `tr`, `ws`, `xl`, `pe`/`x.pe`, `so` ranges, and extra parameters.
- **Verification Suite:**
  - Unit tests, official BEP-3 and NIST FIPS 180-4 vectors, BEP-52 Merkle proofs, `@budget(max_heap_allocs: 0)` verification, and `std.Tape` property/fuzz tests.
