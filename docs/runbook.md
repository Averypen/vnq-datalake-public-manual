# Public Runbook

This runbook describes a safe public workflow for maintaining the sanitized VNQ Datalake manual repository.

## Preconditions

- Do not include paid vendor data.
- Do not include access material.
- Do not include private cache paths.
- Do not include broker files.
- Do not include real trading logs.
- Do not include proprietary signal output.

## Local Review Commands

```bash
git status --short
find . -maxdepth 3 -type f | sort
```

## Public Safety Scan

Use a generic scan before publishing:

```bash
grep -RInE "private-home-placeholder|external-drive-placeholder|access-material-like-value|broker-client-placeholder|broker-identifier-placeholder" \
  --exclude-dir=.git \
  --exclude-dir=__pycache__ \
  .
```

## Commit Checklist

Before commit:

1. README is clear.
2. Docs are English-only.
3. Examples are synthetic.
4. No vendor data is present.
5. No private paths are present.
6. No live trading records are present.
7. No proprietary alpha is present.
