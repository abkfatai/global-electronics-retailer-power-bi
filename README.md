# Global Electronics Retailer | Power BI Business Intelligence Project

**Abdulfatai Abdulkadiri · Optimal Insight**  
**Project type:** Independent data analytics portfolio case study  
**Tools:** Power BI Desktop, Power Query, DAX, DAX Query View  
**Dataset coverage:** 1 January 2016 – 20 February 2021  
**Dashboard preview:** 1 January – 31 December 2020; all other slicers set to All

## Start here

![Executive Overview — 2020](02_Dashboard/01_Executive_Overview.png)

- **Recruiters:** [One-page case study](03_Business_Reports/Global_Electronics_Retailer_Recruiter_Summary.pdf)
- **Dashboard:** [Five-page PDF](02_Dashboard/Global%20Electronics%20Retailer%20Analysis.pdf)
- **Analysts:** [full insights report](03_Business_Reports/Optimal_Insight_Global_Electronics_Business_Insights.pdf)

## Executive summary

This project transforms a multi-table retail practice dataset into an interactive, five-page business intelligence report covering commercial performance, profitability, customer behaviour and delivery efficiency.

The central diagnostic question was: **What drove the $8.97 million revenue decline in 2020, and which areas should management prioritise for recovery?**

The findings indicate a pronounced reduction in order volume rather than a collapse in gross profit margin. A sequential revenue bridge attributes approximately 99.71% of the net revenue loss to fewer orders, with the remaining 0.29% associated with the change in average order value. This is an arithmetic decomposition, not proof of the root cause.

## Dataset and scope

