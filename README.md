# 🛒 RETAIL SALES ANALYSIS
### SQL | Data Analytics | MySQL

<p align="center">
  <img src="https://img.shields.io/badge/MySQL-Database-blue?style=for-the-badge&logo=mysql" />
  <img src="https://img.shields.io/badge/SQL-Data%20Analysis-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Project-Portfolio-success?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge" />
</p>

---

## 📌 TABLE OF CONTENTS

- [Overview](#-project-overview)
- [Objectives](#-project-objectives)
- [Dataset](#-dataset-information)
- [Workflow](#-project-workflow)
- [Data Cleaning](#-data-cleaning)
- [Business Questions](#-business-questions--sql-solutions)
- [SQL Skills](#-sql-skills-used)
- [Key Insights](#-key-business-insights)
- [Project Structure](#-project-structure)
- [How to Run](#-how-to-run)
- [Author](#-author)

---

## 📖 PROJECT OVERVIEW

This project focuses on analyzing retail sales data using **MySQL** to identify sales trends, customer purchasing behavior, and product category performance.

The project follows a complete data analytics workflow, starting with database creation and data cleaning, followed by exploratory data analysis and business problem-solving using SQL queries.

<details>
<summary>🔍 <b>What does this project cover?</b></summary>

- Retail sales performance analysis
- Customer behavior analysis
- Product category analysis
- Monthly and yearly revenue trends
- Top customer identification
- Gender-based sales analysis
- Time-based transaction analysis

</details>

---

## 🎯 PROJECT OBJECTIVES

| No. | Objective |
|---|---|
| 01 | Analyze overall retail sales |
| 02 | Identify top-performing categories |
| 03 | Understand customer purchasing patterns |
| 04 | Analyze monthly and yearly revenue |
| 05 | Identify high-value customers |
| 06 | Compare sales by gender |
| 07 | Analyze orders by time shifts |

---

## 📂 DATASET INFORMATION

**Database:** `Retail`

**Table:** `retail_sales`

| Column | Data Type | Description |
|---|---|---|
| transaction_id | INT | Unique transaction ID |
| sale_date | DATE | Transaction date |
| sale_time | TIME | Transaction time |
| customer_id | INT | Customer identifier |
| gender | VARCHAR | Customer gender |
| age | INT | Customer age |
| category | VARCHAR | Product category |
| price_per_unit | FLOAT | Unit price |
| quantity | INT | Quantity purchased |
| cogs | FLOAT | Cost of goods sold |
| total_sale | FLOAT | Total sales amount |

<details>
<summary>📊 <b>View Dataset Preview</b></summary>

| transaction_id | gender | category | quantity | total_sale |
|---|---|---|---|---|
| 1 | Male | Clothing | 3 | 1500 |
| 2 | Female | Beauty | 2 | 800 |
| 3 | Male | Electronics | 1 | 2500 |

*Illustrative preview, not actual dataset records.*

</details>

---

## 🔄 PROJECT WORKFLOW

```mermaid
flowchart TD
    A[Retail Sales Dataset] --> B[Database Creation]
    B --> C[Data Exploration]
    C --> D[Data Cleaning]
    D --> E[SQL Analysis]
    E --> F[Business Questions]
    F --> G[Insights & Findings]
```

---

## 🧹 DATA CLEANING

<details>
<summary>1️⃣ Check Missing Values</summary>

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

</details>

<details>
<summary>2️⃣ Remove NULL Records</summary>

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

</details>

<details>
<summary>3️⃣ Standardize Gender Values</summary>

```sql
UPDATE retail_sales
SET gender = 'Male'
WHERE gender = 'M';

UPDATE retail_sales
SET gender = 'Female'
WHERE gender = 'F';
```

</details>

<details>
<summary>4️⃣ Verify Cleaned Data</summary>

```sql
SELECT *
FROM retail_sales;
```

</details>

---

## 📊 BUSINESS QUESTIONS & SQL SOLUTIONS

<details>
<summary>🟢 Q1. Retrieve all sales made on November 5, 2022.</summary>

```sql
SELECT *
FROM retail_sales
WHERE sale_date = '2022-11-05';
```

</details>

<details>
<summary>🟢 Q2. Find Clothing transactions with quantity greater than 2 in November 2022.</summary>

```sql
SELECT *
FROM retail_sales
WHERE category = 'Clothing'
  AND quantity > 2
  AND sale_date >= '2022-11-01'
  AND sale_date < '2022-12-01'
ORDER BY quantity DESC;
```

</details>

<details>
<summary>🟢 Q3. Calculate total revenue and transactions for each category.</summary>

```sql
SELECT
    category,
    SUM(total_sale) AS net_sales,
    COUNT(transaction_id) AS total_orders
FROM retail_sales
GROUP BY category
ORDER BY net_sales DESC;
```

</details>

<details>
<summary>🟢 Q4. Find the average age of customers purchasing Beauty products.</summary>

```sql
SELECT
    ROUND(AVG(age), 2) AS avg_customer_age
FROM retail_sales
WHERE category = 'Beauty';
```

</details>

<details>
<summary>🟢 Q5. Retrieve transactions where total sales exceeded 1000.</summary>

```sql
SELECT *
FROM retail_sales
WHERE total_sale > 1000
ORDER BY total_sale DESC;
```

</details>

<details>
<summary>🟢 Q6. Calculate transactions by gender and category.</summary>

```sql
SELECT
    gender,
    category,
    COUNT(transaction_id) AS total_transactions
FROM retail_sales
GROUP BY gender, category
ORDER BY gender, total_transactions DESC;
```

</details>

<details>
<summary>🟡 Q7. Identify the highest-selling month in each year.</summary>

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
<summary>🟢 Q8. Identify the top 5 customers based on total sales.</summary>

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
<summary>🟢 Q9. Calculate unique customers in each product category.</summary>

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
<summary>🟡 Q10. Categorize transactions into Morning, Afternoon, and Evening shifts.</summary>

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

---

## 🧠 SQL SKILLS USED

<details>
<summary>📚 <b>Explore SQL Concepts</b></summary>

| SQL Concept | Usage |
|---|---|
| SELECT | Retrieve data |
| WHERE | Filter records |
| AND / OR | Multiple conditions |
| ORDER BY | Sort data |
| GROUP BY | Group records |
| SUM() | Calculate revenue |
| COUNT() | Count transactions |
| AVG() | Calculate averages |
| ROUND() | Round numerical values |
| DISTINCT | Find unique customers |
| CASE WHEN | Conditional categorization |
| CTE | Organize complex queries |
| RANK() | Rank sales performance |
| Window Functions | Advanced analysis |
| YEAR() / MONTH() | Date analysis |

</details>

---

## 💡 KEY BUSINESS INSIGHTS

The project is designed to identify:

- 🛍️ Highest revenue-generating product categories.
- 📅 Best-performing sales months.
- 👥 Top revenue-generating customers.
- 🚻 Gender-wise purchasing patterns.
- ⏰ Most active transaction shifts.
- 📈 Customer distribution across categories.

*Actual findings and numerical results can be added after executing the SQL queries.*

---

## 🗂️ PROJECT STRUCTURE

```text
Retail-Sales-Analysis/
│
├── Dataset/
│   └── retail_sales.csv
│
├── SQL/
│   └── retail_sales_analysis.sql
│
├── README.md
│
└── Screenshots/
    └── query_results.png
```

---

## ⚙️ HOW TO RUN THIS PROJECT

1. Clone this repository.
2. Open MySQL Workbench.
3. Create the Retail database.
4. Import the retail sales dataset.
5. Open `retail_sales_analysis.sql`.
6. Execute the SQL queries.
7. Explore the business analysis results.

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

---

## 🛠️ TOOLS & TECHNOLOGIES

<p>
<img src="https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white" />
<img src="https://img.shields.io/badge/SQL-Database-blue?style=flat" />
<img src="https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white" />
</p>

- MySQL
- SQL
- GitHub
- MySQL Workbench

---

## 👨‍💻 AUTHOR

**Data Analyst Aspirant**

Skills: SQL | Excel | Python | Power BI

---

<p align="center">
  <b>⭐ If you find this project useful, don't forget to star this repository!</b>
  <br/>
  <i>Learning SQL through real-world business problems.</i>
</p>
