# Retail Sales Analysis Using Microsoft Excel (2027)

## Project overview
Analyze a fictional retail business using Microsoft Excel. Explore sales, profitability, product/category contribution, regional performance, and monthly trends.

**Dataset:** 1,200 synthetic order records from January 2025 to December 2026. No real customer or company data is used.

## Business questions
1. What are total revenue, total profit, order count, and units sold?
2. Which region generates the highest revenue and profit?
3. Which product category contributes most to revenue?
4. How does revenue change month by month?
5. What are the average order value and profit margin?
6. Which products or regions may need closer attention?

## Excel skills demonstrated
- Data cleaning, formatting, sorting, and filtering
- Formulas: SUM, COUNTA, AVERAGE, IF, SUMIFS, COUNTIFS
- PivotTables and PivotCharts
- KPI reporting and dashboard charts
- Business insights and recommendations

## Files
- `Retail_Sales_Analysis.xlsx` — source data, summary sheets, KPI dashboard, and charts.
- `retail_sales_dataset.csv` — raw dataset.
- `README.md` — project documentation.

## How to use
1. Open `Retail_Sales_Analysis.xlsx` in Microsoft Excel.
2. Review the `Sales_Data` sheet and inspect filters and data types.
3. Explore the `Dashboard` and summary sheets.
4. To create interactive PivotTables, select a cell in `Sales_Data` → Insert → Table → Insert → PivotTable → New Worksheet.
5. Suggested PivotTable layouts:
   - Region performance: Rows = Region; Values = Sum of Revenue (INR), Sum of Profit (INR).
   - Category performance: Rows = Category; Columns = Region; Values = Sum of Revenue (INR).
   - Monthly trend: Rows = Order Date (group by Months and Years); Values = Sum of Revenue (INR).
   - Product performance: Rows = Product; Values = Sum of Revenue (INR), Sum of Quantity.
6. Add Region and Category slicers to make your PivotTables interactive (where supported).

## Analysis deliverables
After exploring the workbook, add 3–5 evidence-based findings and 2–3 practical recommendations here. For example, identify the strongest region, highest-revenue category, and any noticeable monthly trend. Use your own PivotTable results rather than guessing.

## Important note
All records are synthetic and created for learning and portfolio demonstration. This project is not based on an actual company's sales.
