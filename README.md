# Retail Sales Analysis | Microsoft Excel

## Project Overview
An Excel-based analysis of retail transactions to understand revenue, profitability, product performance, regional trends, and salesperson performance.

## Business Problem
Retail management needs a clear view of sales performance to identify strong product categories, profitable regions, and changes in monthly sales.

## Objectives
- Measure total revenue, profit, units sold, and average order value.
- Compare sales and profit by month, region, state, and category.
- Identify top-performing products and salespeople.
- Build an interactive dashboard for business users.

## Dataset
The practice dataset contains transaction-level fields such as order ID, order date, customer, region, state, product, category, quantity, unit price, discount rate, unit cost, and salesperson. Review the source data and document its origin before publishing.

## Tools
- Microsoft Excel
- Excel Tables, formulas, PivotTables, PivotCharts, slicers, conditional formatting

## Analysis Workflow
1. Preserve the original data in `Raw_Data`.
2. Check missing values, duplicate order IDs, data types, invalid values, and inconsistent labels.
3. Document cleaning decisions and store the result in `Cleaned_Data`.
4. Calculate sales, cost, profit, and profit margin using clearly documented formulas.
5. Build PivotTables for monthly, regional, category, product, and salesperson analysis.
6. Create an interactive dashboard with KPI cards, charts, and slicers.
7. Validate dashboard totals against the cleaned source data.

## Suggested KPIs
- Total Sales = sum of net sales
- Total Profit = sum of profit
- Units Sold = sum of quantity
- Orders = distinct count of order IDs
- Average Order Value = total sales / distinct orders
- Profit Margin = total profit / total sales

## Key Findings
Add only findings calculated from the completed workbook:
- Best-performing category: [add result]
- Highest-revenue region: [add result]
- Best sales month: [add result]
- Highest-profit product: [add result]

## Repository Structure
```text
Retail-Sales-Analysis/
├── README.md
├── data/
│   └── (add permitted dataset)
├── workbook/
│   └── Retail_Sales_Analysis.xlsx
└── screenshots/
    └── dashboard.png
```

## How to Use
Download the workbook and open it in Microsoft Excel. Enable editing if prompted, refresh PivotTables if applicable, and use dashboard slicers to explore the data.

## Conclusion
This project demonstrates an end-to-end Excel reporting workflow, from data quality checks to interactive business reporting.

## Author
[bhawana] | [LinkedIn] | [Portfolio]
