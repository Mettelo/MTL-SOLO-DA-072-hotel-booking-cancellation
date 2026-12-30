# Data acquisition and preparation

**Start with [Download and access guide](DOWNLOAD_GUIDE.md).** It contains direct/alternative source links and the data readiness gate.


**Official dataset:** [Antonio, de Almeida and Nunes (2019), Hotel booking demand datasets](https://pmc.ncbi.nlm.nih.gov/articles/PMC6297060/)

Read original paper (DOI 10.1016/j.dib.2018.11.126); download the combined CSV from https://raw.githubusercontent.com/rfordatascience/tidytuesday/main/data/2020/2020-02-11/hotels.csv (documented at https://github.com/rfordatascience/tidytuesday/tree/main/data/2020/2020-02-11).

**Required scope:** City Hotel only, arrival year 2016, one row per booking; use resort hotel only as optional separate comparator. Historic bookings, not current performance.

**Fields to locate:** hotel; is_canceled; arrival_date_year; arrival_date_month; lead_time; market_segment; distribution_channel; deposit_type; adr; stays_in_week_nights; stays_in_weekend_nights. These are semantic labels unless literal column names are given; record the actual headings and source sheet in the manifest.

## Steps
1. Open publisher landing page, select the specified file and edition using its title; download locally.
2. Confirm the licence notice and read the publisher notes. Place only local unmodified files in raw/.
3. Fill [source manifest](metadata/SOURCE_MANIFEST.md) with source URL, edition, exact filename, sheet/table, actual field mapping, size, hash, acquisition date and licence.
4. Open preview; document grain, types, missingness, exclusions and units. Follow the approved scope and keep quality counts.
5. Save cleaned data locally in processed/; export summary and quality evidence to outputs/. Do not guess missing fields or substitute an unrelated dataset.

## Data governance
Credit Antonio, de Almeida & Nunes (2019), DOI and TidyTuesday convenience copy; original open-access article CC BY, verify dataset/supplement terms before republishing; raw stays local. Do not commit downloaded raw data unless Mettelo has separately verified the file-level licence and permission. No personal data, scraping behind access controls or claimed client endorsement.

## Key validation
- Cancel flag 0/1, eligible rows reconcile, canceled <= bookings, 0–100 rates, spot-check five rows including band boundaries
- never use reservation_status as a predictor or pretend canceled booking value is realized revenue.