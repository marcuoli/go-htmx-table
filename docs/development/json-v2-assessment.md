# JSON assessment for Go 1.27.5

Issue: [#29](https://github.com/marcuoli/go-htmx-table/issues/29). Static review:
2026-12-29. The module/build requirement is Go 1.27.5; dependency versions and
checksums are unchanged. Compiler qualification passed as recorded below.
Direct v2 API migration and its behavioral comparisons remain deferred.

## Decision and official status

Use Go 1.27.5's default JSON implementation and retain the `encoding/json` API.
Defer a direct `encoding/json/v2` API migration until its contract comparisons
and affected SDK compatibility checks pass. No experiment override is added.

The [Go 1.27 release notes](https://go.dev/doc/go1.27#jsonv2) state that
`encoding/json` is backed by the v2 implementation while preserving marshaling
and unmarshaling behavior. Exact error text may differ. The v1 API remains
supported; adopting the v2 API is optional.

The exact Go 1.27.5 compiler source corroborates this:

- [`internal/buildcfg/exp.go`](https://github.com/golang/go/blob/go1.27.5/src/internal/buildcfg/exp.go)
  sets `JSONv2: true` in the baseline configuration. An empty `GOEXPERIMENT`
  inherits that default; it does not disable JSON v2.
- [`encoding/json/v2_stream.go`](https://github.com/golang/go/blob/go1.27.5/src/encoding/json/v2_stream.go)
  initializes the compatibility encoder and decoder with `DefaultOptionsV1`.
- [`encoding/json/v2_options.go`](https://github.com/golang/go/blob/go1.27.5/src/encoding/json/v2_options.go)
  documents the API defaults and migration differences, including `omitempty`.

A `goexperiment.jsonv2` build constraint alone does not establish whether an
opt-in is necessary. Go 1.27.5 enables that implementation by default. The
migration deferral concerns API semantics and consumer evidence, not access to
the v2 implementation.

## Reviewed surfaces

| Surface | Current contract and static finding | Decision |
| --- | --- | --- |
| `scripts/module-version/main.go`, release planning | `json.Encoder.Encode` writes one compact object followed by a newline. Tagged string fields are `previous`, `bump`, `tag`, `version`, in declaration order. Inputs are validated flags, not JSON. Full version/date/PR text comes from the pinned go-versioning SDK. | Preserve field names, values, order, escaping and newline. Retain v1 API. |
| Same command, `-build-info` | Encodes the SDK's `versioning.Info`: required `version`, `commit`, `build_time`; `overall_build_number` and `build_counter_id` use `omitempty`. Zero/empty counter identity means no known reservation. | Preserve empty required strings and omission of unknown counter fields; preserve positive `uint64` values and their authority ID. The query must not allocate a counter. |
| `scripts/module-version/main_test.go` | Uses `encoding/json.Unmarshal` into typed structs. Existing assertions cover selected values and invalid plans; the unallocated-counter assertion does not distinguish an omitted field from an explicit numeric zero. | Retain current tests; byte-level and field-presence comparisons are still needed before an API migration. The existing suite passes; it does not establish v2 API equivalence. |
| Table components and `queryutil` | No first-party JSON encoder/decoder calls were found in handwritten Go, the six `.templ` owners, or their six generated Go files. No first-party custom JSON methods or alternate build-tag JSON implementations were found. | No import migration or template regeneration is needed for this assessment. Dependencies' internal behavior remains part of later application qualification. |
| `scripts/build-module-version.ps1` | Writes strict `request.json` using `ConvertTo-Json` and captures the pinned SDK CLI's strict `allocation.json` and `counter-check.json`. SDK allocation, linker flags and build operations are separate from this command's planner output. | Preserve machine-readable JSON and the allocation workflow. Do not convert protocol files to JSONC. |
| Pinned go-versioning SDK | `Info` owns metadata tags. The SDK owns persisted counter authority, receipts and journals; its ledger decoder rejects unknown fields. These formats are not first-party application config. | No SDK API/schema changes. Future qualification uses isolated synthetic data and the owning SDK's checks; never migrate a live authority as a JSON experiment. |
| Configuration | No application JSON configuration reader was found. Editor settings are outside the application's wire/storage contract. | No application JSONC conversion applies. |

## Why keep the compatibility API

The SDK metadata declares `overall_build_number` as a `uint64` with `omitempty`.
The v1 API omits zero. With v2 API defaults, numeric zero is not an empty JSON
value and that same tag can emit `"overall_build_number":0`. A migration must
explicitly preserve or approve the presence/absence contract in coordination
with the SDK owner. A typed round trip that produces a zero value cannot prove
that the original field was absent.

Current successful planner payloads use tagged structs containing validated
version strings. They contain no maps, slices, nullable fields or floating-point
numbers. General JSON inputs, duplicate-name handling and case matching are not
production planner inputs. They still matter to any future decoder migration,
including SDK storage or test helpers; such changes need their own scope and
fixtures. Existing validation errors go to stderr and return failure; writer
errors propagate. No exact standard-library error-text guarantee is added.

## Compiler qualification

On 2026-12-29, the exact Go 1.27.5 compiler passed:

- Windows amd64 and 386, CGO disabled: 52 tests each, no failures or skips.
- Linux amd64, CGO enabled: 51 tests under the race detector. The PowerShell
  wrapper test was skipped because PowerShell is absent from the Linux image;
  that test passed on both Windows targets.
- Vet, module verification, helper compilation and compiler metadata checks
  on Windows and Linux; template regeneration produced identical Git content.
- Source and helper-binary govulncheck v1.11.0 scans on both platforms:
  zero findings, with scanners built using Go 1.27.5.

Both platforms used `GOTOOLCHAIN=local`, `GOWORK=off` and no experiment override.
Native Linux qualification used the official Go 1.27.5 Bookworm image pinned
to digest `sha256:d4287285014a0f2664e06158c254c19ac707abbdc2120e66cf6a5b6b6d29ed8f`.
The v1 compatibility API and SDK schemas were unchanged. These results do not
prove compatibility of a direct v2 API migration.

## Migration acceptance matrix

Existing-behavior qualification above is complete for the compiler update.
The additional comparisons below remain required before a direct v2 API migration.

| Concern | Required evidence |
| --- | --- |
| Existing behavior | Run the project's existing required Go and PowerShell checks with the exact selected compiler, target, tags and CGO settings. Record effective compiler/build metadata and experiment settings. |
| Output bytes and round trips | Compare planner and build-info goldens, declaration order, compact encoding, trailing newline and typed round trips. Check actual consumers, not only successful decoding by the same API. |
| Presence and numeric identity | Distinguish missing, null, empty and zero; preserve required empty strings, omitted unknown counter fields, positive counters, maximum `uint64` and paired authority identity. Use synthetic metadata without touching a live counter. |
| Strings and errors | Cover applicable HTML/Unicode escaping, invalid UTF-8 rejection or replacement, custom-method presence, invalid-plan output and failing writers. Account for allowed standard-library error-text differences. |
| Decoder and persisted formats | If decoder APIs or SDK storage change, compare duplicate names, case matching, unknown fields, malformed input, numeric overflow and error types using isolated SDK-approved fixtures. Preserve existing persisted data and strictness. |
| Future payload shapes | Reassess key ordering, nil/empty maps and slices, `omitempty`, custom methods and nullable fields if introduced. These shapes are absent from current first-party output. |
| Performance | Make no performance claim from this static review or the release notes. Measure representative throughput and allocations before claiming a project improvement. |

Revisit direct v2 API adoption when an authorized migration has consumer and SDK
acceptance criteria, isolated behavioral comparisons, and an independent review.
The dated Go 1.27.3 source-compatibility result in README remains historical; it
has not been rerun for this compiler-only candidate. The declared module
requires Go 1.27.5.
