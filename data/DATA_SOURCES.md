# Data sources

**Official dataset:** [Antonio, de Almeida and Nunes (2019), Hotel booking demand datasets](https://pmc.ncbi.nlm.nih.gov/articles/PMC6297060/)

Read original paper (DOI 10.1016/j.dib.2018.11.126); download the combined CSV from https://raw.githubusercontent.com/rfordatascience/tidytuesday/main/data/2020/2020-02-11/hotels.csv (documented at https://github.com/rfordatascience/tidytuesday/tree/main/data/2020/2020-02-11).

**Required scope:** City Hotel only, arrival year 2016, one row per booking; use resort hotel only as optional separate comparator. Historic bookings, not current performance.

**Fields to locate:** hotel; is_canceled; arrival_date_year; arrival_date_month; lead_time; market_segment; distribution_channel; deposit_type; adr; stays_in_week_nights; stays_in_weekend_nights. These are semantic labels unless literal column names are given; record the actual headings and source sheet in the manifest.

Credit Antonio, de Almeida & Nunes (2019), DOI and TidyTuesday convenience copy; original open-access article CC BY, verify dataset/supplement terms before republishing; raw stays local. Do not commit downloaded raw data unless Mettelo has separately verified the file-level licence and permission. No personal data, scraping behind access controls or claimed client endorsement.

See [source register](SOURCE_REGISTER.md) for attribution and [manifest](metadata/SOURCE_MANIFEST.md) to record acquisition.