# NOTICE

`sarif_report` (`Blood-Libs/sarif-report`) is an independent, clean-room pure Blood
implementation of the **OASIS SARIF v2.1.0** (Static Analysis Results Interchange Format)
codec — direct streaming JSON parser without intermediate `JsonValue` trees, complete
v2.1.0 data model, zero-allocation streaming scanner and canonical digester
(`@budget(max_heap_allocs: 0)`), semantic validator, severity/rule aggregators,
fingerprint-based baseline diffing, and canonical RFC 8259 JSON writer.

## Upstream References Studied

- **Project:** `psastras/sarif-rs` (crate `serde-sarif` `0.8.0`)
  - **Repository:** <https://github.com/psastras/sarif-rs>
  - **Crate version studied:** `serde-sarif 0.8.0` (crates.io commit SHA `c1a2c247095ed7277153e8e456064598dc885b39`; repository `HEAD` `cc37a06377f987aa6df562b8ce16231a10528960`)
  - **Original Author:** Paul Sastrasinh (`psastras`) and contributors
  - **Original License:** MIT License (`Copyright (c) 2021 Paul Sastrasinh`)
- **Specification:** OASIS Static Analysis Results Interchange Format (SARIF) Version 2.1.0 Errata 01
  - **Reference:** <https://docs.oasis-open.org/sarif/sarif/v2.1.0/errata01/os/sarif-v2.1.0-errata01-os-complete.html>
  - **Schema:** <https://docs.oasis-open.org/sarif/sarif/v2.1.0/errata01/os/schemas/sarif-schema-2.1.0.json>

## Scope Implemented

- **Direct Streaming RFC 8259 JSON Lexer (`json_lex.blood`):**
  - 16-byte `@derive(Copy)` `JsonCursor` over `[u8]` with 32-byte SIMD whitespace skipping
    and string stop scanning (`std.simd.u8x32`), full `\uXXXX` + UTF-16 surrogate pair
    escape decoding, fast ASCII integer/float parsing, UTF-8 range validation, and
    iterative zero-allocation RFC 8259 unknown-value validation (`skip_value`).
- **Complete OASIS SARIF v2.1.0 Model (`types.blood`, `error.blood`, `parser.blood`):**
  - `SarifLog`, `Run`, `RunAutomationDetails`, `Tool`, `ToolComponent`,
    `ReportingDescriptor`, `Result`, `Location`, `PhysicalLocation`, `ArtifactLocation`,
    `Region`, `Message`, `MultiformatMessageString`, `ArtifactContent`, `Fix`,
    `ArtifactChange`, `Replacement`, `Suppression`, `Invocation`, and `Artifact`.
  - Enumerations `Level`, `ResultKind`, `BaselineState`, `ColumnKind`, `SuppressionKind`,
    and `SuppressionStatus`, plus SARIF §3.27.10 effective level resolution
    (`Result.effective_level`) and defensive `SarifLimits`.
- **Zero-Allocation Streaming Scanner (`stream.blood`):**
  - `SarifStream` and `scan_sarif_summary` proven under `@budget(max_heap_allocs: 0)` —
    parses and validates an entire SARIF v2.1.0 log without heap allocations, producing
    counts (`runs`, `rules`, `results`, per-level counts, `locations`, `fixes`,
    `fingerprints`, `suppressions`, `invocations`, `artifacts`) and a canonical
    key-order-invariant FNV-1a 64-bit digest matching `digest_log`.
- **Validation, Aggregation & Baseline Diffing (`validate.blood`):**
  - `validate_sarif`, `summarize_by_level`, `summarize_by_rule`, `filter_min_level`,
    `result_identity_key`, `diff_baseline`, and `digest_log`.
- **Canonical RFC 8259 JSON Writer (`writer.blood`):**
  - `SarifWriter`, `to_json`, `to_json_bytes`, `to_json_pretty`, and
    `to_json_pretty_with_indent` with full control-character escaping and lossless
    round-trip fidelity.

This repository contains no code copied verbatim from any upstream crate; all Blood source
files are original implementations written in Blood `v0.0.26` and licensed under the MIT
License (see `LICENSE`).
