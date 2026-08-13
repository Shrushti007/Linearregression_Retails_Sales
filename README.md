# Linearregression_Retails_Sales
This project focuses on predicting retail sales revenue using Linear Regression and identifying the key factors that influence sales performance. The analysis combines data preprocessing, exploratory data analysis (EDA), feature engineering, visualization, and machine learning to transform retail transaction data into actionable business insights.

📊 Retail Sales Prediction using Linear Regression

📌 Project Overview

This project focuses on analyzing retail transaction data and building a Linear Regression model to predict Sales.

The project follows an end-to-end data analytics and machine learning workflow, including data preprocessing, exploratory data analysis (EDA), feature engineering, visualization, model building, and model evaluation.

The analysis uses retail transaction information such as store, region, customer demographics, product category, quantity, unit price, discount, profit, payment method, and loyalty status to understand sales patterns and build a predictive model.

🎯 Project Objectives

Analyze retail sales patterns and trends

Understand the factors associated with sales performance

Clean and preprocess retail transaction data

Perform exploratory data analysis

Engineer useful features from transaction data

Encode categorical variables for machine learning

Build a Linear Regression model for Sales prediction

Evaluate model performance using regression metrics

Generate business-oriented insights from the analysis

📂 Dataset

The dataset contains 1,020 retail transaction records and 15 columns.

Main Features

Feature

Description

TransactionID

Unique transaction identifier

Date

Transaction date

Store

Store identifier

Region

Region identifier

CustomerAge

Customer age

Gender

Customer gender

Category

Product category

Product

Product identifier

Quantity

Quantity purchased

UnitPrice

Price per unit

Discount

Discount applied to the transaction

Profit

Profit generated

Payment

Payment method

Loyalty

Customer loyalty indicator

Sales

Sales value / prediction target

🎯 Target Variable

Y = Sales

📈 Features (X)

The project uses relevant transaction and customer attributes as predictors, including:

Quantity

Unit Price

Discount

Customer Age

Store

Region

Gender

Category

Product

Payment

Loyalty

Note: Before final model deployment, features that directly determine Sales should be checked carefully to avoid data leakage.

🔄 Project Workflow

Raw Retail Data
      ↓
Data Understanding
      ↓
Data Cleaning
      ↓
Missing Value Treatment
      ↓
Duplicate Check
      ↓
Exploratory Data Analysis
      ↓
Feature Engineering
      ↓
Categorical Encoding
      ↓
Train-Test Split
      ↓
Linear Regression Model
      ↓
Model Evaluation
      ↓
Business Insights

🧹 Data Preprocessing

The project includes:

Checking dataset shape and structure

Identifying missing values

Treating missing numerical values

Treating missing categorical values

Checking duplicate records

Converting data types where required

Extracting date-related features

Preparing categorical variables for machine learning

📊 Exploratory Data Analysis

The analysis explores:

Sales distribution

Sales trends over time

Store-wise sales

Region-wise sales

Category-wise performance

Quantity and Unit Price relationships

Discount and Sales relationship

Profit patterns

Customer demographics

Correlation between numerical variables

Visualizations are created using Matplotlib and Seaborn.

🤖 Machine Learning Model

Linear Regression

Linear Regression is used to estimate the relationship between the target variable (Sales) and selected independent variables.

from sklearn.linear_model import LinearRegression

model = LinearRegression()
model.fit(X_train, y_train)

y_pred = model.predict(X_test)

📏 Model Evaluation

The model can be evaluated using:

MAE — Mean Absolute Error

MSE — Mean Squared Error

RMSE — Root Mean Squared Error

R² Score — Coefficient of Determination

These metrics help measure how closely the predicted sales values match the actual sales values.

💡 Business Insights

The project aims to help answer questions such as:

Which stores generate higher sales?

Which product categories contribute most to revenue?

How does discount relate to sales?

How does quantity influence sales?

Which customer characteristics are associated with sales performance?

How accurately can retail sales be predicted?

These insights can support sales planning, inventory decisions, pricing analysis, and promotional strategies.

🛠️ Technologies Used

Python

Pandas

NumPy

Matplotlib

Seaborn

Scikit-learn

Jupyter Notebook

📁 Project Structure

Retail-Sales-Prediction/
│
├── data/
│   └── retail_sales.csv
│
├── notebooks/
│   └── Retail_Sales.ipynb
│
├── images/
│   ├── sales_trend.png
│   ├── correlation_heatmap.png
│   └── actual_vs_predicted.png
│
├── README.md
├── requirements.txt
└── .gitignore

🚀 How to Run the Project

1. Clone the repository

git clone YOUR_GITHUB_REPOSITORY_URL

2. Navigate to the project folder

cd Retail-Sales-Prediction

3. Install the required libraries

pip install -r requirements.txt

4. Open the notebook

jupyter notebook

Open:

notebooks/Retail_Sales.ipynb

Run the cells from beginning to end.

📌 Future Improvements

Compare Linear Regression with Ridge and Lasso Regression

Add advanced feature engineering

Build an interactive Streamlit dashboard

Add sales forecasting capabilities

Compare multiple machine learning models

Deploy the model as a web application

👩‍💻 Author

Shrushti

Data Science | Data Analytics | Machine Learning

⭐ Project Highlights

Domain: Retail Analytics
Problem Type: Regression
Machine Learning Algorithm: Linear Regression
Target Variable: Sales
Primary Goal: Retail Sales Prediction

⭐ If you find this project useful, consider giving the repository a star!
