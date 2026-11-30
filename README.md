# 🛒 RETAIL SALES ANALYSIS
### SQL Data Analytics Project | MySQL

<p align="center">

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-Data%20Analysis-orange?style=for-the-badge)
![Project](https://img.shields.io/badge/Project-Portfolio-success?style=for-the-badge)

</p>

---

## 📌 PROJECT OVERVIEW

This project analyzes retail sales data using MySQL to identify sales trends, customer purchasing behavior, and product category performance.

The project includes database creation, data cleaning, exploratory data analysis, and solving real-world business questions using SQL.

## 🎯 PROJECT OBJECTIVES

- Analyze overall sales performance.
- Identify top-performing product categories.
- Understand customer purchasing behavior.
- Analyze monthly and yearly sales trends.
- Identify top customers.
- Evaluate gender-wise sales performance.
- Analyze sales based on transaction time.

---

## 📂 DATASET INFORMATION

**Database:** `Retail`

**Table:** `retail_sales`

| Column | Data Type | Description |
|---|---|---|
| transaction_id | INT | Unique transaction ID |
| sale_date | DATE | Transaction date |
| sale_time | TIME | Transaction time |
| customer_id | INT | Customer ID |
| gender | VARCHAR | Customer gender |
| age | INT | Customer age |
| category | VARCHAR | Product category |
| price_per_unit | FLOAT | Price per unit |
| quantity | INT | Quantity purchased |
| cogs | FLOAT | Cost of goods sold |
| total_sale | FLOAT | Total sales amount |

---

# 💻 SQL PROJECT

## 1️⃣ DATABASE & TABLE CREATION

```sql
CREATE DATABASE Retail;

USE Retail;

DROP TABLE IF EXISTS retail_sales;

CREATE TABLE retail_sales
(
    transaction_id INT PRIMARY KEY,
    sale_date DATE,
    sale_time TIME,
    customer_id INT,
    gender VARCHAR(15),
    age INT,
    category VARCHAR(15),
    price_per_unit FLOAT,
    quantity INT,
    cogs FLOAT,
    total_sale FLOAT
);
```

### View Dataset

```sql
SELECT *
FROM retail_sales;
```

---

## 2️⃣ DATA CLEANING

### Check NULL Values

```sql
SELECT *
FROM retail_sales
WHERE transaction_id IS NULL
   OR sale_date IS NULL
   OR sale_time IS NULL
   OR customer_id IS NULL
   OR gender IS NULL
   OR age IS NULL
   OR category IS NULL
   OR quantity IS NULL
   OR price_per_unit IS NULL
   OR cogs IS NULL
   OR total_sale IS NULL;
```

### Remove NULL Records

```sql
DELETE FROM retail_sales
WHERE transaction_id IS NULL
   OR sale_date IS NULL
   OR sale_time IS NULL
   OR customer_id IS NULL
   OR gender IS NULL
   OR age IS NULL
   OR category IS NULL
   OR quantity IS NULL
   OR price_per_unit IS NULL
   OR cogs IS NULL
   OR total_sale IS NULL;
```

### Standardize Gender Values

```sql
UPDATE retail_sales
SET gender = 'Male'
WHERE gender = 'M';

UPDATE retail_sales
SET gender = 'Female'
WHERE gender = 'F';
```

### Verify Cleaned Data

```sql
SELECT *
FROM retail_sales;
```

---

# 📊 3️⃣ BUSINESS QUESTIONS & SQL SOLUTIONS

### 🟢 Q1. Retrieve all sales transactions made on November 5, 2022.

```sql
SELECT *
FROM retail_sales
WHERE sale_date = '2022-11-05';
```

### 🟢 Q2. Find all Clothing transactions where quantity is greater than 2 during November 2022.

```sql
SELECT *
FROM retail_sales
WHERE category = 'Clothing'
  AND quantity > 2
  AND sale_date >= '2022-11-01'
  AND sale_date < '2022-12-01'
ORDER BY quantity DESC;
```

### 🟢 Q3. Calculate total revenue and total transactions for each product category.

```sql
SELECT
    category,
    SUM(total_sale) AS net_sales,
    COUNT(transaction_id) AS total_orders
FROM retail_sales
GROUP BY category
ORDER BY net_sales DESC;
```

### 🟢 Q4. Find the average age of customers who purchased products from the Beauty category.

```sql
SELECT
    ROUND(AVG(age), 2) AS avg_customer_age
FROM retail_sales
WHERE category = 'Beauty';
```

### 🟢 Q5. Retrieve all transactions where total sales exceeded 1000.

```sql
SELECT *
FROM retail_sales
WHERE total_sale > 1000
ORDER BY total_sale DESC;
```

### 🟢 Q6. Calculate the total number of transactions made by each gender in each product category.

```sql
SELECT
    gender,
    category,
    COUNT(transaction_id) AS total_transactions
FROM retail_sales
GROUP BY gender, category
ORDER BY gender, total_transactions DESC;
```

### 🟡 Q7. Calculate total monthly sales for each year and identify the best-selling month in each year.

```sql
WITH monthly_sales AS
(
    SELECT
        YEAR(sale_date) AS year,
        MONTH(sale_date) AS month,
        SUM(total_sale) AS total_sales,

        RANK() OVER
        (
            PARTITION BY YEAR(sale_date)
            ORDER BY SUM(total_sale) DESC
        ) AS rnk

    FROM retail_sales
    GROUP BY 1, 2
)

SELECT *
FROM monthly_sales
WHERE rnk = 1;
```

### 🟢 Q8. Identify the top 5 customers based on their highest total sales.

```sql
SELECT
    customer_id,
    SUM(total_sale) AS total_sales
FROM retail_sales
GROUP BY customer_id
ORDER BY total_sales DESC
LIMIT 5;
```

### 🟢 Q9. Calculate the number of unique customers who purchased products from each category.

```sql
SELECT
    category,
    COUNT(DISTINCT customer_id) AS unique_customers
FROM retail_sales
GROUP BY category
ORDER BY unique_customers DESC;
```

### 🟡 Q10. Categorize transactions into Morning, Afternoon, and Evening shifts and count orders in each shift.

**Business Logic:**

- Morning: Before 12:00 PM
- Afternoon: 12:00 PM to before 6:00 PM
- Evening: 6:00 PM onward

```sql
SELECT
    CASE
        WHEN sale_time < '12:00:00' THEN 'MORNING'
        WHEN sale_time < '18:00:00' THEN 'AFTERNOON'
        ELSE 'EVENING'
    END AS shift,

    COUNT(*) AS total_orders

FROM retail_sales
GROUP BY shift
ORDER BY total_orders DESC;
```

---

## 🧠 4️⃣ SQL CONCEPTS & SKILLS USED

| SQL Concepts | Application |
|---|---|
| SELECT | Data retrieval |
| WHERE | Data filtering |
| AND / OR | Multiple conditions |
| ORDER BY | Sorting |
| GROUP BY | Data aggregation |
| SUM() | Revenue calculation |
| COUNT() | Transaction counting |
| AVG() | Average calculation |
| ROUND() | Numerical rounding |
| DISTINCT | Unique customers |
| CASE WHEN | Conditional logic |
| CTE | Complex query organization |
| RANK() | Ranking |
| Window Functions | Advanced analysis |
| YEAR() / MONTH() | Date analysis |

---

## 💡 5️⃣ BUSINESS INSIGHTS

This project helps identify:

- Top revenue-generating product categories.
- Best-performing months across different years.
- Highest-value customers.
- Gender-wise purchasing patterns.
- Most active transaction shifts.
- Customer distribution across categories.

*Actual numerical findings should be added after executing the queries.*

---

## 🔄 6️⃣ PROJECT WORKFLOW

```text
Dataset
   ↓
Database Creation
   ↓
Data Cleaning
   ↓
Exploratory Data Analysis
   ↓
Business Questions
   ↓
SQL Query Execution
   ↓
Business Insights
```

---

## 🛠️ 7️⃣ TOOLS & TECHNOLOGIES

- MySQL
- SQL
- MySQL Workbench
- GitHub

---

## 📁 8️⃣ PROJECT STRUCTURE

```text
Retail-Sales-Analysis/
│
├── Dataset/
│   └── retail_sales.csv
│
├── SQL/
│   └── retail_sales_analysis.sql
│
├── Screenshots/
│   └── query_results.png
│
└── README.md
```

---

## 🚀 9️⃣ HOW TO RUN THE PROJECT

1. Clone this repository.
2. Open MySQL Workbench.
3. Create the Retail database.
4. Import the retail sales dataset.
5. Open the SQL project file.
6. Execute the queries.
7. Analyze the results.

---

## 👨‍💻 AUTHOR

**Data Analyst Aspirant**

Skills: SQL | Excel | Python | Power BI

---

<p align="center">

⭐ **If you find this project useful, give this repository a star!**

*Turning Retail Data into Business Insights using SQL.*

</p>
