# 🍪 Cookies & Chocolate Sales Performance Analytics

<p align="center">
  <b>Executive Sales Intelligence, Product Contribution, Regional Performance & Profitability Analysis in Power BI</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI" />
  <img src="https://img.shields.io/badge/Power_Query-ETL-blue?style=for-the-badge" alt="Power Query" />
  <img src="https://img.shields.io/badge/DAX-Commercial_Analytics-success?style=for-the-badge" alt="DAX" />
  <img src="https://img.shields.io/badge/Sales_Analytics-Profitability-orange?style=for-the-badge" alt="Sales Analytics" />
</p>

---

## What this answers

- Which product types carry the business: 1,123,480 units across 699 orders, $4.68M in revenue and a 57.94% profit margin.
- Which regional accounts and cities bring the most revenue, and which are underdeveloped.
- Whether revenue and margin are tracking the target line over time, by month and by quarter.

## Data

> **Data:** the dataset in this repository is a training dataset, not real Nestlé data. The figures in this README and in the report are illustrative and do not represent actual Nestlé financial or operational performance. This project is not affiliated with, endorsed by, or sponsored by Nestlé.

### 🏗️ Data Architecture & Star Schema

The enterprise model is architected as an optimized **Star Schema**:

- **Fact Table:**
  - `fact_orders` — Grain: individual order line items. Contains `order_key`, `Date`, `Units Sold`, foreign keys (`product_key`, `customer_key`), and calculated monetary columns (`CC Total Revenue`, `CC Total Cost`, `CC Total Profit`).
- **Dimension Tables:**
  - `dim_product` — Catalog dimension storing `product_type`, `revenue_per_product`, `cost_per_product`, and `product_key`.
  - `dim_customer` — Geographic and account dimension storing `customer_name`, `customer_address`, `city`, `state`, `zip_code`, and `country`.
  - `dim_date` — Calendar dimension supporting continuous time intelligence (`Year`, `Quarter`, `Month`, `Day`).
  - `Dax` — Dedicated calculation group table holding all DAX measures.

## Getting Started

1. Open `Nestle.pbix` in Power BI Desktop. The report was built with a recent Power BI Desktop version.
2. The source workbooks are the `.xlsx` files in `Data/`. If Power BI asks for the source location, point it at that folder and refresh the model.
3. `Dashboard Previews/` holds a screenshot of every report page, so the report can be followed without opening the file.

What is in the repository: the `.pbix` report, the `Data/` workbooks (one table per file), the `Dashboard Previews/` screenshots, the `Assets/` images used in the report, and `sql/` with the SQL practice questions.

### 🛠️ Tools & Technologies

- 📊 **Power BI Desktop:** KPI design, visual storytelling, custom chart configuration, and interactive slicers.
- 📐 **DAX (Data Analysis Expressions):** Profit margins, distinct counting, average order sizing, and SPLY time intelligence.
- 🗄️ **Power BI Project (PBIP) & TMDL:** Source-control versioning for enterprise tabular model definitions.
- ⚡ **Power Query (M):** Automated state normalization, null-customer key imputation, and multi-sheet staging.
- 🏗️ **Dimensional Data Modeling:** 1-to-many single-direction star schema architecture.

## Dashboard Preview

### 🖼️ Dashboard Visual Tour & Storytelling

#### 1. Landing Page
<p align="center">
  <img src="./Dashboard%20Previews/Landing%20Page.png" alt="Cookies & Chocolate Sales Performance — Landing Page" width="95%">
</p>

#### 2. Overview Dashboard — Page 1
<p align="center">
  <img src="./Dashboard%20Previews/1-%20Overview%20Page.png" alt="Cookies & Chocolate Sales Performance — Overview Dashboard, Page 1" width="95%">
</p>

#### 3. Overview Dashboard — Page 2
<p align="center">
  <img src="./Dashboard%20Previews/2-%20Overview%20Page.png" alt="Cookies & Chocolate Sales Performance — Overview Dashboard, Page 2" width="95%">
</p>

#### 4. Enterprise Star Schema Data Model
<p align="center">
  <img src="./Dashboard%20Previews/Model.png" alt="Cookies & Chocolate Sales Performance — Power BI Data Model" width="95%">
</p>

*The dashboard pages present the sales overview and supporting analysis, while the model view documents the underlying Power BI data architecture.*

## Analysis

### 📌 Executive Overview

