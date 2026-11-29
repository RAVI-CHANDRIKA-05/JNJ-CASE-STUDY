# J&J Screening Case Study - Sales & Gross Profit Visualization (Power BI)

> Assessment:To create interactive Power BI report answering three business questions on 600 rows of
> country / customer sales data (2019-2023), with documented data-quality handling.

## Business questions
1. Top 5 customers by **Sales / Gross Profit (toggle)** in each country
2. Country sales growth as a **benchmark**; classify customers above / below it
3. **Rolling 2 / 3 / 4-year sales** (user selectable) for the **US top 10** customers

## Key findings (fill in after building - 3 to 5 bullets with numbers)
1. US 2023: the top 5 customers make 9.44M, 67% of top-15 sales.
2. US 2023 growth is 17.9% as reported but −4.4% excluding the new account (1308508, 2.66M, no prior-year sales).
3. Only 4 of the US's 15 customers beat the benchmark.
4. 101234565 is the largest US customer over the last three years (7.97M) but fell to 1.32M in 2023 from 3.64M in 2022. 2642831 is rising (3-year 3.86M to 7.02M).
5. Three of the US top 10 by total sales have no sales in the latest 3-year window, so the historical top 10 isn't today's.

## Repo layout
| Path | What |
|---|---|
| `data/raw/` | Original workbook, untouched |
| `powerbi/power_query.m`, `powerbi/dax_measures.dax` | Transform + all measures |
| `dashboard/` | `.pbix` and a PDF export here |
| `screenshots/` | One PNG per page (shown below) |
| `docs/assumptions.md` | Data findings + every assumption made |

## Screenshots
(add `screenshots/page1.png`, `page2.png`, `page3.png`, `page4.png`)

## Method notes
See `docs/assumptions.md`. Data is a top-15-customer extract per country-year, so growth figures describe those
customers, not the total country.
