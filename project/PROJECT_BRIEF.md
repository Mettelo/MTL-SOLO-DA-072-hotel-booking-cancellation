# Project brief — MTL-SOLO-DA-072

## Objective
Which three booking segments should the manager investigate to reduce cancellation exposure without penalising guests unfairly?

## Scope and data
**Official dataset:** [Antonio, de Almeida and Nunes (2019), Hotel booking demand datasets](https://pmc.ncbi.nlm.nih.gov/articles/PMC6297060/)

Read original paper (DOI 10.1016/j.dib.2018.11.126); download the combined CSV from https://raw.githubusercontent.com/rfordatascience/tidytuesday/main/data/2020/2020-02-11/hotels.csv (documented at https://github.com/rfordatascience/tidytuesday/tree/main/data/2020/2020-02-11).

**Required scope:** City Hotel only, arrival year 2016, one row per booking; use resort hotel only as optional separate comparator. Historic bookings, not current performance.

**Fields to locate:** hotel; is_canceled; arrival_date_year; arrival_date_month; lead_time; market_segment; distribution_channel; deposit_type; adr; stays_in_week_nights; stays_in_weekend_nights. These are semantic labels unless literal column names are given; record the actual headings and source sheet in the manifest.

## Business questions
1. Which channels have elevated cancellation rates?
2. How does rate vary across lead-time bands 0–7, 8–30, 31–90, 91+ days?
3. Which channel/lead-time group merits a policy pilot?

## Required output grain
`cancellation_summary.csv`: segment_type,segment,bookings,cancelled,cancellation_pct,baseline_pct,gap_pp. Use one row per explicitly defined comparison group/period; add source sheet or record reference where needed. Include missingness and count reconciliation in a separate quality output.

## Analytical workflow
1. Check binary flag, missing channels, lead_time >=0, filter city and 2016.
2. Retain repeated-looking rows (no unique booking ID). Create lead bands. Aggregate counts and rates by channel and band.
3. Cross-tab only groups with >=100 bookings. Check whether deposit-type patterns are confounded by channel.
4. Do not infer causation..

## Metrics
- cancellation rate = canceled bookings / all eligible bookings ×100
- booking count
- cancellation count
- rate gap (pp) vs eligible city baseline
- optionally indicative booked room-night value at risk, not lost revenue

## Required visualisations and decision
Channel rate bars with booking counts and lead-time rate chart; optional grouped heatmap for eligible cells.

Three targeted investigations or pilots with baseline cancellation rate, booking count, test metric and adverse impact guardrail; avoid promising revenue recovered.

## Out of scope
Production deployment, predictive modelling, collecting personal records, expanding to additional years without a documented need, or claiming causation. City Hotel only, arrival year 2016, one row per booking; use resort hotel only as optional separate comparator. Historic bookings, not current performance.

See [deliverables](DELIVERABLES.md) and [acceptance](ACCEPTANCE_CRITERIA.md).