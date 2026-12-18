🌍 World Layoffs Data Cleaning Using SQL

📌 Project Overview

This project focuses on cleaning and preparing a World Layoffs dataset using MySQL. The main objective is to transform raw and inconsistent data into a clean, structured dataset suitable for further analysis and business insights.

🎯 Business Problem

Raw datasets often contain duplicate records, missing values, inconsistent text formats, and incorrect date formats. These data quality issues can affect the accuracy of analysis and business decision-making.

This project addresses these issues through SQL-based data cleaning techniques.

🛠️ Tools & Technologies

* MySQL
* MySQL Workbench
* SQL

📂 Dataset Description

The dataset contains global company layoff information, including:

* Company
* Location
* Industry
* Total Laid Off
* Percentage Laid Off
* Date
* Stage
* Country
* Funds Raised (Millions)

📥 Dataset Source

The World Layoffs dataset was obtained from Alex The Analyst’s YouTube tutorial and used for educational and portfolio purposes.

Credit: Alex The Analyst.

🔍 Data Cleaning Process

1. Creating Staging Tables

* Created staging tables using CREATE TABLE LIKE.
* Copied original dataset records using INSERT INTO SELECT.
* Preserved the original dataset during cleaning operations.

2. Removing Duplicates

* Identified duplicate records using ROW_NUMBER().
* Used PARTITION BY to identify duplicate rows.
* Created CTEs (Common Table Expressions).
* Removed duplicate records using DELETE.

3. Standardizing Data

* Removed unwanted spaces using TRIM().
* Standardized company names.
* Corrected inconsistent industry values.
* Standardized country names.
* Used LIKE to identify and correct inconsistent values.

4. Handling Date Values

* Converted text-based dates into proper date format using STR_TO_DATE().
* Modified the date column using ALTER TABLE.

5. Handling NULL and Missing Values

* Identified NULL and blank values.
* Updated missing industry information using self-joins.
* Identified records with missing layoff information.
* Removed records where both total_laid_off and percentage_laid_off were NULL.

6. Final Data Cleaning

* Verified the cleaned dataset using SELECT queries.
* Removed the temporary row_num column.
* Prepared the final cleaned staging table for further analysis.

💡 SQL Concepts Used

* SELECT, INSERT, UPDATE and DELETE
* CREATE TABLE and ALTER TABLE
* ROW_NUMBER() and PARTITION BY
* Common Table Expressions (CTEs)
* Self JOIN
* TRIM()
* LIKE
* STR_TO_DATE()
* DISTINCT
* NULL handling

📊 Project Outcome

Successfully cleaned and standardized the World Layoffs dataset by identifying and removing duplicate records, correcting inconsistent values, handling missing data, and preparing a structured dataset for further Exploratory Data Analysis (EDA).

📚 Key Learnings

* Practical experience with SQL data cleaning.
* Understanding duplicate identification and removal.
* Handling NULL and missing values.
* Data standardization techniques.
* Working with staging tables and CTEs.
* Improving data quality for reliable analysis.

👩‍💻 Author

Deepika Gadideshi

Aspiring Data Analyst

Skills: SQL | Python | Power BI

## 📸 Project Screenshots

### 1. Raw Dataset
![Raw Data](Screenshots/1_raw_data.png)

### 2. Duplicate Identification
![Duplicate Identification](Screenshots/2_duplicate_identification.png)

### 3. Data Cleaning and Standardization
See the Screenshots folder for the complete cleaning process, including company, industry, country, and date standardization, NULL handling, and the self-join process.

### 4. Final Cleaned Dataset
![Final Cleaned Data](Screenshots/10_final_cleaned_date.png)
