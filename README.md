📊 Data Cleaning & Exploration of Layoffs Dataset (SQL)

This project focuses on cleaning, transforming, and exploring a real layoffs dataset using SQL.
The goal is to build a clean, reliable version of the dataset and perform analysis to identify patterns and trends across industries, countries, and companies.

🔍 Project Objectives

Clean raw dataset and handle dirty or inconsistent data

Identify and remove duplicates

Standardize column values

Handle NULL values

Create a cleaned staging table

Perform exploratory analysis (EDA) using SQL

Discover insights about layoffs globally

🗂️ Dataset Description

The dataset includes company information and layoff records:

Company

Industry

Country

Date

Total layoffs

Percentage laid off

Stage (e.g., Series A, Public, etc.)

Funds raised (in millions)

The dataset contains real-world inconsistencies, making it ideal for practicing SQL data cleaning.

🛠️ Tools & Technologies

MySQL

SQL (CTEs, JOINS, Window Functions, String Functions)

🧹 Data Cleaning Steps

1. Created a Staging Table

Cloned the raw dataset into a staging table to avoid modifying original data.

CREATE TABLE layoffs_staging AS
SELECT *
FROM layoffs;

2. Identified and Removed Duplicates

Used window functions to detect duplicates.

WITH duplicate_cte AS (
  SELECT *, 
    ROW_NUMBER() OVER (PARTITION BY company, industry, total_laid_off, percentage_laid_off, date) AS row_num
  FROM layoffs_staging
)
DELETE FROM layoffs_staging
WHERE company IN (SELECT company FROM duplicate_cte WHERE row_num > 1);

3. Standardized Text Fields

Example: Fixing inconsistent industry/country names.

UPDATE layoffs_staging
SET industry = 'Crypto'
WHERE industry LIKE '%Crypto%';

4. Handled NULL & Blank Values
UPDATE layoffs_staging
SET industry = NULL
WHERE industry = '';

5. Removed Outliers / Invalid Records

Filtered unrealistic values based on business logic.

📈 Exploratory Data Analysis (SQL)
Total layoffs per industry
SELECT industry, SUM(total_laid_off) AS total_layoffs
FROM layoffs_staging
GROUP BY industry
ORDER BY total_layoffs DESC;

Layoffs by country
SELECT country, SUM(total_laid_off)
FROM layoffs_staging
GROUP BY country;

Trend of layoffs over time
SELECT DATE_FORMAT(date, '%Y-%m') AS month, SUM(total_laid_off)
FROM layoffs_staging
GROUP BY month
ORDER BY month;

Top 10 most impacted companies
SELECT company, SUM(total_laid_off)
FROM layoffs_staging
GROUP BY company
ORDER BY SUM(total_laid_off) DESC
LIMIT 10;

📌 Key Insights

Certain industries like Tech, Retail, and Crypto experienced the largest layoffs.

Layoff peaks correspond to global economic downturns.

Some companies had high layoff percentages, indicating restructuring or near shutdown.


📂 Project Structure
📁 layoffs_sql_project
├── README.md
└── layoffs_cleaning.sql

🚀 What I Learned

Real-world SQL data cleaning

Handling duplicates using window functions

Transforming and standardizing messy data

Performing SQL-based EDA

Building clean analytical tables

🤝 Contributions

Contributions, issues, and suggestions are welcome!
