# Employee-Data-Analysis

# Employee Data Analysis

## Project Overview
This project focuses on analyzing IBM HR Analytics Employee Attrition data to understand employee attrition and identify the factors affecting employee retention.

## Dataset
- Dataset Name: IBM HR Analytics Employee Attrition
- File Format: CSV
- Dataset File: WA_Fn-UseC_-HR-Employee-Attrition.csv

## Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook
- VS Code
- Git and GitHub

## Project Objectives
- Load the employee dataset using Pandas.
- Perform initial data analysis.
- Identify missing values and duplicate records.
- Understand the dataset structure and statistics.
- Frame business questions for further analysis.

## Initial Data Analysis
The following operations were performed:

- Dataset shape using `df.shape`
- Dataset information using `df.info()`
- Statistical summary using `df.describe()`
- Missing values using `df.isna().sum()`
- Duplicate records using `df.duplicated().sum()`

## Business Questions
1. Which department has the highest employee attrition?
2. Does employee age affect attrition?
3. Is there a relationship between monthly income and employee attrition?
4. Which job role has the highest employee turnover?
5. Does work-life balance affect employee attrition?

## Project Structure

```text
Employee-Data-Analysis/
│
├── data/
│   └── WA_Fn-UseC_-HR-Employee-Attrition.csv
│
├── notebooks/
│   └── data.ipynb
│
├── reports/
│
├── README.md
└── .gitignore
```

## Git Branch
`feature/data-analysis`

## Conclusion
This project provides an initial understanding of employee data and helps identify important factors related to employee attrition. Further analysis will be performed to answer the business questions.

## Author
Hariharan
