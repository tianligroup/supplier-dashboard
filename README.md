# Supplier Profiling Dashboard

Supplier profiling for Invent Fortune Sdn Bhd's raw plastic purchases: volume, regularity, price against market, and payment status per supplier. Quality (yield, contamination) will be added once sorting and washing data is recorded.

The page reads live from the Google Sheet "Raw Material Procurement Data" through its read-only "Publish to web" link. Changes in the sheet appear on the dashboard within about 5 minutes.

## Sheet tabs used

| Tab | Purpose |
|---|---|
| Purchase Database | One row per purchase line |
| Supplier Mapping | Merges different spellings of the same supplier into one standard name |
| Material Mapping | Groups descriptions into material groups (PET bottle bale, PET tray, flakes, ABS and so on) |

When a new supplier spelling or description appears, the dashboard lists it under "Data notes". Add it to the mapping tab to merge it.

Keep the three tab names and do not delete and re-create the tabs: the page finds each tab by its ID (`GIDS` in `index.html`).
