# Level 3 – Task 3: Data Cleaning

## Project Overview
This project demonstrates professional data cleaning techniques using Python, Pandas and NumPy. A deliberately messy customer dataset was inspected and transformed into a cleaner, analysis-ready dataset.

## Objectives
- Identify missing values and duplicate records.
- Standardise inconsistent text and date formats.
- Detect invalid values and numerical outliers.
- Correct column data types.
- Compare data quality before and after cleaning.
- Export the cleaned dataset as a CSV file.

## Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab / Jupyter Notebook

## Dataset
The project uses a raw customer dataset containing:
- CustomerID
- Name
- Age
- City
- Purchase_Amount
- Signup_Date

## Data Cleaning Performed

1. **Data Quality Assessment:** Inspected missing values, duplicates, data types, unique values and numerical ranges.
2. **Duplicate Removal:** Identified and removed exact duplicate records.
3. **Age Cleaning:** Converted negative age values into missing values and used median imputation.
4. **City Standardisation:** Removed extra spaces and standardised text casing. Missing values were filled using the mode.
5. **Purchase Amount:** Filled missing values using median imputation.
6. **Date Standardisation:** Converted Signup_Date into datetime format. Missing or invalid dates were retained as missing.
7. **Outlier Detection:** Applied the Interquartile Range (IQR) method to identify numerical outliers. Detected outliers were retained for further investigation.
8. **Data Type Correction:** Converted identifiers and categorical columns to string types and numerical columns to appropriate numeric types.

## Before and After Comparison
A comparison report was generated to evaluate:
- Total rows and columns
- Missing values
- Duplicate records
- Data types

## Output
The final cleaned dataset is saved as:

`Cleaned_Customer_Data.csv`

## Project Files
- `Data_Cleaning_Customer_Dataset.ipynb` – Complete notebook with code and explanations.
- `raw_customer_data.csv` – Original dataset.
- `Cleaned_Customer_Data.csv` – Cleaned dataset.
- `README.md` – Project documentation.

## Conclusion
This project demonstrates a structured data cleaning workflow. The final dataset has standardised text, corrected data types, handled missing values and removed exact duplicate records. It is better prepared for future data analysis.
