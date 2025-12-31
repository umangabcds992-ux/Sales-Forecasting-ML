# Sales-Forecasting-ML
Master’s degree project focused on predicting retail sales under uncertain economic conditions using BI and machine learning techniques. Analyzes key factors such as VAT changes, import restrictions, promotions, and new SKUs to support data-driven decision-making in Sri Lanka’s retail sector.
# Predicting Retail Sales Under Uncertain Economic Conditions
### MSc Business Analytics – Machine Learning Project

## Project Overview
This project was developed as part of my **Master’s Degree in Business Analytics** at the **Informatics Institute of Technology (IIT), Sri Lanka**, affiliated with **Robert Gordon University (RGU), UK**.

The study focuses on **predicting retail sales quantities under uncertain economic conditions after 2020 in Sri Lanka**, using **supervised machine learning regression models**.  
In addition to forecasting, the project identifies **key economic and business factors** that significantly influence retail sales performance.---

## Problem Statement
Following the economic instability after 2020, retail organizations in Sri Lanka faced:
- High volatility in sales quantities
- Reduced reliability of traditional forecasting methods
- Difficulty in planning inventory, promotions, and procurement
This project addresses the need for a **robust, data-driven sales forecasting approach** that performs well under uncertain economic conditions.---

## Research Question
**What factors affect retail sales at XYZ Company, and which machine learning model is most suitable for forecasting future sales under uncertain economic conditions?**---

## Research Objectives
- Identify key factors affecting retail sales quantity
- Analyze sales behavior for **Fashion** and **Home Equipment (TV)** categories
- Build and compare multiple **machine learning regression models**
- Evaluate model performance using **RMSE** and **MAPE**
- Identify the most influential variables affecting sales---

## Dataset Description
The dataset was manually consolidated from multiple internal and external sources.

### Key Variables:
- Year
- Month
- Product Category (Fashion / TV)
- Sales Quantity *(Target Variable)*
- VAT Changes
- Import Restrictions
- Number of Promotions
- Number of New SKUs

>  **Data Confidentiality Notice**  
> Original company data cannot be shared due to confidentiality.  
> Sample or anonymized datasets are included for demonstration purposes only.---

## Machine Learning Models Used
The following **supervised regression models** were implemented and evaluated:
- K-Nearest Neighbors (KNN)
- Artificial Neural Network (ANN)
- Decision Tree Regression (DT)
- Support Vector Machine (SVM)
- Random Forest (RF)
- Multiple Linear Regression *(used for factor impact analysis)*---

## Methodology
1. **Data Preprocessing**
   - Handling missing values
   - Encoding categorical variables
   - Normalization for distance-based algorithms

2. **Feature Selection**
   - Selection of economically meaningful predictors

3. **Train-Test Split**
   - 75% training data
   - 25% testing data

4. **Model Training**
   - Separate models for Fashion and TV categories

5. **Model Evaluation**
   - Root Mean Squared Error (RMSE)
   - Mean Absolute Percentage Error (MAPE)

6. **Factor Impact Analysis**
   - Multiple Linear Regression to identify influential variables---

## Model Evaluation Metrics
- **RMSE (Root Mean Squared Error)**  
  Measures prediction accuracy by penalizing larger errors.

- **MAPE (Mean Absolute Percentage Error)**  
  Measures average percentage error between actual and predicted values.

Lower RMSE and MAPE values indicate better model performance and generalizability.---

## Key Findings
- **KNN and Random Forest** models demonstrated strong performance under uncertain economic conditions
- Promotions and VAT changes showed a significant impact on sales quantity
- Import restrictions heavily affected Home Equipment (TV) sales
- Fashion category showed higher resilience compared to Home Equipment---

## Tools & Technologies
- **R Studio** – Machine learning modeling and evaluation
- **Microsoft Excel** – Data consolidation and preparation
- Machine Learning & Statistical Libraries in R---
