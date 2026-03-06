# Financial-Loan-Data-Analysis-python-mysql-power-bi-Excel
Financial Loan Data Analysis

Project Overview

This project analyzes financial loan data to identify lending patterns, borrower characteristics, and regional loan performance. The goal of the project is to transform raw loan data into meaningful business insights using data cleaning, SQL analysis, and interactive dashboards.

The project follows a complete end-to-end data analytics workflow, including data preprocessing, database integration, SQL-based analysis, and dashboard visualization.

Tools & Technologies Used
Python (Jupyter Notebook)
MySQL
Power BI
Microsoft Excel

Project Workflow
1. Data Cleaning & Exploration (Python – Jupyter Notebook)
The dataset was first explored and cleaned using Python.

Key steps performed:
Dataset overview using:
df.info()

df.describe()

Identification of missing values using:

df.isnull().sum()

Data preprocessing:

Removed unnecessary columns
Replaced or handled null values
Standardized column formats

2. Database Integration (MySQL)
After cleaning the dataset in Python, the processed data was loaded into a MySQL database using a Python connector.
This enabled performing SQL queries to extract analytical insights from the dataset.
3. SQL Data Analysis
Several analytical SQL queries were written to generate business insights.
Insight 1: Year-wise Loan Amount Statistics
Analyzed loan distribution across different years to understand lending growth trends.
Insight 2: Grade & Sub-grade Wise Loan Analysis
Examined loan distribution across borrower credit grades and sub-grades to identify risk-based lending patterns.
Insight 3: Verified vs Non-Verified Loan Analysis
Compared loan amounts between verified and non-verified borrowers to understand the impact of verification status on lending.
Insight 4: State-wise Loan Status Analysis
Analyzed loan status distribution across states to identify regional lending trends and potential risk areas.
Insight 5: Home Ownership vs Loan Distribution
Studied how borrower home ownership status affects loan distribution and borrowing patterns.

4. Data Visualization
Power BI Dashboard
An interactive Power BI dashboard was developed to visualize key metrics and trends including:
Loan distribution by year
Loan distribution by grade and sub-grade
Verified vs non-verified borrower analysis
State-wise loan performance
Home ownership loan distribution

Excel Dashboard

An additional dashboard was created in Microsoft Excel to present summarized insights and support data exploration.
Key Business Insights
Loan issuance trends show variation across years, indicating changes in lending demand.
Higher credit grades are associated with larger volumes of approved loans.
Verified borrowers contribute significantly to overall loan amounts.
Certain states show higher loan activity compared to others.
Borrowers with rented or mortgaged homes account for a major portion of loans.

Skills Demonstrated
Data Cleaning & Preprocessing
Exploratory Data Analysis
SQL Query Writing
Database Integration
Data Visualization
Business Insight Generation

Project Architecture
Raw Dataset → Python Data Cleaning → MySQL Database → SQL Analysis → Power BI Dashboard → Excel Dashboard
            Conclusion

This project demonstrates the complete lifecycle of a data analytics project, from raw data processing to actionable business insights using multiple analytical tools.
It highlights practical skills in Python, SQL, Power BI, and Excel, which are essential for data analyst roles.
