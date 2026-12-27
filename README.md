# Automated Monthly Price Index Pipeline (BigQuery + Google Sheets)

## Overview
Semi-automated monthly pricing reporting pipeline that computes volume-weighted and unweighted price indices in BigQuery across e-commerce/delivery services, then feeds a Google Sheets comparison layer for cross-service and competitor benchmarking.

## Why Semi-Automated?
Due to SQL access boundaries and governance constraints (no direct cross-source import inside a single query), the workflow intentionally splits compute and reporting:
1. **BigQuery compute layer:** Extracts the prior calendar month's history via `UNNEST(last_days_detail)`, filters price outliers (`0.5x` to `2.0x` of reference price), joins 12-month volume weights, enforces minimum SKU coverage (`HAVING`), and outputs reconciled keys (`GLNxServiceKeyOPC`), regions, and base-100 indices.
2. **Google Sheets reporting layer:** Syncs the source tab via `IMPORTRANGE`, enriches rows with lookups (equivalent to `VLOOKUP`/index-match), aggregates with pivot tables (TCD), and formats clean monthly service-vs-competitor comparators.

## Key Metrics & Guardrails
- **Weighted Index (Base 100):** `SUM(price * volume) / SUM(ref_price * volume) * 100` (computed globally and on national brands `MN`).
- **Unweighted Index (Base 100):** Average unit price ratio for sanity-checking long-tail SKU drift.
- **Recomposed Revenue (`CA_recompose`):** Reference price multiplied by volume to quantify exposure.
- **Coverage Thresholds:** Minimum SKU count per store/service before publishing an index.

## Stack
- **SQL:** Google BigQuery (`UNNEST`, `SAFE_DIVIDE`, window functions, `DATE_TRUNC` / `LAST_DAY`)
- **Reporting:** Google Sheets (`IMPORTRANGE`, lookups, pivot tables, formatted comparators)

## Repository Contents
- `sql/monthly_weighted_price_index.sql` — Sanitized BigQuery extraction and index calculation query.
- `docs/architecture_flow.md` — Notes on governance trade-offs, refresh cadence, and manual formatting steps.

## Scope & Sanitization
All project identifiers, store keys, and competitor mappings are anonymized or replaced with placeholders (`mon_projet_gcp`, synthetic IDs). No proprietary data is included.
