# Hotel Booking Cancellation Analysis

**MTL-SOLO-DA-072 · Mettelo Solo Project · Data Analytics · Beginner–Intermediate · 7–10 days (15–25 hours) · One participant**

## 1. What you are building

A hotel operator is experiencing cancelled bookings and wants to understand which booking circumstances are most associated with cancellations before redesigning policies.

**Decision owner:** Hotel revenue operations manager at a fictional organisation.

**Commissioned decision:** Which three booking segments should the manager investigate to reduce cancellation exposure without penalising guests unfairly?

This is a simulated professional engagement using public data, not a real client commission. No paid tools, AI model or team is required. You are responsible for analysis, validation and recommendations; no production deployment.

## 2. Start here: get the data

**Download first:** [Data download and access guide](data/DOWNLOAD_GUIDE.md) — direct file links, alternate publisher routes, exact file choices, large-file handling and first data check.

- [Combined hotel bookings CSV](https://raw.githubusercontent.com/rfordatascience/tidytuesday/main/data/2020/2020-02-11/hotels.csv)
- [File browser; click Download raw file](https://github.com/rfordatascience/tidytuesday/blob/main/data/2020/2020-02-11/hotels.csv)



**Official dataset:** [Antonio, de Almeida and Nunes (2019), Hotel booking demand datasets](https://pmc.ncbi.nlm.nih.gov/articles/PMC6297060/)

Read original paper (DOI 10.1016/j.dib.2018.11.126); download the combined CSV from https://raw.githubusercontent.com/rfordatascience/tidytuesday/main/data/2020/2020-02-11/hotels.csv (documented at https://github.com/rfordatascience/tidytuesday/tree/main/data/2020/2020-02-11).

**Required scope:** City Hotel only, arrival year 2016, one row per booking; use resort hotel only as optional separate comparator. Historic bookings, not current performance.

**Fields to locate:** hotel; is_canceled; arrival_date_year; arrival_date_month; lead_time; market_segment; distribution_channel; deposit_type; adr; stays_in_week_nights; stays_in_weekend_nights. These are semantic labels unless literal column names are given; record the actual headings and source sheet in the manifest.

**Licence and attribution:** Credit Antonio, de Almeida & Nunes (2019), DOI and TidyTuesday convenience copy; original open-access article CC BY, verify dataset/supplement terms before republishing; raw stays local. Do not commit downloaded raw data unless Mettelo has separately verified the file-level licence and permission. No personal data, scraping behind access controls or claimed client endorsement.

Read [data guidance](data/README.md) and [Getting started](project/GETTING_STARTED.md). Raw files are not included in this master repository.

## 3. Questions your work must answer

1. Which channels have elevated cancellation rates?
2. How does rate vary across lead-time bands 0–7, 8–30, 31–90, 91+ days?
3. Which channel/lead-time group merits a policy pilot?

## 4. How to complete it

1. Check binary flag, missing channels, lead_time >=0, filter city and 2016.
2. Retain repeated-looking rows (no unique booking ID). Create lead bands. Aggregate counts and rates by channel and band.
3. Cross-tab only groups with >=100 bookings. Check whether deposit-type patterns are confounded by channel.
4. Do not infer causation..

**First checkpoint:** A populated source manifest, a small filtered preview with field mapping and a manually calculated metric from the approved data. Tools: Excel/LibreOffice or Python pandas. See [local setup](project/LOCAL_BUILD_GUIDE.md).

## 5. What you must submit

| ID | Artifact | Required evidence |
|---|---|---|
| D1 | `data/metadata/SOURCE_MANIFEST.md`, `docs/01-discovery/requirements.md` | Exact files, source dates, scope, unit, cohort inclusion/exclusion, field mapping, licence, business question and stakeholder. |
| D2 | `analysis/analysis.sql`, `analysis/analysis.ipynb` or `analysis/analysis.xlsx` | Editable, repeatable preparation and calculation; retain raw data unmodified; document excluded and missing records. |
| D3 | `outputs/cancellation_summary.csv`, `outputs/data_quality.csv`, `outputs/report.pdf` or editable report | Summary columns: segment_type,segment,bookings,cancelled,cancellation_pct,baseline_pct,gap_pp. Quality table: check, input count, retained count, excluded/missing count, reason, unit. Channel rate bars with booking counts and lead-time rate chart; optional grouped heatmap for eligible cells. |
| D4 | `docs/03-validation/test_results.csv` | All 2 scenario-specific tests recorded with actual/expected, evidence and disposition. At least five traceable source spot checks; resolve material failures or explicitly block affected conclusions. |
| D5 | `docs/04-handover/recommendation.md` | Three targeted investigations or pilots with baseline cancellation rate, booking count, test metric and adverse impact guardrail; avoid promising revenue recovered. Each recommendation links to a figure/table, scope, proposed next step, owner and measure to evaluate. |
| D6 | `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md` | Exact commit/tag, artifact links, reproduction instructions, limitations, assistance disclosure. |

## 6. How you know you have finished

- cancellation rate = canceled bookings / all eligible bookings ×100
- booking count
- cancellation count
- rate gap (pp) vs eligible city baseline
- optionally indicative booked room-night value at risk, not lost revenue

- Cancel flag 0/1, eligible rows reconcile, canceled <= bookings, 0–100 rates, spot-check five rows including band boundaries.
- never use reservation_status as a predictor or pretend canceled booking value is realized revenue..

**Example (invented solely to demonstrate calculation):** Illustrative: 30 cancellations among 120 bookings =25%; baseline 20% gives +5 pp.

Success means transparent, reproducible evidence, not a predetermined finding or achieved operational benefit. If a metric is unsupported, explain why and use the bounded fallback in the brief rather than fabricate results.

## 7. Detailed project pack

| Stage | Documents |
|---|---|
| Start | [Getting started](project/GETTING_STARTED.md) · [Business case](project/BUSINESS_CONTEXT.md) · [Project brief](project/PROJECT_BRIEF.md) |
| Data | [Data guide](data/README.md) · [Source register](data/SOURCE_REGISTER.md) · [Manifest](data/metadata/SOURCE_MANIFEST.md) |
| Build | [Build guide](project/LOCAL_BUILD_GUIDE.md) · [Deliverables](project/DELIVERABLES.md) · [Repository structure](project/REPOSITORY_STRUCTURE.md) |
| Review | [Acceptance criteria](project/ACCEPTANCE_CRITERIA.md) · [Success metrics](project/SUCCESS_METRICS.md) · [Rubric](project/ASSESSMENT_RUBRIC.md) · [Traceability](project/REQUIREMENTS_TRACEABILITY.md) |
| Submit | [Submission guide](submission/SUBMISSION_GUIDE.md) · [Final template](submission/FINAL_SUBMISSION.md) |

## 8. Submit your own work

Create a personal delivery repository named `MTL-SOLO-DA-072-<your-handle>` or the assigned Mettelo repository. Follow the [contribution standard](CONTRIBUTIONS.md). Invite the designated reviewer if required; do not publish restricted materials. Tag your reviewed commit `v1.0-mettelo-submission` and submit the URL. Do not submit work to this master challenge repository.

---
**Mettelo — Built for What's Next**
