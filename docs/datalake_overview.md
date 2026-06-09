# Datalake Overview

The VNQ Datalake public blueprint is organized around one principle: research results must be reproducible from a known data snapshot.

A quant data lake should not be a loose folder of downloaded files. It should behave like a controlled research substrate with explicit identity, schema, lineage, validation, and manifests.

## Core Layers

```text
raw vendor layer
    ↓
canonical identity layer
    ↓
normalized OHLCV layer
    ↓
research panels
    ↓
universe snapshots
    ↓
validation reports
    ↓
run manifests
```

## Design Goals

1. **Reproducibility**  
   Every backtest should reference a known data root, date range, schema version, universe snapshot, and manifest.

2. **Auditability**  
   The system should record what was fetched, normalized, validated, and used.

3. **Vendor independence**  
   Research code should use canonical tickers. Vendor-specific symbol formats should be handled at the data ingestion boundary.

4. **No silent universe drift**  
   Each research run should pin a universe snapshot and hash.

5. **Market-structure awareness**  
   US, global, and A-share markets require different tradability fields and validation checks.

## Non-Goals

This public repository is not a data vendor, alpha model, trading system, or live execution framework.
