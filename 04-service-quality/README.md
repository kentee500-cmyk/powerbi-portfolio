# Service and quality – Power BI report

> **Two releases that let defects through explain the June and October ticket spikes**

A two-page report that links customer support to software releases: whether tickets are resolved within target times, what drives volume, how well each monthly release was tested, and how support load rises in the week after a release.

![Support page: tickets by month and root cause, SLA met by severity, tickets by root cause and SLA met by month](screenshots/support-sla.jpg)

## At a glance

| Measure | Value | Context |
| --- | --- | --- |
| Tickets in 2025 | **6,000** | June 726 · October 672 |
| SLA met | **62.9%** | P1 tickets lowest at 57.1% |
| Defect escape rate | **7.3%** | 38 of 524 found in production |
| CSAT, SLA met vs missed | **4.23** | vs 3.00 when missed |

**Built with:** Power BI Desktop · 2 pages · 6 tables · 17 DAX measures · Calculated columns · Synthetic data

## Business questions

1. **Are we meeting resolution targets?** SLA met by severity and month, with satisfaction compared for met and missed tickets.
2. **What drives ticket volume?** Root causes by month, with product-defect tickets driving the spikes.
3. **Which releases let defects through?** Escapes by release and test fail rates by module, linked to tickets after each release.

## Report pages

### Support & SLA

Page 1: ticket volume by root cause, SLA by severity and the monthly SLA trend.

![Support page: tickets by month and root cause, SLA met by severity, tickets by root cause and SLA met by month](screenshots/support-sla.jpg)

### Release quality

Page 2: defects by release, the module heat map that pinpoints Billing in June, and ticket load in the days after each release.

![Release quality page: defects by release split by test cycle and production, a fail-rate heat map by module and release, days to fix by severity and tickets per weekday after a release](screenshots/release-quality.jpg)

## Data model

A star schema with single-direction, one-to-many relationships, a marked date table and all measures in a `_Measures` table.

- **Fact tables:** fact_tickets, fact_test_runs, fact_defects
- **Dimension tables:** dim_date, dim_module, dim_release
- **Relationships:**
    - dim_date → tickets (created date)
    - dim_module → tickets, test runs, defects
    - dim_release → test runs, defects

## Sample DAX

**SLA met %**

```dax
SLA Met =
COUNTROWS (
    FILTER (
        fact_tickets,
        NOT ISBLANK ( fact_tickets[resolution_hours] )
            && fact_tickets[resolution_hours] <= fact_tickets[sla_target_hours]
    )
)

SLA Met % = DIVIDE ( [SLA Met], [Resolved Tickets] )
```

Each ticket is compared with its own severity target, and unresolved tickets are left out of the rate.

**Days since release (calculated column)**

```dax
Latest Release Date =
VAR _created = fact_tickets[created_date]
RETURN
    MAXX (
        FILTER ( dim_release, dim_release[release_date] <= _created ),
        dim_release[release_date]
    )
```

Ties every ticket to the most recent release, so support load can be measured by days since go-live.

## Key insights

- **62.9%** of resolved tickets met SLA, improving from **59.6%** in H1 to **66.2%** in H2.
- The most urgent tickets are missed most: P1 at **57.1%** against P4 at **65.9%**.
- Billing failed **10%** of tests in the June release and Access & Security **6%** in October; the all-module rate barely moved.
- Weekdays in the first week after a release see about **35** tickets a day, against about **16** later on.
- About **40%** of tickets are configuration or user error: guidance would cut volume.

## Files in this folder

- `PBI 4th report.pbix`: the finished report. Open it in Power BI Desktop (Windows).
- `PBIP 04 Service Quality/`: the same report as a Power BI project (PBIP). The model and every DAX measure are plain-text TMDL files you can read on GitHub.
- `data/`: the synthetic CSV files the report loads.
- `screenshots/`: the images used in this README.

To refresh the data, open the report, go to **Transform data → Edit parameters** and point **DataFolder** at the `data` folder, then click **Refresh**.

## About the data

All tickets, releases and figures are synthetic, generated to practise support and release-quality analysis. Snapshot date: 31 December 2025.

---

Taiwo Afolabi · [LinkedIn](https://www.linkedin.com/in/taiwo-rachael-afolabi-9455281a2) · [Portfolio](https://bit.ly/taiwo-portfolio)
