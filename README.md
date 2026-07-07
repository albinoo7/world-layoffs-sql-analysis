# World Layoffs Data Analysis (SQL Portfolio Project)

## Overview
End-to-end SQL project analyzing global layoffs data from 2022. This project demonstrates data cleaning and exploratory data analysis skills using MySQL.

I followed the [Alex The Analyst Data Analyst Bootcamp](https://www.youtube.com/@AlexTheAnalyst) for this project.

## Project Goals
- Clean messy raw data
- Explore trends and insights about company layoffs
- Prepare the data for further analysis or visualization

## Skills Demonstrated
- Data Cleaning (duplicates, NULL values, standardization)
- Exploratory Data Analysis (EDA)
- Window Functions (`ROW_NUMBER()`, rolling totals)
- Common Table Expressions (CTEs)
- Aggregations, Grouping, and Date handling
- MySQL Workbench

## Files in this Repository
- `layoffs.csv` — Original raw dataset
- `layoffs_cleaning.sql` — All data cleaning steps
- `layoffs_eda.sql` — Exploratory Data Analysis queries
- `README.md` — Project documentation (this file)

## Project Steps

### 1. Data Cleaning
- Removed duplicate records using `ROW_NUMBER()`
- Standardized company names and industry categories
- Converted date formats
- Handled NULL values in key columns
- Dropped unnecessary columns

### 2. Exploratory Data Analysis (EDA)
- Identified companies with the highest layoffs
- Analyzed layoffs by industry, country, and stage
- Explored percentage of workforce laid off
- Calculated rolling totals of layoffs over time
- Found patterns between funding raised and layoffs

## Key Insights
(Replace these with your actual findings)
- The United States had the highest number of layoffs
- Consumer and Retail industries were heavily impacted
- Many companies in "Post-IPO" stage conducted large layoffs
- Some companies laid off 100% of their workforce
- [Add 2-3 more insights you found]

## How to Run the Project
1. Download the files
2. Import `layoffs.csv` into MySQL
3. Run `layoffs_cleaning.sql` first
4. Then run `layoffs_eda.sql`

## Future Improvements
- Connect to Power BI / Tableau for visualizations
- Add more advanced analysis (year-over-year comparison, etc.)

## Tools Used
- MySQL
- MySQL Workbench
- Git & GitHub

---