The **Cookies & Chocolate Sales Performance Dashboard** is an enterprise-grade retail analytics solution built in Power BI. Serving as an executive decision-support system, it evaluates commercial sales performance across products, regional corporate accounts, and multi-year time horizons.

The platform transforms **1,123,480 units sold** across **699 validated orders** into an executive analytical layer monitoring **$4.68M in gross revenue**, **$2.71M in operating profit**, and a robust **57.94% overall profit margin**.

### 📊 Commercial Financial Summary & Core KPIs

| Metric | Portfolio Value | Description / Business Impact |
| :--- | :---: | :--- |
| **Total Gross Revenue** | **$4,676,294.50 (~$4.68M)** | Total realized revenue across 699 wholesale/retail order transactions |
| **Total Product Cost** | **$1,966,789.63 (~$1.97M)** | Total cost of goods sold (COGS) based on product cost matrices |
| **Total Operating Profit** | **$2,709,504.88 (~$2.71M)** | Net profit cleared from product sales across all customer regions |
| **Overall Profit Margin** | **57.94%** | Portfolio-wide profitability margin across product categories |
| **Total Volume Sold** | **1,123,480 Units** | Gross cookie packages and confections shipped to clients |
| **Order Transactions** | **699 Orders** | Recorded business-to-business and commercial account purchases |
| **Average Order Value (AOV)** | **$6,689.98** | Mean sales ticket value per customer purchase (`Total Revenue / Orders`) |
| **Active Corporate Clients** | **5 Accounts (5 States)** | Distributed across Wisconsin, New York, Utah, Alabama, and Washington |
| **Year-over-Year Target Growth** | **223.9% Above Target** | Actual sales performance dramatically outperformed target benchmark |

### 📈 Product Contribution & Margin Analysis

The product portfolio comprises 6 core confectionery types exhibiting varied demand elasticity, pricing power, and margin contribution:

| Product Type | Units Sold | Total Revenue ($) | Total Cost ($) | Total Profit ($) | Profit Margin % | Revenue Share % |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Chocolate Chip** | 338,239.5 | $1,691,197.50 | $676,479.00 | $1,014,718.50 | **60.00%** | **36.17%** |
| **White Chocolate Macadamia Nut** | 160,098.5 | $960,591.00 | $440,270.88 | $520,320.13 | **54.17%** | **20.54%** |
| **Oatmeal Raisin** | 155,315.0 | $776,575.00 | $341,693.00 | $434,882.00 | **56.00%** | **16.61%** |
| **Snickerdoodle** | 146,846.0 | $587,384.00 | $220,269.00 | $367,115.00 | **62.50%** | **12.56%** |
| **Sugar** | 168,783.0 | $506,349.00 | $210,978.75 | $295,370.25 | **58.33%** | **10.83%** |
| **Fortune Cookie** | 154,198.0 | $154,198.00 | $77,099.00 | $77,099.00 | **50.00%** | **3.30%** |
| **Total / Weighted Average** | **1,123,480.0** | **$4,676,294.50** | **$1,966,789.63** | **$2,709,504.88** | **57.94%** | **100.0%** |

### 🌎 Geographic & Regional Account Breakdown

Sales volume is distributed across 5 primary state territories:

| State | Order Count | Units Sold | Total Revenue ($) | Total Profit ($) | Profit Margin % | Revenue Share % |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Wisconsin** | 207 | 329,084.5 | $1,422,437.00 | $823,852.40 | **57.92%** | **30.42%** |
| **New York** | 156 | 266,890.0 | $1,108,643.00 | $639,674.55 | **57.70%** | **23.71%** |
| **Utah** | 132 | 219,895.0 | $901,841.00 | $522,250.43 | **57.91%** | **19.29%** |
| **Alabama** | 114 | 179,447.5 | $725,758.50 | $423,499.63 | **58.35%** | **15.52%** |
| **Washington** | 90 | 128,163.0 | $517,615.00 | $300,227.88 | **58.00%** | **11.07%** |

### 💡 In-Depth Financial Analysis & Key Insights

1. **Volume & Profit Leader (Chocolate Chip):**
   - Generating **$1.69M in revenue (36.2% share)** and **$1.01M in profit**, Chocolate Chip is the undisputed commercial anchor. Combining high consumer demand with a **60.0% margin**, it drives over 37% of portfolio operating profits.
