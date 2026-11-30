# 🛒 Retail Sales Analysis | SQL Data Analytics Project

<p align="center">

**End-to-End SQL Data Analysis Project**

![SQL](https://img.shields.io/badge/SQL-MySQL-blue?style=for-the-badge&logo=mysql&logoColor=white)
![Analysis](https://img.shields.io/badge/Project-Data%20Analysis-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

</p>

---

## 📌 Project Overview

This project focuses on analyzing retail sales data using **SQL (MySQL)** to identify meaningful business insights, understand customer purchasing behavior, and evaluate sales performance.

The project covers the complete data analysis workflow, including database creation, data cleaning, exploratory data analysis (EDA), and business-driven SQL queries.

## 🎯 Project Objectives

- Analyze overall retail sales performance.
- Identify top-performing product categories.
- Understand customer purchasing behavior.
- Analyze monthly and yearly sales trends.
- Identify high-value customers.
- Evaluate sales performance by gender.
- Analyze transaction patterns based on time shifts.

## 🗂️ Dataset Information

**Table Name:** `retail_sales`

| Column | Description |
|---|---|
| transaction_id | Unique transaction identifier |
| sale_date | Date of transaction |
| sale_time | Time of transaction |
| customer_id | Unique customer identifier |
| gender | Customer gender |
| age | Customer age |
| category | Product category |
| price_per_unit | Price per unit |
| quantity | Number of units purchased |
| cogs | Cost of goods sold |
| total_sale | Total transaction amount |

## ⚙️ Project Workflow

```text
          RETAIL SALES ANALYSIS
                   |
                   ▼
          Database Creation
                   |
                   ▼
             Data Cleaning
                   |
                   ▼
       Exploratory Data Analysis
                   |
                   ▼
         Business Questions
                   |
                   ▼
           SQL Query Analysis
                   |
                   ▼
          Business Insights
```

## 🧹 1. Data Cleaning

The following cleaning operations were performed:

- Checked missing values (NULL).
- Identified incomplete records.
- Removed rows containing NULL values.
- Standardized gender values:
  - M → Male
  - F → Female
- Verified cleaned records.

## 📊 2. Business Questions & SQL Analysis

This project answers 10 business questions.

<details>
<summary><b>Q1. Retrieve all sales transactions made on November 5, 2022.</b></summary>

```sql
SELECT *
FROM retail_sales
WHERE sale_date = '2022-11-05';
```
</details>

<details>
<summary><b>Q2. Find Clothing transactions with quantity greater than 2 during November 2022.</b></summary>

```sql
SELECT *
FROM retail_sales
WHERE category = 'Clothing'
  AND quantity > 2
  AND sale_date >= '2022-11-01'
  AND sale_date < '2022-12-01';
```
</details>

<details>
<summary><b>Q3. Calculate total revenue and transactions for each category.</b></summary>

```sql
SELECT
    category,
    SUM(total_sale) AS net_sales,
    COUNT(transaction_id) AS total_orders
FROM retail_sales
GROUP BY category;
```
</details>

<details>
<summary><b>Q4. Find the average age of customers purchasing Beauty products.</b></summary>

```sql
SELECT
    ROUND(AVG(age), 2) AS avg_customer_age
FROM retail_sales
WHERE category = 'Beauty';
```
</details>

<details>
<summary><b>Q5. Retrieve transactions where total sales exceeded 1000.</b></summary>

```sql
SELECT *
FROM retail_sales
WHERE total_sale > 1000
ORDER BY total_sale DESC;
```
</details>

<details>
<summary><b>Q6. Calculate transactions by gender and product category.</b></summary>

```sql
SELECT
    gender,
    category,
    COUNT(transaction_id) AS total_transactions
FROM retail_sales
GROUP BY gender, category;
```
</details>

<details>
<summary><b>Q7. Identify the highest-selling month in each year.</b></summary>

```sql
WITH monthly_sales AS (
    SELECT
        YEAR(sale_date) AS year,
        MONTH(sale_date) AS month,
        SUM(total_sale) AS total_sales,

        RANK() OVER (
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
</details>

<details>
<summary><b>Q8. Identify the top 5 customers based on total sales.</b></summary>

```sql
SELECT
    customer_id,
    SUM(total_sale) AS total_sales
FROM retail_sales
GROUP BY customer_id
ORDER BY total_sales DESC
LIMIT 5;
```
</details>

<details>
<summary><b>Q9. Calculate unique customers for each product category.</b></summary>

```sql
SELECT
    category,
    COUNT(DISTINCT customer_id) AS unique_customers
FROM retail_sales
GROUP BY category
ORDER BY unique_customers DESC;
```
</details>

<details>
<summary><b>Q10. Categorize transactions into Morning, Afternoon, and Evening shifts.</b></summary>

```sql
SELECT
    CASE
        WHEN sale_time < '12:00:00' THEN 'Morning'
        WHEN sale_time < '18:00:00' THEN 'Afternoon'
        ELSE 'Evening'
    END AS shift,

    COUNT(*) AS total_orders

FROM retail_sales
GROUP BY shift
ORDER BY total_orders DESC;
```
</details>

## 🧠 SQL Concepts & Skills Used

| SQL Concept | Application |
|---|---|
| SELECT | Retrieve records |
| WHERE | Filter transactions |
| AND / OR | Apply multiple conditions |
| ORDER BY | Sort results |
| GROUP BY | Aggregate sales |
| SUM() | Calculate revenue |
| COUNT() | Count transactions |
| AVG() | Calculate average age |
| ROUND() | Round numerical values |
| DISTINCT | Find unique customers |
| CASE WHEN | Categorize transactions |
| CTE (WITH) | Organize complex queries |
| RANK() | Rank monthly sales |
| EXTRACT / YEAR / MONTH | Analyze dates |

## 💡 Business Value

The analysis helps answer important retail business questions:

- Which product categories generate the most revenue?
- Which months perform best each year?
- Who are the highest-value customers?
- How does purchasing behavior differ by gender?
- Which time shifts receive the most transactions?
- How many unique customers purchase from each category?

*Actual business findings should be added after executing the queries and reviewing the results.*

## 🛠️ Tools & Technologies

- **Database:** MySQL
- **Language:** SQL
- **Analysis:** Exploratory Data Analysis (EDA)
- **Documentation:** GitHub Markdown

## 🚀 How to Run This Project

1. Install MySQL.
2. Open MySQL Workbench or your preferred SQL editor.
3. Create or select the Retail database.
4. Import the retail sales dataset.
5. Execute the SQL script.
6. Review the query results.

## 📁 Project Structure

```text
Retail-Sales-Analysis/
│
├── dataset/
│   └── retail_sales.csv
│
├── SQL/
│   └── retail_sales_analysis.sql
│
└── README.md
```

## 👨‍💻 Author

**Data Analyst | SQL | Excel | Power BI | Python**

This project demonstrates practical SQL skills and business-oriented data analysis.

---

⭐ If you find this project useful, consider giving this repository a star!

