
## Book Store Analysis

_ This project demonstrates a complete SQL-driven analysis of a bookstore dataset. The repository contains SQL scripts and CSV datasets to create tables, populate sample data, and run common analytical queries to discover sales, inventory, and customer-order trends. Use it to practice SQL (DDL, DML, joins, aggregation, window functions) and to include SQL queries and findings in your portfolio.._

## Business Problem:

A bookstore wants to understand its product and sales performance so it can:
- Identify best-selling books and underperforming titles. 
- Track sales and revenue trends over time (monthly/quarterly).
- Determine revenue, profit, and quantities by category/author.
- Analyze order patterns (peak months, repeat customers)


## Dataset

 The repository contains the following files and Columns:
 - Books.csv —  (Book Id, Title, Author, Genre, Published Year, Price, Stock)
 - Orders.csv —(Order Id, Customer Id, Book Id, Order Date, Quantity, Totak Amount) 
 
 ## Requirements / Dependencies

One relational database engine: Microsoft SQL Server
-Basic knowledge of SQL: CREATE TABLE, COPY/LOAD, SELECT, JOIN, GROUP BY, window functions, and indexes.


## 🚀 Workflow
- Inspect repository files: BookStore.sql, Books.csv, Orders.csv. 
- Create database and tables
- Import Books.csv and Orders.csv into the newly created tables.
- Run analysis queries (examples included in BookStore.sql) to answer business questions



## ✅ Results
outputs the analysis will produce:
- Top 10 books by revenue (title, author, total_sales).
- Monthly sales trend (month, total_sales, total_orders) showing seasonality.
- Revenue by genre/category and profit margin by book. 
- Top customers by purchase amount and frequency.

## How to run

1. Clone the repository.
   ```bash
   git clone https://github.com/komal9918/SQL-BookStore-Analysis
