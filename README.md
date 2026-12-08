# OIC Enterprise Audit & Monitoring Framework

**Oracle Integration Cloud Gen 3 · REST orchestration · Failed-instance monitoring · Fault handling**

A documentation-based portfolio illustrating an integration monitoring and audit workflow. The design aims to consolidate failure information for a requested integration and date range, supporting troubleshooting without manual inspection of every monitoring record.

## Architecture

```mermaid
flowchart LR
 A[REST audit request] --> B[Monitoring data retrieval]
 B --> C[Record iteration and validation]
 C --> D[Error-detail retrieval]
 D --> E[Audit response mapping]
 D -. Fault .-> F[Scope and global fault handling]
```

See the [logical architecture](architecture/README.md) for the workflow and exception paths.

## Key capabilities

- REST-based monitoring request and response design.
- Monitoring record retrieval with per-record processing.
- Error-detail lookup and consolidated audit response design.
- Scope-level and global logging, notification and fault propagation.

The four [original designer screenshots](integration-design/README.md) show the configured action sequence. Exact filters, mappings and runtime behavior are not established. The record-level fault handler rethrows errors; it does not guarantee continuation.

## Documentation

| Section | Contents |
| --- | --- |
| [Integration design](integration-design/README.md) | Four original workflow screenshots |
| [Architecture](architecture/README.md) | Logical orchestration and exception paths |
| [Fault handling](fault-handling/README.md) | Configured scope/global handlers |
| [API examples](api-payloads/README.md) | Synthetic JSON contracts |
| [Testing](testing/README.md) | Two labeled simulations, actual-response observation and test matrix |
| [Technical design](documentation/technical-design.md) | Consolidated technical explanation |
| [Known limitations](documentation/known-limitations.md) | Verification backlog and confidentiality boundaries |

## Testing status

Two simulated expected-result images illustrate single and multiple failure retrieval. Neither is a verified execution. An earlier actual response returned HTTP 200 but showed an integration mismatch and empty failure fields. Correct filtering, error mapping and end-to-end functional success remain unverified.

## Confidentiality

The repository intentionally excludes company-confidential settings, internal endpoints, authentication, proprietary mappings, integration archives and runtime identifiers. The included images are design views and labeled simulations with identifying details redacted where applicable. The repository is documentation-only; publication requires authorization to share the included material.
