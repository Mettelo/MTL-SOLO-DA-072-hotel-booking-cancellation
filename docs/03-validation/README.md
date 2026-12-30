# Validation

Complete test_results.csv with actual results and source evidence. Add five manual source spot checks with source sheet/cell or record filter, expected value, observed value, difference, and status; resolve or explain mismatches. No placeholder pass statuses.

| Test | Condition | Evidence |
|---|---|---|
| T1 | Cancel flag 0/1, eligible rows reconcile, canceled <= bookings, 0–100 rates, spot-check five rows including band boundaries | Record actual value, expected condition and evidence; pass/fail/blocked |
| T2 | never use reservation_status as a predictor or pretend canceled booking value is realized revenue. | Record actual value, expected condition and evidence; pass/fail/blocked |