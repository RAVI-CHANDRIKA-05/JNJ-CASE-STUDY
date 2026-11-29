# Sales & Gross Profit Visualization: Power BI Case Study

> Assessment: build an interactive Power BI report that answers three business questions on 600 rows of
> country / customer sales data (2019-2023), with documented data-quality handling.

## Business questions
1. Top 5 customers by **Sales / Gross Profit (toggle)** in each country
2. Country sales growth as a **benchmark**; classify customers above / below it
3. **Rolling 2 / 3 / 4-year sales** (user selectable) for the **US top 10** customers
> Assumptions and data-quality notes: [docs/assumptions.md](docs/assumptions.md)

## Key findings
1. **US 2023:** the top 5 customers generate 9.44M, 67% of the top-15 customers' sales.
2. **US 2023 growth** is 17.9% as reported, but -4.4% excluding the new account (1308508, 2.66M, no prior-year sales). Only 4 of the US's 15 customers beat the benchmark.
3. **101234565** is the largest US customer over the last three years (7.97M), but its sales fell to 1.32M in 2023 from 3.64M in 2022.
4. **2642831** is rising: its rolling 3-year sales grew from 3.86M to 7.02M.
5. Three of the US top 10 by total sales have **no sales in the latest 3-year window**, so the historical top 10 is not today's top 10.

## Report pages
| Page | Question | Main visuals |
|---|---|---|
| Q1 | Who are our top 5 customers by Sales or Gross Profit in each country? | Single-country bar chart, KPI cards, all-country matrix; slicers for metric, year and country |
| Q2 | Which customers are growing faster than their country, and which are slower? | Diverging bar chart (growth vs benchmark), class-mix chart, detail table, dynamic insight text |
| Q3 | Which US customers have bought the most over a rolling 2-4 years? | Rolling-sales line chart, ranked bar chart, heat-map matrix; window selector (2 / 3 / 4) |
| Notes | How were the numbers produced? | Data, cleaning and assumptions |

## Method
- **Q1:** customers are ranked within each country and year by the selected metric (`Rank in Country`); the visual shows ranks 1-5.
- **Q2:** country benchmark = total current-year sales / total prior-year sales - 1 per country and year. Each customer is classed as **Above**, **Below** or **No PY base** (prior-year sales of zero, so growth is undefined). A like-for-like benchmark that excludes customers with no prior-year base is shown where it differs.
- **Q3:** the US top 10 are the 10 customers with the highest total sales across 2019-2023. Rolling sales are the trailing 2, 3 or 4-year sum of current-year sales; incomplete windows are blank.

## Data and cleaning
- 600 rows: 8 countries x 5 years x exactly 15 customers per country-year.
- Customer set as text (it is an ID), and the long UK country name shortened to "UK".
- Rows with anomalies are **flagged, not deleted**: 19 with PY sales of zero, 1 negative PY sale, 1 with gross profit above sales, 8 with margin below 0.5%.
- No currency is given in the source, so values are shown as plain sales / gross profit.

## Assumptions and limitations
- The file is a **top-15-customer extract** per country-year, so growth figures describe those customers, not the total country.
- A customer missing from a year counts as **zero sales** in the rolling sums, so rolling figures are a lower bound.
- Customer 1308530 (24.8M in 2020 only, near-zero gross profit) is in the US top 10 by total sales; it is kept and noted on the page.
- Full details: [docs/assumptions.md](docs/assumptions.md)

## How to open
- **Power BI Desktop:** open `jnj-analytics-dashboard.pbip` (project format, readable in Git), or the `.pbix` in `dashboard/`.
- A PDF export of the report is in `dashboard/`.
- All DAX measures are in `jnj-analytics-dashboard.SemanticModel/definition/tables/`.
- You can also have a glimpse of report here ![online report](https://ravi-chandrika-05.github.io/JNJ-CASE-STUDY/)

## Repo layout
| Path | What |
|---|---|
| `jnj-analytics-dashboard.pbip` | Power BI project file |
| `jnj-analytics-dashboard.Report/` | Report definition (pages and visuals) |
| `jnj-analytics-dashboard.SemanticModel/` | Data model, DAX measures and Power Query |
| `dashboard/` | `.pbix` and PDF export |
| `data/raw/` | Original workbook, untouched |
| `screenshots/` | One PNG per page |
| [`docs/assumptions.md`](docs/assumptions.md) | Data findings and every assumption made |

## Screenshots
![Q1: Top 5 customers](screenshots/page1.png)
![Q2: Growth vs benchmark](screenshots/page2.png)
![Q3: Rolling sales](screenshots/page3.png)
![Notes](screenshots/page4.png)