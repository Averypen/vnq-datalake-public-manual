# Universe Management

Universe management controls survivorship bias and research drift.

## Required Snapshot Fields

| Field | Description |
|---|---|
| `snapshot_id` | Unique snapshot identifier |
| `created_at_utc` | Snapshot creation timestamp |
| `country` | Country or market |
| `asset_class` | Asset class |
| `tickers` | Canonical ticker list |
| `source` | Listing source or construction process |
| `filters` | Liquidity, listing, price, board, and other filters |
| `snapshot_hash` | Hash of the final universe payload |

## Why Snapshots Matter

A current universe applied to old dates creates survivorship bias. Research should distinguish:

- current universe studies
- point-in-time universe studies
- event-conditioned universe studies
- tradability-filtered universe studies

## A-Share Universe Notes

A-share research needs explicit handling of:

- ST status
- suspension
- limit-up and limit-down
- board classification
- newly listed securities
- delisting risk
- liquidity filters
