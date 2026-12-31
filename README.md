# `http_range` — Pure Blood Zero-Alloc HTTP `Range` & `Content-Range` Parser

<!-- blood-libs:install:start -->
> **Install (Blood `v0.0.26`):** `blood pkg add github:Blood-Libs/http-range@v0.1.0 --name http_range` · Pure Blood (`caps: []`, `0 unsafe`, native + freestanding `wasm32-unknown-unknown`).
<!-- blood-libs:install:end -->

Clean-room, sans-I/O, zero-allocation **RFC 9110 §14 / RFC 7233** HTTP `Range`,
`Content-Range`, and `Accept-Ranges` parser, validator, anti-Range-Bomb coalescer,
and canonical formatter in pure **Blood `v0.0.26`**, with full bit-for-bit parity
against Rust [`http-range-header 1.1.0`](https://crates.io/crates/http-range-header/1.1.0).

## Capabilities & Scope

- **Zero-Allocation `Range` Header Parser & Validator (`range.blood`, `@budget(max_heap_allocs: 0)`):**
  - `@derive(Copy, Eq, Show)` `StartPosition` (`Index(u64)`, `FromLast(u64)`),
    `EndPosition` (`Index(u64)`, `LastByte`), `SyntacticRange`, `ValidRange`
    (`start..=end` inclusive, with `len`, `contains`, `is_overlapping`,
    `is_adjacent_or_overlapping`, `merge`), and streaming `RangeIter`.
  - Single-pass zero-allocation `parse_range_header_into`,
    `parse_range_header_into_with_max`, `validate_range`, `validate_ranges_into`,
    and `validate_ranges_into_with_max` — parsing, validating, clamping, and
    checking overlaps with **0 heap allocations** (including unsorted multi-range
    requests while preserving caller order).
  - Owned `ParsedRanges` API (`parse_range_header`,
    `parse_range_header_with_max_ranges`, `ParsedRanges.try_new`, `validate`,
    `validate_into`, `ranges`, `into_ranges`) matching `http-range-header 1.1.0`
    semantics across every edge case: case-insensitive `bytes=`, OWS & Unicode
    whitespace validation, RFC 9110 Errata 7306 leading space, `MAX_EMPTY = 15`,
    `MAX_DIGIT_LEN = 30`, `u64::MAX` overflow clamping, empty-file suffix handling,
    and at-most-one overlapping pair rejection.
- **CVE-2011-3192 Anti-Range-Bomb Defense (`range.blood`):**
  - `coalesce_ranges_in_place(mut ranges, len) -> u64`: zero-allocation in-place
    sort and merge of overlapping and adjacent ranges without `u64::MAX` overflow.
  - `check_range_amplification(ranges, file_size, max_ratio)` and exact integer
    `check_range_amplification_ratio(ranges, file_size, max_num, max_den)`.
- **`Content-Range` & `Accept-Ranges` Codecs (`content_range.blood`, `@budget(max_heap_allocs: 0)`):**
  - `ContentRange` (`Bytes { start, end, complete_length }` / `Unsatisfied { complete_length }`)
    and strict RFC 9110 §14.4 `parse_content_range` rejecting `bytes */*`,
    reversed bounds, `end >= complete_length`, overflow, and trailing bytes.
  - `AcceptRanges` (`Bytes`, `None`, `Other`) and RFC 9110 §14.3 `parse_accept_ranges`.
- **Canonical Formatters (`writer.blood`):**
  - Zero-allocation slice writers: `format_range_header_into`,
    `format_valid_ranges_header_into`, `format_content_range_into`,
    `format_unsatisfiable_into`, `format_accept_ranges_into`,
    `format_multipart_part_header_into`, `format_multipart_closing_into`.
  - Owned `str` equivalents: `format_range_header`, `format_valid_ranges_header`,
    `format_content_range`, `format_unsatisfiable`, `format_multipart_part_header`,
    `format_multipart_closing`.

## Design Highlights

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, **0 external
  dependencies** (`std` only) — compiles identically on native LLVM, BIR VM, and
  freestanding `wasm32-unknown-unknown` (`0` host imports).
- **Proven zero-allocation hot paths:** `RangeIter`, `parse_range_header_into`,
  `validate_ranges_into`, `coalesce_ranges_in_place`, `check_range_amplification`,
  `parse_content_range`, `parse_accept_ranges`, `format_range_header_into`,
  `format_content_range_into`, `format_unsatisfiable_into`, and
  `format_multipart_part_header_into` are all verified under
  `@budget(max_heap_allocs: 0)` in the Blood BIR VM.

## Installation

Add `http_range` to your `package.blood`:

```blood
Package {
    name: "my_cdn"
    src: "."
    deps: [
        Dep { name: "http_range", git: "https://github.com/Blood-Libs/http-range", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Zero-Allocation Single-Pass Parse & Validate (`@budget(max_heap_allocs: 0)`)

```blood
let out: [http_range.ValidRange; 16] = [http_range.ValidRange.new(0u64, 0u64); 16]
let count: u64 = http_range.validate_ranges_into("bytes=0-1048575, 2097152-, -512", 10_000_000u64, mut out)?
assert count == 3u64
assert out[0u64] == http_range.ValidRange.new(0u64, 1_048_575u64)
assert out[1u64] == http_range.ValidRange.new(2_097_152u64, 9_999_999u64)
assert out[2u64] == http_range.ValidRange.new(9_999_488u64, 9_999_999u64)
```

### Coalescing & Amplification Defense (CVE-2011-3192)

```blood
let ranges: [http_range.ValidRange; 3] = [
    http_range.ValidRange.new(500u64, 999u64),
    http_range.ValidRange.new(0u64, 499u64),
    http_range.ValidRange.new(250u64, 750u64),
]
let _ = http_range.check_range_amplification(ranges, 1000u64, 2.0)?
let merged: u64 = http_range.coalesce_ranges_in_place(mut ranges, 3u64)
assert merged == 1u64
assert ranges[0u64] == http_range.ValidRange.new(0u64, 999u64)
```

### `Content-Range`, `Accept-Ranges` & `multipart/byteranges`

```blood
let cr: http_range.ContentRange = http_range.parse_content_range("bytes 0-499/1234")?
assert http_range.format_content_range(cr)? == "bytes 0-499/1234"
assert http_range.format_unsatisfiable(1234u64) == "bytes */1234"
assert http_range.parse_accept_ranges("bytes")? == .Bytes
```

## Parity & Coverage vs Upstream `http-range-header 1.1.0` & RFC 9110 §14

| Capability | Rust `http-range-header 1.1.0` | `http_range` `v0.1.0` |
|---|---|---|
| `parse_range_header` + configurable `max_ranges` (`100` default) | Yes (`Vec` alloc) | Yes (`ParsedRanges` + zero-alloc `*_into`) |
| `ParsedRanges.try_new` & `validate(file_size)` | Yes (`Vec` allocs) | Yes (owned + single-pass zero-alloc `validate_ranges_into`) |
| Streaming zero-alloc `RangeIter` | No | Yes (`@derive(Copy)`, `@budget(max_heap_allocs: 0)`) |
| Case-insensitive `bytes=`, OWS/Unicode whitespace, RFC 9110 Errata 7306 | Yes | Yes (exact parity) |
| 30-digit cap, `u64::MAX` overflow clamping, `MAX_EMPTY = 15` | Yes | Yes (exact parity) |
| Empty-file (`file_size == 0`) suffix rule (`bytes=-1` -> `Ok([])`) | Yes | Yes (exact parity) |
| At-most-one overlapping pair rejection (sorted & unsorted) | Yes (allocs `Vec` when unsorted) | Yes (**0 heap allocs** sorted & unsorted) |
| Anti-Range-Bomb `coalesce_ranges_in_place` & amplification guards | No | Yes (`@budget(max_heap_allocs: 0)`) |
| Strict `Content-Range` (`RFC 9110 §14.4`) & `Accept-Ranges` (`§14.3`) | No | Yes (`@budget(max_heap_allocs: 0)`) |
| Canonical formatters (`Range`, `Content-Range`, `416`, `multipart/byteranges`) | No | Yes (zero-alloc `*_into` + owned `str`) |

## Known Limitations

- `http_range` is **sans-I/O** (`caps: []`, `0 unsafe`): socket I/O, file seeking,
  and HTTP status line framing remain in the caller's server/runtime layer.
- Like `http-range-header 1.1.0`, numeric positions exceeding `u64::MAX` within 30
  digits clamp to `u64::MAX` (so two >`u64::MAX` endpoints compare equal rather than
  reversed); `Content-Range` strictly rejects `u64` overflow as `InvalidNumber`.
- Non-byte custom range units in `Range` headers are rejected per IANA/RFC 9110
  common practice (`DoesNotStartWithToken`), while `Accept-Ranges` recognizes valid
  extension tokens as `AcceptRanges.Other`.

## Credits & License

- Licensed under the **MIT License** (see [`LICENSE`](LICENSE)).
- Upstream attribution and RFC references are documented in [`NOTICE.md`](NOTICE.md).
