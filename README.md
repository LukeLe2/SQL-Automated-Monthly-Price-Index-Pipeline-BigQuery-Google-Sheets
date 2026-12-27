# Automated Monthly Price Index Pipeline (BigQuery + Google Sheets)

## Overview
Semi-automated monthly pricing reporting pipeline that computes volume-weighted and unweighted price indices in BigQuery across e-commerce and delivery services, then feeds a Google Sheets comparison layer for cross-service, regional, and competitor benchmarking.

<img width="2688" height="1512" alt="Gemini_Generated_Image (1)" src="https://github.com/user-attachments/assets/10e43f28-9175-4f95-a23d-551b71193693" />


## Why Semi-Automated?
Due to SQL access boundaries and governance constraints (no direct cross-source import inside a single query), the workflow intentionally splits compute and reporting:

1. **BigQuery compute layer:** Extracts the prior calendar month's history via `UNNEST(last_days_detail)`, filters price outliers (`0.5x` to `2.0x` of reference price), joins 12-month volume weights, enforces minimum SKU coverage (`HAVING`), and outputs reconciled keys (`GLNxServiceKeyOPC`), regions, and base-100 indices.
2. **Google Sheets reporting layer:** Syncs the source tab via `IMPORTRANGE`, enriches rows with lookups (`VLOOKUP` / index-match equivalents), aggregates with pivot tables (TCD), and formats clean monthly service-vs-competitor comparators.

## Key Metrics & Guardrails
- **Weighted Index (Base 100):** `SUM(price * volume) / SUM(ref_price * volume) * 100` (computed globally and on national brands `MN`).
- **Unweighted Index (Base 100):** Average unit price ratio for sanity-checking long-tail SKU drift.
- **Recomposed Revenue (`CA_recompose`):** Reference price multiplied by volume to quantify exposure.
- **Coverage Thresholds:** Minimum SKU count per store/service before publishing an index.
<img width="2688" height="1512" alt="Gemini_Generated_Image (3)" src="https://github.com/user-attachments/assets/20571cf4-9084-4d09-9ba6-794d5df47ea5" />


## Expected Output & Executive Benchmarking
The synced reporting layer feeds two complementary views for pricing reviews:
- **Service & regional benchmark table:** Tracks SKU coverage, weighted vs. unweighted indices, and competitor variances across services.
- **Annual multi-state & trajectory view:** Combines a state-level matrix (`Q1`, `Q4`, `YoY Δ` across US states) with channel drift trajectories against scraped competitors.
<img width="2688" height="1512" alt="Gemini_Generated_Image (2)" src="https://github.com/user-attachments/assets/c69062a0-2b28-4910-a24f-adbfa072710a" />
<img width="2688" height="1512" alt="Gemini_Generated_Image (4)" src="https://github.com/user-attachments/assets/d34caa69-159f-4931-9796-999a6516da60" />



## Stack
- **SQL:** Google BigQuery (`UNNEST`, `SAFE_DIVIDE`, window functions, `DATE_TRUNC` / `LAST_DAY`)
- **Reporting:** Google Sheets (`IMPORTRANGE`, lookups, pivot tables, formatted comparators)

## Repository Contents
- `sql/monthly_weighted_price_index.sql` — Sanitized BigQuery extraction and index calculation query.
- `docs/architecture_flow.md` — Notes on governance trade-offs, refresh cadence, and manual formatting steps.

## Scope & Sanitization
All project identifiers, store keys, and competitor mappings are anonymized or replaced with placeholders (`mon_projet_gcp`, synthetic IDs). No proprietary data is included.
