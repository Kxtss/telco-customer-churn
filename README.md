# Telco Customer Churn Prediction Project

This project focuses on identifying the key factors that cause customers to leave a telecommunications company (customer churn) and developing a predictive model to forecast this behavior. The ultimate goal is to propose concrete and data-driven retention strategies.

## Project Structure

The analysis and modeling process is documented in the Jupyter Notebook: `TelcoCustomerChurn.ipynb`.

### 1. Data Loading and Exploration

* **Objective:** Load the dataset and perform an initial inspection to understand its structure, data types, and identify missing values.
* **Key Steps:**
    * Loading the dataset from the specified source.
    * Checking the first few rows (`head()`) and data information (`info()`).
    * Handling initial data cleaning, specifically converting the `TotalCharges` column to a numeric format and addressing empty values.

### 2. Data Cleaning and Preprocessing

* **Objective:** Prepare the raw data for machine learning modeling.
* **Key Steps:**
    * Handling remaining missing values (imputation or removal).
    * **Encoding:** Converting categorical features (e.g., gender, service types) into a numerical format using techniques like One-Hot Encoding.
    * **Scaling:** Standardizing numerical features (e.g., `tenure`, `MonthlyCharges`) using `StandardScaler` to ensure they contribute equally to the model.

### 3. Exploratory Data Analysis (EDA)

* **Objective:** Visualize and understand the relationship between different features and the target variable (`Churn`).
* **Key Insights:**
    * Analysis of the imbalance in the `Churn` variable.
    * Visualization of the impact of services like **Contract**, **OnlineSecurity**, and **TechSupport** on customer attrition.

### 4. Conclusions and Proposals

* **Objective:** Interpret the best-performing model to derive actionable insights for the business.
* **Key Findings:**
    * Determining the **Feature Importance** (e.g., from the Random Forest model) to highlight the variables most predictive of churn.
    * Developing a table of findings and **strategic recommendations** (e.g., service bundles, pricing adjustments) based on the data analysis.

***

## Dataset Source

The dataset used for this project was obtained from Kaggle:
[Telco Customer Churn IBM Dataset](https://www.kaggle.com/datasets/yeanzc/telco-customer-churn-ibm-dataset)