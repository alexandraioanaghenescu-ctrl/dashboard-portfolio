# Dashboard Portfolio | Alexandra Ghenescu

Business Intelligence and finance reporting dashboards built in Power BI and SAP Analytics Cloud.

Each project starts from a business question, uses a structured data model and ends with a dashboard that a manager can read in a few seconds.

**Tools:** Power BI (DAX, Power Query, data modelling), SAP Analytics Cloud, Excel
**Certification:** Microsoft Certified: Power BI Data Analyst Associate (PL-300)

> **Note on the data.** All figures in this portfolio are fictional sample data created for practice and demonstration. The dashboards are case studies. They do not use any company's real data and are not affiliated with or endorsed by any company.

## Projects

| # | Dashboard | Industry | Tool |
|---|---|---|---|
| 1 | [Freight Cost and Service Control](#1-freight-cost-and-service-control) | Manufacturing / logistics | Power BI |
| 2 | [Export Sales Performance](#2-export-sales-performance) | Consumer goods | Power BI |
| 3 | [Intermediary Compliance and Commission Reconciliation](#3-intermediary-compliance-and-commission-reconciliation) | Industrial / steel | Power BI |
| 4 | [Air Cargo Financial Trend](#4-air-cargo-financial-trend) | Air cargo | SAP Analytics Cloud |

---

## 1. Freight Cost and Service Control

**Business question:** Is freight spend on budget, what does one shipment cost, and which transport modes, regions and carriers deliver on time?

**Tools:** Power BI, Power Query (Excel source), DAX, date table, slicers by region and transport mode

**Pages:** Overview, Cost and Budget Control, Service and Carrier Performance

![Freight overview](freight-overview.png)

![Freight cost and budget control](freight-cost-budget.png)

![Freight service and carrier performance](freight-service-carriers.png)

**What the dashboard shows (sample data, Jan to Aug 2026)**
- YTD spend of EUR 62.5M against a EUR 61.9M budget, a variance of -1.0%.
- The last month was 0.8% under budget, so the year-to-date gap is getting smaller.
- Western Europe has the largest overspend (-2.9%), while Northern Europe is 1.6% under budget.
- Weighted on-time delivery is 92.2%. Sea freight (88.2%) and intercontinental lanes (84.5%) are the weakest.
- Road carries about 64% of all 70K shipments.

**DAX examples**
```DAX
YTD Actual Spend = TOTALYTD(SUM(Fact_Shipments[ActualCostEUR]), DateTable[Date])

YTD Budget Variance % = DIVIDE([YTD Budget] - [YTD Actual Spend], [YTD Budget])

Weighted OTD % =
DIVIDE(
    SUMX(Fact_Shipments, Fact_Shipments[OTD_pct] * Fact_Shipments[Shipments]),
    SUM(Fact_Shipments[Shipments])
)

Full-Year Run-Rate =
VAR MonthsWithData =
    CALCULATE(
        DISTINCTCOUNT(DateTable[MonthNumber]),
        FILTER(VALUES(DateTable[MonthNumber]), CALCULATE(SUM(Fact_Shipments[Shipments])) > 0)
    )
RETURN
    DIVIDE([YTD Actual Spend], MonthsWithData / 12)
```

---

## 2. Export Sales Performance

**Business question:** How are export sales doing against last year and against budget, and which countries are behind?

**Tools:** Power BI, Power Query, star schema (sales, budget and forecast facts with date, country, customer, product and category dimensions), DAX time intelligence, conditional formatting with DAX colour measures

![Export sales performance](export-sales-overview.png)

**What the dashboard shows (sample data, actuals Jan to Oct 2026, forecast Nov to Dec)**
- Net sales YTD of EUR 13.3M, up 12.7% on last year, with a gross margin of 35.7%.
- Sales are 1.3% below budget overall.
- Eastern Europe is the main gap (-6.8% vs budget), while Latin America is ahead (+1.9%).
- Country view: the Dominican Republic leads (+11.7%), Bosnia and Herzegovina is furthest behind (-19.4%).

A second page covers forecast accuracy, forecast bias by country and a price change simulation, where the user picks a price change and a price elasticity and sees the effect on net sales and gross margin.

**DAX examples**
```DAX
Net Sales LY =
VAR lad = [Last Actual Date]
RETURN
IF(
    MIN(DimDate[Date]) > lad,
    CALCULATE([Net Sales], SAMEPERIODLASTYEAR(DimDate[Date])),
    CALCULATE(
        CALCULATE([Net Sales], SAMEPERIODLASTYEAR(DimDate[Date])),
        KEEPFILTERS(DimDate[Date] <= lad)
    )
)

Var vs Budget % = DIVIDE([Var vs Budget], [Budget Net Sales (to date)])

Forecast Accuracy % = 1 - DIVIDE([Fcst Abs Error], [Actual with Fcst])

Sim Net Sales = [Net Sales] * (1 + [Price Change % Value]) * [Sim Volume Factor]
```

---

## 3. Intermediary Compliance and Commission Reconciliation

**Business question:** Which sales intermediaries have expired or pending due diligence, and do the commissions paid match what was provisioned?

**Tools:** Power BI, Power Query (data cleaning of an Excel data pack), DAX

![Intermediary and compliance overview](compliance-intermediaries.png)

![Commission provisioned vs paid](compliance-commission-reconciliation.png)

**What the dashboard shows (sample data, 2026)**
- 15 intermediaries tracked: 60% active, 20% expired, 20% pending review.
- 3 renewals are due within 60 days, and the detail table is sorted by renewal date with a risk flag.
- Commission provisioned YTD of $2,440K against $2,358K paid, with 8 rows flagged for review.
- South America shows the largest gap between provisioned and paid (-4.43%).

**DAX example**
```DAX
Active % =
DIVIDE(
    CALCULATE(COUNTROWS('Intermediary_DD_Status'), 'Intermediary_DD_Status'[DD Status] = "Active"),
    COUNTROWS('Intermediary_DD_Status')
)
```

---

## 4. Air Cargo Financial Trend

**Business question:** How have revenue, profit after tax and net margin developed over five years, and how much does each aircraft earn?

**Tools:** SAP Analytics Cloud (Stories)

![Air cargo financial trend](financial-trend.png)

**What the dashboard shows (2021 to 2025)**
- Revenue peaked in 2022 (USD 5,100M) and fell sharply in 2023 (USD 2,975M).
- Net margin dropped from 31.4% in 2022 to 9.6% in 2023, then recovered to 13.7% in 2025.
- 2025 vs 2024: revenue +2.5%, profit after tax +3.8%, net margin +0.2 percentage points.
- Revenue per aircraft went from USD 170M in 2022 to USD 114M in 2025.
