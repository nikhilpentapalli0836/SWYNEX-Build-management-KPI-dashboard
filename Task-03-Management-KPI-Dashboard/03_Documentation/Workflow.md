# Project Workflow Documentation

## Management KPI Dashboard – Task 03

**Developed By:** Nikhil Pentapalli  
**Domain:** Data Analytics and Business Intelligence  
**Tool:** Microsoft Power BI Desktop  
**Reporting Period:** January – May 2026

---

## 1. Workflow Objective

The objective of this workflow is to establish a systematic and reproducible process for transforming raw transactional data into an interactive management dashboard containing validated Key Performance Indicators, analytical visualizations and actionable business insights.

## 2. Phase 01 – Data Ingestion

**Input:** Original transactional CSV dataset.

**Tool:** Microsoft Power BI Desktop.

### Implementation

1. Open Microsoft Power BI Desktop.
2. Select Get Data.
3. Select Text/CSV.
4. Import the original transactional dataset.
5. Select Transform Data to open Power Query Editor.
6. Rename the imported query to Raw_Data.
7. Promote the first row as column headers.
8. Inspect the source columns and initial data types.

**Output:** Raw_Data query containing 525 records and eight source columns.

## 3. Phase 02 – Data Profiling

**Input:** Raw_Data query.

**Tool:** Power Query Editor.

### Implementation

Enable the following data profiling features:

- Column Quality
- Column Distribution
- Column Profile

Configure column profiling to evaluate the entire dataset.

Inspect the dataset for:

- Duplicate records
- Missing values
- Date conversion errors
- Inconsistent category names
- Unnecessary whitespace
- Incorrect data types

### Identified Data Quality Issues

| Issue | Record Count |
|---|---:|
| Duplicate records | 25 |
| Missing unit prices | 8 |
| Date conversion errors | 9 |
| Total excluded records | 42 |

**Output:** Identification of data quality issues requiring correction.

## 4. Phase 03 – Data Cleaning

**Input:** Raw_Data query.

### Implementation

Create a reference query named Cleaned_Data.

Perform the following transformations:

1. Remove exact duplicate records.
2. Trim unnecessary whitespace.
3. Clean text values.
4. Standardize category names using capitalization.
5. Remove applicable data errors.
6. Filter out missing unit price values.
7. Convert the date column using the English (United Kingdom) locale.
8. Remove rows containing date conversion errors.
9. Verify the cleaned dataset using column profiling.

### Data Cleaning Reconciliation

| Cleaning Stage | Remaining Records |
|---|---:|
| Original dataset | 525 |
| After duplicate removal | 500 |
| After missing unit price removal | 492 |
| After date error removal | 483 |

Data Retention Rate = (483 / 525) × 100 = 92%

**Output:** Cleaned_Data query containing 483 valid records.

## 5. Phase 04 – Data Transformation

**Input:** Cleaned_Data query.

Create a reference query named Sales_Analysis.

Add seven analytical columns using Power Query custom column functionality.

### Month

```powerquery
Date.StartOfMonth([date])
```

Purpose: Group transactions by reporting month.

### Net_Sales

```powerquery
if [returned] = 1 then 0
else [quantity] * [unit_price]
```

Purpose: Calculate net sales while excluding returned transactions.

### Total_Cost

```powerquery
if [returned] = 1 then 0
else [quantity] * [unit_cost]
```

Purpose: Calculate the cost associated with non-returned transactions.

### Gross_Profit

```powerquery
[Net_Sales] - [Total_Cost]
```

Purpose: Calculate transaction-level gross profit.

### Profit_Margin

```powerquery
if [Net_Sales] = 0 then null
else [Gross_Profit] / [Net_Sales]
```

Purpose: Calculate transaction-level profit margin while avoiding division-by-zero errors.

### Return_Flag

```powerquery
if [returned] = 1 then 1 else 0
```

Purpose: Identify returned transactions.

### Transaction_Count

```powerquery
1
```

Purpose: Support transaction count aggregation.

### Data Type Configuration

