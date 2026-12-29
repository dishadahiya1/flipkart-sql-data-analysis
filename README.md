# Flipkart E-Commerce Data Analysis | SQL

## Project Overview

This project focuses on analysing Flipkart's e-commerce data using **MySQL** to explore customer behaviour, product performance, order trends, and return patterns.

The project involves working with multiple relational tables, performing data cleaning, and writing SQL queries to extract meaningful business insights from a large dataset.

## Dataset Overview

The database contains **975,072 records** distributed across five tables.

| Table | Records |
|---|---:|
| Customers | 25,000 |
| Products | 5,000 |
| Orders | 300,000 |
| Order Items | 585,245 |
| Returns | 59,827 |
| **Total** | **975,072** |

## Tools & Technologies

- MySQL
- MySQL Workbench
- SQL

## Database Structure

The project uses five relational tables:

1. **Customers** – Customer-related information.
2. **Products** – Product details and attributes.
3. **Orders** – Order-level transaction information.
4. **Order Items** – Individual products associated with orders.
5. **Returns** – Information related to returned products and orders.


## Data Preparation

Before performing analysis, the imported CSV datasets were prepared using SQL techniques.

Key preparation activities included:

- Importing multiple CSV files into MySQL.
- Handling missing and empty values.
- Using NULLIF() to convert empty strings into NULL values.
- Applying TRIM() to remove unwanted whitespace.
- Preparing tables for relational analysis.

## Project Objectives

The project explores different aspects of e-commerce operations, including:

- Customer-level analysis.
