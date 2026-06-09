# Validation Workflow

Validation is not a cosmetic report. It is a research control.

## Core Checks

- missing dates
- duplicate rows
- invalid OHLC relationships
- zero or negative prices
- extreme returns
- missing volume
- currency mismatch
- exchange mismatch
- symbol mapping mismatch
- suspicious corporate-action jumps
- stale data
- universe snapshot mismatch

## OHLC Rules

Basic checks:

```text
high >= max(open, close)
low <= min(open, close)
volume >= 0
close > 0
```

## Failure Handling

Validation failures should be classified:

| Severity | Meaning | Action |
|---|---|---|
| INFO | Expected metadata gap | Record only |
| WARN | Non-critical issue | Allow with flag |
| ERROR | Research integrity risk | Block affected symbol or date |
| FATAL | Dataset unusable | Block run |

## Research Rule

If validation status is not PASS or explicitly accepted WARN, the research run should not use the dataset.