| Column | Data Type |
|---|---|
| Month | Date |
| Net_Sales | Decimal Number |
| Total_Cost | Decimal Number |
| Gross_Profit | Decimal Number |
| Profit_Margin | Percentage |
| Return_Flag | Whole Number |
| Transaction_Count | Whole Number |

Disable report loading for intermediate queries where applicable.

Select Close & Apply to load the analytical dataset.

**Output:** Sales_Analysis containing 483 records and 15 columns.

## 6. Phase 05 – Data Modelling

**Input:** Sales_Analysis table.

### Implementation

Create a Date_Table using DAX.

Configure the following date attributes:

- Date
- Year
- Quarter
- Month_Name
- Month_Number
- Month_Year
- Year_Month_Sort

Configure chronological sorting:

| Display Column | Sort Column |
|---|---|
| Month_Name | Month_Number |
| Month_Year | Year_Month_Sort |

Establish the relationship:

Date_Table[Date] → Sales_Analysis[date]

### Relationship Configuration

- Cardinality: One-to-many (1:*)
- Cross-filter direction: Single
- Relationship status: Active

Extend the date table to include June 2026 for empty-data validation, without introducing additional sales transactions.

**Output:** A structured data model supporting time-based filtering.

## 7. Phase 06 – DAX Measure Development

Create the following management KPI measures.

```dax
Total Net Sales =
SUM(Sales_Analysis[Net_Sales])
```

```dax
Total Cost =
SUM(Sales_Analysis[Total_Cost])
```

```dax
Total Gross Profit =
SUM(Sales_Analysis[Gross_Profit])
```

```dax
Gross Profit Margin =
DIVIDE([Total Gross Profit], [Total Net Sales])
```

```dax
Total Transactions =
SUM(Sales_Analysis[Transaction_Count])
```

```dax
Returned Transactions =
SUM(Sales_Analysis[Return_Flag])
```

```dax
Non-Returned Transactions =
[Total Transactions] - [Returned Transactions]
```

```dax
Return Rate =
DIVIDE([Returned Transactions], [Total Transactions])
```

### Formatting

- Financial measures: Two decimal places.
- Transaction counts: Whole numbers.
- Percentage measures: Two decimal places.
- Financial convention: Monetary Units (MU).

Gross Profit Margin is calculated using aggregated gross profit and net sales rather than averaging individual transaction margins.

**Output:** Eight management KPI measures.

## 8. Phase 07 – Dashboard Development

Create a report page named KPI Dashboard.

### Dashboard Header

Title: Management KPI Dashboard

Subtitle: Sales, Profitability & Return Analysis | Jan – May 2026

Financial note: All financial amounts are expressed in Monetary Units (MU).

### KPI Cards

Create eight individual KPI cards:

1. Total Net Sales
2. Total Cost
3. Total Gross Profit
4. Gross Profit Margin
5. Total Transactions
6. Returned Transactions
7. Non-Returned Transactions
8. Return Rate

### Analytical Visualizations

| Visual | Chart Type | Fields |
|---|---|---|
| Monthly Sales & Gross Profit Trend | Line Chart | Month_Year, Total Net Sales, Total Gross Profit |
| Regional Sales Performance | Clustered Bar Chart | Region, Total Net Sales |
| Category-wise Gross Profit | Clustered Column Chart | Category, Total Gross Profit |
| Transaction Return Analysis | Donut Chart | Returned Transactions, Non-Returned Transactions |

Add a separate card displaying Total Transactions in the centre of the donut chart.

### Visual Design

- Dark navy dashboard header.
- Light report canvas background.
- White KPI cards and chart containers.
- Blue for sales and transaction volume.
- Green for gross profit and non-returned transactions.
- Orange for returned transactions and return rate.
- Consistent spacing, alignment and typography.

**Output:** A professionally formatted management dashboard.

## 9. Phase 08 – Dashboard Interactivity

### Slicer Configuration

Create three dropdown slicers:

| Slicer | Source Field |
|---|---|
| Month | Date_Table[Month_Year] |
| Region | Sales_Analysis[region] |
| Category | Sales_Analysis[category] |

