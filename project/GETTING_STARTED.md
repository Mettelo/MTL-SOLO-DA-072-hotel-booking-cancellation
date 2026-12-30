# Getting started — guided walkthrough

## Day 1: establish your workspace and decision
Read the [business case](BUSINESS_CONTEXT.md) and [brief](PROJECT_BRIEF.md). Create a delivery repository and clone it using GitHub Desktop or `git clone <your-delivery-repo-url>`. Copy the master templates without overwriting your existing work. Write one sentence answering what decision your analyst will support.

**Official dataset:** [Antonio, de Almeida and Nunes (2019), Hotel booking demand datasets](https://pmc.ncbi.nlm.nih.gov/articles/PMC6297060/)

Read original paper (DOI 10.1016/j.dib.2018.11.126); download the combined CSV from https://raw.githubusercontent.com/rfordatascience/tidytuesday/main/data/2020/2020-02-11/hotels.csv (documented at https://github.com/rfordatascience/tidytuesday/tree/main/data/2020/2020-02-11).

**Required scope:** City Hotel only, arrival year 2016, one row per booking; use resort hotel only as optional separate comparator. Historic bookings, not current performance.

**Fields to locate:** hotel; is_canceled; arrival_date_year; arrival_date_month; lead_time; market_segment; distribution_channel; deposit_type; adr; stays_in_week_nights; stays_in_weekend_nights. These are semantic labels unless literal column names are given; record the actual headings and source sheet in the manifest.

Save the files locally in `data/raw/`. Open a small preview first; do not try to load a huge file into a spreadsheet. Record filename, URL, release, date acquired, original column headings, unit, and licence in [source manifest](../data/metadata/SOURCE_MANIFEST.md). If a source is revised, select the specified edition or document the replacement and compare scope before continuing.

## Days 2–3: profile and prepare
Use Excel/LibreOffice or Python pandas. Read publisher notes, inspect rows, identify header/footer and total rows (for published tables), create a field mapping for hotel; is_canceled; arrival_date_year; arrival_date_month; lead_time; market_segment; distribution_channel; deposit_type; adr; stays_in_week_nights; stays_in_weekend_nights. Record the row grain and choose exactly the stated cohort. Keep the raw source unchanged and separate from your cleaned working table. Create a quality table with original, eligible, excluded and missing counts; for published tables count source cells/rows, not respondents.

## Days 4–5: compute your metrics
1. Check binary flag, missing channels, lead_time >=0, filter city and 2016.
2. Retain repeated-looking rows (no unique booking ID). Create lead bands. Aggregate counts and rates by channel and band.
3. Cross-tab only groups with >=100 bookings. Check whether deposit-type patterns are confounded by channel.
4. Do not infer causation..

Pause and calculate one metric manually before charting. Illustrative: 30 cancellations among 120 bookings =25%; baseline 20% gives +5 pp. Work from the actual data rather than the example.

## Day 6: build the charts
Channel rate bars with booking counts and lead-time rate chart; optional grouped heatmap for eligible cells. Export the table to `outputs/cancellation_summary.csv` with columns segment_type,segment,bookings,cancelled,cancellation_pct,baseline_pct,gap_pp. Provide titles, units, dates, denominator and labels; avoid visual ranking of suppressed/unsupported cells. A dashboard is optional; a clearly labelled editable analytical report is sufficient.

## Day 7: validate
1. Cancel flag 0/1, eligible rows reconcile, canceled <= bookings, 0–100 rates, spot-check five rows including band boundaries.
2. never use reservation_status as a predictor or pretend canceled booking value is realized revenue..

Complete [validation log](../docs/03-validation/test_results.csv) with actual and expected results. Re-run your calculations starting from the acquired files. If a required source is blocked, preserve the error and notify the reviewer rather than switching datasets without agreement.

## Days 8–10: communicate and submit
Three targeted investigations or pilots with baseline cancellation rate, booking count, test metric and adverse impact guardrail; avoid promising revenue recovered.

For each finding state measure, period, comparison, source row/table, caveat and next step. Finish the [submission template](../submission/FINAL_SUBMISSION.md) and tag your final work. Ask a reviewer to reproduce one result from the instructions.

## Troubleshooting
- Blank or suppressed values are not zero: leave null and report exclusions.
- If a workbook has merged headings, inspect the table notes, then select the actual header row; do not import summary totals as detail.
- If totals disagree, check dimensions, duplicate keys, units, missingness and publisher rounding before presenting a result.
- If required denominators are unavailable, use the bounded fallback in the brief, and describe conclusions that are not supported.
- For Excel alternatives use [LibreOffice Calc](https://www.libreoffice.org/discover/calc/); for Python use [pandas IO](https://pandas.pydata.org/docs/user_guide/io.html), for SQL see [DuckDB import](https://duckdb.org/docs/stable/data/overview).