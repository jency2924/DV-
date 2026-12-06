# Week 13: Hotel Booking Demand Analytics

## Project Overview
This project focuses on analyzing the Hotel Booking Demand Dataset, which contains reservation details from City Hotels and Resort Hotels. The main objective is to understand booking patterns, customer behavior, cancellation trends, and revenue-related factors through data cleaning, feature engineering, and data analysis.

## Objectives
- Explore the Hotel Booking Demand dataset.
- Identify and handle missing values.
- Remove duplicate records and check invalid values.
- Create new features related to guest count and stay duration.
- Analyze reservation cancellations across hotel types.
- Detect outliers in Lead Time and Average Daily Rate (ADR).

## Tools and Technologies
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Tasks Completed

### Task 1: Dataset Exploration
- Loaded the Hotel Booking Demand dataset using Pandas.
- Displayed the first and last five records.
- Identified the number of rows and columns.
- Examined column names and data types.
- Generated descriptive statistics.
- Analyzed reservation status attributes.
- Studied Lead Time distribution using visualization.

### Task 2: Data Cleaning
- Identified missing values in the dataset.
- Handled missing values in country, agent, and company columns using "Unknown".
- Handled missing values in the children column.
- Checked and removed duplicate records.
- Examined invalid and inconsistent values.

### Task 3: Feature Engineering
Created two new columns:

1. **total_stay_duration**
   - Calculated using weekend nights and weekday nights.

2. **total_guests**
   - Calculated using adults, children, and babies.

Verified the newly created features.

### Task 4: Reservation Analytics
- Calculated total reservations.
- Identified canceled and non-canceled reservations.
- Calculated the overall cancellation percentage.
- Calculated cancellation percentages for City Hotel and Resort Hotel separately.
- Compared booking patterns between both hotel types.
- Analyzed the relationship between Lead Time and cancellations.

### Task 5: Outlier Detection
- Detected Lead Time outliers using the IQR method.
- Detected ADR outliers using the IQR method.
- Calculated lower and upper bounds.
- Identified the number of outliers.
- Decided to retain valid outliers to preserve useful booking information.

## Key Features
- Data exploration and cleaning
- Missing value handling
- Duplicate removal
- Feature engineering
- Cancellation analysis
- Hotel type comparison
- Outlier detection using IQR
- Data visualization

## Deliverables
- Cleaned Hotel Booking Demand Dataset (CSV)
- Python Notebook (IPYNB)
- Engineered features: total_stay_duration and total_guests
- Cancellation analysis
- Outlier detection results
- Summary of findings

## Conclusion
This project helped analyze hotel reservation patterns, customer behavior, and cancellation trends. The analysis provides useful insights that can support hotel management in improving reservation planning, reducing cancellations, and making better business decisions.

---
**Project:** Week 13 – Hotel Booking Demand Analytics  
**Domain:** Data Analytics  
**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, Google Colab
