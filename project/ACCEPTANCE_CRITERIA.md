# Acceptance criteria

| Test | Pass condition | Evidence |
|---|---|---|
| T1 | Cancel flag 0/1, eligible rows reconcile, canceled <= bookings, 0–100 rates, spot-check five rows including band boundaries | Record actual value, expected condition and evidence; pass/fail/blocked |
| T2 | never use reservation_status as a predictor or pretend canceled booking value is realized revenue. | Record actual value, expected condition and evidence; pass/fail/blocked |

| Gate | Pass condition |
|---|---|
| A1 | Approved public source edition and licence notice recorded; real data, no fabricated rows. |
| A2 | Exact cohort and field mappings documented; analysis reruns from original data and yields the same summary. |
| A3 | Required summary CSV includes `segment_type,segment,bookings,cancelled,cancellation_pct,baseline_pct,gap_pp` (unsupported optional values null with reason). |
| A4 | Channel rate bars with booking counts and lead-time rate chart; optional grouped heatmap for eligible cells. Report figures agree with summary; charts label scope, periods and measures. |
| A5 | Three targeted investigations or pilots with baseline cancellation rate, booking count, test metric and adverse impact guardrail; avoid promising revenue recovered. |
| A6 | Final submission and contribution disclosure complete; no raw or personal data published without permission. |

Failed material gates prevent sign-off. Blocked tests must state why; revise or constrain conclusion accordingly. Do not mark tests as passed in advance.