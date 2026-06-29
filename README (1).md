# Titanic Data Cleaning and Exploratory Data Analysis

## Project Title

**Titanic Data Cleaning and Exploratory Data Analysis (EDA)**

## Objective

The objective of this project is to clean the Titanic dataset by handling missing values, removing unnecessary data, and preparing it for analysis. After cleaning, exploratory data analysis (EDA) is performed to identify patterns, relationships, and factors that influenced passenger survival.

## Dataset

- **Dataset:** Titanic Dataset
- **Source:** Kaggle
- **Records:** 891 passengers
- **Features:** Passenger ID, Passenger Class, Name, Sex, Age, Fare, Embarked, Survival Status, and other passenger information.

## Data Cleaning Steps

The following preprocessing steps were performed:

- Loaded the Titanic dataset using Pandas.
- Checked for missing values.
- Filled missing values in the **Age** column using the median.
- Filled missing values in the **Embarked** column using the mode.
- Removed the **Cabin** column due to a large number of missing values.
- Checked and removed duplicate records.
- Saved the cleaned dataset as **titanic_cleaned.csv**.

## Exploratory Data Analysis

The cleaned dataset was analyzed using various visualizations:

- Survival Count
- Gender Distribution
- Age Distribution
- Passenger Class vs Survival
- Correlation Heatmap

These visualizations helped understand how different features relate to passenger survival.

## Key Insights

- More passengers did not survive than survived.
- Female passengers had a higher survival rate than male passengers.
- First-class passengers had a better chance of survival compared to second and third-class passengers.
- Most passengers were between 20 and 40 years old.
- Passenger class and fare showed a noticeable relationship with survival.

## Tools Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Conclusion

This project demonstrates the complete process of preparing raw data for analysis and extracting meaningful insights through visualization. The cleaned dataset produced in this project can be used for further machine learning tasks, such as predicting passenger survival.