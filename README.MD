# Data Cleaning and Preprocessing using Python (Pandas)

## Project Overview

This project demonstrates data cleaning and preprocessing techniques using Python and Pandas. The objective is to prepare a raw dataset for analysis by handling missing values, removing duplicates, standardizing formats, and ensuring data quality.

## Objectives

* Identify and handle missing values.
* Remove duplicate records.
* Standardize column names and text values.
* Convert date columns into a consistent format.
* Verify and correct data types.
* Prepare a clean dataset for analysis.

## Tools Used

* Python 3
* Pandas
* Jupyter Notebook / VS Code

## Data Cleaning Steps

### 1. Loaded the Dataset

Imported the dataset using Pandas and examined its structure.

### 2. Missing Value Treatment

* Checked for null values using `isnull().sum()`.
* Replaced missing values where appropriate using `fillna()`.

### 3. Duplicate Removal

* Identified duplicate records.
* Removed duplicates using `drop_duplicates()`.

### 4. Column Name Standardization

* Converted column names to lowercase.
* Replaced spaces with underscores.

### 5. Date Format Conversion

* Converted date columns to datetime format using `pd.to_datetime()`.

### 6. Data Type Validation

* Verified data types using `info()`.
* Corrected inconsistent data types where required.

## Files Included

* `dataset.csv` – Original dataset
* `data_cleaning.py` – Python script for data cleaning
* `cleaned_dataset.csv` – Final cleaned dataset
* `README.md` – Project documentation

## Results

* Missing values handled successfully.
* Duplicate records removed.
* Data formats standardized.
* Dataset prepared for further analysis and visualization.


