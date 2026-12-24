
# DATA CLEANING PROJECT REPORT

## 1. Project Overview

Project: Titanic Dataset Cleaning
Level: Level 1 - Task 3
Tools: Python, Pandas, NumPy, Jupyter Notebook

## 2. Objective

The objective was to identify and correct data quality
issues in a deliberately messy dataset.

## 3. Dataset Information

Original rows: 891
Cleaned rows: 891
Total columns: 12

## 4. Data Quality Assessment

Missing values before cleaning: 866
Missing values after cleaning: 0

Duplicate rows before cleaning: 0
Duplicate rows after cleaning: 0

## 5. Missing Value Treatment

- Age: Missing values replaced using median.
- Embarked: Missing values replaced using mode.
- Cabin: Missing values replaced with Unknown.

## 6. Duplicate Handling

Duplicate records were identified and removed using
Pandas duplicated() and drop_duplicates() methods.

## 7. Data Standardisation

- Sex values converted to lowercase.
- Embarked values converted to uppercase.
- Unnecessary surrounding spaces removed.

## 8. Outlier Detection

The Interquartile Range (IQR) method was used to identify
potential outliers in Age and Fare.

Potential outliers were retained rather than removed
without sufficient justification.

## 9. Data Type Correction

- PassengerId converted to string.
- Age and Fare converted to float.
- Survived, Pclass, SibSp and Parch converted to integer.
- Sex and Embarked converted to string.

## 10. Before and After Comparison

| Metric | Before | After |
|---|---:|---:|
| Rows | 891 | 891 |
| Columns | 12 | 12 |
| Missing values | 866 | 0 |
| Duplicate rows | 0 | 0 |

## 11. Conclusion

The Titanic dataset was inspected and cleaned using
Python, Pandas and NumPy.

Missing values were handled, duplicate records were
checked, categorical values were standardised, potential
outliers were investigated, and data types were corrected.

The cleaned dataset was exported as a CSV file for
further analysis.
