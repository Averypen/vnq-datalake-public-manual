# Update Workflow

The data lake update process should be incremental, validated, and manifest-driven.

## Standard Workflow

1. Load universe snapshot.
2. Resolve vendor symbols.
3. Fetch incremental data.
4. Store raw vendor response.
5. Normalize to canonical schema.
6. Validate OHLCV integrity and date coverage.
7. Update canonical panels.
8. Write ingest manifest.
9. Write validation report.
10. Freeze updated dataset version for research use.

## Incremental Update Discipline

Each update should record:

- start timestamp
- end timestamp
- universe snapshot hash
- requested date range
- successful symbols
- failed symbols
- validation status
- output root
- schema version

## Do Not

- silently overwrite old data without manifest
- mix research-adjusted and raw fields without labels
- update universe membership without a snapshot
- re-run historical sweeps without recording the source data root
