🛒 Supermart Grocery Sales Dashboard (Excel)

An interactive, formula-driven business dashboard built entirely in Microsoft Excel from the Supermart Grocery Sales – Retail Analytics dataset. It lets management answer key questions on sales, profit, products, discounts and geography without scrolling through ~10,000 rows of data.

Built as a SapphireIQ student data-analytics project.

Dashboard preview

📌 Business Objectives
#	Objective	Business question
1	Overall Sales Performance	How is the overall grocery business performing?
2	Product Performance	Which products and categories drive sales and profit?
3	Profit & Discount	How are discounts and profit related to performance?
4	Geographic Performance	Which locations contribute most to the business?
✨ Key Features
Interactive dropdown filters – Year, Region and Category. Every KPI, chart, table and insight updates instantly (no macros needed).
6 KPI cards – Total Sales, Total Profit, Profit Margin %, Total Orders, Average Order Value, Average Discount – each with a change-vs-previous-year indicator (▲ / ▼).
12 charts – trend line, doughnut, clustered/horizontal bars, discount-band analysis.
Heatmaps (conditional formatting) – Month × Year and Region × Category.
Profitability scorecards – Top 10 sub-categories and Top 10 cities flagged ⚠ when they have high sales but below-average margin.
Auto-generated insights – plain-English "Key Insights" sentences written with formulas, so they change with the filters.
100% formula-driven – ~41,000 live formulas; paste new rows into the Data sheet and the dashboard refreshes.
📊 Dataset
Item	Detail
Source file	Supermart Grocery Sales - Retail Analytics Dataset.csv
Rows	9,994 orders
Period	02 Jan 2015 – 30 Dec 2018
Columns	Order ID, Customer Name, Category, Sub Category, City, Order Date, Region, Sales, Discount, Profit, State
Coverage	7 categories · 23 sub-categories · 24 cities · 5 regions
Data cleaning performed
Order Date arrived in two mixed formats (dd-mm-yyyy and m/d/yyyy) → converted to real Excel dates.
Helper columns added: Year, Month, Month No, Discount Band.
No missing values or duplicate orders were found.
Data limitations (flagged in the dashboard)
Every order is from Tamil Nadu, so city is used as the geographic lens.
Region "North" has only 1 order – treated as an anomaly.
The data has no product names, so "products" are analysed at Category / Sub-Category level.
🔍 Key Findings (all data)
Total sales ₹149.6 L, profit ₹37.5 L → 25.1% margin across 9,994 orders.
Sales grew ~18.7% a year (compounded), from ₹29.8 L in 2015 to ₹49.8 L in 2018.
Eggs, Meat & Fish is the largest category by sales; Snacks is the most profitable.
West is the largest region (~32% of sales).
Margins are almost flat across categories (24.4% – 25.4%), so profit simply follows sales.
Discount has no relationship with profit (correlation ≈ 0.00); deep discounts (30–35%) earn about the same margin as light ones (10–14%).
Nov and Sep are peak sales months; Feb is the weakest.
Sales are spread evenly across cities – the top 3 contribute only ~13.7% (vs 12.5% if perfectly even).

💡 Tip: use the filters to drill in – e.g. 2018 → West → Snacks.

🗂️ Workbook Structure
Sheet	Purpose
Dashboard	The one-page interactive report (filters, KPIs, charts, heatmaps, scorecards, insights).
Analysis	Calculation layer – all aggregations, rankings and insight sentences. Feeds the Dashboard.
Data	Cleaned dataset (9,994 rows) with helper columns.
🧰 Excel Techniques Used

SUMIFS · COUNTIFS · AVERAGEIFS · INDEX / MATCH · LARGE (dynamic Top-N ranking) · CORREL · EDATE · TEXT · IFERROR · wildcard criteria for "All" filters · Data Validation dropdowns · Conditional Formatting (colour scales, data bars, status highlighting) · native Excel charts · dynamic text with CHAR(10).

▶️ How to Use
Download Supermart_Grocery_Sales_Dashboard.xlsx.
Open it in Microsoft Excel (desktop recommended, 2016 or later) and go to the Dashboard sheet.
Click the blue Year / Region / Category boxes at the top and choose a value from the dropdown.
Set a filter back to All to reset.
📁 Repository Structure
├── Supermart_Grocery_Sales_Dashboard.xlsx   # final dashboard
├── dashboard_preview.png                    # screenshot used in this README
├── data/
│   └── Supermart Grocery Sales - Retail Analytics Dataset.csv
├── docs/
│   └── Sapphire_IQ_Supermart_Grocery_Sales_Dashboard.pdf   # project brief
└── README.md
📝 Notes & Definitions
Profit Margin % = Profit ÷ Sales
Average Order Value = Sales ÷ Orders (each row is one order)
Average Discount = simple average of the discount % on each order
⚠ Below avg margin = in the top 10 by sales, but margin is below the average of the current selection
L = Lakh (1,00,000) · Cr = Crore (1,00,00,000)
The monthly trend, yearly chart and month heatmap always show all years; each category/region chart ignores its own filter so every bar stays visible.

screenshot image:
<img width="1050" height="2525" alt="image" src="https://github.com/user-attachments/assets/ead274ea-61db-425f-91c4-fad7143170de" />

Project brief by SapphireIQ – Brilliant Minds. Intelligent Solutions.
