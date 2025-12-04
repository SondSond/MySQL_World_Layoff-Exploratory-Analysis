# MySQL_World_Layoff-Exploratory-Analysis
This project explores global layoff trends using MySQL and DBeaver. It highlights companies with the highest job cuts, compares industry-level impacts, and analyzes year-over-year patterns. Includes cleaned datasets, ranking logic, and reproducible SQL scripts for data-driven storytelling.

-- ============================================
-- 📊 DATA CLEANING SCRIPT: World Layoff Dataset
-- Author: Anthony
-- Purpose: Clean, standardize, and deduplicate layoff data
-- Tools: MySQL + DBeaver
-- ============================================

-- 🔍 Preview raw data
SELECT * FROM World_layoff.layoffs;

-- ============================================
-- 🧹 STEP 1: Remove duplicates
-- ============================================

-- Create staging table to isolate cleaning steps
CREATE TABLE IF NOT EXISTS layoffs_staging LIKE layoffs;

-- Load raw data into staging
INSERT INTO layoffs_staging SELECT * FROM layoffs;

-- Identify duplicates using ROW_NUMBER()
WITH duplicate_cte AS (
    SELECT *, ROW_NUMBER() OVER (
        PARTITION BY company, location, industry, total_laid_off,
                     percentage_laid_off, `date`, stage, country, funds_raised_millions
    ) AS row_num
    FROM layoffs_staging
)
SELECT * FROM duplicate_cte WHERE row_num > 1;

-- Attempted DELETE using CTE (not supported in MySQL directly)
-- Instead, recreate clean table and filter out duplicates

-- ============================================
-- 🧱 STEP 2: Create clean staging table
-- ============================================

DROP TABLE IF EXISTS layoffs_staging2;

