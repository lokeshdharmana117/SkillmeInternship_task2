# SurveyLens - Employee Survey Data Cleaning & Feature Engineering

## 1. Project Overview
This project focuses on cleaning and transforming an Employee Survey Dataset using Python and Pandas.

The main objective is to standardise inconsistent categories, handle missing values, create new features, and convert categorical data into numerical representations.

## 2. Dataset
- Dataset Name: Employee Survey – Employee Life Experience and Job Satisfaction Insights
- Source: Kaggle
- Author: lainguyn123
- Dataset Link: https://www.kaggle.com/datasets/lainguyn123/employee-survey
- File Name: employee_survey.csv
- Records: 3,025
- Original Columns: 23

## 3. Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## 4. Tasks Performed

### A. Data Inspection
- Loaded the employee survey CSV file.
- Examined shape, size, columns and data types.
- Generated descriptive statistics.
- Identified numerical and categorical columns.
- Checked unique values in each column.

### B. Category Standardisation
- Used str.strip() to remove unwanted spaces.
- Used str.lower() to standardise text.
- Used replace() with a mapping dictionary.
- Created a reusable clean_categories() function.
- Compared categories before and after cleaning.

### C. Missing Value Handling
- Identified missing values using isnull().
- Introduced missing values for practice in selected columns.
- Used median imputation for numerical columns.
- Used 'Unknown' for categorical missing values.

### D. Feature Engineering
Created new columns:
- Experience_Level: Junior, Mid and Senior.
- Age_Group: Young, Adult, Middle Age and Senior.

Used Pandas cut() to create grouped features.

### E. One-Hot Encoding
Used pandas.get_dummies() to encode:
- MaritalStatus
- Dept
- EmpType

Converted categorical values into numerical columns.

### F. Data Comparison
- Compared unique categorical values before and after cleaning.
- Inspected the transformed DataFrame.
- Checked the newly created columns.

### G. Exporting
Saved the cleaned dataset as:
Survey_clean.csv

## 5. Key Pandas Functions Used
- select_dtypes()
- unique()
- nunique()
- str.strip()
- str.lower()
- replace()
- fillna()
- median()
- pd.cut()
- pd.get_dummies()
- isnull()
- to_csv()

## 6. Project Output
- Cleaned employee survey dataset.
- Standardised categorical values.
- Handled missing values.
- Created new feature columns.
- Encoded categorical variables.
- Exported the cleaned CSV file.

## 7. How to Run
1. Download or clone the project.
2. Keep employee_survey.csv in the notebook folder.
3. Install the required libraries:

   pip install pandas numpy matplotlib seaborn

4. Open Task2.ipynb in Jupyter Notebook.
5. Run all notebook cells.
6. Find the exported Survey_clean.csv file.

## 8. Conclusion
This project provided practical experience in real-world data cleaning and feature engineering using Pandas.

It demonstrates how raw employee survey data can be transformed into a structured dataset suitable for further exploratory data analysis and machine learning.
