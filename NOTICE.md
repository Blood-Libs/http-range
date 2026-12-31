# NOTICE

`http_range` (`Blood-Libs/http-range`) is an independent, clean-room pure Blood
implementation of RFC 9110 §14 / RFC 7233 HTTP `Range`, `Content-Range`, and
`Accept-Ranges` parsing, validation, anti-Range-Bomb coalescing, and canonical
formatting.

## Upstream Reference Studied

- **Crate:** `http-range-header` `1.1.0` on crates.io (165.0M+ downloads, zero runtime dependencies)
  - **Repository:** `https://github.com/MarcusGrass/http-range-header`
  - **Crates.io tarball:** `https://static.crates.io/crates/http-range-header/http-range-header-1.1.0.crate`
  - **Tarball SHA-256:** `b9da4ef94fe6551507165b22e3685e13c3bb5fbcabb64d38615c80b44c85d2be`
  - **VCS Git SHA-1 (`.cargo_vcs_info.json`):** `a876a6faf6688941f5e7162bdb0256101baa9aa8`
  - **Original Author / Copyright:** Copyright (c) 2021 MarcusGrass
  - **Original License:** MIT License (`LICENSE` in `http-range-header-1.1.0.crate`)

## Specifications & Security Advisories Referenced

- **IETF RFC 9110 §14 (HTTP Semantics — Range Requests):** §14.1 (`Range` units & byte ranges), §14.1.2 (byte range validation, empty-file suffix rule, Errata EID 7306 optional whitespace), §14.2 (`Range` header field), §14.3 (`Accept-Ranges`), §14.4 (`Content-Range` including `bytes start-end/total`, `bytes start-end/*`, `bytes */total`, and prohibition of `bytes */*`), and §14.6 (`multipart/byteranges`).
- **IETF RFC 7233 (Hypertext Transfer Protocol (HTTP/1.1): Range Requests):** canonical standard, open, suffix, and multi-range examples (obsoleted by RFC 9110).
- **CVE-2011-3192 (Apache HTTPd Range Header Amplification / "Range Bomb"):** motivates range count caps, overlap rejection, in-place range coalescing, and byte amplification limits.

This repository contains no code copied verbatim from any upstream Rust package;
all Blood source files are original implementations written in Blood `v0.0.26`
and licensed under the MIT License (see [`LICENSE`](LICENSE)).
