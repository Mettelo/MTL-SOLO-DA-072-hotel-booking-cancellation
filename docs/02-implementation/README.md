# Implementation notes

Record actual source mapping, transformations and calculations in implementation.md.

1. Check binary flag, missing channels, lead_time >=0, filter city and 2016.
2. Retain repeated-looking rows (no unique booking ID). Create lead bands. Aggregate counts and rates by channel and band.
3. Cross-tab only groups with >=100 bookings. Check whether deposit-type patterns are confounded by channel.
4. Do not infer causation..

Paste reproducible commands/formulas, input/output counts, exclusions and metric units. Link the runnable analysis.