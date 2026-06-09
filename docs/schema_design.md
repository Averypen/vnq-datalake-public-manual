# Schema Design

The daily OHLCV schema should be explicit about adjusted versus raw prices, currencies, exchange identity, and symbol lineage.

## Minimum Daily OHLCV Schema

| Field | Type | Required | Description |
|---|---:|---:|---|
| `date` | date | yes | Trading date |
| `ticker` | string | yes | Canonical research ticker |
| `vendor_symbol` | string | yes | Symbol used by the vendor at fetch time |
| `open` | float | yes | Open price under the dataset contract |
| `high` | float | yes | High price under the dataset contract |
| `low` | float | yes | Low price under the dataset contract |
| `close` | float | yes | Close price under the dataset contract |
| `volume` | float | yes | Reported volume |
| `currency` | string | yes | Trading currency |
| `exchange` | string | yes | Listing exchange |
| `country` | string | yes | Listing country |
| `adjustment_type` | string | yes | Raw, adjusted, split-adjusted, or total-return adjusted |
| `source_vendor` | string | yes | Data source name |
| `ingested_at_utc` | timestamp | yes | Ingestion timestamp |

## A-Share Extensions

A-share research often requires additional fields:

| Field | Description |
|---|---|
| `is_suspended` | Whether the security was suspended |
| `is_st` | Whether the security had ST or similar risk treatment |
| `limit_up_price` | Daily limit-up reference price |
| `limit_down_price` | Daily limit-down reference price |
| `hit_limit_up` | Whether price touched or closed at limit-up |
| `hit_limit_down` | Whether price touched or closed at limit-down |
| `board` | Main board, STAR, ChiNext, Beijing Stock Exchange, etc. |
| `t_plus_one_restricted` | Whether same-day sell assumptions must be blocked |

## Schema Rule

Research code should fail loudly if required schema fields are missing. Silent fallback is a major source of backtest drift.
