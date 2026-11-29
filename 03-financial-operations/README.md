# Financial operations – Power BI report

> **A normal-looking 2.4% refund rate hid a 9.3% spike in one category**

A three-page report for a payments team: are payments settling, where refunds and chargebacks come from, which reconciliation differences are still open and for how long, and how accurate the fraud flags are.

![Payments page: KPI cards, refund rate by month, chargeback rate by channel, failure rate by payment method and a refund heat map by merchant category and month](screenshots/payments-refunds.jpg)

## At a glance

| Measure | Value | Context |
| --- | --- | --- |
| Transactions · value | **24,000** | $2.93M in 2025 |
| Refund rate | **2.38%** | Aug 3.3%; Digital Services 9.3% |
| Open exceptions | **110** | 53 older than 60 days |
| Confirmed fraud | **37.3%** | of reviewed flags; ~63% false positives |

**Built with:** Power BI Desktop · 3 pages · 4 tables · 20 DAX measures · Heat-map matrix · Synthetic data

## Business questions

1. **Are payments settling?** Failure, refund and chargeback rates by month, channel, method and merchant category.
2. **What is still unreconciled, and how old is it?** Open exceptions aged at the snapshot date, valued in absolute and net terms.
3. **How good are the fraud flags?** Flag rate by method and channel and the share of reviewed flags confirmed as fraud.

## Report pages

### Payments & refunds

Page 1: refund trend, chargebacks by channel, failures by payment method and the heat map that exposes the August spike.

![Payments page: KPI cards, refund rate by month, chargeback rate by channel, failure rate by payment method and a refund heat map by merchant category and month](screenshots/payments-refunds.jpg)

### Reconciliation

Page 2: open exceptions by age and type, how long each type takes to resolve, and the oldest open items.

![Reconciliation page: open exceptions by age and type, median days to resolve by type, and the oldest open exceptions](screenshots/reconciliation.jpg)

### Fraud & risk

Page 3: where fraud flags fire, how often they are confirmed, and the review queue largest first.

![Fraud page: flags by reason, flag rate by payment method and channel, flags per month and the pending-review queue](screenshots/fraud-risk.jpg)

## Data model

A star schema with single-direction, one-to-many relationships, a marked date table and all measures in a `_Measures` table.

- **Fact tables:** fact_transactions, fact_reconciliation
- **Dimension tables:** dim_date, dim_region
- **Relationships:**
    - dim_date → transactions (transaction date)
    - dim_region → transactions
    - dim_date → reconciliation (opened date, active; resolved date, inactive)

## Sample DAX

**Open variance (absolute)**

```dax
Open Variance (Absolute) =
SUMX (
    FILTER ( fact_reconciliation, fact_reconciliation[status] = "Open" ),
    ABS ( fact_reconciliation[variance] )
)
```

Net variance can hide offsetting errors; the absolute sum is the amount that actually needs investigating.

**Flag precision**

```dax
Flag Precision =
DIVIDE ( [Confirmed Fraud], [Reviewed Flags] )
```

Measures how many reviewed flags were real fraud, which tells you whether the rules are tuned or just noisy.

## Key insights

- **93.0%** of payments settled; **4.1%** failed, **2.4%** were refunded and **0.6%** charged back.
- August refunds hit **3.3%**, driven by Digital Services at **9.3%**: the average hid it.
- Partner-channel chargebacks run at **1.6%**, about 3.6 times Web and Mobile.
- **110** exceptions are open (about **$45.8K** absolute); missing settlements are the largest group and slowest to close (median **17 days**).
- Only **37%** of reviewed fraud flags were confirmed; digital wallets and the Partner channel are flagged most.

## Files in this folder

- `PBI 3rd report.pbix`: the finished report. Open it in Power BI Desktop (Windows).
- `PBIP 03 Financial Operations/`: the same report as a Power BI project (PBIP). The model and every DAX measure are plain-text TMDL files you can read on GitHub.
- `data/`: the synthetic CSV files the report loads.
- `screenshots/`: the images used in this README.

To refresh the data, open the report, go to **Transform data → Edit parameters** and point **DataFolder** at the `data` folder, then click **Refresh**.

## About the data

All transactions, customers and figures are synthetic, generated to practise payments and reconciliation analysis. Snapshot date: 31 December 2025.

---

Taiwo Afolabi · [LinkedIn](https://www.linkedin.com/in/taiwo-rachael-afolabi-9455281a2) · [Portfolio](https://bit.ly/taiwo-portfolio)
