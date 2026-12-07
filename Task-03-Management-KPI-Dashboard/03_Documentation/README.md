# Management KPI Dashboard – Task 03

## 1. Project Overview

The Management KPI Dashboard is an interactive business intelligence solution developed using Microsoft Power BI to analyze sales performance, profitability, regional sales, product category performance and transaction returns.

The dashboard transforms raw transactional data into meaningful Key Performance Indicators (KPIs) and actionable business insights to support management decision-making.

## 2. Project Objectives

- Clean and transform raw transactional data.
- Develop a structured data model.
- Implement accurate KPI calculations using DAX.
- Design an interactive and professional management dashboard.
- Analyze monthly, regional and category-wise business performance.
- Monitor transaction returns and profitability.
- Validate dashboard calculations against Task 02 Excel analysis.
- Provide actionable business recommendations.

## 3. Tools and Technologies

| Tool | Purpose |
|---|---|
| Microsoft Power BI Desktop | Dashboard development |
| Power Query | Data cleaning and transformation |
| DAX | KPI calculations |
| Microsoft Excel | KPI reconciliation and validation |
| CSV | Source data format |
| Markdown | Project documentation |

## 4. Dataset Overview

The dataset contains transactional sales records covering January to May 2026.

| Column | Description |
|---|---|
| order_id | Unique order identifier |
| date | Transaction date |
| region | Geographical sales region |
| category | Product category |
| quantity | Number of units |
| unit_price | Selling price per unit |
| unit_cost | Cost per unit |
| returned | Transaction return indicator |

Return indicator:

- 0 – Non-returned transaction
- 1 – Returned transaction

All financial amounts are expressed in Monetary Units (MU).

## 5. Data Cleaning and Transformation

The following data cleaning operations were performed using Power Query:

- Removed exact duplicate records.
- Trimmed unnecessary spaces.
- Cleaned text values.
- Standardized category names.
- Assigned appropriate data types.
- Removed records containing missing unit prices.
- Converted transaction dates using the appropriate locale.
- Removed records containing date conversion errors.
- Verified the quality of the cleaned dataset.

### Data Cleaning Summary

| Description | Record Count |
|---|---:|
| Original records | 525 |
| Duplicate records removed | 25 |
| Missing unit price records removed | 8 |
| Date error records removed | 9 |
| Total excluded records | 42 |
| Final cleaned records | 483 |
| Data retention rate | 92% |

## 6. Power Query Architecture

The project uses three Power Query queries:

### Raw_Data

Contains the imported source dataset.

### Cleaned_Data

Contains the validated and standardized transactional dataset.

### Sales_Analysis

Contains the cleaned dataset with additional analytical columns.

The following analytical columns were created:

- Month
- Net_Sales
- Total_Cost
- Gross_Profit
- Profit_Margin
- Return_Flag
- Transaction_Count

## 7. Business Calculation Rules

| Metric | Calculation |
|---|---|
| Net Sales | Quantity × Unit Price for non-returned transactions |
| Total Cost | Quantity × Unit Cost for non-returned transactions |
| Gross Profit | Net Sales − Total Cost |
| Gross Profit Margin | Gross Profit ÷ Net Sales × 100 |
| Total Transactions | Count of cleaned transactions |
| Returned Transactions | Count of returned transactions |
| Non-Returned Transactions | Total Transactions − Returned Transactions |
| Return Rate | Returned Transactions ÷ Total Transactions × 100 |

Returned transactions contribute zero net sales and zero total cost under the calculation convention used in this project.

## 8. Data Modelling

The Power BI data model contains two analytical tables:

- Date_Table
- Sales_Analysis

An active one-to-many relationship was established between Date_Table[Date] and Sales_Analysis[date].

Relationship properties:

- Cardinality: One-to-many
- Cross-filter direction: Single
- Relationship status: Active

The Date_Table supports chronological sorting and monthly filtering.

## 9. DAX Measures

The following eight KPI measures were implemented:

### Total Net Sales

```dax
Total Net Sales =
SUM(Sales_Analysis[Net_Sales])
```

### Total Cost

```dax
Total Cost =
SUM(Sales_Analysis[Total_Cost])
```

### Total Gross Profit

```dax
Total Gross Profit =
SUM(Sales_Analysis[Gross_Profit])
```

### Gross Profit Margin

```dax
Gross Profit Margin =
DIVIDE([Total Gross Profit], [Total Net Sales])
```

### Total Transactions

```dax
Total Transactions =
SUM(Sales_Analysis[Transaction_Count])
```

### Returned Transactions

```dax
Returned Transactions =
SUM(Sales_Analysis[Return_Flag])
```

### Non-Returned Transactions

