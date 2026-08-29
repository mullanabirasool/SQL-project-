# Sample Superstore Sales Analysis

A SQL-based data analysis project using the **Sample Superstore dataset** to analyze sales performance, profitability, customer segments, product categories, and regional business performance.

## Project Overview

The objective of this project is to analyze retail sales data using **SQL** and extract meaningful business insights from transactional data.

The analysis focuses on identifying sales trends, evaluating profitability, understanding customer and product performance, and answering common business questions using SQL queries.

## Objectives

* Analyze overall sales and profit performance
* Identify top-performing products and categories
* Analyze sales by region and state
* Compare customer segment performance
* Identify profitable and loss-making products
* Analyze order and shipping information
* Calculate key business metrics using SQL
* Generate actionable insights from the dataset

## Dataset

The **Sample Superstore** dataset contains retail transaction information, including:

* Order details
* Customer information
* Product information
* Sales
* Quantity
* Discount
* Profit
* Shipping details
* Geographic information
* Product categories and sub-categories

## Technology Used

| Technology                | Purpose                    |
| ------------------------- | -------------------------- |
| SQL                       | Data analysis and querying |
| MySQL                     | Database management        |
| Sample Superstore Dataset | Source data                |
| Git & GitHub              | Version control            |

## SQL Concepts Demonstrated

This project demonstrates practical SQL skills including:

* Database and table creation
* Data insertion
* `SELECT` statements
* `WHERE` filtering
* `ORDER BY`
* `GROUP BY`
* Aggregate functions
* `COUNT()`
* `SUM()`
* `AVG()`
* `MIN()`
* `MAX()`
* `DISTINCT`
* `HAVING`
* `CASE` statements
* `INNER JOIN`
* `LEFT JOIN`
* Subqueries
* Common Table Expressions (CTEs)
* Date-based analysis
* Conditional aggregation
* Sorting and filtering
* Business-oriented data analysis

## Key Analysis

### Sales Analysis

Analyzed:

* Total sales
* Total profit
* Average order value
* Sales by year
* Sales by month
* Sales by category
* Sales by sub-category

### Customer Analysis

Analyzed:

* Customer segments
* Sales by customer segment
* Profit by customer segment
* Top customers by sales
* Top customers by profit

### Product Analysis

Analyzed:

* Best-selling products
* Most profitable products
* Loss-making products
* Category performance
* Sub-category performance
* Quantity sold
* Discount impact on profitability

### Geographic Analysis

Analyzed:

* Sales by region
* Profit by region
* Sales by state
* Profit by state
* Top-performing locations
* Low-performing locations

## Sample SQL Queries

### Total Sales

```sql
SELECT SUM(Sales) AS total_sales
FROM superstore;
```

### Total Profit

```sql
SELECT SUM(Profit) AS total_profit
FROM superstore;
```

### Sales by Category

```sql
SELECT 
    Category,
    SUM(Sales) AS total_sales
FROM superstore
GROUP BY Category
ORDER BY total_sales DESC;
```

### Profit by Region

```sql
SELECT 
    Region,
    SUM(Profit) AS total_profit
FROM superstore
GROUP BY Region
ORDER BY total_profit DESC;
```

### Top 10 Products by Sales

```sql
SELECT 
    Product_Name,
    SUM(Sales) AS total_sales
FROM superstore
GROUP BY Product_Name
ORDER BY total_sales DESC
LIMIT 10;
```

### Loss-Making Products

```sql
SELECT 
    Product_Name,
    SUM(Profit) AS total_profit
FROM superstore
GROUP BY Product_Name
HAVING SUM(Profit) < 0
ORDER BY total_profit ASC;
```

## Business Insights

The analysis can be used to identify:

* Products generating the highest revenue
* Products contributing the most profit
* Categories with strong sales performance
* Regions requiring performance improvement
* Customer segments generating higher revenue
* Products affected by excessive discounts
* Loss-making products and business areas

These insights can help businesses improve **pricing, product strategy, regional performance, and profitability**.

## Project Structure

```text
Sample-Superstore-SQL/
│
├── dataset/
│   └── SampleSuperstore.csv
│
├── sql/
│   └── superstore_analysis.sql
│
├── README.md
└── screenshots/
```

## How to Run the Project

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Open MySQL

Create a database:

```sql
CREATE DATABASE superstore_db;
```

### 3. Select the database

```sql
USE superstore_db;
```

### 4. Create the required table

Create the table according to the dataset columns.

### 5. Import the dataset

Import the Sample Superstore dataset into the database.

### 6. Run the SQL queries

Execute the queries from:

```text
superstore_analysis.sql
```

to perform the analysis.

## Skills Demonstrated

This project demonstrates practical experience in:

* SQL
* Relational databases
* Data analysis
* Data cleaning and querying
* Aggregation
* Joins
* Subqueries
* CTEs
* Business intelligence
* Data-driven problem solving
* Business insights generation

## Project Outcome

This project strengthened practical SQL and data analysis skills by transforming raw retail transaction data into meaningful business insights.

The analysis demonstrates how SQL can be used to answer real-world business questions related to **sales, customers, products, geography, and profitability**.

## Author

**Mulla Nabirasool**

GitHub: https://github.com/mullanabirasool

## License

This project is created for educational and portfolio purposes.
