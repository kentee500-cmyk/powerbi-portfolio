# GRC control assurance – Power BI report

> **Control effectiveness rose from 59% to 84% in 2025, but access and vendor controls still fail**

A four-page governance, risk and compliance (GRC) report for a fictional mid-sized financial-services company. It brings the four things an IT risk or audit team tracks into one place: control testing, the risk register, audit findings and quarterly user access reviews. Every control is mapped to **NIST CSF 2.0**, **ISO/IEC 27001:2022 Annex A**, **SOX ITGC domains** and **SOC 2 trust services criteria**, so one test result can answer "how are we doing against each framework?"

![Control health page](screenshots/control-health.jpg)

## At a glance

| Measure | Value | Context |
| --- | --- | --- |
| Control effectiveness | **72.0%** | of 125 tests; 58.6% in Q1 → 83.8% in Q4 |
| Key controls not effective | **5** | in their latest test (3 IAM, 2 vendor risk) |
| Risk reduction from controls | **46.3%** | total residual score vs inherent score |
| Open audit findings | **27** | 13 past due; median 84 days to close |
| Access review completion | **87.2%** | 78.6% in Q1 → 92.6% in Q4 |
| SoD conflicts resolved | **69.8%** | of 53 found in access reviews |

**Built with:** Power BI Desktop · DAX · Power Query (M) · PBIP/TMDL · 5 CSV tables + date table

## Business questions

1. **Are our controls working?** Share of control tests rated Effective, by quarter, framework function and control owner.
2. **Which key controls failed, and where do they map?** Controls not effective in their latest test, with their NIST CSF, ISO 27001, SOC 2 and ITGC references.
3. **Where is our biggest residual risk?** A likelihood × impact heat map of open risks after controls, and how much each risk category is reduced.
4. **Are audit findings being fixed on time?** Open, overdue and aged findings by source, severity and owner team.
5. **Are access reviews (an ITGC key control) done properly?** Completion, on-time rate, revocation rate and segregation-of-duties (SoD) conflicts by application.

## Report pages

### Control health

Control testing results for 37 controls. KPIs, effectiveness by quarter and by NIST CSF function, a heat map by control owner, and the list of controls that were not effective in their latest test with their framework mapping.

![Control health page](screenshots/control-health.jpg)

### Risk register

30 IT and security risks scored 1–5 for likelihood and impact, before (inherent) and after (residual) controls. A colour-coded residual heat map (green low → red critical), inherent vs residual score by category, and the open-risk register sorted by residual score.

![Risk register page](screenshots/risk-register.jpg)

### Findings & remediation

86 findings from control testing, internal audit, the external SOC 2 audit, penetration tests and regulatory review. Findings raised vs closed each month, open findings by age and owner, and the overdue list.

![Findings and remediation page](screenshots/findings-remediation.jpg)

### Access reviews & SoD

Quarterly user access review (UAR) campaigns for 8 in-scope applications: completion and on-time rate, completion by application and tier, SoD conflicts found vs resolved, and a completion heat map.

![Access reviews and SoD page](screenshots/access-reviews-sod.jpg)

## Data model

A star schema with single-direction, one-to-many relationships, a marked date table and all measures in a `_Measures` table.

- **Fact tables:** fact_control_tests, fact_risks, fact_findings, fact_access_reviews
- **Dimension tables:** dim_control (the control library with framework mapping), dim_date
- **Relationships:**
    - dim_control → control tests, risks, findings (control ID)
    - dim_date → control tests (test date), findings (opened date, active; closed date, inactive), access reviews (due date)

## Sample DAX

**Control effectiveness**

```dax
Control Effectiveness % =
DIVIDE (
    CALCULATE ( COUNTROWS ( fact_control_tests ), fact_control_tests[result] = "Effective" ),
    COUNTROWS ( fact_control_tests )
)
```

The headline assurance metric: the share of control tests with no exceptions.

**Key controls not effective in their latest test**

```dax
Is Latest Test =  -- calculated column
IF (
    fact_control_tests[test_date]
        = CALCULATE ( MAX ( fact_control_tests[test_date] ), ALLEXCEPT ( fact_control_tests, fact_control_tests[control_id] ) ),
    1, 0
)

Key Controls Not Effective =
CALCULATE (
    DISTINCTCOUNT ( fact_control_tests[control_id] ),
    fact_control_tests[Is Latest Test] = 1,
    fact_control_tests[result] <> "Effective",
    dim_control[key_control] = "Y"
)
```

Auditors care about the current state of key controls, so this looks only at each control's most recent test.

**Risk reduction**

```dax
Risk Reduction % =
1 - DIVIDE ( SUM ( fact_risks[Residual Score] ), SUM ( fact_risks[Inherent Score] ) )
```

How much of the inherent risk score the controls remove.

**Findings closed (inactive relationship)**

```dax
Findings Closed =
CALCULATE (
    CALCULATE ( COUNTROWS ( fact_findings ), fact_findings[Status] = "Closed" ),
    USERELATIONSHIP ( fact_findings[closed_date], dim_date[date] )
)
```

Counts closures in the month they closed, so the "raised vs closed" chart compares like with like.

## Key insights

- Control effectiveness improved every quarter, from 58.6% to 83.8%, but Govern and Respond are the weakest NIST CSF functions (60.0% effective).
- 5 key controls were not effective in their latest test: new-user approval, leaver access removal and the quarterly access review (IAM), plus vendor onboarding assessment and SOC 2 report review. These map to SOX ITGC "Access to programs & data" and SOC 2 CC6 / CC9, so they would likely become audit findings.
- Third-party risk is the least reduced of the mitigated categories (25%). A critical-vendor breach is the only Critical residual risk, and its treatment is past its target date.
- 27 findings are open and 13 are overdue; Vendor Management owns 6 of the overdue ones. Only 54.2% of closed findings closed by their due date.
- Access review completion rose from 78.6% to 92.6% and SoD conflicts resolved rose from 42.9% to 92.9%. Critical applications (Payments Hub, Claims System) are the least complete.

## Files in this folder

- `PBIP 06 GRC Control Assurance/`: the report as a Power BI project (PBIP). The model and every DAX measure are plain-text TMDL files you can read on GitHub.
- `data/`: the synthetic CSV files the report loads.
- `screenshots/`: the images used in this README.

To refresh the data, open the report, go to **Transform data → Edit parameters** and point **DataFolder** at the `data` folder, then click **Refresh**.

## About the data

All data is synthetic, generated for this portfolio for a fictional company. None of it comes from any employer. Snapshot date: 31 December 2025.

---

Taiwo Afolabi · [LinkedIn](https://www.linkedin.com/in/taiwo-rachael-afolabi-9455281a2) · [Portfolio](https://bit.ly/taiwo-portfolio)
