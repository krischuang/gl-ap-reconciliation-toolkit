# Example walkthrough

`sample_gl.csv` and `sample_ap.csv` are synthetic (fictional) data — not real transactions,
not a real business. Running the toolkit against them (output in `sample_report.csv`) produces
every category the report can contain, in one small example:

| Section | Row | What it means |
|---|---|---|
| MATCHED | `BILL-2201`, `BILL-2202`, `BILL-2206` | Same reference on both sides, amount agrees — confirmed. |
| DISCREPANCY | `BILL-2203` | Same reference, but GL says 60.00 and AP says 65.00 — a real $5 gap to investigate, not auto-resolved either way. |
| SUGGESTED_MATCH | `SUP-900` / `CHK-7701` | **Different** reference numbers that happen to share an amount (750.00) and date. The toolkit does *not* claim this is a confirmed match — it's flagged for a human to check, because two different references agreeing on amount/date could be coincidence, not the same transaction. |
| UNMATCHED_GL | `BILL-2204`, `BILL-2205` | Posted in the ledger, no counterpart found in AP at all — worth checking for a missing AP entry or a timing difference. |
| UNMATCHED_AP | `BILL-2208` | Recorded in AP, nothing in the GL yet. |
| EXCLUDED_GL / EXCLUDED_AP | `BILL-2209` (both sides) | Voided on the GL side, cancelled on the AP side — correctly excluded from matching and from the unexplained-balance total, not silently included. |

The real download's SOP walks through exactly how to work a report like this to a clean
month-end sign-off.
