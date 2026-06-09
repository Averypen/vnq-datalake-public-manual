# Folder Structure

A clean data lake separates raw vendor data, canonical normalized data, research panels, validation, and manifests.

## Public Example

```text
datalake/
  raw/
    vendor_name/
      country/
      asset_class/
        symbol/
  canonical/
    equities/
      daily_ohlcv/
        by_symbol/
        by_date/
  panels/
    equities/
      daily_ohlcv/
      tradability/
      corporate_actions/
  universe_snapshots/
    country/
      snapshot_id.json
  manifests/
    ingest/
    validation/
    research_runs/
  validation/
    reports/
    exceptions/
  metadata/
    exchanges/
    calendars/
    symbol_maps/
```

## Separation Rules

- `raw/` is append-only where practical.
- `canonical/` should follow stable schema contracts.
- `panels/` should be optimized for research consumption.
- `universe_snapshots/` should be versioned and hashed.
- `manifests/` should make runs reproducible.
- `validation/` should preserve failure evidence, not just pass/fail status.

## Anti-Pattern

Avoid mixing vendor dumps, research outputs, notebooks, and live trading logs in the same folder. That creates hidden dependencies and makes backtests hard to reproduce.
