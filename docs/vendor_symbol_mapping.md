# Vendor Symbol Mapping

Research code should use canonical tickers. Vendor-specific symbols should be resolved only at ingestion or fetch time.

## Example

```text
canonical ticker: AAPL
vendor symbol:    AAPL.US
research cache:   AAPL
```

The public principle is:

1. keep research identity stable
2. map to vendor symbol only at fetch time
3. record both canonical and vendor symbols in the manifest
4. never let vendor naming conventions leak into core strategy logic

## Mapping Table Fields

| Field | Description |
|---|---|
| `canonical_ticker` | Stable research identifier |
| `vendor` | Data vendor name |
| `vendor_symbol` | Vendor-specific symbol |
| `exchange` | Exchange or venue |
| `country` | Listing country |
| `currency` | Trading currency |
| `valid_from` | Optional effective start date |
| `valid_to` | Optional effective end date |
| `mapping_status` | Active, deprecated, unresolved, manual review |

## Failure Modes

- vendor renames a symbol
- delisted names disappear from current listings
- country suffixes differ across vendors
- dual listings are mapped incorrectly
- ADRs are mixed with local shares
- A-share tickers are confused across Shanghai and Shenzhen
