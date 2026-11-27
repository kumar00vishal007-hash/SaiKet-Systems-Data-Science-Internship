# Customer Churn Analysis and Prediction — SaiKet Systems Data Science Internship

## Project Overview
This repository contains my completed tasks for the **Data Science Internship** at **SaiKet Systems**. The objective of this project is to analyze customer behavior in a telecommunications dataset (`Telco_Customer_Churn_Dataset.csv` — 7,043 records, 21 features), identify key churn drivers, build machine learning models to predict at-risk customers, and provide actionable retention recommendations.

## Repository Structure
- `Task1_Data_Preparation.ipynb` — Data loading, cleaning (`TotalCharges` type conversion and missing value imputation), categorical encoding, and stratified train-test splitting (80/20).
- `Task2_Exploratory_Data_Analysis.ipynb` — Overall churn rate calculation (26.54%) and visual analysis across demographics, tenure, contract types, and payment methods.
- `Task3_Customer_Segmentation.ipynb` — Customer segmentation by tenure, monthly charges, and contract type to identify high-value at-risk segments.
- `Task4_Churn_Prediction_Model.ipynb` — Training, evaluation, and hyperparameter tuning of Logistic Regression, Decision Tree, and Random Forest models.
- `Task5_Model_Evaluation_and_Interpretation.ipynb` — Model evaluation using ROC-AUC curve, classification metrics, and top churn feature importance analysis.
- `Task6_Business_Recommendations.ipynb` — Data-driven retention strategies and estimated revenue impact analysis.
- `Telco_Customer_Churn_Dataset  (3).csv` — Dataset used for analysis and modeling.

## Key Insights
- **Overall Churn Rate:** 26.54% (1,869 out of 7,043 customers churned).
- **Contract Type Impact:** Month-to-month contract customers have the highest churn rate (42.71%), compared to One-year (11.27%) and Two-year (2.83%) contracts.
- **Tenure Effect:** Churned customers had an average tenure of ~18 months compared to ~37.6 months for retained customers.
- **Payment Method:** Electronic check users showed the highest churn rate (45.29%) among all payment methods.

## Tools & Technologies Used
- **Language:** Python
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn
- **Environment:** Google Colab / Jupyter Notebook
