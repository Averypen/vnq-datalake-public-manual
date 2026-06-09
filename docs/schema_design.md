# Schema Design

Minimum daily OHLCV schema:

| Field | Type | Description |
|---|---|---|
| date | date | Trading date |
| ticker | string | Canonical ticker |
| vendor_symbol | string | Vendor-specific symbol |
| open | float | Adjusted or raw open based on dataset contract |
| high | float | Adjusted or raw high based on dataset contract |
| low | float | Adjusted or raw low based on dataset contract |
| close | float | Adjusted or raw close based on dataset contract |
| volume | float | Reported volume |
| currency | string | Trading currency |
| exchange | string | Listing exchange |
| country | string | Listing country |