CREATE TABLE layoffs_staging2 (
    company TEXT,
    location TEXT,
    industry TEXT,
    total_laid_off INT DEFAULT NULL,
    percentage_laid_off TEXT,
    date TEXT,
    stage TEXT,
    country TEXT,
    funds_raised_millions INT DEFAULT NULL,
    row_num INT
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

-- Insert deduplicated data using ROW_NUMBER()
INSERT INTO layoffs_staging2 (
    company, location, industry, total_laid_off, percentage_laid_off,
    date, stage, country, funds_raised_millions, row_num
)
SELECT 
    company,
    location,
    industry,
    NULLIF(total_laid_off, 'NULL'),
    percentage_laid_off,
    date,
    stage,
    country,
    NULLIF(funds_raised_millions, 'NULL'),
    ROW_NUMBER() OVER (
        PARTITION BY company, location, industry, total_laid_off,
                     percentage_laid_off, date, stage, country, funds_raised_millions
    ) AS row_num
FROM layoffs_staging;

-- Remove duplicate rows
DELETE FROM layoffs_staging2 WHERE row_num > 1;

-- ============================================
-- 🧼 STEP 3: Standardize text fields
-- ============================================

-- Trim whitespace from company names
UPDATE layoffs_staging2 SET company = TRIM(company);

-- Normalize industry labels (e.g., 'Crypto', 'Crypto/Web3', etc.)
UPDATE layoffs_staging2 SET industry = 'Crypto' WHERE industry LIKE 'Crypto%';

-- Clean country names (remove trailing punctuation)
UPDATE layoffs_staging2
SET country = TRIM(TRAILING '.' FROM country)
WHERE country LIKE 'United States%';

-- ============================================
-- 🕳️ STEP 4: Handle NULL and placeholder values
-- ============================================

-- Convert date strings to DATE format
UPDATE layoffs_staging2
SET date = CASE 
    WHEN date IS NULL OR date = '' OR date = 'NULL' THEN NULL
    ELSE STR_TO_DATE(date, '%m/%d/%Y')
END;

-- Alter column type to DATE
ALTER TABLE layoffs_staging2 MODIFY COLUMN date DATE;

-- Replace 'NULL' strings with actual NULLs
UPDATE layoffs_staging2 SET percentage_laid_off = NULL WHERE percentage_laid_off = 'NULL';
UPDATE layoffs_staging2 SET industry = NULL WHERE industry = '' OR industry = 'NULL';

-- Fill missing industry values using matching company/location pairs
UPDATE layoffs_staging2 ls1
JOIN layoffs_staging2 ls2 ON ls1.company = ls2.company AND ls1.location = ls2.location
SET ls1.industry = ls2.industry
WHERE ls1.industry IS NULL AND ls2.industry IS NOT NULL;

-- Remove rows with no layoff data
DELETE FROM layoffs_staging2
WHERE total_laid_off IS NULL AND percentage_laid_off = 'NULL';

-- ============================================
-- 🧹 Final cleanup
-- ============================================

-- Drop helper column
ALTER TABLE layoffs_staging2 DROP COLUMN row_num;

-- ✅ Cleaned dataset is now ready for analysis
SELECT * FROM layoffs_staging2;



-- ============================================================
-- 📊 EXPLORATORY DATA ANALYSIS (EDA)
-- Dataset: World Layoff Dataset (Cleaned)
-- Purpose: Explore trends, patterns, and insights after cleaning
-- ============================================================


-- ------------------------------------------------------------
-- ✅ Convert placeholder "NULL" strings into actual NULL values
-- ------------------------------------------------------------
UPDATE layoffs_staging2
SET percentage_laid_off = NULL
WHERE percentage_laid_off = 'NULL';


-- ------------------------------------------------------------
-- ✅ Identify companies with 100% layoffs (percentage = 1)
-- Useful for spotting full shutdowns or major restructuring
-- ------------------------------------------------------------
SELECT *
FROM layoffs_staging2
WHERE percentage_laid_off = 1
ORDER BY funds_raised_millions DESC;


-- ------------------------------------------------------------
-- ✅ Total layoffs per company
-- Shows which companies laid off the most employees overall
-- ------------------------------------------------------------
SELECT company, SUM(total_laid_off) AS total_laid_off
FROM layoffs_staging2
GROUP BY company
ORDER BY total_laid_off DESC;


-- ------------------------------------------------------------
-- ✅ Date range of the dataset
-- Helps understand the time coverage of the layoff data
-- ------------------------------------------------------------
SELECT MIN(date) AS earliest_date,
       MAX(date) AS latest_date
FROM layoffs_staging2;


-- ------------------------------------------------------------
-- ✅ Total layoffs by industry
-- Reveals which industries were hit hardest
-- ------------------------------------------------------------
SELECT industry, SUM(total_laid_off) AS total_laid_off
FROM layoffs_staging2
GROUP BY industry
ORDER BY total_laid_off DESC;


-- ------------------------------------------------------------
-- ✅ Total layoffs by country
-- Useful for geographic impact analysis
-- ------------------------------------------------------------
SELECT country, SUM(total_laid_off) AS total_laid_off
FROM layoffs_staging2
GROUP BY country
ORDER BY total_laid_off DESC;


-- ------------------------------------------------------------
-- ✅ Total layoffs by year
-- Shows macro trends and economic cycles
-- ------------------------------------------------------------
SELECT YEAR(date) AS year,
       SUM(total_laid_off) AS total_laid_off
FROM layoffs_staging2
GROUP BY YEAR(date)
ORDER BY year DESC;


-- ------------------------------------------------------------
-- ✅ Total layoffs by company stage (Startup, Series A, Public, etc.)
-- Helps understand which maturity levels were most affected
-- ------------------------------------------------------------
SELECT stage, SUM(total_laid_off) AS total_laid_off
FROM layoffs_staging2
GROUP BY stage
ORDER BY total_laid_off DESC;


-- ------------------------------------------------------------
-- ✅ Average percentage laid off per company
-- Highlights companies with the most severe proportional cuts
-- ------------------------------------------------------------
SELECT company,
       AVG(percentage_laid_off) AS avg_percentage_laid_off
FROM layoffs_staging2
GROUP BY company
ORDER BY avg_percentage_laid_off DESC;


-- ------------------------------------------------------------
-- ✅ Monthly layoffs (YYYY-MM format)
-- Useful for time-series visualization
-- ------------------------------------------------------------
SELECT SUBSTRING(date, 1, 7) AS month,
       SUM(total_laid_off) AS total_laid_off
FROM layoffs_staging2
WHERE SUBSTRING(date, 1, 7) IS NOT NULL
GROUP BY month
ORDER BY month ASC;


-- ------------------------------------------------------------
-- ✅ Rolling total of layoffs over time
-- Shows cumulative impact month by month
-- ------------------------------------------------------------
WITH Rolling_total AS (
    SELECT SUBSTRING(date, 1, 7) AS month,
           SUM(total_laid_off) AS total_laid
    FROM layoffs_staging2
    WHERE SUBSTRING(date, 1, 7) IS NOT NULL
    GROUP BY month
    ORDER BY month ASC
)
SELECT month,
       total_laid,
       SUM(total_laid) OVER (ORDER BY month) AS rolling_total
FROM Rolling_total;


-- ------------------------------------------------------------
-- ✅ Total layoffs per company (repeated for convenience)
-- ------------------------------------------------------------
SELECT company, SUM(total_laid_off) AS total_laid_off
FROM layoffs_staging2
GROUP BY company
ORDER BY total_laid_off DESC;


-- ------------------------------------------------------------
-- ✅ Total layoffs per company per year
-- Helps identify peak years for each company
-- ------------------------------------------------------------
SELECT company,
       YEAR(date) AS year,
       SUM(total_laid_off) AS total_laid_off
FROM layoffs_staging2
GROUP BY company, YEAR(date)
ORDER BY total_laid_off DESC;


-- ------------------------------------------------------------
-- ✅ Top 5 companies with the most layoffs per year
-- Uses window functions to rank companies annually
-- ------------------------------------------------------------
WITH Company_Year AS (
    SELECT company,
           YEAR(date) AS years,
           SUM(total_laid_off) AS total_laid_off
    FROM layoffs_staging2
    GROUP BY company, YEAR(date)
),
Company_Year_Rank AS (
    SELECT *,
           DENSE_RANK() OVER (PARTITION BY years ORDER BY total_laid_off DESC) AS ranking
    FROM Company_Year
    WHERE years IS NOT NULL
)
SELECT *
FROM Company_Year_Rank
WHERE ranking <= 5;


-- ------------------------------------------------------------
-- ✅ Top 5 industries with the most layoffs per year
-- Similar ranking logic but grouped by industry
-- ------------------------------------------------------------
WITH Industry_Year AS (
    SELECT industry,
           YEAR(date) AS years,
           SUM(total_laid_off) AS total_laid_off
    FROM layoffs_staging2
    GROUP BY industry, YEAR(date)
),
Industry_Year_Rank AS (
    SELECT *,
           DENSE_RANK() OVER (PARTITION BY years ORDER BY total_laid_off DESC) AS ranking
    FROM Industry_Year
    WHERE years IS NOT NULL
)
SELECT *
FROM Industry_Year_Rank
WHERE ranking <= 5;
