# Data Cleaning and Preparation - Task 2

## 📊 Project Overview
This project focuses on Data Cleaning and 
Preparation using Python and Pandas library 
as part of the Data Analyst Internship at 
SkillCraft Technology. The goal was to load 
a real world dataset, identify issues, clean 
it and export the cleaned version.

## 🛠️ Tools & Libraries Used
- Python 3
- Pandas Library
- Google Colab (Jupyter Notebook)

## 📁 Dataset Information
- Source: Superstore Sales Dataset
- Records: 9994 rows
- Columns: 21 columns
- Fields: Order ID, Order Date, Ship Date,
  Customer Name, Segment, Category, 
  Sub-Category, Sales, Quantity, 
  Discount, Profit etc.

## 🧹 Data Cleaning Steps Performed

### Step 1: Load Dataset
- Loaded CSV file using pd.read_csv()
- Used encoding='latin1' to handle 
  special characters

### Step 2: Explore Dataset
- Checked shape: 9994 rows × 21 columns
- Displayed first 5 rows using df.head()
- Checked all column data types

### Step 3: Handle Missing Values
- Used df.isnull().sum() to check
- Result: No missing values found ✅

### Step 4: Remove Duplicates
- Used df.duplicated().sum() to check
- Result: No duplicate rows found ✅

### Step 5: Convert Date Columns
- Order Date: object → datetime64
- Ship Date: object → datetime64
- Used pd.to_datetime() for conversion

### Step 6: Fix Postal Code
- Changed from integer to string format
- Used str.zfill(5) to preserve leading zeros

### Step 7: Export Cleaned Data
- Exported to Superstore_Cleaned.csv
- Used df.to_csv() with index=False

## 🔍 Key Findings
- Dataset had no missing values
- Dataset had no duplicate rows
- Date columns were in wrong object 
  format → Converted to datetime!
- Postal Code was integer type 
  → Fixed to string format!

## 📂 Files in Repository
- SCT_DA_2_Data_Cleaning.ipynb 
  → Complete Colab Notebook with code
- Superstore_Cleaned.csv 
  → Final cleaned dataset

## 👩‍💻 Author
Bhagyashree | Data Analyst Intern
SkillCraft Technology | May 2026
