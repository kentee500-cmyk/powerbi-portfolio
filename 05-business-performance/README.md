# Business performance – Power BI report

> **Revenue grew 44.8% to $19.7M, while two large regions missed target**

A two-page report on revenue, margin and targets by region and product, plus customer churn and retention by segment and signup cohort.

![Revenue page: KPI cards, monthly revenue against target, gross margin by product, target attainment by region and revenue by segment](screenshots/revenue-targets.jpg)

## At a glance

| Measure | Value | Context |
| --- | --- | --- |
| Revenue 2025 | **$19.70M** | ▲ 44.8% vs 2024 |
| Gross margin | **49.9%** | Software 74% · Hardware 24% |
| Target attainment | **99.9%** | Ontario 96.8% · Quebec 96.5% |
| Churn rate | **37.9%** | SMB 45.6% · Enterprise 10.5% |

**Built with:** Power BI Desktop · 2 pages · 7 tables · 30 DAX measures · Time intelligence · Synthetic data

## Business questions

1. **How is revenue growing, and is it profitable?** Revenue and year-on-year growth, with gross margin by product and category.
2. **Which regions hit target?** Attainment by region against a 100% line, coloured green or red.
3. **Which customers leave, and how soon?** Churn by segment, retention at 3, 6, 9 and 12 months and tenure at churn.

## Report pages

### Revenue & targets

Page 1: revenue against target by month, margin by product, attainment by region (red = below target) and revenue by segment.

![Revenue page: KPI cards, monthly revenue against target, gross margin by product, target attainment by region and revenue by segment](screenshots/revenue-targets.jpg)

### Retention & churn

Page 2: churn by segment, retention at fixed horizons, signup cohorts and how long churned customers stayed.

![Retention page: churn by segment, retention at 3 to 12 months, a cohort retention matrix and tenure at churn](screenshots/retention-churn.jpg)

## Data model

A star schema with single-direction, one-to-many relationships, a marked date table and all measures in a `_Measures` table.

- **Fact tables:** fact_sales, fact_subscriptions, fact_targets
- **Dimension tables:** dim_date, dim_product, dim_customer, dim_region
- **Relationships:**
    - dim_date → sales (order date), targets (month)
    - dim_product → sales
    - dim_customer → sales, subscriptions
    - dim_region → sales, targets

## Sample DAX

**Revenue YoY %**

```dax
Revenue LY =
CALCULATE ( [Revenue], SAMEPERIODLASTYEAR ( dim_date[date] ) )

Revenue YoY % =
DIVIDE ( [Revenue] - [Revenue LY], [Revenue LY] )
```

Time intelligence on a marked date table, driven by the year buttons on the page.

**Retention at 6 months**

```dax
Retained at 6 Months =
COUNTROWS (
    FILTER (
        fact_subscriptions,
        fact_subscriptions[start_date] <= EDATE ( DATE ( 2025, 12, 31 ), -6 )
            && (
                ISBLANK ( fact_subscriptions[end_date] )
                    || fact_subscriptions[end_date] > EDATE ( fact_subscriptions[start_date], 6 )
            )
    )
)
```

Only customers old enough to have reached six months are counted, so newer cohorts do not distort the rate.

## Key insights

- Revenue grew from **$13.6M** to **$19.7M** (+44.8%) at a **49.9%** gross margin.
- Software earns **74%** margin against **35%** for Services and **24%** for Hardware, so product mix drives profit.
- Overall attainment of **99.9%** hides Ontario (**96.8%**) and Quebec (**96.5%**) missing target.
- **569** of 1,500 customers churned; about **31%** of churn happens in the first three months.
- 12-month retention is **71.6%** for SMB against **95.0%** for Enterprise: onboarding is the place to start.

## Files in this folder

- `PBI 5th report.pbix`: the finished report. Open it in Power BI Desktop (Windows).
- `PBIP 05 Business Performance/`: the same report as a Power BI project (PBIP). The model and every DAX measure are plain-text TMDL files you can read on GitHub.
- `data/`: the synthetic CSV files the report loads.
- `screenshots/`: the images used in this README.

To refresh the data, open the report, go to **Transform data → Edit parameters** and point **DataFolder** at the `data` folder, then click **Refresh**.

## About the data

All customers, orders and figures are synthetic, generated to practise revenue and retention analysis. Snapshot date: 31 December 2025.

---

Taiwo Afolabi · [LinkedIn](https://www.linkedin.com/in/taiwo-rachael-afolabi-9455281a2) · [Portfolio](https://bit.ly/taiwo-portfolio)
