# Credit Risk Exploratory Data Analysis (EDA)

Exploratory analysis of a credit risk dataset using `pandas` and `matplotlib` only (no ML/modeling stage yet).

## Dataset Overview
- Total rows: 1,150 (9 columns)
- Historical labeled clients (`known`): 700 (`Default` rate: 26.14%)
- Unlabeled new applications (`new_apps`): 450 (`Default` is missing)
- Feature completeness: no missing values across predictor columns

## Key Findings
- **Debt-to-income (`Debt_Income`)**: default rate rises sharply from ~12.2% (`<= 8`) to ~85.7% (`25+`).
- **Employment tenure (`Employment`)**: longer tenure lowers risk, from ~49.0% (`0–2` years) down to ~12.2% (`10+` years).
- **Income (`Income`)**: lower median among defaulters (~29 vs. ~36), with weaker separation than debt load or tenure.
- **New applications (`new_apps`)**: broadly comparable in `Debt_Income` (+3.5% median diff) with higher median `Income` (+14.7%) and `Employment` (+14.3%), though `Credit_Debt` is higher (+18.5%).

## How to Run
1. Open `credit_risk_eda.ipynb` in Jupyter Notebook / JupyterLab.
2. Ensure the dataset path matches your local setup.
3. Run all cells from top to bottom (`Restart & Run All`).
4. Dataset used in this EDA: [Kaggle — Credit Risk Analysis for Extending Bank Loans](https://www.kaggle.com/datasets/atulmittal199174/credit-risk-analysis-for-extending-bank-loans).
