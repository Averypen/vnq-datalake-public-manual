# Manifest Design

A manifest is the reproducibility contract for a data operation or research run.

## Minimum Manifest Fields

```json
{
  "run_id": "sample_run_20260101T000000Z",
  "created_at_utc": "2026-01-01T00:00:00Z",
  "operation": "incremental_update",
  "asset_class": "equity",
  "country": "US",
  "schema_version": "daily_ohlcv_v1",
  "universe_snapshot_hash": "example_hash",
  "data_root": "public_example_placeholder",
  "start_date": "2020-01-01",
  "end_date": "2025-12-31",
  "validation_status": "PASS"
}
```

## Why Manifest Matters

Without a manifest, two identical scripts can produce different research results because of:

- universe changes
- vendor corrections
- missing data repairs
- schema changes
- stale cache
- different corporate-action adjustments
- different timezone assumptions