Configure the slicers to dynamically filter KPI cards and analytical visualizations.

### Reset Filters Functionality

1. Clear all slicer selections.
2. Create a bookmark representing the default dashboard state.
3. Insert a Reset Filters button.
4. Enable the button action.
5. Assign the default-state bookmark.
6. Verify that the original dashboard values are restored after filtering.

**Output:** Interactive dashboard with dynamic filtering and reset functionality.

## 10. Phase 09 – Validation and Testing

Perform functional, data quality and calculation validation.

| Test ID | Test Scenario | Observed Result | Status |
|---|---|---|---|
| TC_001 | January filter | January KPI values displayed correctly | PASS |
| TC_002 | Empty or missing-input case | Blank KPI values and empty charts displayed without errors | PASS |
| TC_003 | Invalid date constraint | Nine date error records removed | PASS |
| TC_004 | Reset Filters | Original dashboard state restored | PASS |
| TC_005 | Task 02 reconciliation | Eight KPI values matched at displayed precision | PASS |

### KPI Reconciliation

| KPI | Task 02 Excel | Task 03 Power BI |
|---|---:|---:|
| Net Sales (MU) | 6,99,180.00 | 6,99,180.00 |
| Total Cost (MU) | 4,54,517.12 | 4,54,517.12 |
| Gross Profit (MU) | 2,44,662.88 | 2,44,662.88 |
| Gross Profit Margin | 34.99% | 34.99% |
| Total Transactions | 483 | 483 |
| Returned Transactions | 39 | 39 |
| Non-Returned Transactions | 444 | 444 |
| Return Rate | 8.07% | 8.07% |

All eight KPI values reconcile at the displayed precision.

**Output:** Completed validation template and supporting screenshot evidence.

## 11. Phase 10 – Business Insights

Analyze the dashboard results to identify key business findings.

### Findings

- Total net sales reached 6,99,180 MU.
- Gross profit reached 2,44,662.88 MU.
- Overall gross profit margin was 34.99%.
- West recorded the highest regional net sales.
- South recorded the lowest regional net sales.
- Home generated the highest category-wise gross profit.
- Accessories generated the lowest category-wise gross profit.
- March recorded the highest monthly net sales.
- The overall transaction return rate was 8.07%.
- Data cleaning retained 92% of the original records.

### Recommendations

- Investigate lower sales performance in the South region.
- Review product pricing and procurement costs.
- Investigate the causes of returned transactions.
- Monitor monthly sales fluctuations.
- Improve source-level data validation.
- Establish regular management KPI monitoring.

Detailed findings are documented in business-insights.md.

**Output:** Business insights and management recommendations.

## 12. Phase 11 – Documentation and Delivery

Prepare the following project deliverables:

- Management_KPI_Dashboard.pbix
- Original source dataset
- README.md
- workflow.md
- business-insights.md
- validation-template.csv
- Final dashboard screenshot
- Validation evidence screenshots

Verify that all deliverables are accessible, correctly named and organized before submission.

**Output:** Submission-ready project package.

## 13. Workflow Summary

Raw Data → Data Profiling → Data Cleaning → Data Transformation → Data Modelling → DAX Calculations → Dashboard Development → Interactive Filtering → Validation → Business Insights → Documentation → Final Delivery

## 14. Limitations

- The dataset covers January to May 2026.
- Financial values are expressed in Monetary Units.
- Returned transactions are excluded from net sales and total cost according to the project calculation convention.
- Return reasons are unavailable.
- The analysis does not establish causal relationships.
- Regional and category chart values may be rounded.

## 15. Conclusion

The Management KPI Dashboard workflow establishes a structured approach to data ingestion, cleaning, transformation, modelling, KPI development, visualization and analytical validation.

The implementation converts 525 raw records into 483 cleaned transactions and provides an interactive dashboard containing eight validated KPIs, four analytical visualizations, three slicers and a Reset Filters feature.

The completed solution supports management reporting, financial performance monitoring and informed business decision-making.