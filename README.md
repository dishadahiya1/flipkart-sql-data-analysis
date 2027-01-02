# Flipkart E-Commerce Data Analysis | SQL

## Project Overview

This project focuses on analysing e-commerce data using **MySQL** to explore customer behaviour, product performance, sales trends, and return patterns.

The project involves working with a relational database containing **975,072 records across five tables**. SQL is used to clean and prepare raw data, establish relationships between tables, and perform analytical queries to extract meaningful business insights.

Through this project, I explore different aspects of e-commerce operations and apply SQL concepts to answer business-related questions using structured data analysis.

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
- **Query Language:** SQL
- **Data Format:** CSV

## Database Structure

The project uses five relational tables:

1. **Customers:** Contains customer information and related details.
2. **Products:** Stores product information, categories, and attributes.
3. **Orders:** Contains order-level transaction information.
4. **Order Items:** Stores individual products associated with customer orders.
5. **Returns:** Contains information about returned products and orders.

These tables are connected through relational keys, allowing analysis across customers, products, transactions, and returns.

## Data Preparation & Cleaning

Before performing the analysis, raw CSV datasets were imported and prepared using SQL techniques.

Key preparation activities included:

- Importing multiple CSV datasets into MySQL.
- Handling missing and empty values.
- Using `NULLIF()` to convert empty strings into `NULL` values.
- Applying `TRIM()` to remove unwanted whitespace.
- Preparing relational tables for accurate analysis.
- Reviewing data formats and consistency before querying.

## SQL Concepts & Techniques

The project applies the following SQL concepts:

### Basic SQL

- SELECT, WHERE, ORDER BY
- DISTINCT and LIMIT
- Aggregate Functions (`SUM()`, `AVG()`, `COUNT()`, MIN(), MAX())

### Intermediate SQL

- GROUP BY and HAVING
- Joins (INNER JOIN, LEFT JOIN)
- Subqueries
- CASE Statements
- Date and String Functions

### Advanced SQL

- Common Table Expressions (CTEs)
- Window Functions
- Views

## Project Objectives

The analysis explores different aspects of e-commerce operations, including:

- **Customer Analysis:** Understanding customer activity, purchasing behaviour, and order patterns.
- **Product Performance:** Exploring product and category-level sales performance.
- **Sales Analysis:** Evaluating revenue, order trends, and transaction patterns.
- **Return Analysis:** Examining product returns and identifying return-related patterns.
- **Business Insights:** Applying SQL queries to identify trends and support data-driven decision-making.

## Key Learning Outcomes

Through this project, I gained practical experience in:

- Working with large relational datasets in MySQL.
- Importing and preparing raw CSV data.
- Cleaning data using SQL functions.
- Understanding relationships between multiple database tables.
- Writing queries using different types of joins.
- Applying CTEs, subqueries, and window functions.
- Using aggregate functions to summarize business data.
- Exploring business questions through structured SQL analysis.

## Project Status

**Ongoing**

This project is continuously updated as I work through additional analytical questions, practise SQL techniques, and develop further insights into e-commerce operations.
