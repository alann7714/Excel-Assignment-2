# Excel-Assignment-2
Data Cleaning
Excel Assignment 2: Data Cleaning and Transformation

 Overview
This project demonstrates end-to-end data cleaning, transformation, formatting, and visual highlighting in Microsoft Excel using the Excel Assignment 2 - Data Cleaning and Transformation** workbook. The raw dataset (located in the `Dataset` sheet) consists of product inventory records with the following initial columns:

- `Product ID`
- `Product Name`
- `Brand Name`
- `Price ($)`
- `Quantity`
- `Category`

 Tasks Performed

 1. Handling Missing Values
- **Price Column: Checked the `Price ($)` column for blank/missing values and applied a consistent handling strategy (e.g., flagging missing prices, imputing with category averages, or excluding incomplete records depending on analysis needs).
- Category Column: Evaluated missing values in the `Category` column and proposed/applied an imputation strategy (e.g., inferring the category from `Product Name` / `Brand Name` or assigning an `"Uncategorized"` label).

 2. Correcting Inconsistent Data
- Product Name Standardization: Identified inconsistent casing, spacing, and text formatting in the `Product Name` column.
- Category Typo Correction: Identified spelling errors and typos in the `Category` column.
- Find & Replace: Used Excel's Find and Replace (`Ctrl + H`) to standardize text formatting in `Product Name` and correct misspellings in `Category`.

 3. Removing Duplicates
- Identified exact duplicate rows across all columns of the dataset.
- Used Excel's Remove Duplicates feature (`Data > Remove Duplicates`) with all columns selected to ensure only unique records remain.

4. Splitting and Merging Data
- Split `Product ID`: Separated the `Product ID` column into two distinct columns—`Manufacturing Date` and `Country Code`—and stripped any unnecessary characters or delimiters.
- Merge Columns: Combined `Brand Name` and `Product Name` into a single unified column named `Product Brand`.

5. Number Formatting
- Price: Formatted the `Price ($)` column using Currency format.
- Manufacturing Date: Formatted the `Manufacturing Date` column to display dates in `DD-MM-YYYY` format.

 6. Conditional Formatting
- Price Visualization: Applied **Data Bars / Color Scales** conditional formatting to the `Price ($)` column to visually compare product prices at a glance.
- Category Highlighting:** Created a custom conditional formatting rule on the `Category` column to highlight all cells where the value equals `Electronics`.


Repository Contents
- `Excel Assignment 2 - Data Cleaning and Transformation.xlsx` — Workbook containing the `Instructions` sheet and the cleaned/transformed `Dataset` sheet.
- `README.md` — Project documentation summarizing the data cleaning and transformation workflow.


 Tools Used
- Microsoft Excel (Data Cleaning, Find & Replace, Remove Duplicates, Text to Columns / Formulas, Number Formatting, Conditional Formatting)
