# Data Cleaning and Preprocessing – Titanic Dataset

## Project Overview
This project focuses on cleaning and preprocessing the Titanic dataset using Python. The objective is to identify and handle missing values, remove duplicate records, detect outliers, and prepare a clean dataset for further analysis.

## Objectives
- Identify and handle missing values.
- Remove duplicate records.
- Detect and handle outliers.
- Correct data types.
- Standardize inconsistent data.
- Export the cleaned dataset for further analysis.

## Technologies Used
- Python
- Pandas
- NumPy
- Jupyter Notebook
- Matplotlib

## Dataset
**Dataset Name:** Titanic Dataset

**Source:** Kaggle – Titanic: Machine Learning from Disaster

The dataset contains passenger information such as age, gender, passenger class, fare, and survival status.

## Data Cleaning Steps
1. Loaded and explored the Titanic dataset.
2. Identified missing values.
3. Filled missing Age values using the median.
4. Filled missing Embarked values using the mode.
5. Handled missing Cabin values using "Unknown".
6. Removed duplicate records.
7. Standardized categorical values.
8. Detected outliers in Age and Fare using the IQR method.
9. Corrected data types.
10. Exported the cleaned dataset as a CSV file.

## Project Structure
```text
Data-Cleaning-Analysis/
├── dataset/
│   └── train.csv
├── notebooks/
│   └── Data_Cleaning_Analysis.ipynb
├── output/
│   └── titanic_cleaned.csv
├── reports/
│   └── Data_Cleaning_Report.md
└── README.md
```

## Output
The cleaned dataset is saved as:

`output/titanic_cleaned.csv`

A detailed analysis report is available in the `reports` folder.

## Key Learning Outcomes
- Practical experience with data preprocessing.
- Working with Pandas and NumPy.
- Handling missing and duplicate values.
- Understanding outlier detection.
- Preparing datasets for data analysis.

## Conclusion
This project provided practical experience in data cleaning and preprocessing using Python. The cleaned dataset is now organized and ready for further exploratory data analysis and machine learning applications.

---
**Project Category:** Data Analytics Internship – Task 1  
**Created by:** M. Sreeja  
**GitHub:** [manthenasreeja6-ux](https://github.com/manthenasreeja6-ux)
