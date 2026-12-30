# Third-Party Notices and Specification References

`bencode_torrent` (`github:Blood-Libs/bencode-torrent`) is an independent, clean-room implementation written in pure Blood `v0.0.26` (`caps: []`, zero `unsafe`, zero `extern service`, zero OS/disk I/O, zero external dependencies, compatible with native LLVM targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`).

## Open Specifications Implemented

### 1. BEP-3 — The BitTorrent Protocol Specification (Bencode & v1 Metainfo)
- **Reference:** B. Cohen, *The BitTorrent Protocol Specification*, BEP 3 (<https://www.bittorrent.org/beps/bep_0003.html>)
- **Scope:** Canonical Bencode encoding and strict decoding (`i<int>e`, `<len>:<bytes>`, `l...e`, `d...e`), strict rejection of leading zeros, `-0`, `i64` overflow, unsorted/duplicate dictionary keys, and trailing bytes; BitTorrent v1 `.torrent` single-file and multi-file metainfo, 20-byte SHA-1 piece verification, and exact raw `info` dictionary SHA-1 InfoHash calculation.

### 2. BEP-9 — Extension for Peers to Send Metadata Files (Magnet URIs)
- **Reference:** G. Hazel & A. Norberg, *Extension for Peers to Send Metadata Files*, BEP 9 (<https://www.bittorrent.org/beps/bep_0009.html>)
- **Scope:** `magnet:?` URI parsing and canonical formatting, `xt=urn:btih:` (40-character hexadecimal and 32-character RFC 4648 base32), `dn`, `tr`, `xl`, and `pe`/`x.pe` parameters.

### 3. BEP-12 — Multitracker Metadata Extension
- **Reference:** J. Hoffman, *Multitracker Metadata Extension*, BEP 12 (<https://www.bittorrent.org/beps/bep_0012.html>)
- **Scope:** Multi-tier `announce-list` (`Vec<Vec<str>>`) parsing, serialization, and priority-ordered tracker extraction for Magnet URI generation.

### 4. BEP-19 — WebSeed — HTTP/FTP Seeding (GetRight Style)
- **Reference:** J. Hoffman, *WebSeed — HTTP/FTP Seeding (GetRight Style)*, BEP 19 (<https://www.bittorrent.org/beps/bep_0019.html>)
- **Scope:** `url-list` metainfo field supporting both single-string and list-of-strings representations, and Magnet URI `ws` parameters.

### 5. BEP-27 — Private Torrents
- **Reference:** D. Harrison, *Private Torrents*, BEP 27 (<https://www.bittorrent.org/beps/bep_0027.html>)
- **Scope:** `info.private` integer flag (`1` = private torrent).

### 6. BEP-47 — Padding Files and Extended File Attributes
- **Reference:** The 8472, *Padding Files and Extended File Attributes*, BEP 47 (<https://www.bittorrent.org/beps/bep_0047.html>)
- **Scope:** File `attr` metadata (`"p"` padding flag) and `.pad/<length>` piece-alignment padding files in Hybrid v1+v2 torrents.

### 7. BEP-52 — The BitTorrent Protocol Specification v2
- **Reference:** B. Cohen, A. Norberg, & The 8472, *The BitTorrent Protocol Specification v2*, BEP 52 (<https://www.bittorrent.org/beps/bep_0052.html>)
- **Scope:** `meta version: 2`, recursive `file tree` parsing & construction, 16 KiB SHA-256 Merkle trees (`pieces root` and height-adjusted zero-subtree padding), `piece layers` generation & verification, Hybrid v1+v2 torrent creation & validation, 32-byte SHA-256 InfoHash v2 (plus 20-byte truncated ID), and `xt=urn:btmh:1220<64-hex>` Magnet URIs (including indexed `xt.1`/`xt.2`).

### 8. BEP-53 — Magnet URI Extension (Select Specific File Indices)
- **Reference:** A. Norberg, *Magnet URI Extension*, BEP 53 (<https://www.bittorrent.org/beps/bep_0053.html>)
- **Scope:** `so` file-index and inclusive range selection (`0,2,4-6`).

### 9. Cryptographic & Encoding Standards
- **FIPS PUB 180-4:** NIST *Secure Hash Standard (SHS)* — SHA-1 and SHA-256 digest algorithms (via Blood `std.crypto.sha1` and `std.crypto.sha256`, verified against official NIST test vectors).
- **RFC 3986:** T. Berners-Lee, R. Fielding, & L. Masinter, *Uniform Resource Identifier (URI): Generic Syntax* — percent-encoding/decoding.
- **RFC 4648:** S. Josefsson, *The Base16, Base32, and Base64 Data Encodings* — hexadecimal and base32 InfoHash encoding/decoding.

## Trademarks

BitTorrent is a trademark of Rainberry, Inc. All other trademarks belong to their respective owners. This project is an independent open-source implementation and is not affiliated with or endorsed by any of those organizations.
