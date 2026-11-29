# Access governance – Power BI report

> **59% of leavers lost access within 30 days, rising from 41% to 69% during the year**

A three-page Power BI report on identity and access hygiene: how quickly leavers lose their access, whether managers complete quarterly access reviews on time, and how well service accounts and sign-in methods are controlled. Built on synthetic data modelled on access-remediation work.

![Leaver access page: KPI cards, terminations by time to remove access, median days by month, open terminations by department and the list of leavers who still have access](screenshots/leaver-access.jpg)

## At a glance

| Measure | Value | Context |
| --- | --- | --- |
| Leavers in 2025 | **420** | across 12 departments |
| Removed within 30 days | **59.0%** | ▲ 41% in Q1 → 69% in Q4 |
| Still have access | **39** | 9 privileged, 15 over 90 days |
| Review completion, Q4 | **94.1%** | ▲ from 80.4% in Q1 |

**Built with:** Power BI Desktop · 3 pages · 7 tables · 22 DAX measures · Inactive relationship · Synthetic data

## Business questions

1. **How fast is access removed after someone leaves?** Time-to-removal buckets, the monthly median and an aged list of leavers who still have access.
2. **Are access reviews done on time, and do they revoke anything?** Completion and on-time rates by campaign and application, plus the revocation rate as a quality check.
3. **Are service accounts and sign-ins under control?** Expired functional IDs, owner gaps, password-only logins and spikes in blocked attempts.

## Report pages

### Leaver access

Page 1: how long access removal takes, the median by month, and every leaver who still has access, oldest first.

![Leaver access page: KPI cards, terminations by time to remove access, median days by month, open terminations by department and the list of leavers who still have access](screenshots/leaver-access.jpg)

### Access reviews

Page 2: quarterly certification campaigns, completion by application (red = critical tier) and a heat map by campaign.

![Access reviews page: completion and on-time rate by campaign, completion by application coloured by tier, and a heat map by application and campaign](screenshots/access-reviews.jpg)

### Service accounts & sign-in

Page 3: the expired service-account backlog, the shift away from password-only sign-in, and daily blocked attempts.

![Service accounts page: expired functional ID backlog, login share by authentication method, failed login rate by method and blocked attempts per day](screenshots/service-accounts-sign-in.jpg)

## Data model

A star schema with single-direction, one-to-many relationships, a marked date table and all measures in a `_Measures` table.

- **Fact tables:** fact_terminations, fact_access_reviews, fact_functional_ids, fact_functional_id_monthly, fact_auth_daily
- **Dimension tables:** dim_date, dim_department
- **Relationships:**
    - dim_date → fact_terminations (termination date, active; access-removed date, inactive)
    - dim_department → terminations, access reviews, functional IDs
    - dim_date → access reviews (due date), daily sign-ins, monthly functional-ID backlog

## Sample DAX

**% removed within 30 days**

```dax
% Removed Within 30 Days =
DIVIDE (
    CALCULATE (
        [Terminations],
        FILTER (
            fact_terminations,
            NOT ISBLANK ( fact_terminations[days_to_remove] )
                && fact_terminations[days_to_remove] <= 30
        )
    ),
    [Terminations]
)
```

Open items stay in the denominator, so a leaver who still has access counts against the target.

**Removals by removal date**

```dax
Removed by Removal Date =
CALCULATE (
    [Access Removed],
    USERELATIONSHIP ( fact_terminations[access_removed_date], dim_date[date] )
)
```

Switches to the inactive relationship to count removals in the month they happened, not the month the person left.

## Key insights

- **59.0%** of 420 leavers lost access within 30 days; the median fell from **41 days** (Q1) to **13.5 days** (Q4).
- **39** leavers still had access at year end, **9** of them privileged; Operations, Sales and Finance hold the most.
- Review completion rose every quarter, **80.4% → 94.1%**, and on-time reviews from **17%** to **83%**.
- Critical applications are reviewed least completely (**86.7%**), the opposite of what risk calls for.
- Password-only logins fell from **21.3%** to **6.7%** and fail at **6.0%**, against under 2% for MFA methods.

## Files in this folder

- `PBI 2nd report.pbix`: the finished report. Open it in Power BI Desktop (Windows).
- `PBIP 02 Access Governance/`: the same report as a Power BI project (PBIP). The model and every DAX measure are plain-text TMDL files you can read on GitHub.
- `data/`: the synthetic CSV files the report loads.
- `screenshots/`: the images used in this README.

To refresh the data, open the report, go to **Transform data → Edit parameters** and point **DataFolder** at the `data` folder, then click **Refresh**.

## About the data

All people, departments and figures are synthetic, generated to practise access-governance analysis. No employer data was used. Snapshot date: 31 December 2025.

---

Taiwo Afolabi · [LinkedIn](https://www.linkedin.com/in/taiwo-rachael-afolabi-9455281a2) · [Portfolio](https://bit.ly/taiwo-portfolio)
