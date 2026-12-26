# E-commerce Sales Analysis (SQL)

An end-to-end **SQL Data Analysis** project examining e-commerce customer and order data (Jan–Mar 2026) across Mumbai, Pune, Chandrapur, Nagpur, and Wardha to track revenue, category demand, order statuses, and top customers.

## Project Overview
* **Tools Used:** SQL (Table Creation, Filtering, Aggregations, Grouping, Joins)
* **Dataset:** 2 relational tables — `ecom_customers` (8 customers) and `ecom_orders` (12 orders)
* **Prepared By:** Sakshi Akash Tiple

## Key Metrics (Delivered Orders)
* **Total Delivered Orders:** 10 *(1 Cancelled, 1 Returned)*
* **Total Units Sold:** 21
* **Total Revenue:** ₹17,986

## Revenue by Category
| Category | Orders | Units Sold | Revenue (₹) |
| :--- | :---: | :---: | :---: |
| Electronics | 5 | 10 | ₹9,092 |
| Fashion | 2 | 4 | ₹4,896 |
| Home | 3 | 7 | ₹3,998 |
| **Total** | **10** | **21** | **₹17,986** |

## Revenue by City
| City | Orders | Revenue (₹) |
| :--- | :---: | :---: |
| Mumbai | 3 | ₹6,895 |
| Pune | 2 | ₹4,995 |
| Chandrapur | 2 | ₹2,697 |
| Nagpur | 2 | ₹2,500 |
| Wardha | 1 | ₹899 |

## Key Insights
* **Electronics** generated the highest revenue (**₹9,092** — 50.5% of total delivered sales).
* **Mumbai** was the top-performing city (**₹6,895** across 3 orders), followed by **Pune** (**₹4,995**).
* **Sneha Patil** (Mumbai) was the highest-spending customer (**₹4,396** across 2 orders).
* Out of 12 total orders, **10 were Delivered**, **1 Cancelled**, and **1 Returned**.

## Files in This Repository
* `ecommerce_sales_analysis.sql` — Complete SQL script with table creation, sample data, and analysis queries.

## SQL Skills Practised
* Database & Table Setup (`CREATE TABLE`, `INSERT INTO`, `PRIMARY KEY`, `FOREIGN KEY`)
* Filtering & Sorting (`WHERE`, `ORDER BY`, `DESC`)
* Calculated Columns & Aliases (`AS`)
* Aggregations & Grouping (`COUNT`, `SUM`, `GROUP BY`)
* Relational Queries (`INNER JOIN`)
