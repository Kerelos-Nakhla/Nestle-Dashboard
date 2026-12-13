# SQL practice: Nestle-Dashboard

Status: **not written yet.** This folder holds the SQL side of the project: one query per question below, run against the same schema the Power BI report uses.

## Checklist

- [ ] **Q1.** For each customer (regional account), rank products by revenue and return the top 3 per customer (`ROW_NUMBER` over `fact_orders` joined to `dim_product` and `dim_customer`).
- [ ] **Q2.** Monthly revenue, cost and profit with the change against the previous month (`LAG`) and a running year-to-date total (`SUM ... OVER`), using `dim_date`.
- [ ] **Q3.** Product contribution: each product's share of total revenue and of total profit, so high-volume and high-margin products can be compared.
- [ ] **Q4.** Data-quality check: `fact_orders` rows whose `product_key` has no match in `dim_product`, and order dates that do not exist in `dim_date`.
- [ ] **Q5.** Order economics by customer: average order value, average units per order, and each customer's share of total revenue.

## Where the schema lives

The tables are the workbooks in [`../Data/`](../Data), one table per file. Load them as-is into any SQL engine (DuckDB, SQLite, SQL Server, PostgreSQL) so the questions can be answered without reshaping anything.

| Table | Columns |
| :--- | :--- |
| `dim_customer` | `customer_key`, `customer_name`, `customer_phone`, `customer_address`, `city`, `state`, `zip_code`, `country` |
| `dim_date` | `Date`, `Year`, `Quarter`, `Month`, `Day` |
| `dim_product` | `product_type`, `revenue_per_product`, `cost_per_product`, `product_key` |
| `fact_orders` | `order_key`, `Date`, `Units Sold`, `CC Total Revenue`, `CC Total Cost`, `CC Total Profit`, `product_key`, `Product`, `customer_key` |

## Conventions for the queries

- One query per question, numbered to match this checklist.
- Each query starts with a comment naming the question and what the result should show.
- Join the fact tables to the dimensions on their `*_key` columns; do not hard-code dimension values.
- Include at least one query that checks data quality (a fact row with no matching dimension row), not only reporting queries.
