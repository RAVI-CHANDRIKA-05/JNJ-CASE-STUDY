# Assumptions & data-quality log
Fill in / edit after you decide. Every one of these should be visible on a dashboard "Notes" page.

## Data facts found during profiling
- 600 rows = 8 countries x 5 years (2019-2023) x exactly **15 customers**. The file looks like a *top-15 extract*, so
  "country growth" here is the growth of the top-15 customers, not the whole country.
- `Customer` is a numeric ID (212 unique, none shared across countries) -> treat as text.
- UK country name is very long -> shortened to "UK".
- `PY Sale` of a year does NOT equal prior-year `CY Sale` for the same customer (0 of 355 matchable rows) -> PY and CY
  are independent fields; do not rebuild PY from CY.
- 19 rows with PY Sale = 0 (13 in Italy). Growth is undefined for them -> "No PY base".
- 1 row with negative PY Sale (Italy 2022, customer 20868078, also ~0 GP).
- 1 row with GP > Sale (France 2021, customer 18744214).
- 8 rows with near-zero margin (<0.5%), e.g. US 2020 customer 1308530: sales 24.8M, GP 4.2K.
- Italy 2021/2022 country growth is 626% / 281% (many new customers with PY = 0) -> benchmark distorted.
- US 2023: reported growth 17.9% but like-for-like (PY > 0 only) is -4.4%.

## Decisions (change if you disagree, but state them)
| Topic | Default | Why |
|---|---|---|
| Rows with anomalies | Kept, flagged | Deleting hides information; show a toggle if needed |
| Country benchmark | SUM(CY)/SUM(PY)-1 (sales-weighted) | Matches "country-level sales growth" literally |
| Customer with PY = 0 | "No PY base", not Above/Below | Growth undefined |
| Year for Q1/Q2 | Slicer, default 2023 | One year at a time avoids mixing periods |
| Q3 cohort | Top 10 US customers by total CY sales 2019-2023 | Stable set across the chart |
| Q3 window | Trailing N-year **sum** of CY Sale; incomplete windows blank | Avoids misleading partial sums |
| Missing year for a customer | Counts as 0 sales in the rolling sum | Customer not in top-15 that year |