2. **Margin Champion (Snickerdoodle):**
   - Although 4th in sales volume ($587.4K), **Snickerdoodle boasts the portfolio's highest margin at 62.50%**, making it an ideal candidate for targeted B2B promotion and product bundling.
3. **Regional Market Concentration:**
   - **Wisconsin (30.4%) and New York (23.7%)** collectively capture more than **54% of total revenues ($2.53M)**, highlighting vital geographical dependencies.
4. **Target Outperformance:**
   - With sales pacing from $1.1M (2019) to over $3.6M (2020), actual commercial velocity outpaced target forecasts by **223.9%**, driven by strong wholesale re-order rates.

### 📐 Key DAX Measures & Formula Reference

All core calculations are centralized inside the dedicated `Dax` table in the Power BI Semantic Model:

#### 1. Revenue, Cost & Profit Engine
Calculates line-level commercial realization across the transactions fact table:

```dax
// Total Gross Revenue across all orders
Total Revenue = 
SUM('fact_orders'[CC Total Revenue])

// Total Cost of Goods Sold (COGS)
Total Cost = 
SUM('fact_orders'[CC Total Cost])

// Net Gross Profit Realization
Total Profit = 
SUM('fact_orders'[CC Total Profit])

// Overall Profitability Ratio
Profit Margin % = 
DIVIDE([Total Profit], [Total Revenue])
```

#### 2. Operational Volume & Customer Metrics
Measures transaction frequency, customer base breadth, and order density:

```dax
// Total unique purchase orders
Count Orders = 
DISTINCTCOUNT('fact_orders'[order_key])

// Total unique corporate customer accounts
Count Customers = 
COUNTROWS('dim_customer')

// Market geographic footprint
Count Cities = 
DISTINCTCOUNT('dim_customer'[city])

// Average order ticket value (AOV)
AVG Sales by Order = 
DIVIDE([Total Revenue], [Count Orders])
```

#### 3. Dynamic Time Intelligence & YoY Benchmarking
Evaluates performance trends against prior-year milestones:

```dax
// Same Period Last Year Revenue
SPLY = 
CALCULATE(
    [Total Revenue], 
    SAMEPERIODLASTYEAR('dim_date'[Date])
)
```

### 🎯 Business Problem & Objectives

1. 📈 **Sales Expansion & Velocity:** Track revenue growth across monthly and quarterly cycles.
2. 🍪 **Product Portfolio Optimization:** Benchmark profitability across product types to determine optimal manufacturing allocation.
3. 🌎 **Geographic Penetration:** Identify high-yield sales territories and underserved regional accounts.
4. 💰 **Margin Protection:** Ensure cost fluctuations do not erode the healthy 57%+ target margin.
5. 🎯 **Target Benchmark Tracking:** Continuously monitor actual vs. expected target lines using Power BI KPI visuals.

## SQL

The SQL side of this project is being added. `sql/README.md` tracks the five questions below as a checklist and `sql/queries.sql` will hold the queries. Nothing has been written there yet, so no query results are published for these questions.

The schema is the set of workbooks in `Data/`, one table per file. Load them into any SQL engine (DuckDB, SQLite, SQL Server, PostgreSQL) to run the queries.

1. For each customer (regional account), rank products by revenue and return the top 3 per customer (`ROW_NUMBER` over `fact_orders` joined to `dim_product` and `dim_customer`).
2. Monthly revenue, cost and profit with the change against the previous month (`LAG`) and a running year-to-date total (`SUM ... OVER`), using `dim_date`.
3. Product contribution: each product's share of total revenue and of total profit, so high-volume and high-margin products can be compared.
4. Data-quality check: `fact_orders` rows whose `product_key` has no match in `dim_product`, and order dates that do not exist in `dim_date`.
5. Order economics by customer: average order value, average units per order, and each customer's share of total revenue.

## Notes and limitations

- Every figure in this README is computed from the training dataset in `Data/`. Treat the numbers as an illustration of the analysis, not as a report on the real organisation.
- The screenshots in `Dashboard Previews/` are static. Interactivity (slicers, drill-through, tooltips) needs the `.pbix` file opened in Power BI Desktop.
- The SQL section is a plan, not a result. The five questions are listed so the queries can be reviewed as they are written.
- Bands, tiers and segments used in the report are fields defined in the dataset, not external industry benchmarks.

### 📜 License & Author

- **Author:** Kerelos Nakhla ([GitHub](https://github.com/Kerelos-Nakhla))
- **License:** MIT License
