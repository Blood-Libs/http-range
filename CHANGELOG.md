# Changelog

All notable changes to `http_range` (`Blood-Libs/http-range`) are documented here.

## [0.1.0] - 2026-12-31

### Added
- **Structured Error Taxonomy (`error.blood`):** `@derive(Copy, Eq, Show)`
  `RangeInvalid`, `RangeRejected`, `ContentRangeError`, and `RangeError` with
  full parity against Rust `http-range-header 1.1.0` plus buffer-size,
  amplification, and `Content-Range` diagnostics.
- **Zero-Allocation `Range` Parser, Validator & Coalescer (`range.blood`):**
  - `@derive(Copy, Eq, Show)` `StartPosition`, `EndPosition`, `SyntacticRange`,
    `ValidRange` (`len`, `contains`, `is_overlapping`,
    `is_adjacent_or_overlapping`, `merge`), and streaming `RangeIter`.
  - Single-pass zero-allocation `parse_range_header_into`,
    `parse_range_header_into_with_max`, `validate_range`, `validate_ranges_into`,
    and `validate_ranges_into_with_max` proven under `@budget(max_heap_allocs: 0)`.
  - Owned `ParsedRanges` API (`parse_range_header`,
    `parse_range_header_with_max_ranges`, `ParsedRanges.try_new`, `validate`,
    `validate_into`, `ranges`, `into_ranges`) with exact `http-range-header 1.1.0`
    semantics (case-insensitive `bytes=`, OWS/Unicode whitespace validation,
    30-digit cap, `u64::MAX` overflow clamping, empty-file suffix behavior,
    `MAX_EMPTY = 15`, `DEFAULT_MAX_RANGES = 100`, and at-most-one overlap check).
  - Anti-Range-Bomb (CVE-2011-3192) defenses: zero-allocation in-place sorting
    and merging (`coalesce_ranges_in_place`) and amplification guards
    (`check_range_amplification`, `check_range_amplification_ratio`).
- **`Content-Range` & `Accept-Ranges` Codecs (`content_range.blood`):**
  `@derive(Copy, Eq, Show)` `ContentRange` (`Bytes` / `Unsatisfied`),
  `parse_content_range` (strict RFC 9110 §14.4 validation rejecting `bytes */*`,
  reversed bounds, and `end >= complete_length`), `AcceptRanges` (`Bytes`, `None`,
  `Other`), and `parse_accept_ranges` (RFC 9110 §14.3).
- **Canonical Formatters (`writer.blood`):** zero-allocation slice writers
  (`format_range_header_into`, `format_valid_ranges_header_into`,
  `format_content_range_into`, `format_unsatisfiable_into`,
  `format_accept_ranges_into`, `format_multipart_part_header_into`,
  `format_multipart_closing_into`) plus owned `str` equivalents.
- **Verification Suite:** 50+ tests porting all upstream `http-range-header 1.1.0`
  unit and regression tests, RFC 9110 §14 edge cases, anti-DoS coalescing &
  amplification tests, `Content-Range`/`Accept-Ranges` round-trips,
  `@budget(max_heap_allocs: 0)` proofs, `std.Tape` property tests, and
  arbitrary-byte zero-trap fuzzing.
