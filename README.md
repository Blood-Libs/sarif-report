# `sarif_report` — Pure Blood OASIS SARIF v2.1.0 Codec, Zero-Alloc Scanner, Validator & Writer

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/sarif-report/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/sarif-report/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/sarif-report@v0.1.0 --name sarif_report`
> **Docs & Benchmarks:** [blood-libs.github.io/sarif-report/](https://blood-libs.github.io/sarif-report/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Text, Unicode & Templates

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.367 ms | 1.309 ms | **Blood 3.56× faster** |
| WASM32 `Oz` gz | 36.4 KiB | 142.3 KiB | -74% |
| Native ELF / RSS | 267.5 KiB / 2200 KiB | 962.8 KiB / 6016 KiB | -72% ELF |
| LLVM Tests | 36/36 passed (1.15s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room pure **Blood `v0.0.26`** implementation of the **OASIS SARIF v2.1.0**
(Static Analysis Results Interchange Format) standard, featuring a direct streaming
RFC 8259 JSON parser (zero intermediate `JsonValue` allocations), complete SARIF v2.1.0
data model, a **zero-allocation streaming scanner & digester** proven under
`@budget(max_heap_allocs: 0)`, semantic validator, severity/rule aggregators,
fingerprint-based baseline diffing, and a canonical JSON writer.

## Capabilities & Scope

- **Direct Streaming JSON Parser (`json_lex.blood`, `parser.blood`):**
  - Parses `[u8]` directly into typed SARIF structs without constructing any intermediate
    `JsonValue` DOM tree.
  - 32-byte SIMD (`std.simd.u8x32`) whitespace skipping and string boundary scanning,
    complete RFC 8259 escape decoding (including `\uXXXX` BMP escapes and UTF-16 surrogate
    pair reassembly), strict UTF-8 validation, and fast ASCII integer/float parsing.
  - Defensive `SarifLimits` (`max_depth`, `max_runs`, `max_rules`, `max_results`,
    `max_locations`, `max_string_bytes`, `max_map_entries`) and deterministic `std.BTreeMap`
    storage for untrusted keys (immune to HashDoS without needing OS randomness).
- **Zero-Allocation Streaming Scanner (`stream.blood`):**
  - `SarifStream` and `scan_sarif_summary` traverse and validate a complete SARIF v2.1.0
    log under **`@budget(max_heap_allocs: 0)`** (zero heap allocations!), computing run,
    rule, severity, location, fix, fingerprint, suppression, invocation, and artifact counts
    plus a canonical key-order-invariant FNV-1a 64-bit digest bit-identical to `digest_log`.
- **Complete OASIS SARIF v2.1.0 Model (`types.blood`, `error.blood`):**
  - `SarifLog`, `Run`, `RunAutomationDetails`, `Tool`, `ToolComponent`,
    `ReportingDescriptor`, `Result`, `Location`, `PhysicalLocation`, `ArtifactLocation`,
    `Region`, `Message`, `MultiformatMessageString`, `ArtifactContent`, `Fix`,
    `ArtifactChange`, `Replacement`, `Suppression`, `Invocation`, and `Artifact`.
  - Enumerations `Level`, `ResultKind`, `BaselineState`, `ColumnKind`, `SuppressionKind`,
    and `SuppressionStatus`, plus SARIF §3.27.10 effective severity resolution
    (`Result.effective_level`).
- **Semantic Validation, Aggregation & Baseline Diffing (`validate.blood`):**
  - `validate_sarif`: checks version `"2.1.0"`, driver names, duplicate/empty rule IDs,
    `ruleIndex` bounds & `ruleId` consistency, 1-based line/column region invariants
    (`endLine >= startLine`, `endColumn >= startColumn`), non-negative byte/char ranges,
    valid `rank` (`[-1.0, 100.0]`), non-empty messages, non-empty fix changes/replacements,
    and `artifactLocation.index` bounds.
  - `summarize_by_level`, `summarize_by_rule`, `filter_min_level`, and `diff_baseline`
    (fingerprint / `partialFingerprints` / location-fallback comparison classifying findings
    into `new_results`, `unchanged_results`, and `absent_results`).
- **Canonical RFC 8259 JSON Writer (`writer.blood`):**
  - `SarifWriter`, `to_json`, `to_json_bytes`, `to_json_pretty`, and
    `to_json_pretty_with_indent` with complete RFC 8259 control-character escaping and
    100% lossless round-trip fidelity.

## Installation

Add `sarif_report` to your `package.blood`:

```blood
Package {
    name: "my_sarif_app"
    src: "."
    deps: [
        Dep { name: "sarif_report", git: "https://github.com/Blood-Libs/sarif-report", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Parse, Validate & Summarize a SARIF v2.1.0 Log

```blood
let raw: str = r#"{
  "version": "2.1.0",
  "runs": [
    {
      "tool": {
        "driver": {
          "name": "StaticGuard",
          "version": "3.4.1",
          "rules": [
            { "id": "SG001", "defaultConfiguration": { "level": "error" } }
          ]
        }
      },
      "results": [
        {
          "ruleId": "SG001",
          "ruleIndex": 0,
          "message": { "text": "Unvalidated input reaches SQL sink" },
          "locations": [
            {
              "physicalLocation": {
                "artifactLocation": { "uri": "src/db/query.rs" },
                "region": { "startLine": 42, "startColumn": 9, "endLine": 42, "endColumn": 54 }
              }
            }
          ]
        }
      ]
    }
  ]
}"#

let log: sarif_report.SarifLog = sarif_report.parse(raw)?
let issues: Vec<sarif_report.ValidationIssue> = sarif_report.validate_sarif(log)
let levels: sarif_report.LevelSummary = sarif_report.summarize_by_level(log)
let by_rule: Vec<sarif_report.RuleSummary> = sarif_report.summarize_by_rule(log)
let errors_only: sarif_report.SarifLog = sarif_report.filter_min_level(log, .Error)
```

### Zero-Allocation Streaming Scan (`@budget(max_heap_allocs: 0)`)

```blood
let raw_bytes: [u8] = raw
let summary: sarif_report.SarifSummary = sarif_report.scan_sarif_summary(raw_bytes)?
// summary.runs == 1, summary.rules == 1, summary.results == 1, summary.locations == 1
// summary.digest == sarif_report.digest_log(log)
```

### Baseline Diff & Canonical JSON Serialization

```blood
let diff: sarif_report.BaselineDiff = sarif_report.diff_baseline(baseline_log, current_log)
let compact_json: str = sarif_report.to_json(current_log)?
let pretty_json: str = sarif_report.to_json_pretty(current_log)?
```

## Coverage & Parity Matrix (vs `serde-sarif 0.8.0`)

| Area | Feature | Status | Notes |
|---|---|---|---|
| Root & Runs | `SarifLog` (`$schema`, `version = "2.1.0"`, `runs`), `Run`, `RunAutomationDetails`, `ColumnKind` | Complete | Strict `"2.1.0"` version enforcement |
| Tools & Rules | `Tool` (`driver`, `extensions`), `ToolComponent`, `ReportingDescriptor` (`defaultConfiguration`, `properties.tags`) | Complete | Zero intermediate `JsonValue` |
| Findings | `Result` (`ruleId`, `ruleIndex`, `level`, `kind`, `message`, `locations`, `relatedLocations`, `fingerprints`, `partialFingerprints`, `fixes`, `suppressions`, `rank`, `baselineState`, `guid`, `correlationGuid`, `occurrenceCount`) | Complete | Full §3.27.10 effective level resolution |
| Locations & Fixes | `Location`, `PhysicalLocation`, `ArtifactLocation`, `Region`, `ArtifactContent`, `Fix`, `ArtifactChange`, `Replacement` | Complete | Line/column, byte/char offsets, snippets, context regions |
| Execution & Files | `Invocation`, `Artifact` (`hashes`, `roles`, `contents`), `Suppression` | Complete | Deterministic `std.BTreeMap` maps |
| Streaming Scanner | `SarifStream` & `scan_sarif_summary` (`@budget(max_heap_allocs: 0)`) | Complete | Extends beyond `serde-sarif` (0 heap allocations) |
| Validation & Diff | `validate_sarif`, `summarize_by_level`, `summarize_by_rule`, `filter_min_level`, `diff_baseline` | Complete | Extends beyond `serde-sarif` |
| JSON Writer | `SarifWriter`, `to_json`, `to_json_bytes`, `to_json_pretty`, `to_json_pretty_with_indent` | Complete | Complete RFC 8259 escaping & lossless round-trip |
| Advanced SARIF | `codeFlows`, `graphs`, `stacks`, `webRequests`/`webResponses`, `inlineExternalProperties`, arbitrary `PropertyBag` extras | Phase 2 | Safely syntax-validated and skipped on parse |
| CLI Tool Converters | Clippy / clang-tidy / hadolint / shellcheck log converters | Phase 2 | Core SARIF v2.1.0 codec is complete and standalone |

## Verification

```bash
blood check
blood lint
blood test --engine vm
blood test --engine native
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `serde-sarif` 0.8.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`881082153550546891`), ABBA interleaving, and `5×` liveness gates. Full harness and all 237 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 229-sarif-report Benchmark Workload (OASIS SARIF v2.1.0 Static Analysis Report Parsing & Digester)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.367 ms/call | 1.309 ms/call | **Blood 3.56× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2200 KiB | 6016 KiB | -63% |
| **Native ELF binary** (stripped release) | 267.5 KiB | 962.8 KiB | -72% |
| **Release build time** (cold) | 3.0s | 15.9s | 5.3× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.718 ms/call | 1.139 ms/call | **Blood 1.58× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 180.8 KiB / **42.6 KiB** | 563.3 KiB / 176.8 KiB | -76% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 79.3 KiB / **36.4 KiB** | 400.7 KiB / 142.3 KiB | -74% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=36 executed=36 passed=36 failed=0 skipped=0 refused=0` (1.15s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 3.56× faster natively** (`0.367 ms` vs `1.309 ms`) and **Blood is 1.58× faster in WASM32** (-74% `Oz` gz), with `0 unsafe`, `caps: []`, -72% native ELF, and -63% Peak RSS.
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

MIT — see [`LICENSE`](LICENSE) and [`NOTICE.md`](NOTICE.md).
