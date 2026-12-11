# Mall Customer Segmentation – Data Cleaning and Preprocessing

## 1. Project Overview

This project focuses on cleaning and preprocessing the Mall Customer Segmentation dataset as part of my Data Analyst Internship (Task 1).

The objective is to identify potential data quality issues and prepare a clean, structured dataset for further analysis.

## 2. Dataset Information

The dataset contains customer information, including:

- Customer ID
- Gender
- Age
- Annual Income
- Spending Score

**Dataset size:** 200 rows and 5 columns.

## 3. Tools and Technologies

- Python
- Pandas
- Jupyter Notebook
- Microsoft Excel
- GitHub

## 4. Data Cleaning Operations

The following operations were performed:

1. **Missing Values:** Checked using `isnull()`. No missing values were found.
2. **Duplicate Records:** Checked using `duplicated()` and applied `drop_duplicates()`. No duplicate records were found.
3. **Text Standardization:** Standardized Gender values using `str.strip()` and `str.title()`.
4. **Column Renaming:** Converted column headers into lowercase names using underscores.
5. **Data Type Verification:** Checked and assigned appropriate data types to each column.
6. **Data Validation:** Rechecked missing values, duplicates and data types.

## 5. Final Results

| Parameter | Result |
|---|---:|
| Total Records | 200 |
| Total Columns | 5 |
| Missing Values | 0 |
| Duplicate Records | 0 |

## 6. Project Files

- `Mall_Customers.csv` – Original dataset.
- `mall_customers_cleaned.csv` – Cleaned dataset.
- `Mall_Customer_Cleaning.ipynb` – Jupyter Notebook containing the Python code.
- `cleaning_summary.txt` – Summary of cleaning operations.
- `README.md` – Project documentation.

## 7. Conclusion

The Mall Customer Segmentation dataset was successfully inspected, cleaned and validated using Python Pandas.

The resulting dataset is structured and ready for further data analysis and customer segmentation.

**Internship Task:** Task 1 – Data Cleaning and Preprocessing.