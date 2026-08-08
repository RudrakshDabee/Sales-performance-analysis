# Sales Performance Analysis — Regional & Category Trends (2021–2025)

A self-directed data analysis project modeled on the kind of business-review work done in JPMorgan Chase's Corporate Analyst Development Program (CADP): pulling raw transactional data, building an Excel analysis with live formulas, and communicating findings to a leadership audience in a short presentation.

## Objective

Analyze 5 years of sales data across regions and product categories to answer: *where is the business growing, where is it stalling, and what should leadership do about it?*

## Dataset

- 650 orders, January 2021 – December 2025
- 4 regions: North, South, East, West
- 3 categories / 12 sub-categories: Furniture, Office Supplies, Technology
- Fields: Order ID, Order Date, Region, Segment, Category, Sub-Category, Quantity, Discount, Sales, Profit

`sales_data.csv` — raw dataset

## Method

1. **Cleaned** the data in Excel — checked for nulls, duplicate order IDs, and formula errors (verified with a formula-recalculation pass, zero errors).
2. **Built two analysis tables** using `SUMIFS`/`SUMIF`/`AVERAGEIF` formulas (not hardcoded values, so the workbook recalculates if the raw data changes):
   - **Regional Analysis** — year-by-year sales, 5-year CAGR, total profit, and profit margin per region, with conditional formatting flagging strong (>10% CAGR) and declining (<0% CAGR) regions.
   - **Category Analysis** — total sales, profit, margin, average discount, and % of total sales per category, plus a sub-category breakdown, with conditional formatting flagging thin-margin categories.
3. **Visualized** the results with a native Excel line chart (regional sales trend) and bar chart (profit by category).
4. **Summarized findings** in a 5-slide presentation aimed at a leadership audience: methodology, two key findings, and three prioritized recommendations.

## Key Findings

- **North (+15.1% CAGR) and East (+15.6% CAGR)** grew fastest over the 5-year window; **South (−1.6%) and West (−2.8%)** declined.
- **Furniture** is the largest category by revenue (48% of sales) but has the thinnest profit margin (3.1%), driven by the highest average discount rate (11.0%) of any category.
- **Office Supplies** is the smallest category by revenue (9.4%) but the most profitable per dollar sold (12.9% margin).

## Recommendations

1. Investigate the South & West slowdown (pricing, competition, account mix).
2. Rebalance the Furniture discount strategy — tier discount approval by sub-category rather than applying it broadly.
3. Increase investment in Office Supplies, which has the best profit-per-dollar payback of the three categories.

## Files

| File | Description |
|---|---|
| `sales_data.csv` | Raw dataset |
| `Sales_Performance_Analysis.xlsx` | Full Excel workbook: Raw Data, Regional Analysis, Category Analysis tabs with live formulas, conditional formatting, and charts |
| `Sales_Performance_Analysis_Summary.pptx` | 5-slide leadership summary deck |

## Tools

Excel (SUMIFS/SUMIF/AVERAGEIF, conditional formatting, native charts), PowerPoint

---
*This is a self-directed project built to practice the analytical, Excel, and stakeholder-communication skills relevant to JPMorgan Chase's Corporate Analyst Development Program (CADP). It is not affiliated with or endorsed by JPMorgan Chase.*
