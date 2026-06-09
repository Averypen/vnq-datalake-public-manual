# VNQ Datalake Public Manual

VNQ Datalake Public Manual documents a public, sanitized blueprint for building a reproducible equity research data lake.

The repository focuses on data architecture rather than proprietary alpha. It explains how a quant research data lake can separate raw vendor ingestion, canonical security identity, normalized research panels, validation reports, universe snapshots, and run manifests.

No paid vendor data, access material, private cache files, broker data, real trading logs, or local production paths are included.

## Why This Matters

Systematic research quality depends heavily on the data layer. A data lake that is not reproducible will eventually create research drift, survivorship bias, silent universe changes, and non-auditable backtest results.

This public manual demonstrates the design discipline behind:

- canonical ticker identity
- vendor-symbol mapping
- schema contracts
- data validation
- universe snapshots
- manifest-based auditability
- incremental refresh workflows
- global equity expansion planning
- market-structure-specific extensions for A-share research

## Documentation Map

| Document | Purpose |
|---|---|
| `docs/datalake_overview.md` | High-level architecture and design goals |
| `docs/folder_structure.md` | Suggested folder layout and separation of concerns |
| `docs/schema_design.md` | Daily OHLCV schema and extension fields |
| `docs/vendor_symbol_mapping.md` | Canonical ticker and vendor-symbol mapping discipline |
| `docs/update_workflow.md` | Incremental update workflow |
| `docs/validation_workflow.md` | Data quality checks and failure handling |
| `docs/manifest_design.md` | Reproducible run manifest design |
| `docs/universe_management.md` | Universe snapshots, hashes, and anti-survivorship controls |
| `docs/global_expansion_plan.md` | Roadmap from US equities to global equities and A-shares |
| `docs/runbook.md` | Operator runbook for public/synthetic workflows |

## Public Boundary

This repository intentionally excludes:

- paid vendor datasets
- private cache files
- production data roots
- access material
- broker configuration
- real orders, fills, positions, or PnL
- proprietary trading signals
- ticker-level live picks

## Example Artifacts

The `examples/` folder contains synthetic examples only:

- `sample_manifest.json`
- `sample_schema.yaml`
- `sample_universe_snapshot.json`
- `sample_validation_report.json`

## Intended Audience

This repository is designed for researchers, engineers, and reviewers who want to understand how to build a reproducible market data foundation for systematic research.
