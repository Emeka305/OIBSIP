a# OIBSIP Data Analytics – Level 1, Task 3: Data Cleaning

## Project Overview
This project focuses on cleaning a deliberately messy Iris dataset using Python and Pandas. The goal was to improve data quality by identifying and handling missing values, duplicate records, inconsistent text entries, incorrect data types, and invalid measurements.

## Tools and Technologies
- Python
- Pandas
- NumPy
- Jupyter Notebook

## Dataset Information
The original dataset contains 2,110 rows and 9 columns, including flower measurements, species labels, collection dates, locations, and measurement teams.

## Data Cleaning Steps
1. Inspected the dataset structure and identified data quality issues.
2. Removed duplicate records.
3. Converted measurement columns from text to numeric values.
4. Identified and handled invalid numerical measurements.
5. Standardised inconsistent species names.
6. Standardised site names.
7. Converted collection dates into datetime format.
8. Handled missing values using median imputation for numerical columns and `unknown` for missing site and measurement-team values.
9. Preserved missing species and collection dates where reliable replacement values were unavailable.

## Before and After Cleaning

| Data Quality Check | Before | After |
|---|---:|---:|
| Total Rows | 2,110 | 2,030 |
| Total Columns | 9 | 9 |
| Duplicate Records | 80 | 0 |
| Missing Values | 648 | 151 |
| Measurement Data Types | Text | Numeric |
| Collection Date | Text | Datetime |

## Final Result
The dataset was reduced from 2,110 to 2,030 records after duplicate removal. Numerical measurements and categorical values were cleaned and standardised. The final cleaned dataset was saved as `iris_cleaned.csv`.

## Project Files
- `Data_Cleaning.ipynb` – Jupyter Notebook containing the cleaning process.
- `iris_dirty_2000.csv` – Original messy dataset.
- `iris_cleaned.csv` – Final cleaned dataset.
- `dataset-metadata.json` – Dataset metadata.

## Author
OIBSIP Data Analytics Intern