- **Dataset:** [Global Electronics Retailer — Maven Analytics Data Playground](https://mavenanalytics.io/data-playground/global-electronics-retailer).
- **Original source:** Microsoft, as credited by Maven Analytics.
- **Licence:** Public domain, as listed by the dataset publisher.
- **Data domains:** Sales transactions, products, customers, stores and exchange rates.
- **Coverage:** Eight customer countries, eight product categories and eleven brands in the 2019–2020 diagnostic analysis.
- **Currency:** USD for reported monetary metrics.
- **Coverage limitation:** 2021 ends on 20 February, so it was treated as a partial year and compared with the same dates in 2020.

The underlying retailer is fictitious. This project is an analytical case study rather than an engagement for a real client.

## Business objectives

1. Monitor revenue, gross profit, margins, order volume and average order value.
2. Evaluate product performance by category, brand and individual product.
3. Identify major markets and assess customer behaviour and repeat purchasing.
4. Compare in-store and online sales performance.
5. Measure delivery efficiency and investigate changes in operational performance.
6. Diagnose the annual revenue decline and propose prioritised management actions.

## Dashboard architecture

| Report page | Business purpose |
|---|---|
| Executive Overview | Monitor high-level financial, sales and customer indicators; compare revenue trends and key business segments. |
| Sales Performance | Examine revenue, profitability, year-over-year and month-over-month trends, quarterly comparisons and sales channels. |
| Product Analysis | Assess category revenue, brand profit contributions, top products (including ties), margins and product hierarchy. |
| Customer Analysis | Track active customers, revenue per customer, repeat purchases, orders per customer, customer geography and gender. |
| Delivery Analysis | Evaluate valid online delivery duration, online order volume, online revenue, delivery trends and country-level performance. |

Common year, month, country, category and brand slicers support consistent exploration. Report navigation, tooltips, KPI comparisons and conditional formatting are used to improve clarity. Two internal measure-validation pages support quality checks.

## Technical implementation

- **Data preparation:** Imported and transformed source tables in Power Query, reviewed data types and date values, and prepared monetary fields for consistent reporting.
- **Data modelling:** Built relationships between transaction data and supporting customer, product, store and calendar tables; incorporated exchange-rate data for USD measures.
- **DAX development:** Calculated core business KPIs, time-intelligence comparisons, repeat-customer measures, channel measures and delivery metrics. The measure inventory at the validation stage contained 76 measures, including validation measures; the reporting-period display was added afterwards.
- **Reporting:** Designed five interactive analytical pages with consistent navy and teal Optimal Insight branding, dynamic filters, KPI cards, trend charts, ranking visuals and performance matrices.
- **Diagnostic analysis:** Used temporary DAX Query View measures to rank 2019–2020 revenue losses by country, category, brand, channel and month without adding unnecessary permanent measures.

## Key performance metrics

| Metric | Recorded reporting period |
|---|---:|
| Sales revenue | $55,755,479.59 |
| Gross profit | $32,662,688.38 |
| Weighted gross profit margin | 58.58% |
| Sum of annual distinct-order counts | 26,326 |
| Units sold | 197,757 |
| Online revenue | $11.40M |

*Reporting period includes the partial 2021 data. Gross profit margin is total gross profit divided by total revenue, not an average of annual percentages. The order figure is the sum of annual distinct-order counts.*

## Diagnostic findings

2019 revenue of $18.26M decreased to $9.29M in 2020, a **49.11% decline**. Annual orders decreased from 9,083 to 4,635 (48.97%) while gross margin remained broadly stable at 58.57% and 58.61%, respectively.

| Dimension | Highest absolute contribution | Net revenue loss | Share of annual net loss |
|---|---|---:|---:|
| Country | United States, United Kingdom, Germany | $6.92M | 77.17% |
| Category | Computers and Home Appliances | $4.89M | 54.48% |
| Brand | Adventure Works, Contoso, Wide World Importers | $5.25M | 58.53% |
| Channel | In-store | $7.13M | 79.50% |
| Time | July–December | $7.76M | 86.53% |

These five perspectives overlap and must not be summed together.

Other notable findings:

- The annual repeat-customer rate fell from 30.14% in 2019 to 17.17% in 2020. This is repeat purchasing within the selected period, not cohort retention.
- Mean valid online delivery time improved from 7.17 days in 2016 to 4.03 days in 2020.
- Online revenue share rose from 21.40% to 22.27% in 2020, despite a 47.04% decline in absolute online revenue.
- For 1 January–20 February, 2021 revenue declined 70.23% against the equivalent 2020 period.

## Recommended business actions

| Priority | Recommendation | Suggested measurement |
|---|---|---|
| 1 | Diagnose priority market/category/brand overlaps and underlying order drivers. | Incremental orders, gross profit and segment revenue. |
| 2 | Test targeted win-back and repeat-purchase campaigns. | Repeat purchasing, incremental orders and incremental gross profit compared with a control group. |
| 3 | Test demand recovery across stores and online channels without indiscriminate discounting. | Order volume, AOV and gross margin. |
| 4 | Review SKU demand, assortment and availability, particularly Computers and Home Appliances. | Stock availability, SKU margins and order contribution. |
| 5 | Investigate second-half weakness and develop quarterly recovery plans. | Like-for-like revenue trends and seasonality. |
| 6 | Maintain average delivery duration at or below the five-day target while adding an on-time delivery metric. | Delivery duration, on-time rate and exceptions. |

## Validation and analytical integrity

- Reconciled eight core measures across six reporting years: 48 annual checks, all differences zero at the selected precision.
- Reviewed the 76-measure inventory and valid statuses at the earlier validation stage.
- Verified the 2021 calendar cutoff and like-for-like prior-year comparison.
- Reconciled each of the five diagnostic exports to 2019 revenue of $18,264,382.48, 2020 revenue of $9,294,632.14 and a net loss of $8,969,750.34.
- Tested navigation, report slicers, visual interactions and selected KPI values in Power BI Desktop.

Validation is based on the model outputs and reconciliation tests, not independent auditing of the original source records.

## Limitations

The case study identifies where and when revenue declined, but it does not establish causal explanations. Inventory levels, marketing spend, footfall, traffic and other operational evidence would be required to investigate root causes. Delivery coverage measures valid delivery observations, not orders delivered within a promised time. Proposed actions and targets are recommendations, not implemented or guaranteed outcomes.

## Portfolio deliverables

| File | Description |
|---|---|
| Editable Power BI report (PBIX) | Available on request, subject to review of embedded source data and connection paths. |
| [Dashboard PDF](02_Dashboard/Global%20Electronics%20Retailer%20Analysis.pdf) | Original five-page static export, filtered to 2020. |
| [Business insights report](03_Business_Reports/Optimal_Insight_Global_Electronics_Business_Insights.pdf) | Comprehensive 13-page diagnostic analysis, recommendations and limitations. |
| [Recruiter summary](03_Business_Reports/Global_Electronics_Retailer_Recruiter_Summary.pdf) | One-page case study. |
| [Annual KPIs](04_Validation/Annual_KPIs.csv) | Six-year summary with 2021 explicitly marked as partial. |
| [Revenue decline diagnostic](04_Validation/Diagnostic_Revenue_Decline.csv) | 41 segment rows, across five independent analytical perspectives. |
| [Validation and usage notes](04_Validation/Validation_and_Usage.md) | Package verification, definitions and caveats. |

### Dashboard gallery

| Page | Image |
|---|---|
| 1. Executive Overview | [View PNG](02_Dashboard/01_Executive_Overview.png) |
| 2. Sales Performance | [View PNG](02_Dashboard/02_Sales_Performance.png) |
| 3. Product Analysis | [View PNG](02_Dashboard/03_Product_Analysis.png) |
| 4. Customer Analysis | [View PNG](02_Dashboard/04_Customer_Analysis.png) |
| 5. Delivery Analysis | [View PNG](02_Dashboard/05_Delivery_Analysis.png) |


### How to use

The editable PBIX is available on request after review; use Microsoft Power BI Desktop on Windows to explore the model and slicers. The PDF and PNGs can be viewed without Power BI. The original source datasets are not bundled; refreshing Power Query may require downloading the source data from the linked dataset and updating file paths.


## Author

**Abdulfatai Abdulkadiri | Optimal Insight**  
Data analytics portfolio project | Retail analytics, business intelligence and diagnostic analysis