```dax
Non-Returned Transactions =
[Total Transactions] - [Returned Transactions]
```

### Return Rate

```dax
Return Rate =
DIVIDE([Returned Transactions], [Total Transactions])
```

Percentage measures are formatted as percentages with two decimal places.

## 10. Dashboard Components

### KPI Cards

- Total Net Sales
- Total Cost
- Total Gross Profit
- Gross Profit Margin
- Total Transactions
- Returned Transactions
- Non-Returned Transactions
- Return Rate

### Analytical Visualizations

| Visualization | Purpose |
|---|---|
| Monthly Sales & Gross Profit Trend | Analyze monthly financial performance |
| Regional Sales Performance | Compare sales across regions |
| Category-wise Gross Profit | Compare product category profitability |
| Transaction Return Analysis | Analyze returned and non-returned transactions |

### Interactive Filters

- Month
- Region
- Category
- Reset Filters button

The dashboard dynamically updates its KPI cards and analytical charts based on user selections.

## 11. Final KPI Results

Reporting period: January – May 2026.

| KPI | Final Value |
|---|---:|
| Total Net Sales (MU) | 6,99,180.00 |
| Total Cost (MU) | 4,54,517.12 |
| Total Gross Profit (MU) | 2,44,662.88 |
| Gross Profit Margin | 34.99% |
| Total Transactions | 483 |
| Returned Transactions | 39 |
| Non-Returned Transactions | 444 |
| Return Rate | 8.07% |

## 12. Business Insights

- West recorded the highest regional net sales of approximately 195.32K MU.
- South recorded the lowest regional net sales of approximately 142.40K MU.
- Home generated the highest category-wise gross profit of approximately 68.61K MU.
- Accessories generated the lowest category-wise gross profit of approximately 53.45K MU.
- March recorded the highest monthly net sales.
- Sales declined in April and recovered in May.
- The overall transaction return rate was 8.07%.
- Data cleaning retained 92% of the original dataset.

Detailed findings and management recommendations are documented in business-insights.md.

## 13. Validation and Testing

Five validation scenarios were conducted.

| Test ID | Test Scenario | Status |
|---|---|---|
| TC_001 | Normal case – January filter | PASS |
| TC_002 | Empty or missing-input case | PASS |
| TC_003 | Constraint violation – Invalid date | PASS |
| TC_004 | Reset Filters functionality | PASS |
| TC_005 | Task 02 KPI reconciliation | PASS |

The dashboard KPI values matched the Task 02 Excel analysis at the displayed precision.

The empty-data test confirmed that the dashboard displayed blank values without calculation errors.

The date validation test confirmed that nine records containing date conversion errors were excluded.

## 14. How to Use the Dashboard

1. Install Microsoft Power BI Desktop.
2. Open Management_KPI_Dashboard.pbix.
3. Update the source dataset path in Power Query if required.
4. Refresh the dataset.
5. Navigate to the KPI Dashboard report page.
6. Select the required Month, Region or Category.
7. Review the updated KPI cards and analytical visualizations.
8. Use the Reset Filters button to restore the default dashboard view.

## 15. Project Deliverables

- Power BI dashboard file (.pbix)
- Original source dataset
- Dashboard screenshot
- Validation template
- Validation evidence screenshots
- Business insights documentation
- README documentation
- Workflow documentation

## 16. Limitations

- The transactional dataset covers January to May 2026 only.
- A specific currency is not established; therefore, financial values are represented in Monetary Units.
- Return reasons are not available in the dataset.
- The dashboard provides descriptive analysis and does not establish causal relationships.
- Historical data is insufficient for reliable long-term forecasting.

## 17. Future Enhancements

- Automated data refresh.
- Sales forecasting.
- Budget versus actual performance analysis.
- Category-wise and region-wise return analysis.
- Monthly growth and year-over-year comparisons when additional data becomes available.
- Management performance targets and alerts.
- Power BI Service deployment and scheduled reporting.

## 18. Conclusion

The Management KPI Dashboard successfully transforms raw transactional data into an interactive and validated business intelligence solution.

Through Power Query transformations, structured data modelling, DAX measures and interactive visualizations, the dashboard provides meaningful insights into sales, profitability, regional performance and transaction returns.

The project demonstrates practical skills in data cleaning, business intelligence, KPI development, dashboard design, analytical validation and management reporting.

## 19. Project Information

**Project Title:** Management KPI Dashboard

**Task Number:** Task 03

**Domain:** Data Analytics and Business Intelligence

**Developed By:** Nikhil Pentapalli

**Development Tool:** Microsoft Power BI Desktop

**Project Status:** Dashboard Development and Validation Completed