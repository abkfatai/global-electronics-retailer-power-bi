# Validation and usage notes

## Evidence from the project

- The earlier DAX Query View inventory returned 76 measures; this predates the reporting-period display addition.
- Eight core KPI differences across six calendar years returned zero (48 checks) in the validation query.
- The 2021 sales period ended on 20 February. Comparable prior-year orders and revenue for 1 January–20 February 2020 were 1,742 and $3,490,830.05 respectively.
- User-tested navigation and slicers operated correctly in Power BI Desktop.
- Annual figures and segment outputs in the supplied CSVs were reproduced from the project's DAX Query View results. The percentages in CSVs are percentage points (e.g. 49.11 means 49.11%), not decimal fractions.

## Final package verification

- Original PBIX archive integrity check passed. The report definition has five visible pages in the expected order and two hidden measure-validation pages. The embedded data model is present.
- Original dashboard PDF contains five pages and has been visually reviewed. All pages display the period 01 Jan 2020 – 31 Dec 2020 with other slicers set to All.
- The five dashboard PNGs are rendered from the original PDF.
- Key visible headline totals agree with the 2020 annual output: $9.29M revenue, $5.45M gross profit, 58.61% margin, 4,635 orders, 3,868 customers, $2,005 AOV, 17.17% repeat rate, $2.07M online revenue and 4.03 average delivery days.
- Each of country (8 rows), category (8), brand (11), channel (2), and month (12) independently reconciles to $18,264,382.48 in 2019, $9,294,632.14 in 2020, and $8,969,750.34 in net lost revenue. Negative loss means growth offsetting the overall loss.

## Presentation notes

The Product Analysis matrix is expanded and horizontally clipped at the quantity column in the supplied static export. The 'Total Distinct Products' KPI label is ellipsized and some small treemap labels are truncated. The Delivery Analysis count cards show a rounded '1K' while the matrix gives the exact 1,071. These are minor visual issues, not a difference in the calculated metrics. The original PBIX and PDF have been preserved unchanged. For the final public presentation, consider widening the matrix area or narrowing its category column, collapsing the hierarchy for the static export, shortening the KPI label to 'Distinct Products Sold', and setting count display units to None.

## Scope and limitations

These are package-level checks plus the earlier model-output validation, not an independent audit of all source records. The final PBIX was inspected structurally; it was not opened or recalculated in a live Power BI Desktop session during packaging. The sample retailer is fictitious. The five diagnostic dimensions overlap and must not be added together. The repeat rate describes repeat purchases within the selected reporting period and is not cohort retention. Delivery coverage measures valid delivery records, not on-time delivery. 2021 is a partial year and should be compared only with equivalent 2020 dates. Recommendations are proposed actions rather than observed outcomes.

Raw source files are not included. Refreshing the PBIX may require the original source data and updated local paths. Review embedded sample customer fields and connection paths before making editable files publicly accessible.
