# Waze-User-Churn-Analysis

## Project Overview

This project focuses on analyzing user churn patterns in the Waze application using Python.

The main objective is to explore user behaviour and identify differences between users who continue using Waze (retained users) and those who stop using the application (churned users).

This project was completed as part of the **Google Advanced Data Analytics Professional Certificate**.

## Business Problem

User churn is an important challenge for businesses that rely on customer engagement.

Waze aims to understand user behaviour and identify patterns associated with users leaving the application.

Through exploratory data analysis, this project investigates user activity, driving behaviour, device preferences, and differences between churned and retained users.

## Project Objectives

- Explore and understand the Waze dataset.
- Identify and examine missing values.
- Analyze user distribution by device type.
- Compare churned and retained users.
- Examine driving activity and usage patterns.
- Investigate whether device type is associated with user churn.

## Tools & Technologies

- Python
- Pandas
- Jupyter Notebook
- Anaconda Navigator

## Dataset Description

The dataset contains information about Waze users, including:

- User ID
- User labels (Churned and Retained)
- Sessions and drives
- Total sessions
- Days after onboarding
- Navigation activity
- Driving distance
- Driving duration
- Activity days
- Driving days
- Device type

## Project Workflow

### 1. Data Exploration

- Inspected the first few rows using `df.head()`.
- Examined dataset structure using `df.info()`.
- Checked the number of rows, columns, and data types.
- Identified missing values using `isnull()`.

### 2. Missing Value Analysis

- Identified missing values in the dataset.
- Examined the distribution of missing labels by device type.
- Compared rows with missing labels against rows with available labels.

### 3. Descriptive Statistics

- Calculated summary statistics using `describe()`.
- Compared median values for churned and retained users.
- Examined driving activity and user engagement patterns.

### 4. User Behaviour Analysis

- Calculated kilometres per drive.
- Calculated drives per driving day.
- Grouped users by their labels.
- Compared the driving behaviour of churned and retained users.

### 5. Device and Churn Analysis

- Calculated Android and iPhone user counts.
- Examined device distribution percentages.
- Used `value_counts()` to analyze user categories.
- Used `groupby()` to compare device preferences by user label.
- Used `pd.crosstab()` to compare churn rates between Android and iPhone users.

## Key Findings

### 1. Missing Values

- The dataset contained 700 missing values, all found in the `label` column.
- Among users with missing labels, 63.86% were iPhone users and 36.14% were Android users.
- All other variables had no missing values.

### 2. Device Distribution

- iPhone users represented 64.48% of the dataset.
- Android users represented 35.52% of the dataset.

### 3. User Churn

Among users with available labels:

- 82.26% of users were retained.
- 17.74% of users churned.

### 4. User Behaviour

The comparison of median statistics showed:

- Churned users had a median of 59 sessions, compared to 56 for retained users.
- Churned users had a median of 50 drives, compared to 47 for retained users.
- Median kilometres per drive were similar: 74.11 km for churned users and 75.01 km for retained users.
- Churned users had a higher median number of drives per driving day (10) compared to retained users (4.06).

### 5. Churn by Device

- Android users had a churn rate of 17.56%.
- iPhone users had a churn rate of 17.83%.
- The difference between the two churn rates was approximately 0.27 percentage points.

This suggests that device type alone does not show a substantial difference in user churn rates.

## Conclusion

This project provided an opportunity to explore user churn patterns and understand differences in user behaviour through exploratory data analysis.

The analysis showed that most users with available labels were retained, while a smaller percentage churned.

Churned and retained users showed some differences in sessions, drives, and driving frequency. However, the churn rates of Android and iPhone users were very similar.

These findings provide useful insights into user behaviour and can help guide further investigation into factors associated with user churn.

## Skills Demonstrated

- Data Exploration
- Data Cleaning and Missing Value Analysis
- Exploratory Data Analysis (EDA)
- Python Programming
- Data Manipulation with Pandas
- Descriptive Statistics
- Grouping and Aggregation
- Data Interpretation
- Analytical Thinking

## Project Information

**Project:** Waze User Churn Analysis

**Course:** Google Advanced Data Analytics Professional Certificate

**Project Type:** Academic / Course Project
