# Changelog

All notable changes to `sarif_report` (`Blood-Libs/sarif-report`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Core Diagnostics, Limits & FNV-1a Primitives (`error.blood`):**
  - `@derive(Copy, Eq, Show)` `Span`, `SarifLimits`, `RequiredField`, and `SarifError` with
    byte-offset diagnostics and zero-allocation FNV-1a 64-bit string/UTF-8 folding helpers.
- **Complete OASIS SARIF v2.1.0 Data Model (`types.blood`):**
  - Full structs for `SarifLog`, `Run`, `RunAutomationDetails`, `Tool`, `ToolComponent`,
    `ReportingDescriptor`, `Result`, `Location`, `PhysicalLocation`, `ArtifactLocation`,
    `Region`, `Message`, `MultiformatMessageString`, `ArtifactContent`, `Fix`,
    `ArtifactChange`, `Replacement`, `Suppression`, `Invocation`, and `Artifact`.
  - Enumerations `Level`, `ResultKind`, `BaselineState`, `ColumnKind`, `SuppressionKind`,
    and `SuppressionStatus`, plus SARIF §3.27.10 `Result.effective_level`.
- **Direct Streaming RFC 8259 JSON Lexer & DOM Parser (`json_lex.blood`, `parser.blood`):**
  - SIMD-accelerated (`std.simd.u8x32`) whitespace and string scanning, full RFC 8259 escape
    decoding including `\uXXXX` and UTF-16 surrogate pair reassembly, strict UTF-8 validation,
    zero-allocation iterative `skip_value` for unknown properties, and direct deserialization
    into SARIF types with zero intermediate `JsonValue` allocations.
- **Zero-Allocation Streaming Scanner (`stream.blood`):**
  - `SarifStream`, `SarifSummary`, `scan_sarif_summary`, and `scan_sarif_summary_with_limits`
    proven under `@budget(max_heap_allocs: 0)` with exact canonical FNV-1a 64-bit digest
    parity against `digest_log`.
- **Semantic Validator, Aggregators & Baseline Diff (`validate.blood`):**
  - `validate_sarif`, `summarize_by_level`, `summarize_by_rule`, `filter_min_level`,
    `result_identity_key`, `diff_baseline`, and `digest_log`.
- **Canonical RFC 8259 JSON Writer (`writer.blood`):**
  - `SarifWriter`, `to_json`, `to_json_bytes`, `to_json_pretty`, and
    `to_json_pretty_with_indent` with complete RFC 8259 escaping and 100% round-trip fidelity.
- **Verification Suite (`parser_tests.blood`, `stream_validate_tests.blood`, `property_tests.blood`):**
  - 36 BIR VM tests covering full v2.1.0 parsing, Unicode/surrogate escapes, key-order
    invariance, limits enforcement, semantic validation, aggregation, baseline diffing,
    writer round-trips, `@budget(max_heap_allocs: 0)` streaming proofs, `std.Tape` property
    tests, and zero-trap fuzzing.
