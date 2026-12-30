# Flipkart E-Commerce Data Analysis | SQL

## Project Overview

This project focuses on analysing Flipkart's e-commerce data using **MySQL** to explore customer behaviour, product performance, sales trends, and return patterns.

The project involves working with multiple relational tables, preparing raw datasets, and applying SQL concepts to extract meaningful business insights and understand e-commerce operations.

## Dataset Overview

The database contains **975,072 records** distributed across five relational tables.

| Table | Records |
|---|---:|
| Customers | 25,000 |
| Products | 5,000 |
| Orders | 300,000 |
| Order Items | 585,245 |
| Returns | 59,827 |
| **Total** | **975,072** |

## Tools & Technologies

- **Database:** MySQL
- **Environment:** MySQL Workbench
- **Language:** SQL

## Database Structure

The project uses five relational tables:

1. **Customers** – Customer-related information and details.
2. **Products** – Product information, categories, and attributes.
3. **Orders** – Order-level transaction information.
4. **Order Items** – Individual products associated with customer orders.
5. **Returns** – Information related to returned products and orders.

## Data Preparation & Cleaning

Before performing analysis, the imported CSV datasets were prepared using SQL techniques.

Key preparation activities included:

- Importing multiple CSV datasets into MySQL.
- Handling missing and empty values.
- Using `NULLIF()` to convert empty strings into `NULL` values.
- Applying `TRIM()` to remove unwanted whitespace.
- Preparing relational tables for accurate analysis.

## SQL Concepts & Techniques

The project applies the following SQL concepts:

- SELECT, WHERE, ORDER BY
- Aggregate Functions (`SUM()`, `AVG()`, `COUNT()`, etc.)
- GROUP BY and HAVING
- Joins (INNER JOIN, LEFT JOIN)
- Subqueries
- Common Table Expressions (CTEs)
- Window Functions
- CASE Statements
- Date and String Functions
- Views

## Project Objectives

The analysis explores different aspects of e-commerce operations, including:

- **Customer Analysis:** Understanding customer activity, purchasing behaviour, and order patterns.
- **Product Performance:** Identifying products and categories based on sales performance.
- **Sales Analysis:** Evaluating revenue, order trends, and transaction patterns.
- **Return Analysis:** Examining product returns and identifying return-related patterns.
- **Business Insights:** Using SQL queries to identify trends and support data-driven decision-making.

## Key Learnings

Through this project, I gained practical experience in:

- Working with large relational datasets in MySQL.
- Cleaning and preparing raw CSV data using SQL.
- Understanding relationships between multiple database tables.
- Writing analytical queries using joins, CTEs, subqueries, and window functions.
- Exploring business questions through structured SQL analysis.

## Project Status

<text>Ongoing – Exploring e-commerce data and developing SQL-based business insights.</text>
