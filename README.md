# Retail Performance Dashboard

An interactive Excel dashboard analyzing sales, profitability, and discount impact across regions, product categories, and time — built on the Superstore retail dataset (~10,000 transactions).

![Dashboard Overview](images/dashboard.png)

## What this project does

This dashboard answers four questions a retail operations team would actually ask:

1. **Where does our revenue come from?** — Sales and profit by region
2. **What products make money, and what don't?** — Profit by category
3. **When do we sell?** — Monthly sales trend and seasonality
4. **Are our discounts profitable?** — Profit margin by discount level

It's fully interactive: the three slicers (Year, Category, Region) filter every chart and KPI card simultaneously.

## Key findings

**1. Discounts above 30% destroy profitability.**
Average profit margin stays positive up to a 20% discount (17.7%), but turns negative at 30% (-11.5%) and collapses to -182% at 80%. Across the dataset, 1,393 orders (~14% of all orders) were discounted at 30% or more, costing an estimated **$134,275 in lost profit**. The single most actionable recommendation: cap discounts at 30%, and investigate why the largest discounts are being applied.

**2. Sales volume does not equal profitability by region.**
The Central region generated the second-highest sales (~$501K) but the lowest profit (~$40K) — roughly a 7.9% margin, about half the West region's 14.9%. High sales with low profit usually signals heavier discounting or unfavorable product mix.

**3. Furniture is the weakest category.**
Despite competitive sales volume, Furniture earns the thinnest profit of the three categories, with sub-categories like Tables and Bookcases running at a loss. Technology and Office Supplies carry the business's profitability.

**4. Strong Q4 seasonality.**
Sales peak sharply in November and December and trough in February, with consistent year-over-year growth from 2014 to 2017.

## How to use it

1. Download `workbook/RetailPerformance_v1.xlsx`
2. Open in Microsoft Excel (desktop — slicers require the desktop app)
3. Click any slicer button (Region, Category, Year) to filter the entire dashboard
4. Use the "clear filter" icon on each slicer to reset

![Filtered View](images/dashboard-filtered.png)

## Tools and techniques

- **Power Query** — imported and cleaned the raw CSV, resolved a locale-based date parsing issue (US vs. local date formats), and added derived columns (Profit Margin, Shipping Days). All transformations are reproducible: drop in a new CSV and the cleaning re-runs automatically.
- **PivotTables** — five pivots driving the analysis (regional, category, temporal, customer, and discount breakdowns)
- **PivotCharts** — bar, line, and combo charts visualizing each pivot
- **Slicers with report connections** — connected to all pivots and KPI cards for unified interactivity
- **Dynamic KPI cards** — built on a no-row summary pivot so they recalculate correctly under any slicer filter

## Dataset

Superstore sample dataset (~9,994 rows of retail transactions), covering orders, customers, products, regions, sales, profit, discounts, and shipping from 2014–2017. Located in `data/`.

## Repository structure
retail-performance-dashboard/
├── README.md
├── data/
│   └── superstore.csv
├── workbook/
│   └── RetailPerformance_v1.xlsx
└── images/
├── dashboard.png
└── dashboard-filtered.png

## About

Built by Nnenna Clifford-Ordor as part of a data analytics portfolio.
[LinkedIn](https://www.linkedin.com/in/nnenna-clifford-ordor-nnenna) · [GitHub](https://github.com/that-melani-hacker)