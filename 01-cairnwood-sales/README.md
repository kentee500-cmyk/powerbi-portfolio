# Cairnwood Outdoor sales – Power BI report

> **Online sales passed half of revenue in 2026, while growth slowed to 6.5%**

A three-page Power BI report for Cairnwood Outdoor, a fictional outdoor-gear retailer selling in 15 countries through online and retail channels. It compares 2024, 2025 and 2026 and takes the viewer from headline KPIs to the individual orders behind them.

![Overview page](screenshots/overview.jpg)

## At a glance

| Measure | Value | Context |
| --- | --- | --- |
| Revenue 2026 | **$17.97M** | ▲ 6.5% vs 2025 |
| Online share | **52.4%** | ▲ 4.4 pp vs 2025 |
| New category (Trail Tech) | **12.2%** | of revenue, launched Mar 2025 |
| Gross margin | **49.7%** | ▼ 0.2 pp vs 2025 |

**Built with:** Power BI Desktop · Star schema (6 tables) · 67 DAX measures · ~135,000 orders · Drill-through · Fictional data

## Business questions

1. **How are we doing?** Six KPI cards with change against last year, and monthly revenue by region against last year's line.
2. **Why do the numbers move?** Seasonality by hemisphere, growth by country, and the shift from retail to online.
3. **What is behind a number?** Right-click any country to open a hidden page listing every order line, with order and customer numbers.

## Report pages

### Overview
Six KPIs against last year, monthly revenue coloured by region with last year as a dashed line, and revenue by category and country.

![Overview page](screenshots/overview.jpg)

### Analysis
Seasonality index by hemisphere, online share, growth by country and the monthly online vs retail mix.

![Analysis page](screenshots/analysis.jpg)

### Order details (hidden drill-through)
Reached by right-clicking a country: "Orders for United States, 2026" with KPIs and every order line.

![Order details drill-through page](screenshots/order-details.jpg)

## Data model

![Star schema](screenshots/data-model.jpg)

One Sales fact table with five dimension tables (Date, Product, Country, Customer, Channel): one-to-many single-direction relationships, hidden keys, a marked date table and all measures in a separate `!Measures` table.

## What I built into the report

- **Dynamic titles:** every title is a measure, so it reads "Revenue for Europe · Footwear, 2026" when those are selected.
- **Cross-filtering:** clicking a month, region or category filters the other visuals instead of only highlighting them.
- **Synced slicers:** year, region and channel selections follow the user across pages.
- **Drill-through to orders:** a hidden page keeps all other filters and shows one row per order line.
- **Explicit measures only:** every number comes from a named, documented measure.

## Sample DAX

**Revenue YoY %**

```dax
Revenue PY =
CALCULATE ( [Revenue], SAMEPERIODLASTYEAR ( 'Date'[Date] ) )

Revenue YoY % =
DIVIDE ( [Revenue] - [Revenue PY], [Revenue PY] )
```

**Online share %**

```dax
Online Share % =
DIVIDE (
    [Online Revenue],
    CALCULATE ( [Revenue], REMOVEFILTERS ( Channel ) )
)
```

Removes the channel filter from the denominator so the share stays correct inside a channel breakdown.

## Key insights

- Revenue grew from **$15.57M** in 2024 to **$17.97M** in 2026; growth slowed from 8.4% to **6.5%** in the last year.
- Online sales reached **52.4%** of revenue in 2026, up from 43.9% in 2024.
- Trail Tech, launched in March 2025, already brings **12.2%** of revenue.
- India **(+22%)** and South Korea **(+17%)** grow fastest; Japan, France and Switzerland are flat.
- Australia and Brazil peak in December and January, the opposite of the northern markets.

## Files in this folder

- `PBI 1st report.pbix`: the finished report. Open it in Power BI Desktop (Windows).
- `Cairnwood Sales Report/`: the same report as a Power BI project (PBIP), with the model and DAX as readable TMDL files.
- `data/`: the fictional CSV files the report loads.
- `screenshots/`: the images used in this README.

## About the data

Cairnwood Outdoor and all customers, orders and figures are fictional, generated to practise realistic sales patterns.

---

Taiwo Afolabi · [LinkedIn](https://www.linkedin.com/in/taiwo-rachael-afolabi-9455281a2) · [Portfolio](https://bit.ly/taiwo-portfolio)
